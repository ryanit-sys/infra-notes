
# OSD – Object Storage Daemon

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 21 BlueStore và FileStore (tài nguyên ngoài tập nhập), 22 Luồng đọc ghi - Peering - Recovery - Scrub (tài nguyên ngoài tập nhập)

## Vai trò
- [ ] **1 OSD = 1 disk**. Với NVMe dung lượng lớn đôi khi chia 2 OSD/disk.
- [ ] Lưu object qua backend **BlueStore**.
- [ ] Đóng vai **primary** hoặc **replica** cho từng PG.
- [ ] Thực hiện replication, recovery, backfill, scrub.
- [ ] Gửi heartbeat tới các OSD peer và báo cáo OSD lỗi lên MON.

## Hai cặp trạng thái
| Trạng thái | Ý nghĩa |
|---|---|
| **up / down** | Process có đang chạy và phản hồi hay không |
| **in / out** | OSD có được CRUSH chọn để chứa dữ liệu hay không |

```mermaid
stateDiagram-v2
    [*] --> up_in: hoạt động bình thường
    up_in --> down_in: OSD chết, PG chuyển degraded
    down_in --> down_out: sau mon_osd_down_out_interval (600s), bắt đầu recovery
    down_in --> up_in: OSD sống lại, chỉ cần log recovery
    down_out --> up_in: OSD sống lại, backfill dữ liệu trở lại
    up_in --> up_out: ceph osd out, dữ liệu được rút đi
```

## Phát hiện lỗi
- OSD ping peer qua `cluster_network` mỗi khoảng 6 giây.
- Không có phản hồi sau `osd_heartbeat_grace` (20 giây): các peer báo lên MON. MON cần đủ số báo cáo (`mon_osd_min_down_reporters`, mặc định 2) mới đánh dấu OSD **down**.
- Down quá 600 giây: OSD bị đánh dấu **out**, cluster tự rebalance dữ liệu.

## Ngưỡng dung lượng
| Ngưỡng | Mặc định | Hậu quả |
|---|---|---|
| `nearfull_ratio` | 0.85 | Chỉ cảnh báo |
| `backfillfull_ratio` | 0.90 | Không nhận backfill vào OSD này |
| `full_ratio` | 0.95 | **Chặn mọi thao tác ghi** của cluster |

> [!danger]
> Chỉ cần **một** OSD chạm full ratio là ghi bị chặn trên các pool liên quan. Hãy theo dõi `ceph osd df tree` (cột %USE, VAR) chứ không chỉ nhìn tổng dung lượng.

## Lệnh thường dùng
```bash
ceph osd tree
ceph osd df tree
ceph osd perf                      # commit/apply latency
ceph osd metadata <id>
ceph osd find <id>                 # OSD nằm trên host nào
ceph daemon osd.<id> dump_historic_ops   # chạy trên node chứa OSD
ceph tell osd.<id> bench
ceph osd ok-to-stop <id>
ceph osd safe-to-destroy <id>
```

## Sizing
- [ ] RAM: `osd_memory_target`, mặc định 4 GiB/OSD; nên tăng lên 6–8 GiB cho NVMe.
- [ ] CPU: khoảng 1 core/OSD với HDD; 2–4 core/OSD với NVMe.
- [ ] OSD HDD: đặt `block.db` trên SSD/NVMe, xem 21 BlueStore và FileStore (tài nguyên ngoài tập nhập).
