
# MDS – Metadata Server

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 31 CephFS - File Storage (tài nguyên ngoài tập nhập)

## Vai trò
- [ ] **Chỉ cần khi dùng CephFS**.
- [ ] Quản lý namespace POSIX: thư mục, tên file, inode, quyền, quota, snapshot.
- [ ] Cấp **capabilities (caps)** cho client, dùng để điều phối cache và lock.
- [ ] Ghi journal metadata vào **metadata pool**. MDS không lưu dữ liệu trên disk cục bộ.
- [ ] **Không** nằm trên đường đi của data: client đọc và ghi dữ liệu file thẳng với OSD.

## Chế độ chạy
| Chế độ | Mô tả |
|---|---|
| active | Phục vụ một rank (một phần namespace) |
| standby | Chờ thay thế khi active lỗi |
| standby-replay | Liên tục đọc journal của active, nên failover nhanh hơn |
| multi-active | `max_mds > 1`: nhiều rank chia nhau cây thư mục |

```bash
ceph fs status
ceph fs set <fs> max_mds 2
ceph fs set <fs> allow_standby_replay true
ceph mds stat
ceph tell mds.<id> session ls
ceph config set mds mds_cache_memory_limit 8G
```

## Cảnh báo hay gặp
| Cảnh báo | Ý nghĩa |
|---|---|
| `MDS_CACHE_OVERSIZED` | Cache vượt `mds_cache_memory_limit` |
| `MDS_CLIENT_LATE_RELEASE` | Client không trả caps đúng hạn |
| `MDS_SLOW_REQUEST` | Request metadata xử lý chậm |
| `FS_DEGRADED` | Một rank không active |
