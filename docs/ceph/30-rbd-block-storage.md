
# RBD – RADOS Block Device

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 20 Replication và Erasure Coding (tài nguyên ngoài tập nhập)

## Cách lưu trữ
- Mỗi image được chia thành các object kích thước **4 MiB** (`object_size`, có thể chỉnh từ 4K đến 32M).
- Tên các object:
  - `rbd_header.<id>`: metadata của image (size, features, snapshot), lưu trong omap.
  - `rbd_data.<id>.<offset hex>`: dữ liệu. Object chỉ được tạo khi vùng đó được ghi lần đầu (**thin provisioning**).
  - `rbd_directory`, `rbd_id.<name>`: ánh xạ giữa tên và id.
  - `rbd_object_map.<id>`: bitmap đánh dấu object nào đang tồn tại.

```
Image 100 GiB  →  25.600 object 4 MiB (tối đa)
rbd_data.5f3a1b2c.0000000000000000   offset 0
rbd_data.5f3a1b2c.0000000000000001   offset 4 MiB
...
```

## Client
| Client | Đặc điểm |
|---|---|
| **librbd** (QEMU) | Chạy userspace, hỗ trợ đủ feature và RBD cache |
| **krbd** (`/dev/rbdX`) | Kernel module, latency thấp nhưng hỗ trợ ít feature hơn |
| **rbd-nbd** | Userspace qua NBD, đủ feature |

Proxmox dùng librbd mặc định; có thể bật tùy chọn `krbd` trên storage.

## Feature
| Feature | Tác dụng |
|---|---|
| layering | Snapshot và clone |
| exclusive-lock | Chỉ một client được ghi tại một thời điểm |
| object-map | Tăng tốc resize, delete, export |
| fast-diff | Tính diff giữa các snapshot nhanh, phục vụ backup |
| deep-flatten | Flatten được cả snapshot của clone |
| journaling | Dùng cho mirroring kiểu journal |

## Lệnh thường dùng
```bash
rbd create vm/disk1 --size 50G
rbd info vm/disk1
rbd du vm/disk1
rbd snap create vm/disk1@snap1
rbd clone vm/disk1@snap1 vm/disk1-clone
rbd export-diff --from-snap snap1 vm/disk1@snap2 - | ...   # backup tăng dần
rbd status vm/disk1           # xem watcher (client nào đang mở image)
rbd trash ls vm
rbd sparsify vm/disk1
```

## Mirroring (DR giữa 2 cluster)
| Mode | Cơ chế | Ghi chú |
|---|---|---|
| journal | Mọi lần ghi đi qua journal rồi được replay ở site kia | RPO gần 0, nhưng ghi chậm hơn khoảng 2 lần |
| snapshot | Định kỳ chụp mirror snapshot rồi sync phần diff | Nhẹ hơn, RPO tính theo chu kỳ |

Cần chạy daemon `rbd-mirror` ở site nhận dữ liệu.
