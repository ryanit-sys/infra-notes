
# Ceph – Map of Content

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


> [!info] Phạm vi
> Bộ ghi chú về kiến trúc, thành phần, cơ chế lưu trữ và vận hành Ceph.
> Tham chiếu theo Ceph Squid 19 / Tentacle 20 (cũng đúng phần lớn cho Reef 18).

## 1. Kiến trúc
- 01 Kiến trúc tổng quan (tài nguyên ngoài tập nhập)
- 02 RADOS - Pool - PG - CRUSH (tài nguyên ngoài tập nhập)

## 2. Thành phần (daemon)
- 10 MON - Monitor (tài nguyên ngoài tập nhập)
- 11 MGR - Manager (tài nguyên ngoài tập nhập)
- 12 OSD - Object Storage Daemon (tài nguyên ngoài tập nhập)
- 13 MDS - Metadata Server (tài nguyên ngoài tập nhập)
- 14 RGW - RADOS Gateway (tài nguyên ngoài tập nhập)

## 3. Cơ chế lưu trữ
- 20 Replication và Erasure Coding (tài nguyên ngoài tập nhập)
- 21 BlueStore và FileStore (tài nguyên ngoài tập nhập)
- 22 Luồng đọc ghi - Peering - Recovery - Scrub (tài nguyên ngoài tập nhập)

## 4. Giao diện lưu trữ cho client
- 30 RBD - Block Storage (tài nguyên ngoài tập nhập)
- 31 CephFS - File Storage (tài nguyên ngoài tập nhập)
- 32 RGW - Object Storage S3 (tài nguyên ngoài tập nhập)

## 5. Vận hành
- 40 Vận hành hằng ngày (tài nguyên ngoài tập nhập)
- 41 Bảo trì - Thêm bớt OSD - Upgrade (tài nguyên ngoài tập nhập)
- 42 Trạng thái PG và Troubleshooting (tài nguyên ngoài tập nhập)
- 43 Phiên bản Ceph (tài nguyên ngoài tập nhập)

## Quick reference
| Việc cần làm | Lệnh |
|---|---|
| Xem trạng thái | `ceph -s` |
| Chi tiết cảnh báo | `ceph health detail` |
| Cây OSD | `ceph osd tree` |
| Dung lượng | `ceph df` / `ceph osd df tree` |
| Bảo trì node | `ceph osd set noout` |
