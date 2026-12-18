# Biên bản kiểm tra · 16/12/2026

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.

Môi trường cục bộ Windows, WSL Debian và Docker. Các thử nghiệm dùng dữ liệu riêng. Không thao tác cụm Ceph, DNS, gateway hoặc DB đang vận hành. [Cách tái hiện](10-nghiem-thu-va-ban-giao.md).

| Hạng mục | Bằng chứng quan sát |
|---|---|
| OpenResty | Build từ source 1.27.1.2 trong Ubuntu 24.04, VTS v0.2.3 và GeoIP2 3.4, nginx -t đạt. DB MaxMind test. |
| Cache Public và nâng cao | Máy chủ giả lập trả MISS, HIT, đổi version, thiếu validator, 403, 404, 503 và 502 khi mất upstream. Nội dung được kiểm tra trên cả hai lần GET. |
| Ceph thực trong lab | Một MON, MGR, OSD file và RGW 20.2.0 trong namespace mạng cô lập. Tạo bucket, PUT/GET ký bằng Boto3 1.34.162, anonymous bị 403. Request ID bằng trans_id. curl cũ trong image không ký đúng ở lần thử ban đầu. |
| Chuỗi HTTPS thực | Boto3 → OpenResty HTTPS → RGW HTTP → Ceph. Path và virtual host, presigned GET, private, thay Content-Type, ghi đè, xóa, GET sau xóa 404. Access log không chứa chữ ký. |
| Vector 0.49.0 → ClickHouse 25.8.3.66 | Hai tiến trình Vector đọc lại cặp file từ lần thử thực. 14 eid riêng biệt. lab-reader có 3 HIT, 4 MISS, 6 BYPASS. anonymous có 1 BYPASS với 403. Không có unknown trong tập này. Total Cache 7, tỷ lệ HIT 42,86%. |
| SQL | Fixture 3 request, tổng OUT 300 byte vẫn giữ nguyên sau khi ghi lại snapshot. Inventory ghép owner riêng. Mẫu trễ 90 giây và hơn 24 giờ, chạy lại thủ công hai lần không tăng số lượt. 282/288 mẫu đạt 97,92%, P95 bằng 0 với 12 mẫu hoạt động. |
| HA ClickHouse | Ba container và Keeper tích hợp. Dừng ch3, ghi vào ch2, khởi động ch3 và đồng bộ. Mỗi node có 4 bản ghi. Kiểm tra bằng kết nối trực tiếp, chưa thử VIP. |
| Grafana 11.6.0 | Plugin ClickHouse 4.8.2 kết nối OK. Import dashboard UID s3-two-sites thành công. Đã gọi API truy vấn với biến thay sẵn. 31 câu SQL chạy trong ClickHouse Local. |
| Prometheus 3.5.0 | promtool kiểm tra config và rule. 4 câu PromQL trả 2, 8, 10, 10 chuỗi tương ứng khi scrape VTS thật với hai bộ nhãn trỏ cùng một proxy. |
| Mô phỏng web | Playwright trên Edge kiểm tra cache, quyền đọc, timeout, xử lý đến muộn, chuyển site, gián đoạn, BLOCK, phục hồi, 502, chiều rộng 390/768/1360. |

## Giới hạn cần giữ khi đánh giá
- Đây là thử nghiệm chức năng trong một máy. Chưa kiểm chứng hai cụm vật lý, CephX sản xuất, TLS upstream thật, chứng chỉ DNS-01, HA của LB, tải cao, thời gian lưu thực tế 90/365 ngày, nguồn địa lý thật hay sự cố đĩa đầy kéo dài.
- Dashboard được nhập và kiểm tra API. Chưa xác minh tương tác mọi biến và map tile trên giao diện Grafana thật. Trang web mô phỏng là sản phẩm riêng.
- Cần kiểm thử lại URL hết hạn, thu hồi ACL, logrotate, crash trong lúc gửi bù, log error chứa URL, dữ liệu thiếu chủ bucket và chi phí JOIN ở tải đích. Cấu hình cache yêu cầu validator mạnh và không cam kết giảm I/O. Thử nghiệm không chứng minh tuyệt đối không mất log.
- Tài liệu giữ thông tin tài khoản giả trong bài thử cô lập. Không sao chép bí mật hoặc log thô của lab vào gói. Image và công cụ thử nghiệm có thể còn trong cache Docker/WSL của máy phát triển.
