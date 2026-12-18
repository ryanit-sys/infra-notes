# CEPH Storage triển khai

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


1. Components
2. [RADOS Block Device (RBD)](#rbd)
3. [RADOS Gateway (RGW)](#rgw)
4. [Monitor](#Monitor)
5. [Upgrade](#Upgrade)
### Các thành phần
### RBD
### RGW
#### 1. Install Ceph S3 RGW
First I created the keyring to store the keys:
```
ceph-authtool --create-keyring /etc/ceph/ceph.client.radosgw.keyring
```
Next, I generated the keys and added them to the keyring:

```
ceph-authtool /etc/ceph/ceph.client.radosgw.keyring -n client.radosgw.pve1 --gen-key
ceph-authtool /etc/ceph/ceph.client.radosgw.keyring -n client.radosgw.pve2 --gen-key
ceph-authtool /etc/ceph/ceph.client.radosgw.keyring -n client.radosgw.pve3 --gen-key
```

And then I added the proper capabilities:
```
ceph-authtool -n client.radosgw.pve1 --cap osd 'allow rwx' --cap mon 'allow rwx' /etc/ceph/ceph.client.radosgw.keyring
ceph-authtool -n client.radosgw.pve2 --cap osd 'allow rwx' --cap mon 'allow rwx' /etc/ceph/ceph.client.radosgw.keyring
ceph-authtool -n client.radosgw.pve3 --cap osd 'allow rwx' --cap mon 'allow rwx' /etc/ceph/ceph.client.radosgw.keyring
```
Finally, I add the keys to the cluster:

```
ceph -k /etc/ceph/ceph.client.admin.keyring auth add client.radosgw.pve1 -i /etc/ceph/ceph.client.radosgw.keyring
ceph -k /etc/ceph/ceph.client.admin.keyring auth add client.radosgw.pve2 -i /etc/ceph/ceph.client.radosgw.keyring
ceph -k /etc/ceph/ceph.client.admin.keyring auth add client.radosgw.pve3 -i /etc/ceph/ceph.client.radosgw.keyring
```

I also copied the keyring into the Proxmox ClusterFS so that it'd be available on all nodes. Note: I might have been able to generate the key directly in the /etc/pve/priv folder, and saved this step.

```
cp /etc/ceph/ceph.client.radosgw.keyring /etc/pve/priv
```

Add the following lines to `/etc/ceph/ceph.conf`:

```
[client.radosgw.pve1]
        host = pve1
        keyring = /etc/pve/priv/ceph.client.radosgw.keyring
        log file = /var/log/ceph/client.radosgw.$host.log
        rgw_dns_name = s3.example.net

[client.radosgw.pve2]
        host = pve2
        keyring = /etc/pve/priv/ceph.client.radosgw.keyring
        log file = /var/log/ceph/client.radosgw.$host.log
        rgw_dns_name = s3.example.net

[client.radosgw.pve3]
        host = pve3
        keyring = /etc/pve/priv/ceph.client.radosgw.keyring
        log file = /var/log/ceph/client.rados.$host.log
        rgw_dns_name = s3.example.net
```

Here again, I think there's room for optimization. It's my understanding that multiple [client] sections can be combined, so everything below the host line could potentially be merged into a single section to eliminate repetition.

At this point it was time to log into each of the nodes and add the proper packages:
```
apt install radosgw
```
Create systemd service symlink on each node

```
root@pve1:~# mkdir /etc/systemd/system/ceph-radosgw.target.wants
root@pve1:~# ln -s /lib/systemd/system/ceph-radosgw@.service /etc/systemd/system/ceph-radosgw.target.wants/ceph-radosgw@radosgw.radosgw.pve1
root@pve1:~# systemctl daemon-reload
root@pve2:~# mkdir /etc/systemd/system/ceph-radosgw.target.wants
root@pve2:~# ln -s /lib/systemd/system/ceph-radosgw@.service /etc/systemd/system/ceph-radosgw.target.wants/ceph-radosgw@radosgw.radosgw.pve2
root@pve2:~# systemctl daemon-reload
root@pve3:~# mkdir /etc/systemd/system/ceph-radosgw.target.wants
root@pve3:~# ln -s /lib/systemd/system/ceph-radosgw@.service /etc/systemd/system/ceph-radosgw.target.wants/ceph-radosgw@radosgw.radosgw.pve3
root@pve3:~# systemctl daemon-reload
```

And then fire up the gateway per node:

```
root@pve1:~# systemctl enable ceph-radosgw@radosgw.pve1
systemctl start ceph-radosgw@radosgw.pve1
root@pve2:~# systemctl enable ceph-radosgw@radosgw.pve2
systemctl start ceph-radosgw@radosgw.pve2
root@pve3:~# systemctl enable ceph-radosgw@radosgw.pve3
systemctl start ceph-radosgw@radosgw.pve3
```

If all goes well, RADOSGW will create some default pools for you (see below), and you should be able to visit any of your nodes on port 7480 (e.g. [http://pve1.example.net:7480](http://pve1.example.net:7480/)) and you should see something like this:

```
<ListAllMyBucketsResult xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <Owner>
        <ID>anonymous</ID>
        <DisplayName/>
    </Owner>
    <Buckets/>
</ListAllMyBucketsResult>
```

If not, you can follow your logs to troubleshoot:

```
tail -f /var/log/ceph/client.radosgw.pve1.log
```

I was getting warnings on my Ceph cluster that the application hadn't been enabled on pools, so I ran the following:

```
ceph osd pool application enable .rgw.root rgw
ceph osd pool application enable default.rgw.control rgw
ceph osd pool application enable default.rgw.data.root rgw
ceph osd pool application enable default.rgw.gc rgw
ceph osd pool application enable default.rgw.log rgw
ceph osd pool application enable default.rgw.users.uid rgw
ceph osd pool application enable default.rgw.users.email rgw
ceph osd pool application enable default.rgw.users.keys rgw
ceph osd pool application enable default.rgw.buckets.index rgw
ceph osd pool application enable default.rgw.buckets.data rgw
ceph osd pool application enable default.rgw.lc rgw
```

Note: some of these pools showed up only when I needed them, such as creating a user, so I may need to go back and rerun this command with any newly created pools

So now you can setup your first user:

```
radosgw-admin user create --uid=testuser --display-name="Test User" --email=test.user@example.net
```
### Monitor
1. Enable Prometheus
```
ceph mgr module enable prometheus
ceph mgr module ls
ceph config set mgr mgr/prometheus/server_addr 0.0.0.0
ceph config set mgr mgr/prometheus/server_port 9283
ceph config set mgr mgr/prometheus/scrape_interval 20
ceph config set mgr mgr/prometheus/stale_cache_strategy return
```
2. Cài đặt Ceph Exporter
```
#Version < 19.x
apt update
apt install -y ceph-exporter
mkdir -p /etc/systemd/system/ceph-exporter.service.d/
cat << 'EOF' > /etc/systemd/system/ceph-exporter.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/bin/ceph-exporter -f --id admin --setuser root --setgroup ceph
EOF
systemctl daemon-reload
systemctl reset-failed ceph-exporter
systemctl enable --now ceph-exporter
systemctl status ceph-exporter
```

```
#Version 20.2
apt update
apt install -y ceph-exporter
mkdir -p /etc/systemd/system/ceph-exporter.service.d/
cat << 'EOF' > /etc/systemd/system/ceph-exporter.service
[Unit]
Description=Ceph exporter
After=network-online.target ceph.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/ceph-exporter -f --id admin --setuser root --setgroup ceph
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF
rm -rf /etc/systemd/system/ceph-exporter.service.d
systemctl daemon-reload
systemctl enable --now ceph-exporter
systemctl status ceph-exporter
```
### Upgrade
```
Ceph
#17to18
sed -i 's/quincy/reef/' /etc/apt/sources.list.d/ceph.list

#18to19
ceph osd set noout
sed -i 's/reef/squid/' /etc/apt/sources.list.d/ceph.list
apt update
apt full-upgrade -y
systemctl restart ceph-mon.target
ceph mon dump | grep min_mon_release
systemctl restart ceph-mgr.target
systemctl restart ceph-osd.target
ceph osd require-osd-release squid

#Issue Ceph
/usr/share/pve-manager/migrations/pve-cephx-rotate-service-keys --rotate-cluster-keys
/usr/share/pve-manager/migrations/pve-cephx-rotate-service-keys --rotate-cluster-keys --apply
/usr/share/pve-manager/migrations/pve-cephx-rotate-service-keys --apply --confirm-all-clients-refreshed --restrict-ciphers
```
