
# Luồng đọc ghi – Peering – Recovery – Scrub

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 20 Replication và Erasure Coding (tài nguyên ngoài tập nhập), 42 Trạng thái PG và Troubleshooting (tài nguyên ngoài tập nhập)

## Luồng ghi (pool replicated)
1. Client lấy cluster map từ MON. Bước này chỉ làm lúc khởi tạo hoặc khi epoch thay đổi.
2. Client tính PG: `hash(object) mod pg_num`.
3. Client tính acting set bằng CRUSH, rồi gửi lệnh ghi tới **primary OSD**.
4. Primary gửi song song tới các replica.
5. Mọi OSD commit (BlueStore WAL/RocksDB), sau đó primary trả ack cho client.

## Luồng đọc
- Mặc định đọc từ **primary**.
- Có thể đọc từ replica gần nhất (`rbd_read_from_replica_policy = localize`, cần cấu hình `crush_location` phía client).
- Reef có thêm read balancer (`pg_upmap_primary`) để phân đều vai trò primary giữa các OSD.

## Peering
Mỗi khi acting set của một PG thay đổi (OSD up/down, map đổi), các OSD trong PG phải:
1. Trao đổi **PG log** (lịch sử thao tác gần nhất).
2. Thống nhất "authoritative history".
3. Xác định OSD nào thiếu object nào.

Trong lúc peering, PG ở trạng thái `peering` và **không phục vụ I/O**, nên peering kéo dài đồng nghĩa với I/O bị treo.

## Recovery và Backfill
| | Recovery | Backfill |
|---|---|---|
| Khi nào | OSD quay lại sau thời gian ngắn, các thay đổi còn trong PG log | OSD mới, hoặc OSD vắng quá lâu so với PG log |
| Cách làm | Chỉ đồng bộ các object đã thay đổi | Quét và copy toàn bộ PG |
| Trạng thái PG | `recovering` | `backfilling`, `backfill_wait` |

### Điều tiết tốc độ (mClock, từ Quincy)
```bash
ceph config set osd osd_mclock_profile high_client_ops     # ưu tiên client (mặc định)
ceph config set osd osd_mclock_profile high_recovery_ops   # ưu tiên phục hồi nhanh
# Muốn chỉnh osd_max_backfills / osd_recovery_max_active:
ceph config set osd osd_mclock_override_recovery_settings true
```

## Scrub
| Loại | Kiểm tra gì | Chu kỳ mặc định |
|---|---|---|
| Scrub (light) | So sánh metadata (size, attr) giữa các replica | Mỗi ngày |
| Deep scrub | Đọc toàn bộ data, so checksum | Mỗi 7 ngày |

```bash
ceph config set osd osd_scrub_begin_hour 22
ceph config set osd osd_scrub_end_hour 6
ceph pg deep-scrub <pgid>
ceph pg repair <pgid>          # khi PG ở trạng thái inconsistent
rados list-inconsistent-obj <pgid> --format=json-pretty
```

> [!tip]
> Cảnh báo `PG_NOT_DEEP_SCRUBBED` thường do khung giờ scrub quá hẹp hoặc OSD quá tải. Có thể nới khung giờ hoặc tăng `osd_max_scrubs`.
