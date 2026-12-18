
# BlueStore và FileStore

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 12 OSD - Object Storage Daemon (tài nguyên ngoài tập nhập), 43 Phiên bản Ceph (tài nguyên ngoài tập nhập)

## Tóm tắt
- **FileStore**: mỗi object là một file trên XFS, kèm journal riêng. Mọi lần ghi đều phải ghi hai lần.
- **BlueStore**: ghi thẳng lên raw device, metadata nằm trong RocksDB. Mỗi lần ghi chỉ ghi một lần.

## Stack I/O
```
FileStore                          BlueStore
---------                          ---------
OSD                                OSD
 ├─ Journal (SSD)  ← ghi lần 1      ├─ RocksDB (metadata, omap)
 ├─ omap → LevelDB                  │    └─ BlueFS
 └─ XFS + xattr    ← ghi lần 2      │         ├─ block.wal (tùy chọn)
     page cache kernel              │         └─ block.db  (tùy chọn)
                                    └─ block (raw) ← data, ghi 1 lần
                                         cache riêng (osd_memory_target)
```

## Luồng ghi của BlueStore
| Loại write | Cách xử lý |
|---|---|
| Write lớn / ghi vào vùng mới | Ghi data vào extent trống (copy-on-write), rồi commit metadata vào RocksDB |
| Overwrite nhỏ (< `bluestore_prefer_deferred_size`) | Deferred: ghi vào WAL, ack cho client, rồi áp xuống block sau |

## So sánh
| Tiêu chí | FileStore | BlueStore |
|---|---|---|
| Write amplification | ~2x | ~1x |
| Checksum | Không | crc32c cho mọi block, kiểm tra mỗi lần đọc |
| Nén inline | Không | snappy / zlib / lz4 / zstd |
| EC overwrite | Kém | Tốt |
| Vấn đề đặc trưng | Directory split, latency spike khi syncfs | BlueFS spillover, cần nhiều RAM |

## Bố trí device
- [ ] Toàn SSD/NVMe: chỉ cần `block`.
- [ ] HDD: đặt `block.db` trên NVMe, khoảng **1–4%** dung lượng HDD. WAL tự động nằm chung với DB.
- [ ] Theo dõi cảnh báo `BLUEFS_SPILLOVER` (DB tràn xuống HDD làm giảm hiệu năng).
- [ ] Mỗi OSD cần ≥ 4 GiB RAM.

```bash
ceph-volume lvm create --bluestore --data /dev/sdb --block.db ceph-db/db-sdb
pveceph osd create /dev/sdb --db_dev /dev/nvme0n1 --db_size 120   # Proxmox
ceph osd count-metadata osd_objectstore
ceph-bluestore-tool show-label --dev /dev/<vg>/<lv>
```

## Nén
```bash
ceph osd pool set <pool> compression_algorithm zstd
ceph osd pool set <pool> compression_mode aggressive   # none|passive|aggressive|force
ceph df detail   # xem cột USED COMPR / UNDER COMPR
```

## Timeline
| Version | Mốc |
|---|---|
| Jewel 10 (2016) | BlueStore tech preview |
| Kraken 11 (2017) | BlueStore stable |
| **Luminous 12 (2017)** | BlueStore là mặc định |
| Pacific 16 (2021) | `min_alloc_size` mặc định giảm còn 4K, thêm RocksDB sharding |
| Quincy 17 (2022) | FileStore deprecated |
| **Reef 18 (2023)** | FileStore không còn được hỗ trợ |

> [!warning] Migrate FileStore
> Không chuyển in-place được. Phải tạo lại từng OSD theo quy trình: out → chờ `safe-to-destroy` → destroy → zap → create bằng `--osd-id` cũ. Xem 41 Bảo trì - Thêm bớt OSD - Upgrade (tài nguyên ngoài tập nhập).
