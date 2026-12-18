# Đối chiếu S3 UID

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên Một worker ClickHouse.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/08-reconciliation
cd /opt/S3-Gateway/08-reconciliation
```

## Bước 2. Tạo audit.sql

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'audit.sql' <<'S3_CONFIG_EOF'
SELECT site,gateway,count() AS total,uniqExact(eid) AS distinct_ids,countIf(user_id='unknown') AS unresolved,sum(rx),sum(tx)
FROM s3.events WHERE ts>=toDateTime({lo:UInt32}) AND ts<toDateTime({hi:UInt32}) GROUP BY site,gateway ORDER BY site,gateway;
S3_CONFIG_EOF
```

## Bước 3. Tạo inventory.sh

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'inventory.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -eu
: "${SITE:?}" "${CLUSTER:?}" "${START:?UTC start}" "${END:?UTC end}"
radosgw-admin bucket stats --bucket="${1:?bucket}" | jq -ce --arg s "$SITE" --arg c "$CLUSTER" --arg t "$START" --arg e "$END" 'select(.owner and .bucket)|{site:$s,cluster:$c,ts:$t,ends:$e,bucket,owner}'
S3_CONFIG_EOF
```

## Bước 4. Tạo match.sql

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'match.sql' <<'S3_CONFIG_EOF'
INSERT INTO s3.overrides (site,cluster,gateway,ts,eid,rid,uid,bucket,owner,operation,anonymous)
SELECT e.site,e.cluster,e.gateway,e.ts,e.eid,e.rid,o.uid,o.bucket,
 if(o.owner!='',o.owner,if(i.ends>e.ts,i.owner,'')),o.operation,o.anonymous
FROM (SELECT * FROM s3.edge FINAL WHERE ts>=toDateTime({lo:UInt32}) AND ts<toDateTime({hi:UInt32})) e
INNER ANY JOIN (SELECT * FROM s3.ops FINAL WHERE rid NOT IN ('','-')) o
 ON e.site=o.site AND e.cluster=o.cluster AND e.gateway=o.gateway AND e.rid=o.rid
ASOF LEFT JOIN (SELECT * FROM s3.inventory FINAL) i ON e.site=i.site AND e.cluster=i.cluster AND o.bucket=i.bucket AND e.ts>=i.ts
WHERE {manual:UInt8}=1 OR o.received<=e.received+INTERVAL 24 HOUR;
S3_CONFIG_EOF
```

## Bước 5. Tạo reconcile.service

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'reconcile.service' <<'S3_CONFIG_EOF'
[Unit]
Description=S3 UID reconciliation
After=clickhouse-server.service
[Service]
Type=oneshot
ExecStart=/bin/bash /opt/S3-Gateway/08-reconciliation/reconcile.sh
TimeoutStartSec=1h
S3_CONFIG_EOF
```

## Bước 6. Tạo reconcile.sh

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'reconcile.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")"
exec 9>/run/s3-reconcile.lock
flock -n 9 || exit 75
now=$(date +%s)
mode=0
lo=$((now-90000))
hi=$now
if [[ $# == 2 ]]; then
 mode=1
 lo=$(date -u -d "$1" +%s)
 hi=$(date -u -d "$2" +%s)
elif [[ $# != 0 ]]; then exit 2; fi
((lo>=now-7776000 && lo<hi && hi<=now)) || exit 2
lo=$((lo/300*300))
hi=$((hi/300*300))
((lo<hi)) || exit 2
while ((lo<hi)); do
 end=$((lo+86400))
 ((end<=hi)) || end=$hi
 run_sql() {
  clickhouse-client --param_lo="$lo" --param_hi="$end" --param_manual="$mode" --queries-file "$1"
 }
 echo "UTC epoch [$lo,$end)"
 run_sql audit.sql
 run_sql match.sql
 run_sql ../06-clickhouse/sql/snapshot.sql
 run_sql audit.sql
 lo=$end
done
S3_CONFIG_EOF
```

## Bước 7. Tạo reconcile.timer

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'reconcile.timer' <<'S3_CONFIG_EOF'
[Unit]
Description=Refresh S3 summaries
[Timer]
OnCalendar=*-*-* *:0/5:00
Persistent=true
[Install]
WantedBy=timers.target
S3_CONFIG_EOF
```

Chỉ dùng một worker tại DB, account hệ điều hành được cấp quyền đọc cấu hình client riêng. Sao chép cây vào /opt/S3-Gateway thuộc root trước khi bật unit. Cài reconcile.service và reconcile.timer vào /etc/systemd/system, chạy systemctl daemon-reload rồi systemctl enable --now reconcile.timer. Khi host worker hỏng, xác nhận timer cũ dừng trước khi chuyển sang replica khác. Xem journalctl -u reconcile.
- events ghép site, cluster, gateway, x-amz-request-id và trans_id. eid từ OpenResty là định danh request client, không dùng IP hoặc đuôi access key. Đảm bảo mỗi request chỉ một upstream, kiểm tra trans_id duy nhất theo site/gateway. Nếu ID mâu thuẫn, cách ly nguồn trước khi chạy. Chờ tối đa 60 giây từ lúc nhận tại DB cho Log Explorer. Báo cáo 5 phút cập nhật sau khi đóng khoảng và timer chạy.
- Tác vụ tự động xét 25 giờ gần nhất, chấp nhận RGW đến trong 24 giờ sau khi nhận edge. Nếu sự kiện cũ hơn cửa sổ do gián đoạn, chạy bù. Snapshot lưu phiên bản thay thế cả khoảng, không cộng delta vào số đã ghi. Kiểm tra không trùng trước/sau. Chia nhỏ khi dữ liệu lớn. Đo bộ nhớ JOIN với tập log thực trước khi tăng tải.
- Trên host quản trị, xuất inventory bằng SITE=hcm CLUSTER=ceph-hcm START='2026-01-01 00:00:00' END='2026-01-02 00:00:00' bash inventory.sh demo. Đổi khoảng hiệu lực UTC theo bằng chứng sở hữu, không chồng lấn. Chuyển JSON an toàn, nhập qua clickhouse-client -q 'INSERT INTO s3.inventory FORMAT JSONEachRow' rồi chạy ghép lại. Đây là tùy chọn khi ops thiếu owner, không tự suy lịch sử.
- Chạy thủ công `bash reconcile.sh '2 days ago' 'now'` hoặc dùng hai timestamp ISO có Z. Làm tròn xuống mốc 5 phút, đầu bao gồm cuối loại trừ. Giới hạn 90 ngày còn dữ liệu. Ghi lại output audit trước và sau, kiểm tra unknown giảm, tổng count và byte không đổi. Nếu thiếu file hoặc TTL đã xóa một phần khoảng, không chạy đè khoảng đó. Khi lui, dừng timer và phục hồi overrides/snap từ backup cùng mốc trước khi mở lại.

### Bật đối chiếu định kỳ

Sau khi tạo đầy đủ SQL và script theo các khối ở trên, cài unit và bật timer trên một worker.



## Bước 8. Cài file vào vị trí sử dụng

```bash
install -m 0644 reconcile.service reconcile.timer /etc/systemd/system/
```



## Bước 9. Nạp lại cấu hình dịch vụ

```bash
systemctl daemon-reload
```



## Bước 10. Bật dịch vụ

```bash
systemctl enable --now reconcile.timer
systemctl list-timers reconcile.timer
journalctl -u reconcile.service -n 30 --no-pager
```

