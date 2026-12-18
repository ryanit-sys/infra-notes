
# RADOS – Pool – PG – CRUSH

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 01 Kiến trúc tổng quan (tài nguyên ngoài tập nhập), 20 Replication và Erasure Coding (tài nguyên ngoài tập nhập)

## Chuỗi ánh xạ dữ liệu

```mermaid
flowchart LR
    F[File / Block / S3 object] -->|chia nhỏ, mặc định 4 MiB| O[RADOS Object]
    O -->|hash tên object mod pg_num| PG[Placement Group<br/>pool_id.pg_id]
    PG -->|CRUSH + rule| A[Acting set<br/>OSD.3, OSD.12, OSD.27]
    A --> P[Primary OSD]
```

**Tại sao cần PG?** Nếu theo dõi vị trí của từng object riêng lẻ (hàng tỷ object) thì tốn quá nhiều tài nguyên. Ceph gom object vào PG, nên chỉ phải theo dõi vài nghìn PG. Peering, recovery và scrub đều diễn ra ở cấp PG.

## Pool
Pool là namespace logic, mỗi pool có cấu hình riêng:
- `size` / `min_size` (khi dùng replication), hoặc EC profile
- `pg_num` / `pgp_num`
- `crush_rule`: dữ liệu nằm ở đâu (SSD/HDD, failure domain)
- `application`: `rbd`, `cephfs` hoặc `rgw`
- quota, nén (compression)

```bash
ceph osd pool create vm-ssd 128 128 replicated ssd-rule
ceph osd pool set vm-ssd size 3
ceph osd pool set vm-ssd min_size 2
ceph osd pool application enable vm-ssd rbd
ceph osd pool ls detail
```

## Placement Group (PG)
- [ ] Mục tiêu khoảng **100 PG/OSD** (`mon_target_pg_per_osd`), tính cả các bản replica.
- [ ] `pg_num` nên là **lũy thừa của 2**.
- [ ] Từ Nautilus có thể **tăng hoặc giảm** `pg_num` (giảm được nhờ PG merge).
- [ ] Bật `pg_autoscaler` để Ceph tự điều chỉnh: `ceph osd pool set <pool> pg_autoscale_mode on`.
- [ ] Pool dự kiến lớn thì đặt `target_size_ratio` để autoscaler tính đúng từ đầu.

```bash
ceph osd pool autoscale-status
ceph pg dump pgs_brief | head
ceph pg map 2.1f          # PG 2.1f nằm trên OSD nào
ceph osd map vm-ssd rbd_data.abc.0000000000000000   # object nằm ở PG/OSD nào
```

## CRUSH (Controlled Replication Under Scalable Hashing)
Là thuật toán **deterministic**: cùng một input luôn cho cùng một output. Client, OSD và MON tính ra cùng một kết quả mà không cần tra bảng.

### Cây phân cấp (bucket)
```
root default
 ├── datacenter DC1
 │    ├── rack R1
 │    │    ├── host node01
 │    │    │    ├── osd.0 (ssd)
 │    │    │    └── osd.1 (hdd)
 │    │    └── host node02
 │    └── rack R2
 └── datacenter DC2
```
- Các loại bucket: `osd, host, chassis, rack, row, pdu, pod, room, datacenter, zone, region, root`
- Thuật toán bucket mặc định là `straw2`: khi thêm hoặc bớt OSD chỉ một lượng dữ liệu tối thiểu bị di chuyển.

### Device class
Ceph tự gán class `hdd`, `ssd` hoặc `nvme` cho OSD. Rule có thể chọn theo class mà không cần tạo cây riêng:
```bash
ceph osd crush rule create-replicated ssd-rule default host ssd
ceph osd crush rule create-replicated hdd-rule default host hdd
ceph osd crush set-device-class nvme osd.5   # phải rm-device-class trước nếu OSD đã có class
```

### Failure domain
Failure domain là cấp độ trong cây mà các bản replica **không được nằm chung**:
| Failure domain | Ý nghĩa | Yêu cầu tối thiểu với size=3 |
|---|---|---|
| `osd` | Chỉ khác disk, **không an toàn** | 3 OSD |
| `host` | Khác node, **mặc định** | 3 host |
| `rack` | Khác rack | 3 rack |
| `datacenter` | Khác site, xem stretch mode | 3 DC hoặc 2 DC + tiebreaker |

### Rule mẫu (dạng text sau khi decompile)
```
rule ssd-rule {
    id 1
    type replicated
    step take default class ssd
    step chooseleaf firstn 0 type host
    step emit
}
```

### Weight và reweight
| Tham số | Ý nghĩa | Lệnh |
|---|---|---|
| CRUSH weight | Tỷ lệ theo dung lượng (TiB), cố định | `ceph osd crush reweight osd.N 3.49` |
| reweight | Hệ số 0–1 dùng tạm thời để giảm tải | `ceph osd reweight osd.N 0.9` |
| upmap | Ánh xạ PG cụ thể, chính xác nhất | `ceph balancer mode upmap` |

> [!tip] Balancer
> Dùng `ceph balancer on` với mode `upmap` thay cho reweight thủ công. Chế độ này yêu cầu mọi client từ Luminous trở lên: `ceph osd set-require-min-compat-client luminous`.

### Sửa CRUSH map thủ công
```bash
ceph osd getcrushmap -o cm.bin
crushtool -d cm.bin -o cm.txt
# sửa cm.txt
crushtool -c cm.txt -o cm.new
crushtool -i cm.new --test --show-statistics --rule 1 --num-rep 3
ceph osd setcrushmap -i cm.new
```
> [!warning]
> Sửa CRUSH map có thể làm di chuyển lượng lớn dữ liệu. Nên `set norebalance` trước, kiểm tra kỹ, rồi mới `unset`.
