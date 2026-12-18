
# CephFS – File Storage

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 13 MDS - Metadata Server (tài nguyên ngoài tập nhập)

## Cách lưu trữ
| Pool | Nội dung | Khuyến nghị |
|---|---|---|
| **metadata pool** | Inode, dentry, journal của MDS | Replicated, đặt trên **SSD/NVMe** |
| **data pool** | Nội dung file | Replicated hoặc EC (pool mặc định nên là replicated) |

- File được chia thành các object 4 MiB, đặt tên theo `<inode hex>.<số thứ tự block>`.
- Ví dụ: `10000000abc.00000000`, `10000000abc.00000001`, ...
- Có thể gán thư mục vào pool khác bằng file layout:
```bash
ceph fs add_data_pool cephfs cephfs-ec
setfattr -n ceph.dir.layout.pool -v cephfs-ec /mnt/cephfs/archive
```

## Luồng truy cập
```mermaid
sequenceDiagram
    participant C as Client
    participant M as MDS
    participant O as OSD
    C->>M: open("/a/b.txt")
    M-->>C: inode + caps
    C->>O: đọc/ghi trực tiếp object 10000000abc.*
    C->>M: trả caps khi đóng file
```

## Client
| Client | Ghi chú |
|---|---|
| Kernel (`mount -t ceph`) | Hiệu năng tốt nhất |
| ceph-fuse | Có feature mới sớm hơn, nhưng chậm hơn |
| NFS-Ganesha | Export CephFS qua NFS |
| SMB (mgr module, Tentacle) | Export qua Samba |

```bash
ceph fs volume create cephfs
ceph fs authorize cephfs client.app /data rw
mount -t ceph mon1,mon2,mon3:/data /mnt/data -o name=app,secretfile=/etc/ceph/app.secret
# quota
setfattr -n ceph.quota.max_bytes -v 107374182400 /mnt/cephfs/project
# snapshot
mkdir /mnt/cephfs/project/.snap/daily-2026-12-03
# subvolume (dùng cho Kubernetes CSI)
ceph fs subvolume create cephfs sv1 --size 10G
```
