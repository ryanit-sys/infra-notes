
# RGW – Object Storage (S3)

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 14 RGW - RADOS Gateway (tài nguyên ngoài tập nhập)

## Pool của một zone (mặc định)
| Pool | Nội dung |
|---|---|
| `.rgw.root` | Cấu hình realm, zonegroup, zone |
| `default.rgw.control` | Thông báo watch/notify giữa các RGW |
| `default.rgw.meta` | User, bucket metadata |
| `default.rgw.log` | Log phục vụ sync và gc |
| `default.rgw.buckets.index` | **Bucket index** (omap) → nên đặt trên SSD |
| `default.rgw.buckets.data` | Dữ liệu object (phù hợp với EC) |
| `default.rgw.buckets.non-ec` | Metadata của multipart upload |

## Cách một S3 object được lưu
- **Head object**: chứa metadata, ACL và phần data đầu tiên (mặc định tối đa 4 MiB).
- **Tail objects**: phần còn lại, chia theo stripe 4 MiB.
- **Multipart upload**: mỗi part được lưu thành các object riêng; một manifest trong head object ghép chúng lại.
- **Bucket index**: một entry trong omap cho mỗi object, chia thành nhiều **shard** để tránh một object RADOS quá lớn.

> [!warning] Bucket index
> Bucket có hàng chục triệu object mà index ít shard sẽ sinh cảnh báo `LARGE_OMAP_OBJECTS` và gây chậm khi list.
> - [ ] Dynamic resharding được bật mặc định (`rgw_dynamic_resharding`).
> - [ ] Kiểm tra: `radosgw-admin bucket limit check`.
> - [ ] Reshard thủ công: `radosgw-admin bucket reshard --bucket=b1 --num-shards=101`.

## Tính năng
- [ ] Versioning, Object Lock (WORM)
- [ ] Lifecycle (expiration, transition sang storage class khác)
- [ ] Bucket policy, STS, presigned URL
- [ ] Bucket notification (Kafka, AMQP, HTTP)
- [ ] Multisite active-active
