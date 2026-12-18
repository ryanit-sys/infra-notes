# Biên dịch OpenResty

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM OpenResty.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/04-openresty
cd /opt/S3-Gateway/04-openresty
```

## Bước 2. Tạo build.sh

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'build.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
source ./versions.env
: "${OR_SHA256:?Provide verified source checksum}"
apt-get update
apt-get install -y build-essential git curl ca-certificates libpcre2-dev libssl-dev zlib1g-dev libmaxminddb-dev mmdb-bin perl
work=$(mktemp -d)
cd "$work"
curl -fSLo or.tar.gz "https://openresty.org/download/openresty-$OR_VERSION.tar.gz"
echo "$OR_SHA256  or.tar.gz" | sha256sum -c -
tar xzf or.tar.gz
git clone --depth 1 -b "$VTS_REF" https://github.com/vozlt/nginx-module-vts vts
git clone --depth 1 -b "$GEO_REF" https://github.com/leev/ngx_http_geoip2_module geo
cd "openresty-$OR_VERSION"
./configure --prefix=/usr/local/openresty --with-http_ssl_module --with-http_stub_status_module --with-http_realip_module --add-module="$work/vts" --add-module="$work/geo"
make -j2
make install
ln -sfn /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx
/usr/local/bin/nginx -V
S3_CONFIG_EOF
```

## Bước 3. Tạo geoip2.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'geoip2.conf' <<'S3_CONFIG_EOF'
geoip2 /etc/s3/GeoLite2-City.mmdb {
 $geo_lat default=NA location latitude;
 $geo_lon default=NA location longitude;
 auto_reload 1h;
 $country default=ZZ country iso_code;
 $city default=Unknown city names en;
}
S3_CONFIG_EOF
```

## Bước 4. Tạo log-format.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'log-format.conf' <<'S3_CONFIG_EOF'
log_format s3 escape=json '{"ts":"$time_iso8601","eid":"$request_id","rid":"$upstream_http_x_amz_request_id","domain":"$domain","ip":"$remote_addr","country":"$country","city":"$city","lat":"$geo_lat","lon":"$geo_lon","method":"$request_method","status":$status,"rx":$request_length,"tx":$bytes_sent,"latency":$request_time,"up":"$upstream_response_time","cache":"$cache_result"}';
S3_CONFIG_EOF
```

## Bước 5. Tạo nginx.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'nginx.conf' <<'S3_CONFIG_EOF'
user www-data;
worker_processes auto;
pid /run/s3-nginx.pid;
error_log /var/log/s3/error.log crit;
events { worker_connections 8192; }
http {
  include /usr/local/openresty/nginx/conf/mime.types;
  default_type application/octet-stream;
  lua_shared_dict objects 128m;
  include /etc/s3/vts.conf;
  include /etc/s3/geoip2.conf;
  include /etc/s3/log-format.conf;
  access_log off;
  server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
  }
  server {
    listen 443 ssl;
    server_name s3-hcm.example.com *.s3-hcm.example.com;
    set $cache_result BYPASS;
    set $domain s3-hcm.example.com;
    include /etc/s3/tls/server.conf;
    access_log /var/log/s3/access.json s3;
    client_max_body_size 0;
    merge_slashes off;
    location / {
      include /etc/s3/proxy.conf;
      include /etc/s3/upstream.conf;
      include /etc/s3/cache.conf;
    }
  }
}
S3_CONFIG_EOF
```

## Bước 6. Tạo openresty.service

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'openresty.service' <<'S3_CONFIG_EOF'
[Unit]
Description=S3 OpenResty
After=network-online.target
[Service]
Type=simple
ExecStartPre=/usr/local/bin/nginx -t -c /etc/s3/nginx.conf
ExecStart=/usr/local/bin/nginx -c /etc/s3/nginx.conf -g "daemon off;"
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
[Install]
WantedBy=multi-user.target
S3_CONFIG_EOF
```

## Bước 7. Tạo versions.env

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'versions.env' <<'S3_CONFIG_EOF'
OR_VERSION=1.27.1.2
VTS_REF=v0.2.3
GEO_REF=3.4
S3_CONFIG_EOF
```

## Bước 8. Tạo vts.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'vts.conf' <<'S3_CONFIG_EOF'
vhost_traffic_status_zone shared:vts:16m;
server {
 listen 9113;
 location /status {
   allow 127.0.0.1;
   allow 192.0.2.10;
   deny all;
   vhost_traffic_status_display;
   vhost_traffic_status_display_format prometheus;
 }
 location / { return 404; }
}
S3_CONFIG_EOF
```

Trên proxy mới, kiểm tra không có nginx khác chiếm 443 hoặc /usr/local/bin/nginx. Chọn phiên bản đã qua xét duyệt bảo mật trong versions.env. Các mốc mẫu không phải cam kết phiên bản mới nhất. Xác minh tarball với chữ ký từ [OpenResty](https://openresty.org/en/download.html), đặt OR_SHA256 bằng checksum đã xác minh. Ghi lại commit hai module. Binary nginx là Nginx đã biên dịch trong OpenResty, symlink dùng chung binary, không cài thêm nginx từ apt.


## Bước 9. Thực hiện lệnh và kiểm tra kết quả

```bash
: "${OR_SHA256:?Đặt checksum OpenResty đã xác minh trước khi build}"
export OR_SHA256
bash build.sh
install -d /etc/s3
install -d -m 0750 -o www-data -g adm /var/log/s3
install -m 0644 *.conf /etc/s3/
install -m 0644 openresty.service /etc/systemd/system/
: "${MMDB_SOURCE:?Đặt đường dẫn file GeoLite2-City.mmdb đã tải}"
install -m 0644 "$MMDB_SOURCE" /etc/s3/GeoLite2-City.mmdb
```



## Bước 10. Nạp lại cấu hình dịch vụ

```bash
systemctl daemon-reload
```
Tải [GeoLite2 City](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data/) theo tài khoản có quyền, cập nhật định kỳ bằng geoipupdate, thay file nguyên tử. Kiểm tra bằng `mmdblookup --file /etc/s3/GeoLite2-City.mmdb --ip 8.8.8.8 country iso_code`. IP riêng thường trả ZZ. Không tin X-Forwarded-For từ client.
Hoàn tất phần 05 rồi chạy `nginx -t -c /etc/s3/nginx.conf`, `systemctl enable --now openresty`, `curl -fsS localhost:9113/status/format/prometheus | grep nginx_vts_main_connections`. So sánh một request với log và ID từ RGW. Không log query, Host chứa bucket hoặc Authorization. Error log crit vẫn có thể chứa URI khi sự cố nghiêm trọng, giữ riêng và kiểm tra bằng URL thử trước vận hành. Khi nâng cấp giữ prefix cũ và lui bằng khôi phục binary cùng config, restart sau nginx -t.
