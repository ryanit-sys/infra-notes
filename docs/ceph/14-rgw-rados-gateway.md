
# RGW – RADOS Gateway

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


Back: 00 Ceph MOC (tài nguyên ngoài tập nhập) | Liên quan: 32 RGW - Object Storage S3 (tài nguyên ngoài tập nhập)

## Vai trò
- [ ] HTTP gateway cung cấp **S3 API** và **Swift API**.
- [ ] Stateless, nên có thể scale ngang và đặt sau HAProxy / load balancer.
- [ ] Frontend mặc định là **beast** (Boost.Asio).
- [ ] Quản lý user, bucket, quota, lifecycle, versioning, object lock, multisite.

## Cấu trúc multisite
```
realm
 └── zonegroup (ví dụ: vn)
      ├── zone master (vn-hcm)  ← metadata master
      └── zone secondary (vn-hn) ← sync data bất đồng bộ
```

```bash
radosgw-admin user create --uid=demo --display-name="Demo"
radosgw-admin user info --uid=demo
radosgw-admin bucket stats --bucket=b1
radosgw-admin quota set --uid=demo --quota-scope=user --max-size=100G
radosgw-admin quota enable --uid=demo --quota-scope=user
radosgw-admin sync status
radosgw-admin gc list --include-all
```

> [!tip] Triển khai sau HAProxy
> - [ ] Chạy ≥ 2 RGW sau HAProxy, kết thúc TLS tại HAProxy hoặc tại RGW.
> - [ ] Health check: `GET /swift/healthcheck` hoặc request anonymous tới `/`.
> - [ ] Đặt `rgw_dns_name` để hỗ trợ virtual-host style (`bucket.s3.domain`).
