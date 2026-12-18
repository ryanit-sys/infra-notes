# Thu log bằng Vector

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM OpenResty và VM RGW.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/07-vector
cd /opt/S3-Gateway/07-vector
```

## Bước 2. Tạo coverage.py

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'coverage.py' <<'S3_CONFIG_EOF'
"""Run once per minute locally on gateway. Do not attest gaps."""
import os,time,datetime,json,pathlib,subprocess
base=pathlib.Path(os.getenv('LOG_DIR','/var/log/s3'))
state=base/'heartbeat.state'
now=int(time.time())
minute=now//60*60
ok=subprocess.run(['systemctl','is-active','--quiet','openresty']).returncode==0
log=base/'access.json'
samples=json.loads(state.read_text()) if state.exists() else {}
samples[str(minute)]=bool(ok and log.exists())
samples={k:v for k,v in samples.items() if int(k)>=minute-720}
tmp=state.with_suffix('.tmp')
tmp.write_text(json.dumps(samples))
tmp.replace(state)
if minute%300!=60: raise SystemExit
slot=minute-360
ids=set()
valid=all(samples.get(str(t)) for t in range(slot,slot+301,60))
for file in [base/'access.json.1',log]:
    if not file.exists(): continue
    with file.open() as stream:
        for row in stream:
            try:
                x=json.loads(row)
                t=datetime.datetime.fromisoformat(x['ts']).timestamp()
                if slot<=t<slot+300: ids.add(x['eid'])
            except (ValueError,KeyError): valid=False
with (base/'coverage.json').open('a') as out:
    print(json.dumps(dict(ts=slot,expected=len(ids),verified=int(valid))),file=out)
S3_CONFIG_EOF
```

## Bước 3. Tạo logrotate/nginx

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'logrotate'
cat > 'logrotate/nginx' <<'S3_CONFIG_EOF'
/var/log/s3/access.json /var/log/s3/coverage.json /var/log/s3/error.log {
 daily
 rotate 7
 missingok
 delaycompress
 compress
 create 0640 www-data adm
 sharedscripts
 postrotate
   systemctl kill -s USR1 --kill-who=main openresty
 endscript
}
S3_CONFIG_EOF
```

## Bước 4. Tạo logrotate/rgw

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'logrotate'
cat > 'logrotate/rgw' <<'S3_CONFIG_EOF'
/var/log/ceph/ops.json {
 daily
 rotate 7
 missingok
 compress
 delaycompress
 create 0640 ceph ceph
 postrotate
   systemctl kill -s HUP --kill-who=main s3-rgw
 endscript
}
S3_CONFIG_EOF
```

## Bước 5. Tạo nginx.yaml

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'nginx.yaml' <<'S3_CONFIG_EOF'
data_dir: /var/lib/vector
sources:
  proof:
    type: file
    include: ["/var/log/s3/coverage.json", "/var/log/s3/coverage.json.1"]
    read_from: beginning
    fingerprint:
      strategy: device_and_inode
    max_line_bytes: 1048576
  logs:
    type: file
    include: ["/var/log/s3/access.json", "/var/log/s3/access.json.1"]
    read_from: beginning
    fingerprint:
      strategy: device_and_inode
    max_line_bytes: 1048576
transforms:
  decode:
    type: remap
    inputs: [proof]
    drop_on_error: true
    source: |
      . = object!(parse_json!(.message))
      .site = "${SITE}"
      .cluster = "${CLUSTER}"
      .gateway = "${GATEWAY}"
  normalize:
    type: remap
    inputs: [logs]
    drop_on_error: true
    source: |
      x = object!(parse_json!(.message))
      x.ts = to_unix_timestamp(parse_timestamp!(string!(x.ts), format: "%+"))
      . = x
      .site = "${SITE}"
      .cluster = "${CLUSTER}"
      .gateway = "${GATEWAY}"
sinks:
  proofdb:
    type: clickhouse
    inputs: [decode]
    endpoint: "${CH_URL}"
    database: s3
    table: audit
    auth:
      strategy: basic
      user: s3_ingest
      password: "REPLACE_ME"
    acknowledgements:
      enabled: true
    batch:
      timeout_secs: 2
    buffer:
      type: disk
      max_size: ${BUFFER_BYTES}
      when_full: block

  db:
    type: clickhouse
    inputs: [normalize]
    endpoint: "${CH_URL}"
    database: s3
    table: edge
    auth:
      strategy: basic
      user: s3_ingest
      password: "REPLACE_ME"
    acknowledgements:
      enabled: true
    batch:
      timeout_secs: 2
    buffer:
      type: disk
      max_size: ${BUFFER_BYTES}
      when_full: block
