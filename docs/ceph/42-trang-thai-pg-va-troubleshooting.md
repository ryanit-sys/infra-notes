
# Trạng thái PG và Troubleshooting

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 22 Luồng đọc ghi - Peering - Recovery - Scrub (tài nguyên ngoài tập nhập)

## Trạng thái PG
| Trạng thái | Ý nghĩa | Mức độ |
|---|---|---|
| `active+clean` | Bình thường | ✅ |
| `peering` | Các OSD đang đồng bộ lịch sử PG, I/O tạm dừng | Bình thường nếu ngắn, đáng lo nếu kéo dài |
| `degraded` | Thiếu bản sao của một số object | ⚠️ |
| `undersized` | Số OSD trong acting set ít hơn `size` | ⚠️ |
| `remapped` | PG tạm nằm trên OSD khác vị trí đích | ℹ️ |
| `recovering` / `backfilling` | Đang phục hồi dữ liệu | ℹ️ |
| `backfill_toofull` | OSD đích vượt backfillfull ratio | ⚠️ |
| `inconsistent` | Scrub phát hiện các bản sao không khớp | ⚠️ cần `pg repair` |
| `stale` | MON không nhận được báo cáo từ primary | 🔴 |
| `down` | Không còn OSD nào có dữ liệu mới nhất | 🔴 I/O bị treo |
| `incomplete` | Không đủ lịch sử để peering | 🔴 |
| `unknown` | MGR chưa có thông tin, thường do MGR chết | 🔴 |

```bash
ceph pg stat
ceph pg dump_stuck unclean
ceph pg dump_stuck inactive
ceph pg <pgid> query | less    # xem recovery_state, blocked_by
```

## Kịch bản thường gặp
### OSD down
- [ ] `ceph osd tree down`
- [ ] Trên node chứa OSD: `systemctl status ceph-osd@<id>` (Proxmox) hoặc `cephadm logs --name osd.<id>`.
- [ ] Kiểm tra disk: `dmesg -T | grep -i error`, `smartctl -a /dev/sdX`.
- [ ] OSD flap (lên xuống liên tục): kiểm tra MTU, packet loss và mạng cluster.

### Slow ops / slow requests
- [ ] `ceph health detail`: xác định OSD nào có slow ops.
- [ ] `ceph daemon osd.<id> dump_ops_in_flight`.
- [ ] Trùng nhiều OSD trên một host thì nghi host đó (mạng, CPU). Chỉ một OSD thì nghi disk.
- [ ] `ceph osd perf`, `iostat -x 1`.

### Gần đầy (nearfull / full)
- [ ] `ceph osd df tree`, sắp xếp theo %USE.
- [ ] Bật balancer upmap: `ceph balancer on`.
- [ ] Xử lý tạm thời: `ceph osd reweight <id> 0.9`.
- [ ] Trường hợp khẩn cấp: `ceph osd set-full-ratio 0.96` để có thể xóa dữ liệu, sau đó **trả lại giá trị cũ**.
- [ ] Giải pháp lâu dài: thêm OSD hoặc dọn dữ liệu (rbd trash, snapshot cũ).

### PG inconsistent
```bash
ceph health detail | grep inconsistent
rados list-inconsistent-obj <pgid> --format=json-pretty
ceph pg repair <pgid>
```

### Clock skew
- [ ] `ceph time-sync-status`, `chronyc tracking` trên các node MON.

> [!danger] Lệnh nguy hiểm
> `ceph osd lost`, `ceph pg ... mark_unfound_lost revert|delete`, `ceph osd force-create-pg`, `ceph-objectstore-tool --op remove`: **có thể mất dữ liệu**. Chỉ dùng khi đã hết phương án khác và đã sao lưu PG bằng `ceph-objectstore-tool --op export`.
