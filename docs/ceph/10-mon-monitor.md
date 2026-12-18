
# MON – Monitor

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 01 Kiến trúc tổng quan (tài nguyên ngoài tập nhập)

## Vai trò
- [ ] Lưu bản gốc (authoritative) của **cluster map**: monmap, osdmap, crushmap, fsmap, mgrmap.
- [ ] Đạt đồng thuận bằng **Paxos**; luôn cần **quorum là đa số** MON.
- [ ] **Xác thực cephx**: cấp key và ticket cho client và daemon.
- [ ] Lưu **centralized config** (`ceph config set ...`).
- [ ] Quyết định trạng thái OSD up/down dựa trên báo cáo của các OSD khác.
- [ ] **Không** nằm trên đường đi của data I/O.

## Số lượng MON
| Số MON | Chịu được bao nhiêu MON lỗi |
|---|---|
| 1 | 0 (chỉ dùng cho lab) |
| 3 | 1 |
| 5 | 2 |

> [!important]
> Luôn dùng **số lẻ**. Chạy 4 MON vẫn chỉ chịu được 1 lỗi, giống như 3 MON. Với nhiều site, đặt MON trải đều theo failure domain.

## Lưu trữ
- Dữ liệu nằm trong RocksDB tại `/var/lib/ceph/mon/<cluster>-<id>/store.db`.
- Nên đặt trên SSD. Đồng hồ (NTP/chrony) phải đồng bộ: độ lệch vượt `mon_clock_drift_allowed` (0.05s) sẽ sinh cảnh báo `MON_CLOCK_SKEW`.
- Store có thể phình to khi cluster không HEALTH_OK trong thời gian dài, vì MON phải giữ các osdmap cũ.

## Lệnh thường dùng
```bash
ceph mon stat
ceph quorum_status -f json-pretty
ceph mon dump
ceph mon enable-msgr2
ceph time-sync-status
ceph tell mon.<id> compact      # thu gọn store.db
```

## Cảnh báo hay gặp
| Cảnh báo | Nguyên nhân | Xử lý |
|---|---|---|
| `MON_DOWN` | MON chết hoặc mất mạng | Kiểm tra service, mạng, port 3300/6789 |
| `MON_CLOCK_SKEW` | Đồng hồ lệch | Kiểm tra chrony/NTP |
| `MON_DISK_LOW` / `MON_DISK_CRIT` | Phân vùng `/var/lib/ceph` gần đầy | Dọn ổ, compact store |
