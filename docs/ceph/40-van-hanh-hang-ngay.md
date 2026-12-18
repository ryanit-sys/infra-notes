
# Vận hành hằng ngày

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập)

## Checklist hằng ngày
- [ ] `ceph -s`: cluster đang `HEALTH_OK` hay có cảnh báo gì.
- [ ] `ceph health detail`: đọc kỹ từng cảnh báo.
- [ ] `ceph osd df tree`: OSD nào có %USE > 75%; cột VAR lệch nhiều so với 1.0 nghĩa là phân bổ dữ liệu không đều.
- [ ] `ceph osd perf`: OSD nào có latency bất thường (dấu hiệu disk sắp hỏng).
- [ ] `ceph crash ls-new`: có daemon nào crash mới.
- [ ] `ceph df`: dung lượng khả dụng của từng pool (MAX AVAIL).

## Checklist hằng tuần
- [ ] SMART: `ceph device ls`, `ceph device get-health-metrics <devid>`.
- [ ] Không còn PG ở trạng thái `PG_NOT_DEEP_SCRUBBED`.
- [ ] Theo dõi xu hướng dung lượng. Mốc an toàn: dữ liệu thực < 70% raw, để còn chỗ khi mất một host.
- [ ] Kiểm tra store của MON không phình to: `du -sh /var/lib/ceph/mon/*`.

## Đọc `ceph -s`
```
  cluster:
    id:     xxxx
    health: HEALTH_WARN            ← OK / WARN / ERR
            1 osds down
  services:
    mon: 3 daemons, quorum a,b,c   ← đủ quorum chưa
    mgr: a(active), standbys: b
    osd: 36 osds: 35 up, 36 in     ← up < in nghĩa là có OSD chết nhưng chưa bị out
  data:
    pools:   6 pools, 1024 pgs
    usage:   40 TiB used, 60 TiB / 100 TiB avail
    pgs:     980 active+clean
             44  active+undersized+degraded
  io:
    client:   200 MiB/s rd, 80 MiB/s wr, 3k op/s
    recovery: 150 MiB/s, 40 objects/s
```

## Flag vận hành
| Flag | Tác dụng | Dùng khi |
|---|---|---|
| `noout` | Không tự đánh dấu out OSD đang down | Reboot hoặc bảo trì node |
| `norebalance` | Không rebalance dữ liệu | Thay đổi CRUSH |
| `nobackfill` / `norecover` | Tạm dừng backfill / recovery | Giờ cao điểm |
| `noscrub` / `nodeep-scrub` | Tạm dừng scrub | Đang recovery hoặc cần hiệu năng |
| `pause` | Dừng toàn bộ I/O | Hầu như không dùng |

```bash
ceph osd set noout
ceph osd unset noout
ceph osd add-noout osd.5        # chỉ áp cho một OSD
```

> [!danger]
> Luôn nhớ **unset** flag sau khi xong việc. Flag `noout` bị quên sẽ khiến cluster không tự phục hồi khi một disk hỏng thật.

## Giám sát
- [ ] MGR prometheus module, kết hợp dashboard Grafana "Ceph Cluster".
- [ ] Alert tối thiểu: health ≠ OK, OSD down, %USE > 80%, PG không active, MON mất quorum, latency OSD cao.
- [ ] Có thể đẩy alert qua Telegram để xử lý nhanh.
