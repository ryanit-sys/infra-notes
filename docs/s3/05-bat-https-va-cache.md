# Bật HTTPS và cache

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM OpenResty và VM RGW.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/05-proxy-cache
cd /opt/S3-Gateway/05-proxy-cache
```

## Bước 2. Tạo authorize.lua

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'authorize.lua' <<'S3_CONFIG_EOF'
-- Use headers from this exact upstream response, never cached headers.
local v, c = ngx.var, ngx.ctx
if v.request_method ~= "GET" or ngx.status ~= 200 or v.upstream_status ~= "200" then return end
local h, err = ngx.req.get_headers(100)
if err or h.range or h["x-amz-server-side-encryption-customer-key"] then return end
local args, truncated = ngx.req.get_uri_args(100)
if truncated then return end
for k in pairs(args) do
  if k ~= 'versionId' and not k:lower():match('^x%-amz%-') then return end
end
if v.mode == "public" then
  if h.authorization or v.args or h.cookie or h["x-amz-security-token"] then return end
  -- Explicit public bucket allowlist, edit per site.
  if not ((v.host == v.domain and v.uri:match("^/public%-assets/")) or v.host == "public-assets."..v.domain) then return end
end
local n = tonumber(v.upstream_http_content_length)
if not n or n <= 0 or n > 1048576 then return end
local cc = (v.upstream_http_cache_control or ""):lower()
if cc:find("no%-store") or cc:find("private") or v.upstream_http_set_cookie or v.upstream_http_vary then return end
local ver = v.upstream_http_x_amz_version_id
local sum = v.upstream_http_x_amz_checksum_sha256
local et = v.upstream_http_etag
if not et or et:sub(1,2)=="W/" then return end
local validator
if ver and ver ~= "" and ver ~= "null" then validator="v:"..ver
elseif sum and #sum==44 and not sum:find("-") then validator="sha256:"..sum
else return end
local rawpath=v.request_uri:match("^[^?]+")
local hash=require("resty.sha256"):new()
hash:update(table.concat({v.mode,v.host,rawpath,validator,et,tostring(n),v.upstream_http_content_encoding or ""},"\0"))
local key=ngx.encode_base64(hash:final())
local old=ngx.shared.objects:get(key)
if old and #old==n then
 c.hit=old
 v.cache_result="HIT"
else
 c.key,c.n,c.data,c.size=key,n,{},0
 v.cache_result="MISS"
end
S3_CONFIG_EOF
```

## Bước 3. Tạo body.lua

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'body.lua' <<'S3_CONFIG_EOF'
local c=ngx.ctx
if c.hit then
 ngx.arg[1],ngx.arg[2]=c.hit,true
 c.hit=nil
 return
