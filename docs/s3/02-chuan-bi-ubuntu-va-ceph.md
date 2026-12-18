# Chuẩn bị Ubuntu và Ceph

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM RGW và host quản trị Ceph.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/02-prerequisites
cd /opt/S3-Gateway/02-prerequisites
```

## Bước 2. Tạo preflight.sh

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'preflight.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -eu
. /etc/os-release
test "$ID:$VERSION_ID" = ubuntu:24.04
timedatectl show -p NTPSynchronized
df -h / /var
if [[ $# == 1 ]]; then
 test "$(ceph fsid)" = "$1"
 ceph -s
 ceph versions
 ceph osd pool ls detail
fi
S3_CONFIG_EOF
```

Trên từng VM chạy `bash preflight.sh`. Yêu cầu đồng hồ đồng bộ, DNS phân giải đúng, đủ đĩa. Trên host quản trị Ceph kiểm tra riêng `ceph fsid`, `ceph -s`, `ceph versions`, `ceph osd pool ls detail`. Chỉ truyền FSID cho script nếu máy quản trị cũng chạy Ubuntu 24.04. Không chuyển admin key lên gateway.

Trên RGW dùng [kho Ceph](https://docs.ceph.com/en/tentacle/install/get-packages/) và xác minh fingerprint khóa theo kênh quản trị trước khi tin cậy.


## Bước 3. Cài các gói cần thiết

```bash
apt update && apt install -y curl gpg ca-certificates jq
curl -fsSLo /tmp/ceph-release.asc https://download.ceph.com/keys/release.asc
gpg --show-keys --fingerprint /tmp/ceph-release.asc
# Sau khi xác minh
gpg --dearmor -o /usr/share/keyrings/ceph-tentacle.gpg /tmp/ceph-release.asc
echo 'deb [signed-by=/usr/share/keyrings/ceph-tentacle.gpg] https://download.ceph.com/debian-tentacle/ noble main' > /etc/apt/sources.list.d/ceph-tentacle.list
apt update
apt-cache policy radosgw
# Chỉ tiếp tục khi candidate thuộc 20.x
apt install -y radosgw ceph-common
radosgw --version
```
Trên host quản trị xác minh zone và pool bằng `radosgw-admin zone get`. Với cụm chưa có RGW, tạo zone mặc định theo chính sách Ceph hiện hành trước khi cấp quyền. Kiểm tra .rgw.root, log, control, meta, index và data của đúng zone, application rgw, replication/EC, quota và autoscaler. Không đổi pool hay tạo realm trên cụm đang phục vụ. Chỉ chạy lệnh dưới cho identity mới, sau khi kiểm tra application tag và cấp trước pool cần thiết.


## Bước 4. Thực hiện lệnh và kiểm tra kết quả

```bash
umask 077
ceph auth get-or-create client.rgw.gw-a mon 'allow r' osd 'allow rwx tag rgw *=*' -o ceph.client.rgw.gw-a.keyring
ceph config generate-minimal-conf > ceph.conf.min
```
Chuyển hai file bằng kênh quản trị bảo mật. Thay gw-a bằng gw-b ở site B. Kiểm tra caps theo pool nếu cụm không dùng application tag. Chỉ thu hồi identity mới sau khi dừng daemon và xác nhận không còn người dùng. Không xóa pool khi rollback.
