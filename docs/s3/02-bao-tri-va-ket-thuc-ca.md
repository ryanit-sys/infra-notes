# Bảo trì và kết thúc ca

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


⌂ Sổ tay (tài nguyên ngoài tập nhập)

## Bước 1. Bảo trì định kỳ đề xuất
- [ ] Hằng ngày kiểm tra đĩa, backlog, thời hạn chứng chỉ và số UID chưa ghép.
- [ ] Hằng tuần đối chiếu sau logrotate, kiểm tra bản sao lưu và cập nhật GeoIP2.
- [ ] Hằng tháng thử phục hồi trên môi trường riêng, rà lại sizing và quyền truy cập.

## Bước 2. Khi cần thay đổi
- [ ] Sao chép Phiếu thay đổi (tài nguyên ngoài tập nhập). Ghi tệp, bản sao trước thay đổi, người phụ trách và điều kiện quay lui.
- [ ] Thực hiện trên một site. Mỗi site chỉ có một proxy và một RGW nên cần dự kiến gián đoạn khi restart.
- [ ] Kiểm tra lại theo Kiểm tra đầu ca (tài nguyên ngoài tập nhập) trước khi làm site tiếp theo.

## Bước 3. Bàn giao
- [ ] Ghi coverage, các khoảng mất log, alert đang mở, thao tác đã làm, người nhận và hạn kiểm tra lại.
- [ ] Gắn liên kết tới nhật ký ca mới. Giữ nguyên mẫu trống.