end
if not c.key then return end
local chunk=ngx.arg[1] or ""
c.size=c.size+#chunk
if c.size>c.n then c.key=nil return end
c.data[#c.data+1]=chunk
if ngx.arg[2] and c.size==c.n then
 local ok=ngx.shared.objects:set(c.key,table.concat(c.data),300)
 if not ok then ngx.log(ngx.WARN,"s3 object buffer full") end
end
S3_CONFIG_EOF
```

## Bước 4. Tạo cache-advanced/cache.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'cache-advanced'
cat > 'cache-advanced/cache.conf' <<'S3_CONFIG_EOF'
set $mode advanced;
header_filter_by_lua_file /etc/s3/authorize.lua;
body_filter_by_lua_file /etc/s3/body.lua;
S3_CONFIG_EOF
```

## Bước 5. Tạo cache-public/cache.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'cache-public'
cat > 'cache-public/cache.conf' <<'S3_CONFIG_EOF'
set $mode public;
header_filter_by_lua_file /etc/s3/authorize.lua;
body_filter_by_lua_file /etc/s3/body.lua;
S3_CONFIG_EOF
```

## Bước 6. Tạo proxy.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'proxy.conf' <<'S3_CONFIG_EOF'
proxy_http_version 1.1;
proxy_set_header Host $http_host;
proxy_set_header Connection "";
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto https;
proxy_request_buffering off;
proxy_buffering off;
proxy_connect_timeout 5s;
proxy_read_timeout 300s;
proxy_send_timeout 300s;
proxy_next_upstream off;
proxy_intercept_errors off;
proxy_redirect off;
S3_CONFIG_EOF
```

## Bước 7. Tạo tls/lab.sh

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'tls'
cat > 'tls/lab.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -eu
d=${1:?domain}
umask 077
test ! -e privkey.pem && test ! -e fullchain.pem || exit 1
openssl req -x509 -newkey rsa:3072 -sha256 -nodes -days 30 -keyout privkey.pem -out fullchain.pem -subj "/CN=$d" -addext "subjectAltName=DNS:$d,DNS:*.$d"
S3_CONFIG_EOF
```

## Bước 8. Tạo tls/server.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'tls'
cat > 'tls/server.conf' <<'S3_CONFIG_EOF'
ssl_certificate /etc/s3/tls/fullchain.pem;
ssl_certificate_key /etc/s3/tls/privkey.pem;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_session_cache shared:TLS:10m;
S3_CONFIG_EOF
```

## Bước 9. Tạo upstream-http.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'upstream-http.conf' <<'S3_CONFIG_EOF'
proxy_pass http://192.0.2.10:7480;
S3_CONFIG_EOF
```

## Bước 10. Tạo upstream-https.conf

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p '.'
cat > 'upstream-https.conf' <<'S3_CONFIG_EOF'
proxy_ssl_server_name on;
proxy_ssl_name rgw-a.internal.example.com;
proxy_ssl_verify on;
proxy_ssl_verify_depth 3;
proxy_ssl_trusted_certificate /etc/s3/tls/rgw-ca.pem;
proxy_pass https://192.0.2.10:8443;
S3_CONFIG_EOF
```

# Điều kiện bật cache
| Thử trên bucket dùng riêng | Kỳ vọng |
|---|---|
| GET hai lần object versioned hợp lệ | MISS rồi HIT, cùng SHA256, mỗi lần có ID mới |
| Chưa bật version và thiếu checksum | BYPASS |
| Signed GET chế độ public, Range, multipart, HEAD | BYPASS, bảo toàn status |
| GET private bằng hai user, thu hồi quyền một user | User bị thu hồi không nhận body sau khi RGW từ chối |
| Chỉ đổi Content-Type, ghi đè, xóa | Header mới, body mới hoặc lỗi gốc 403/404, không biến thành 500 |
| URL hết hạn và mất RGW | Không trả bản cache, 4xx hoặc 5xx tương ứng |
| Kiểm tra logs sau lỗi | Không phát tán chữ ký vào ClickHouse, báo cáo hay Grafana |


Tạo bản ghi A cho endpoint và wildcard cùng trỏ đến proxy. Với tên bucket có dấu chấm, đặt addressing_style=path trong profile AWS CLI trước khi ký. Giữ nguyên Host và đường dẫn, không rewrite. TLS trên chặng ngoài luôn bật.

1. Chứng chỉ có sẵn cần SAN endpoint và wildcard. Ghép leaf trước intermediate, cài fullchain.pem và privkey.pem (0600) vào /etc/s3/tls/.
2. Với DNS-01, ví dụ Cloudflare trên Ubuntu, cài certbot và python3-certbot-dns-cloudflare. Tạo file 0600 /root/dns.ini chứa dns_cloudflare_api_token chỉ có quyền sửa DNS zone cần thiết. Dùng lệnh dưới, liên kết hai file trong live đến đường dẫn server.conf. Với DNS khác chọn plugin tương ứng.
3. Với lab chạy `bash tls/lab.sh s3-hcm.example.com` ở thư mục trống chứa script phù hợp. Chỉ chuyển fullchain.pem tới client, dùng AWS_CA_BUNDLE hoặc curl --cacert. Không tắt kiểm tra TLS.



## Bước 11. Thực hiện lệnh và kiểm tra kết quả

```bash
certbot certonly --dns-cloudflare --dns-cloudflare-credentials /root/dns.ini -d s3-hcm.example.com -d '*.s3-hcm.example.com'
```



## Bước 12. Bật dịch vụ

```bash
systemctl enable --now certbot.timer
certbot renew --dry-run
# Đặt script executable trong /etc/letsencrypt/renewal-hooks/deploy/ chạy nginx -t -c /etc/s3/nginx.conf && systemctl reload openresty
```
Trên RGW cho HTTPS đặt rgw_frontends = beast ssl_endpoint=192.0.2.10:8443 ssl_certificate=/etc/ceph/rgw.pem. File PEM chứa cả chain và private key đọc được bởi ceph, mode 0600. SAN phải có tên trùng proxy_ssl_name. Khởi động lại unit, kiểm tra openssl s_client với -verify_hostname và CA. Với HTTP giữ 7480 trong mạng cô lập.



## Bước 13. Cài file vào vị trí sử dụng

```bash
install -d /etc/s3/tls
install -m 644 tls/server.conf /etc/s3/tls/
install -m 644 proxy.conf *.lua /etc/s3/
# Cài cặp chứng chỉ và CA trước khi test
install -m 644 upstream-https.conf /etc/s3/upstream.conf
install -m 644 cache-public/cache.conf /etc/s3/cache.conf
```



## Bước 14. Kiểm tra cấu hình Nginx

```bash
nginx -t -c /etc/s3/nginx.conf
```
Thay file nguồn bằng upstream-http.conf hoặc cache-advanced/cache.conf khi cần. Đổi IP, SAN, domain và allowlist. Khi chuyển chế độ, restart để xóa cache RAM. Lui bằng file cache.conf chỉ chứa `proxy_cache off;` và reload sau khi test.

**Cơ chế.** Mẫu Lua lưu body trong 128 MiB RAM, tối đa 1 MiB/object trong 300 giây. RGW xử lý chính GET gốc và trả header mới trên mọi lần đọc. Chỉ dùng body cũ khi 200 và khớp host, đường dẫn, validator, ETag, độ dài, encoding. Cần version ID khác null hoặc checksum SHA256 toàn object do RGW cung cấp. ETag đơn thuần không đủ. Không bật với backend không bảo đảm version ID duy nhất. Mọi phản hồi lỗi giữ nguyên. Không cam kết giảm I/O tại RGW vì GET đã bắt đầu. Không dùng cache này làm bằng chứng giảm băng thông upstream. Mẫu phát HIT/MISS/BYPASS, các trạng thái khác chỉ phát sinh khi dùng backend cache có hỗ trợ. Không lấy số liệu cache Lua từ bộ đếm proxy_cache của VTS.


