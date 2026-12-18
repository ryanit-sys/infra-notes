
# Bảo trì – Thêm/bớt OSD – Upgrade

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 40 Vận hành hằng ngày (tài nguyên ngoài tập nhập)

## Reboot hoặc bảo trì một node
- [ ] `ceph -s` đang HEALTH_OK.
- [ ] `ceph osd ok-to-stop <các id OSD trên node>`.
- [ ] `ceph osd set noout`.
- [ ] Migrate VM đi nơi khác (nếu node vừa chạy Ceph vừa chạy VM, kiểu hyperconverged).
- [ ] Reboot, chờ toàn bộ OSD của node `up` và PG về `active+clean`.
- [ ] `ceph osd unset noout`.
- [ ] Chỉ bảo trì **một failure domain tại một thời điểm**.

## Thêm OSD
```bash
# cephadm
ceph orch daemon add osd node05:/dev/sdc
ceph orch apply osd --all-available-devices
# Proxmox
pveceph osd create /dev/sdc --db_dev /dev/nvme0n1
# thủ công
ceph-volume lvm create --bluestore --data /dev/sdc
```
- [ ] Muốn thêm nhiều OSD cùng lúc: `set norebalance`, thêm xong hết rồi mới `unset` để dữ liệu chỉ di chuyển một lần.
- [ ] Hoặc thêm OSD với CRUSH weight = 0 (`osd_crush_initial_weight = 0`), sau đó tăng weight dần dần.

## Thay disk hỏng
```bash
ceph osd out <id>
while ! ceph osd safe-to-destroy osd.<id>; do sleep 60; done
systemctl stop ceph-osd@<id>
ceph osd destroy <id> --yes-i-really-mean-it   # giữ lại id
# thay disk vật lý
ceph-volume lvm zap /dev/sdX --destroy
ceph-volume lvm create --bluestore --data /dev/sdX --osd-id <id>
```
> [!tip]
> Dùng `destroy` (giữ id) thay vì `purge`, để CRUSH map không thay đổi và lượng dữ liệu phải di chuyển là ít nhất.

## Gỡ hẳn một OSD
```bash
ceph osd out <id>
# chờ dữ liệu rút hết, active+clean
systemctl stop ceph-osd@<id>
ceph osd purge <id> --yes-i-really-mean-it
```

## Upgrade major version
- [ ] Đọc release notes, chỉ nhảy tối đa **2 bản** mỗi lần.
- [ ] Không còn OSD FileStore (bắt buộc từ Reef trở lên).
- [ ] Cluster HEALTH_OK, `ceph versions` cho thấy mọi daemon cùng một version.
- [ ] `ceph osd set noout`.
- [ ] Thứ tự: **MON → MGR → OSD (từng host) → MDS → RGW → client**.
- [ ] Xác nhận MON: `ceph mon dump | grep min_mon_release`.
- [ ] Xác nhận OSD: `ceph osd require-osd-release <release mới>`.
- [ ] `ceph osd unset noout`.
- [ ] Bật feature mới nếu cần, ví dụ `ceph fs set <fs> ...`.

```bash
# cephadm: upgrade tự động theo đúng thứ tự
ceph orch upgrade start --ceph-version 20.2.4
ceph orch upgrade status
# Proxmox: đổi repo, rồi apt full-upgrade từng node và restart daemon theo thứ tự trên
```
