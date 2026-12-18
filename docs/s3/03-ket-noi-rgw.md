# Kết nối RGW

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM RGW.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/03-rgw
cd /opt/S3-Gateway/03-rgw
```

## Bước 2. Tạo ceph.conf.example

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'ceph.conf.example' <<'S3_CONFIG_EOF'
[client.rgw.gw-a]
keyring = /etc/ceph/ceph.client.rgw.gw-a.keyring
rgw_dns_name = s3-hcm.example.com
rgw_frontends = beast endpoint=192.0.2.11:7480
rgw_enable_ops_log = true
rgw_ops_log_rados = false
rgw_ops_log_file_path = /var/log/ceph/ops.json
rgw_log_nonexistent_bucket = true
S3_CONFIG_EOF
```

## Bước 3. Tạo rgw.service.example

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'rgw.service.example' <<'S3_CONFIG_EOF'
[Unit]
Description=S3 gateway
After=network-online.target
Wants=network-online.target
[Service]
User=ceph
Group=ceph
UMask=0027
ExecStart=/usr/bin/radosgw -f -n client.rgw.gw-a -c /etc/ceph/ceph.conf
Restart=on-failure
[Install]
WantedBy=multi-user.target
S3_CONFIG_EOF
```

# Hợp đồng dữ liệu RGW
Đối chiếu [mã nguồn Tentacle](https://github.com/ceph/ceph/blob/tentacle/src/rgw/rgw_log.cc) với bản đang chạy. Dùng jq chỉ chọn trường an toàn.


## Bước 4. Thực hiện lệnh và kiểm tra kết quả

```bash
tail -n 5 /var/log/ceph/ops.json | jq -c '(.log_entry // .) | {trans_id,user,bucket,operation,http_status}'
```
Kiểm tra mỗi dòng là một JSON. Nếu bản phân phối khác định dạng phải sửa parser trước khi chạy Vector. Không dùng object_owner thay bucket owner. Dùng bucket_owner nếu nguồn có, nếu thiếu thì nhập inventory bằng công cụ phần 08 từ host quản trị. Chỉ suy ra owner theo khoảng hiệu lực được kiểm chứng, để trống nếu thiếu. Với tenant cần tên bucket kèm tenant nhất quán. Chưa xác nhận mapping thì không dùng chung inventory đa tenant.
Không suy đoán anonymous từ dấu gạch ngang hoặc lỗi 403. Trong lab Tentacle 20.2.0, yêu cầu không ký có user=anonymous cả với 200 lẫn 403, còn chữ ký sai trả user rỗng. Chỉ bật RGW_ANON_CONFIRMED=yes khi đã xác nhận marker này với bản đang chạy. Không dùng mã trạng thái làm điều kiện nhận diện. Trường user có thể là tài khoản, không tự suy thành IAM subuser. Log gốc RGW có thể chứa URI ký và access key ID. Phân quyền hạn chế, mã hóa đĩa, giữ ngắn theo yêu cầu gửi bù, không chuyển nguyên dòng sang ClickHouse.


Thực hiện sau phần 02 trên VM RGW mới. Đổi gw-a, IP và domain trong cả unit và cấu hình theo site. FSID và MON nằm trong ceph.conf.min. Không chạy đồng thời unit mẫu và unit radosgw do gói cung cấp cho cùng identity.


## Bước 5. Cài file vào vị trí sử dụng

```bash
install -d -o ceph -g ceph -m 0750 /var/log/ceph
install -m 0640 -o ceph -g ceph ceph.client.rgw.gw-a.keyring /etc/ceph/
cat ceph.conf.min ceph.conf.example > /etc/ceph/ceph.conf
install -m 0644 rgw.service.example /etc/systemd/system/s3-rgw.service
```



## Bước 6. Nạp lại cấu hình dịch vụ

```bash
systemctl daemon-reload
```



## Bước 7. Bật dịch vụ

```bash
systemctl enable --now s3-rgw
journalctl -u s3-rgw -n 30
curl -sSI http://192.0.2.11:7480/
```
Phản hồi S3 403 khi chưa ký có thể hợp lệ. Kiểm tra firewall chỉ nhận từ proxy. Tạo hai user lab trên host quản trị, lưu đầu ra vào kho bí mật, không đưa vào log.


## Bước 8. Thực hiện lệnh và kiểm tra kết quả

```bash
umask 077
radosgw-admin user create --uid=lab-reader --display-name=Reader > reader.secret
radosgw-admin user create --uid=lab-owner --display-name=Owner > owner.secret
```
Dùng profile owner tạo bucket thử ở phần 10. Cấp reader quyền GetObject riêng cho prefix thử, so sánh trước và sau thu hồi. Đối chiếu ID response với trans_id **đầy đủ**, bao gồm với URL ký sẵn. Đọc [hợp đồng log](03-ket-noi-rgw.md). Khi lui dừng s3-rgw, khôi phục config và unit cũ, không sửa object.


