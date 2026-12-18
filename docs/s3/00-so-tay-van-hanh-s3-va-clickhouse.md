# Hướng dẫn cài đặt và vận hành S3 – ClickHouse

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Mỗi thành phần có một trang chính. Lệnh tạo cấu hình, script và SQL nằm trong code block ngay trên trang. Các file được tạo trên máy đích khi sao chép lệnh, không cần mở file cấu hình riêng.

## Cài đặt theo thứ tự

1. [01 - Quy hoạch hai site](01-quy-hoach-hai-site.md)
2. [02 - Chuẩn bị Ubuntu và Ceph](02-chuan-bi-ubuntu-va-ceph.md)
3. [03 - Kết nối RGW](03-ket-noi-rgw.md)
4. [04 - Biên dịch OpenResty](04-bien-dich-openresty.md)
5. [05 - Bật HTTPS và cache](05-bat-https-va-cache.md)
6. 06 - Thiết lập ClickHouse (tài nguyên ngoài tập nhập)
7. [07 - Thu log bằng Vector](07-thu-log-bang-vector.md)
8. [08 - Đối chiếu S3 UID](08-doi-chieu-s3-uid.md)
9. [09 - Giám sát Grafana và Prometheus](09-giam-sat-grafana-va-prometheus.md)
10. [10 - Nghiệm thu và bàn giao](10-nghiem-thu-va-ban-giao.md)

## Vận hành và kiểm thử

- 99 - Quy chuẩn tài liệu (tài nguyên ngoài tập nhập)
- [01 - Kiểm tra đầu ca](01-kiem-tra-dau-ca.md)
- [02 - Bảo trì và kết thúc ca](02-bao-tri-va-ket-thuc-ca.md)
- [01 - Khoanh vùng sự cố](01-khoanh-vung-su-co.md)
- [02 - Gửi bù và đối chiếu UID](02-gui-bu-va-doi-chieu-uid.md)
- [Nhật ký ca](nhat-ky-ca.md)
- [Phiếu thay đổi](phieu-thay-doi.md)
- [01 - Thực hành và nghiệm thu](01-thuc-hanh-va-nghiem-thu.md)
- [02 - Kết quả kiểm thử trước đây](02-ket-qua-kiem-thu-truoc-day.md)
- README (tài nguyên ngoài tập nhập)

Các giá trị ví dụ phải được thay theo site trước khi chạy. Kết quả kiểm thử cũ là bằng chứng lab tại thời điểm ghi nhận, không xác nhận mọi câu lệnh đã được chạy lại sau khi sắp xếp tài liệu.
