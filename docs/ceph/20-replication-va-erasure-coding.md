
# Replication và Erasure Coding

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 02 RADOS - Pool - PG - CRUSH (tài nguyên ngoài tập nhập)

## Replication (replicated pool)
- Mỗi object có `size` bản sao đầy đủ, đặt ở các failure domain khác nhau.
- **`size=3, min_size=2`** là chuẩn cho production.
- Số PG replica còn sống nhỏ hơn `min_size` thì PG ngừng nhận I/O, để bảo vệ tính toàn vẹn dữ liệu.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary OSD
    participant R1 as Replica OSD
    participant R2 as Replica OSD
    C->>P: write(obj)
    par
        P->>R1: replicate
        P->>R2: replicate
    end
    R1-->>P: commit
    R2-->>P: commit
    P-->>C: ack (khi mọi OSD trong acting set đã commit)
```

> [!danger] Không dùng size=2 / min_size=1
> Nếu một OSD chết, cluster chỉ còn 1 bản dữ liệu và vẫn tiếp tục nhận ghi. Lỗi thêm một disk nữa là mất dữ liệu, hoặc dữ liệu bị lệch (split-brain).

## Erasure Coding (EC pool)
- Object được chia thành **k** khối data và sinh thêm **m** khối parity, tổng **k+m** khối nằm trên k+m failure domain khác nhau.
- Chịu được tối đa **m** khối bị mất.
- Overhead dung lượng = (k+m)/k.

| Profile | Overhead | Chịu lỗi | Cần tối thiểu bao nhiêu host (failure domain=host) |
|---|---|---|---|
| 2+1 | 1.5x | 1 | 3 (không khuyến nghị) |
| 4+2 | 1.5x | 2 | 6 (nên có 7) |
| 8+3 | 1.375x | 3 | 11 |
| Replica 3 | 3x | 2 | 3 |

```bash
ceph osd erasure-code-profile set ec42 k=4 m=2 crush-failure-domain=host crush-device-class=hdd
ceph osd pool create data-ec 64 64 erasure ec42
ceph osd pool set data-ec allow_ec_overwrites true   # bắt buộc cho RBD/CephFS
ceph osd pool set <pool-name>-data allow_ec_optimizations 1 # enable FastEC 
```

### Dùng EC cho RBD
Metadata của image phải nằm trên pool replicated; chỉ phần data nằm trên pool EC:
```bash
rbd create rbd-meta/vm-100-disk-0 --size 100G --data-pool data-ec
```

## So sánh
| Tiêu chí | Replication | Erasure Coding |
|---|---|---|
| Dung lượng sử dụng được | 33% (size=3) | 67% (4+2) |
| Latency ghi | Thấp | Cao hơn, nhất là write nhỏ (read-modify-write) |
| CPU | Thấp | Cao hơn (tính parity) |
| Recovery | Copy nguyên bản | Phải đọc k khối để dựng lại, tốn mạng |
| Phù hợp | VM, database, metadata | Backup, archive, S3, file lớn |
| `min_size` mặc định | 2 | k+1 |

> [!note]
> Từ Tentacle 20, EC được tối ưu cho small write (FastEC), giúp thu hẹp khoảng cách latency với replication. Vẫn nên benchmark trước khi dùng EC cho VM.