S3_CONFIG_EOF
```

## Bước 6. Tạo rgw.yaml

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'rgw.yaml' <<'S3_CONFIG_EOF'
data_dir: /var/lib/vector
sources:
  logs:
    type: file
    include: ["/var/log/ceph/ops.json", "/var/log/ceph/ops.json.1"]
    read_from: beginning
    fingerprint:
      strategy: device_and_inode
    max_line_bytes: 1048576
transforms:
  normalize:
    type: remap
    inputs: [logs]
    drop_on_error: true
    source: |
      x = object!(parse_json!(.message))
      if is_object(x.log_entry) { x = object!(x.log_entry) }
      event_time = parse_timestamp(string(x.time) ?? "", format: "%+") ?? now()
      u = string(x.user) ?? ""
      anon = 0
      if u == "anonymous" {
        u = ""
        if (get_env_var("RGW_ANON_CONFIRMED") ?? "no") == "yes" { anon = 1 }
      }
      . = {"ts": to_unix_timestamp(event_time), "rid": string(x.trans_id) ?? "", "uid": u, "owner": string(x.bucket_owner) ?? "", "bucket": string(x.bucket) ?? "", "operation": string(x.operation) ?? "", "anonymous": anon}
      .site = "${SITE}"
      .cluster = "${CLUSTER}"
      .gateway = "${GATEWAY}"
sinks:
  db:
    type: clickhouse
    inputs: [normalize]
    endpoint: "${CH_URL}"
    database: s3
    table: ops
    auth:
      strategy: basic
      user: s3_ingest
      password: "REPLACE_ME"
    acknowledgements:
      enabled: true
    batch:
      timeout_secs: 2
    buffer:
      type: disk
      max_size: ${BUFFER_BYTES}
      when_full: block
S3_CONFIG_EOF
```

## Bước 7. Tạo vector.env.example

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'vector.env.example' <<'S3_CONFIG_EOF'
SITE=hcm
CLUSTER=ceph-hcm
GATEWAY=gw-a
CH_URL=http://192.0.2.15:8123
CH_PASSWORD=REPLACE_INGEST
BUFFER_BYTES=2147483648
RGW_ANON_CONFIRMED=no
S3_CONFIG_EOF
```

Cài [Vector deb](https://vector.dev/docs/setup/installation/package-managers/apt/) trên cả bốn VM. Cấu hình kiểm tra bằng 0.49.0. Chọn nginx.yaml trên OpenResty, rgw.yaml trên RGW. Sửa vector.env.example, đặt cùng site, cluster và gateway cho hai VM một site. Dùng IP VIP cho HA. Đặt mật khẩu thật trên máy đích, không dùng nguyên file mẫu.


## Bước 8. Cài file vào vị trí sử dụng

```bash
install -m 600 vector.env.example /etc/vector/s3.env
install -m 640 -g vector nginx.yaml /etc/vector/vector.yaml
install -d /etc/systemd/system/vector.service.d
printf '[Service]\nEnvironmentFile=/etc/vector/s3.env\n' > /etc/systemd/system/vector.service.d/s3.conf
set -a
. /etc/vector/s3.env
set +a
```



## Bước 9. Kiểm tra cấu hình Vector

```bash
vector validate --no-environment /etc/vector/vector.yaml
```



## Bước 10. Nạp lại cấu hình dịch vụ

```bash
systemctl daemon-reload
systemctl restart vector
journalctl -u vector -n 20
```
Cấp ACL chỉ đọc log cần thiết cho vector (quyền x trên thư mục cha, r trên file và default ACL cho file mới, thử lại sau rotate). Không cấp quyền đọc keyring. Đặt cấu hình logrotate tương ứng trong /etc/logrotate.d sau khi kiểm tra không trùng luật Ceph. Dùng logrotate -d và kiểm tra inode sau lần xoay thật, đặc biệt cần xác minh RGW mở lại ops.json sau HUP. File .1 vẫn được Vector theo dõi, file nén cần nhập bù thủ công. Điều chỉnh số ngày giữ theo dung lượng và thời gian khôi phục.
Trên proxy, cài coverage.py thuộc root tại /opt/S3-Gateway/07-vector, tạo cron mỗi phút chạy dưới www-data có quyền đọc log và ghi thư mục /var/log/s3.
```text
* * * * * www-data /usr/bin/flock -n /var/log/s3/coverage.lock /usr/bin/python3 /opt/S3-Gateway/07-vector/coverage.py
```
Script đếm eid khác nhau trong khoảng vừa đóng sau 60 giây, kiểm tra trạng thái dịch vụ từng phút. Bản mẫu đọc file hiện tại và .1, cần đo chi phí với log lớn. Data Coverage xác nhận vận chuyển từ log gốc, không chứng minh không mất log trước lúc ghi. Khi mất heartbeat không gán 0. Kiểm tra bảng audit, lỗi parse và telemetry Vector, so sánh số request với VTS. RGW dùng time từ ops log, nếu thiếu thì dùng thời điểm thu log cho TTL nguồn, đối chiếu giới hạn theo thời điểm edge. Chỉ bật RGW_ANON_CONFIRMED=yes sau kiểm chứng phần 03.
Mỗi sink dùng một BUFFER_BYTES riêng, proxy có hai sink. Chọn dung lượng đủ cho tối thiểu 256 MiB mỗi buffer. Đề xuất cảnh báo sử dụng đĩa ở 75/90%, theo dõi lỗi ghi, discarded events, độ trễ và dung lượng /var/lib/vector. Khi đầy, block chỉ giảm tốc độ đọc. Kiểm tra cả khoảng trống log nguồn. Khi lui khôi phục file YAML và env cũ, không xóa data_dir.
