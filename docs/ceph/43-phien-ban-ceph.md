
# Phiên bản Ceph

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 21 BlueStore và FileStore (tài nguyên ngoài tập nhập)

## Quy ước
- Đánh số `x.y.z`: `x.0.z` là bản dev, `x.1.z` là RC, `x.2.z` là bản stable.
- Mỗi năm một release, được hỗ trợ khoảng 24 tháng.
- Rolling upgrade chỉ hỗ trợ từ **2 bản stable gần nhất**.

## Trạng thái (12/2026)
| Release | Ra mắt | Trạng thái |
|---|---|---|
| Tentacle 20.x | 11/2025 | Active, bản mới nhất 20.2.4 (08/2026) |
| Squid 19.x | 09/2024 | Hết hỗ trợ khoảng cuối 2026 |
| Reef 18.x | 08/2023 | EOL, 18.2.8 là bản cuối |
| Quincy 17.x trở về trước | | EOL |

## Các mốc kiến trúc
| Version | Mốc |
|---|---|
| Firefly 0.80 | Erasure Coding, cache tiering |
| Jewel 10 | CephFS stable, RBD mirroring, BlueStore preview |
| **Luminous 12** | BlueStore mặc định, MGR bắt buộc, EC overwrite, device class, upmap |
| Mimic 13 | Centralized config, Dashboard v2 |
| **Nautilus 14** | msgr2 (port 3300), PG autoscaler, PG merge, ceph-volume thay ceph-disk |
| **Octopus 15** | cephadm + container, RBD snapshot mirroring |
| Pacific 16 | Stretch mode, min_alloc_size 4K, RocksDB sharding |
| **Quincy 17** | mClock là scheduler mặc định, FileStore deprecated, Crimson preview |
| Reef 18 | Bỏ FileStore, read balancer, NVMe-oF preview |
| Squid 19 | Cải thiện hiệu năng BlueStore, NVMe-oF gateway |
| Tentacle 20 | FastEC, SMB mgr module, tiếp tục phát triển Crimson/SeaStore |

## Crimson OSD (tương lai)
- [ ] OSD viết lại trên framework Seastar, mô hình thread-per-core, shared-nothing, tối ưu cho NVMe.
- [ ] Backend: BlueStore (tương thích) và SeaStore (native).
- [ ] Hiện vẫn là **tech preview**, không dùng cho production.

```bash
ceph versions
ceph features
```
