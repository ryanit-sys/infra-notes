
# Kiến trúc tổng quan Ceph

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập)

## Nguyên tắc thiết kế
- [ ] **Không có điểm lỗi đơn (SPOF)**: mọi thành phần đều chạy nhiều bản.
- [ ] **Không có bảng tra vị trí trung tâm**: client tự tính vị trí dữ liệu bằng thuật toán CRUSH (02 RADOS - Pool - PG - CRUSH (tài nguyên ngoài tập nhập)).
- [ ] **Mọi thứ là object**: block, file và S3 đều được lưu thành object trong RADOS.
- [ ] **Tự phục hồi**: OSD tự phát hiện lỗi, tự replicate và tự cân bằng lại dữ liệu.
- [ ] **Scale-out**: thêm node là tăng cả dung lượng lẫn hiệu năng.

## Mô hình phân lớp

```mermaid
flowchart TB
    subgraph Clients
        VM[VM / Proxmox / CloudStack]
        K8S[Kubernetes CSI]
        APP[Ứng dụng S3]
        FS[Mount CephFS]
    end

    subgraph Interfaces["Giao diện"]
        RBD[RBD<br/>Block]
        CFS[CephFS<br/>File]
        RGW[RGW<br/>S3/Swift]
    end

    LIB[librados]

    subgraph RADOS["RADOS - Reliable Autonomic Distributed Object Store"]
        MON[MON x3/5]
        MGR[MGR active/standby]
        OSD[OSD x N]
        MDS[MDS]
    end

    VM --> RBD
    K8S --> RBD
    K8S --> CFS
    FS --> CFS
    APP --> RGW
    RBD --> LIB
    CFS --> LIB
    CFS -.metadata.-> MDS
    RGW --> LIB
    LIB --> OSD
    LIB -.cluster map.-> MON
```

## Vai trò từng lớp
| Lớp | Thành phần | Vai trò |
|---|---|---|
| Lưu trữ lõi | OSD (tài nguyên ngoài tập nhập) | Lưu object, replicate, recovery, scrub |
| Điều phối | MON (tài nguyên ngoài tập nhập) | Giữ cluster map, đồng thuận bằng Paxos, xác thực cephx |
| Quản lý | MGR (tài nguyên ngoài tập nhập) | Metrics, dashboard, orchestrator, balancer, autoscaler |
| Metadata file | MDS (tài nguyên ngoài tập nhập) | Namespace của CephFS (thư mục, inode, quyền) |
| Gateway | RGW (tài nguyên ngoài tập nhập) | API S3/Swift |
| Thư viện | librados | Client nói chuyện trực tiếp với OSD |

## Hai mạng
| Mạng | Dùng cho | Khuyến nghị |
|---|---|---|
| `public_network` | Client ↔ MON/OSD/MDS/RGW | ≥ 10/25 GbE |
| `cluster_network` | OSD ↔ OSD (replication, recovery, heartbeat) | ≥ 25 GbE, tách VLAN |

> [!tip]
> Có thể chạy một mạng duy nhất. Tách `cluster_network` giúp recovery không chiếm băng thông của client.

## Port mặc định
| Daemon | Port |
|---|---|
| MON | 3300 (msgr2), 6789 (msgr1) |
| OSD / MGR / MDS | 6800–7568 |
| MGR dashboard | 8443 |
| MGR prometheus | 9283 |
| RGW | 80/443 hoặc 7480 |

## Cluster map
Client lấy cluster map từ MON, sau đó **tự tính** vị trí dữ liệu mà không cần hỏi lại MON:
- **monmap**: danh sách MON
- **osdmap**: OSD up/down, in/out, pool và PG
- **crushmap**: cây phân cấp và rule đặt dữ liệu
- **mgrmap / fsmap**: MGR và CephFS/MDS
- **epoch**: mỗi lần map thay đổi thì tăng epoch; daemon và client đồng bộ theo epoch
