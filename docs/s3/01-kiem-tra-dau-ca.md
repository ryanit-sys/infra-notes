# Kiểm tra đầu ca

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


⌂ Sổ tay (tài nguyên ngoài tập nhập)

Sao chép Nhật ký ca (tài nguyên ngoài tập nhập) trước khi ghi nhận. Các bước dưới đây chỉ đọc trạng thái.

## Bước 1. Nhận ca
- [ ] Xác nhận site, gateway, khoảng giờ, múi giờ và sự cố chưa đóng.
- [ ] Lần lượt chọn từng site trong Grafana. Kiểm tra Overview, HTTP Status, Performance và Cache. So sánh với cùng kỳ, ghi thời điểm bắt đầu bất thường.

## Bước 2. Kiểm tra dịch vụ
Chạy từng dòng trên đúng VM. Kỳ vọng dịch vụ active. Kiểm tra log lỗi nếu khác.

```bash
# Proxy
systemctl is-active openresty vector
curl -fsS localhost:9113/status/format/prometheus | grep nginx_vts_main_connections
# RGW
systemctl is-active s3-rgw vector
# DB chủ động
systemctl is-active clickhouse-server reconcile.timer
# Giám sát
systemctl is-active prometheus grafana-server
df -h / /var
```

## Bước 3. Kiểm tra độ mới
Trong Prometheus chạy `up{job="s3-vts"}`. Kỳ vọng hai target bằng 1. Trên DB dùng tài khoản vận hành có quyền đọc bảng nguồn.

```sql
SELECT site,gateway,max(ts) AS last_event,max(received) AS last_received
FROM s3.edge WHERE ts >= now()-INTERVAL 1 HOUR GROUP BY site,gateway;
SELECT gateway,max(ts) AS last_slot,countIf(valid=0) AS gaps
FROM s3.snap FINAL WHERE ts>=now()-INTERVAL 1 HOUR GROUP BY gateway;
SELECT database,table,is_readonly,queue_size,absolute_delay
FROM system.replicas WHERE database='s3';
```

- [ ] So sánh với danh sách gateway dự kiến. Standalone có thể không có dòng trong system.replicas.
- [ ] Kiểm tra 5 phút đã đóng và heartbeat. Không coi mất mẫu là 0 Mbps. P95 thiếu mẫu phải ghi là tạm tính.
- [ ] Kiểm tra dung lượng buffer từng sink, log nguồn và lỗi ghi. Ghi cả thời gian log trễ.

Có bất thường → Khoanh vùng sự cố (tài nguyên ngoài tập nhập). Bình thường → Bảo trì và kết thúc ca (tài nguyên ngoài tập nhập).
