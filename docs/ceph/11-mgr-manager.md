
# MGR – Manager

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập)

## Vai trò
- [ ] Bắt buộc từ **Luminous**. Thiếu MGR thì `ceph -s` không hiển thị thống kê PG và I/O.
- [ ] Mô hình **active / standby**: chỉ 1 MGR active, các MGR còn lại chờ failover.
- [ ] Thu thập metrics (PG stats, I/O) mà trước đây MON phải gánh.
- [ ] Chạy các **module** viết bằng Python.

## Module quan trọng
| Module | Chức năng |
|---|---|
| `dashboard` | Web UI |
| `prometheus` | Exporter metrics (port 9283) |
| `balancer` | Cân bằng PG (upmap / crush-compat) |
| `pg_autoscaler` | Tự chỉnh `pg_num` |
| `cephadm` / `orchestrator` | Deploy và quản lý daemon dạng container |
| `crash` | Thu thập crash report |
| `devicehealth` | Theo dõi SMART, dự đoán disk hỏng |
| `telemetry` | Gửi thống kê ẩn danh lên upstream |

```bash
ceph mgr stat
ceph mgr module ls
ceph mgr module enable prometheus
ceph mgr services          # URL của dashboard và prometheus
ceph mgr fail              # ép failover sang MGR standby
ceph crash ls ; ceph crash archive-all
```

> [!tip]
> Nên chạy ít nhất 2 MGR, thường đặt chung node với MON. MGR không lưu state quan trọng, nên failover rất nhanh.
