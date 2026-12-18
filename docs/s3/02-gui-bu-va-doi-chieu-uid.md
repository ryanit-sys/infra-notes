# Gửi bù và đối chiếu UID

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


⌂ Sổ tay (tài nguyên ngoài tập nhập)

## Bước 1. Giữ bằng chứng
- [ ] Ghi khoảng UTC, site, gateway và số liệu ban đầu. Sao lưu bảng overrides, snap và checkpoint Vector. Không xóa data_dir.
- [ ] Kiểm tra log Nginx và RGW còn đủ. Nếu TTL đã xóa một phần khoảng, dừng để tránh ghi đè dữ liệu tổng hợp tốt.

## Bước 2. Gửi bù
- [ ] Khôi phục đích ClickHouse và kết nối trước. Chờ buffer giảm. Đối chiếu eid để tìm thiếu, trùng.
- [ ] Với log đến trong 24 giờ, kiểm tra timer và cửa sổ xử lý trước khi chạy tay. VTS không được khôi phục từ Vector.

## Bước 3. Ghép lại thủ công
Dùng khi còn đủ log trong 90 ngày. Trên một worker, chọn khoảng UTC trọn 5 phút. Ví dụ sau xử lý hai giờ đã đóng gần nhất theo cách làm tròn của script. **Script áp dụng cho mọi site trong khoảng**, không có tham số lọc riêng gateway.

```bash
cd /opt/S3-Gateway/08-reconciliation
bash reconcile.sh '2 hours ago' 'now'
```

- [ ] So sánh số request, eid duy nhất và tổng byte trước/sau theo site. UID có thể thay đổi nhưng tổng không được tăng do ghép lại.
- [ ] Nếu sai, dừng tác vụ, bảo toàn bản ghi và dùng quy trình lui tại Đối chiếu S3 UID (tài nguyên ngoài tập nhập). Ghi khoảng mất dữ liệu vào Nhật ký ca (tài nguyên ngoài tập nhập).

Tham khảo [recovery.md](10-nghiem-thu-va-ban-giao.md) · [audit.sql](08-doi-chieu-s3-uid.md).
