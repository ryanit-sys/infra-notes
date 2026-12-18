# Quy hoạch hai site

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên Máy quản trị.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/01-architecture
cd /opt/S3-Gateway/01-architecture
```

## Bước 2. Tạo sites.env.example

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'sites.env.example' <<'S3_CONFIG_EOF'
SITE_A=hcm
CLUSTER_A=ceph-hcm
DOMAIN_A=s3-hcm.example.com
GW_A=192.0.2.10
RGW_A=192.0.2.10
SITE_B=hn
CLUSTER_B=ceph-hn
DOMAIN_B=s3-hn.example.com
GW_B=192.0.2.10
RGW_B=192.0.2.10
MONITOR=192.0.2.10
CH1=192.0.2.10
CH2=192.0.2.10
CH3=192.0.2.10
CH_VIP=192.0.2.10
S3_CONFIG_EOF
```

## Bước 3. Tạo topology.mmd

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'topology.mmd' <<'S3_CONFIG_EOF'
flowchart LR
 A[Client A] --> NA[OpenResty A] --> RA[RGW A] --> CA[(Ceph A)]
 B[Client B] --> NB[OpenResty B] --> RB[RGW B] --> CB[(Ceph B)]
 NA & RA & NB & RB -->|Vector| CH[(ClickHouse)]
 P[Prometheus] -->|scrape| NA & NB
 G[Grafana] --> P & CH
S3_CONFIG_EOF
```

# Ma trận TCP
| Nguồn → đích | Cổng và mục đích |
|---|---|
| Client → proxy | 443 S3 |
| Proxy → RGW cùng site | 7480 HTTP mạng riêng hoặc 8443 HTTPS |
| RGW → Ceph | MON 3300/6789, OSD theo dải thực tế của cluster (thường 6800–7568) |
| Prometheus → proxy | 9113 VTS nội bộ |
| Vector, worker → DB | 8123 qua mạng cách ly hoặc 8443 TLS nếu cấu hình riêng |
| Grafana → ClickHouse, Prometheus | 9000 native nội bộ, localhost 9090 |
| Admin → Grafana | 3000 qua tunnel hoặc reverse proxy TLS |
| DB ↔ DB | 9000 native, 9009 sao chép, 9181 Keeper, 9234 Raft |
| VM → DNS, NTP, kho gói | UDP/TCP 53, UDP 123, TCP 443 |

Với HA, VIP là dịch vụ cân bằng tải TCP hiện có hoặc do đơn vị mạng cấp. Cho phép health check từ LB. Không trỏ cả ba host vào cùng một IP thật.


# Đo trước khi cấp phát
Đo giờ cao điểm và ít nhất một chu kỳ ngày đêm. Tính riêng từng nguồn, đơn vị byte.
- Buffer khả dụng = đĩa trống trừ dự phòng OS, logrotate, dữ liệu khác và biên an toàn. Chia ngân sách cho từng sink. Giờ chịu gián đoạn ≈ buffer / tốc độ ghi buffer lúc đích dừng / 3600. Ví dụ 72 GB ở 1 MB/s được 20 giờ. Băng thông gửi bù phải lớn hơn tốc độ sinh.
- Raw = 90 × byte nén/ngày của tất cả bảng nguồn. Tổng hợp = 365 × 288 × số nhóm trung bình mỗi khoảng × byte nén/nhóm. Tính thêm phần snapshot ghi lại trước merge và vùng trống cho merge, backup. HA ba bản nhân ba dung lượng toàn cụm.
- Đo bằng SELECT table, sum(bytes_on_disk), sum(rows) FROM system.parts WHERE active AND database='s3' GROUP BY table. Đo Prometheus sau 24 giờ rồi nhân 90, cộng WAL và biên an toàn. Cache mẫu dùng RAM giới hạn riêng.


```mermaid
flowchart LR
 A[Client A] --> NA[OpenResty A] --> RA[RGW A] --> CA[(Ceph A)]
 B[Client B] --> NB[OpenResty B] --> RB[RGW B] --> CB[(Ceph B)]
 NA & RA & NB & RB -->|Vector| CH[(ClickHouse)]
 P[Prometheus] -->|scrape| NA & NB
 G[Grafana] --> P & CH
```
Bốn VM gateway, một VM giám sát và một hoặc ba VM ClickHouse. HA bảo vệ một host DB, không bảo vệ site, gateway, VIP hoặc VM giám sát. Đặt ba replica trên ba host độc lập. Không có định tuyến tự động S3 giữa A và B.

Đối chiếu [bảng địa chỉ](01-quy-hoach-hai-site.md) với DNS trước khi cấu hình. Thay mọi địa chỉ mẫu kể cả trong YAML, XML, SQL và ACL. Các tên gateway dùng thống nhất gw-a, gw-b. Chỉ mở chiều kết nối cần thiết trong [ma trận cổng](01-quy-hoach-hai-site.md). Với mạng liên site dùng VPN riêng hoặc TLS có CA tin cậy. Không công khai endpoint nội bộ.

**Sơ bộ để lập lab**. Mỗi proxy 4 vCPU/8 GiB, RGW 4/8, monitoring 4/16, mỗi DB 8/32. Tăng theo kiểm thử tải và [cách tính đĩa](01-quy-hoach-hai-site.md). Đối chiếu lại máy thật trước khi cấp phát. Lui bằng khôi phục DNS/ACL cũ sau khi hạ TTL có kế hoạch.


