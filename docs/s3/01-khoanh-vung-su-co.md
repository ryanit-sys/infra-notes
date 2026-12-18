# Khoanh vùng sự cố

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


⌂ Sổ tay (tài nguyên ngoài tập nhập)

## Bước 1. Chốt phạm vi
- [ ] Lưu thời gian UTC, site, gateway, mã HTTP và request ID đã làm sạch. So sánh site còn lại.
- [ ] Xác định khách hàng có lỗi thật hay chỉ thiếu số liệu. Đừng restart đồng loạt.

## Bước 2. Chọn nhánh
| Triệu chứng | Kiểm tra theo thứ tự | Hướng dẫn |
|---|---|---|
| 403 | Giờ hệ thống → Host, URI đã ký → quyền RGW | Bật HTTPS và cache (tài nguyên ngoài tập nhập) |
| 502 hoặc 504 | Trạng thái RGW → TCP → CA, SAN và timeout | Kết nối RGW (tài nguyên ngoài tập nhập) |
| Cache trả sai dữ liệu | Ngừng dùng cache, giữ kiểm quyền tại RGW, kiểm tra lại 403/404 | Bật HTTPS và cache (tài nguyên ngoài tập nhập) |
| VTS trống | Targets → ACL 9113 → nhãn site và gateway | Giám sát Grafana và Prometheus (tài nguyên ngoài tập nhập) |
| Log ngừng về | Dung lượng → Vector → DB → Keeper nếu dùng HA | Thu log bằng Vector (tài nguyên ngoài tập nhập) |
| UID unknown tăng | So khớp ID → kiểm tra độ trễ → timer | Gửi bù và đối chiếu UID (tài nguyên ngoài tập nhập) |
| Replica chỉ đọc | Kiểm tra quorum, đĩa và hàng đợi trước khi mở ghi | Thiết lập ClickHouse |

## Bước 3. Đóng sự cố
- [ ] Chạy lại Kiểm tra đầu ca (tài nguyên ngoài tập nhập), xác minh cùng loại request đã lỗi.
- [ ] Ghi ảnh hưởng, bằng chứng và dữ liệu chưa phục hồi vào nhật ký. Đọc thêm [troubleshooting.md](10-nghiem-thu-va-ban-giao.md).
