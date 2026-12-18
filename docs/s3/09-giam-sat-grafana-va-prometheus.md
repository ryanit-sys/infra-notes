# Giám sát Grafana và Prometheus

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên VM Prometheus và Grafana.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/09-grafana
cd /opt/S3-Gateway/09-grafana
```

## Bước 2. Tạo datasources/s3.yaml

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'datasources'
cat > 'datasources/s3.yaml' <<'S3_CONFIG_EOF'
apiVersion: 1
datasources:
  - name: S3 ClickHouse
    uid: s3ch
    type: grafana-clickhouse-datasource
    access: proxy
    jsonData:
      host: 192.0.2.15
      port: 9000
      protocol: native
      username: s3_read
      defaultDatabase: s3
      secure: false
    secureJsonData:
      password: $S3_READ_PASSWORD
  - name: S3 Prometheus
    uid: s3prom
    type: prometheus
    access: proxy
    url: http://127.0.0.1:9090
S3_CONFIG_EOF
```

## Bước 3. Tạo prometheus/prometheus.yml

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'prometheus'
cat > 'prometheus/prometheus.yml' <<'S3_CONFIG_EOF'
global:
  scrape_interval: 15s
  scrape_timeout: 8s
rule_files:
  - s3.rules.yml
scrape_configs:
  - job_name: s3-vts
    metrics_path: /status/format/prometheus
    static_configs:
      - targets: ["192.0.2.10:9113"]
        labels: {site: hcm, cluster: ceph-hcm, gateway: gw-a}
      - targets: ["192.0.2.12:9113"]
        labels: {site: hn, cluster: ceph-hn, gateway: gw-b}
S3_CONFIG_EOF
```

## Bước 4. Tạo prometheus/s3.rules.yml

Tạo file dùng cho bước cài đặt bên dưới. Thay địa chỉ, tên site và giá trị mẫu theo hệ thống.

```bash
mkdir -p 'prometheus'
cat > 'prometheus/s3.rules.yml' <<'S3_CONFIG_EOF'
groups:
  - name: s3-gateways
    rules:
      - alert: GatewayScrapeUnavailable
        expr: up{job="s3-vts"} == 0
        for: 2m
        labels: {severity: warning}
        annotations:
          summary: "Không lấy được VTS từ {{ $labels.gateway }}"
S3_CONFIG_EOF
```

# Quy ước chỉ số
- IN = request_length, OUT = bytes_sent của Nginx. Có header HTTP, không phải dung lượng object hoặc byte trên dây TLS. Ghi toàn bộ byte vào thời điểm kết thúc request, tải dài qua nhiều khoảng có thể làm lệch đỉnh. Băng thông quan sát = byte × 8 / 300 bps.
- Total cộng IN + OUT theo khoảng rồi mới tính Peak và P95. Chỉ lấy khoảng 5 phút trọn vẹn, đủ các gateway đã chọn. Khoảng audit hợp lệ không có request của UID cho giá trị 0. Khoảng thiếu loại khỏi mẫu, đánh dấu P95 tạm tính. Khi không có mẫu trả NULL. Coverage = số khoảng đủ / số khoảng dự kiến. Ví dụ 282/288 = 97,92%. Biểu đồ observed hiển thị giá trị ghi nhận, không nội suy lỗ hổng.
- HIT và MISS chia cho Total Cache gồm HIT, MISS, EXPIRED, STALE, UPDATING, REVALIDATED. BYPASS riêng, mẫu số 0 trả NULL. Dùng số liệu Lua trong ClickHouse cho cache. Không lấy counter proxy_cache làm HIT của Lua.
- Request User tách theo site và cluster. Chọn cùng tên UID trên nhiều site sẽ tổng hợp ở ô tổng, bảng Top vẫn tách site. Bucket và owner chỉ để đối soát nội bộ. Log Explorer chỉ hiển thị 500 yêu cầu gần nhất trong phạm vi lọc. 90 ngày cho log, GeoIP, latency, IP, VTS. 365 ngày cho nhóm 5 phút. Không suy ra số 0 từ dữ liệu quá hạn.

- Geomap chỉ dùng tọa độ của bản ghi tra được trong GeoLite2 City. Tọa độ đại diện khu vực IP, không phải vị trí chính xác. Máy trạm cần truy cập máy chủ bản đồ nền hoặc cấu hình tile nội bộ. Đừng gửi IP khách hàng đến dịch vụ bản đồ.


## Bước 5. Tạo 02.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/02.sql' <<'S3_CONFIG_EOF'
SELECT sum(requests) AS request_count,sumIf(requests,status>=400) AS errors,100*errors/nullIf(request_count,0) AS error_pct FROM (SELECT requests AS requests,status,ts,site,cluster,gateway,domain,user_id FROM s3.history) WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))
S3_CONFIG_EOF
```


## Bước 6. Tạo 03.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/03.sql' <<'S3_CONFIG_EOF'
SELECT sum(rx) AS inbound,sum(tx) AS outbound,sum(rx+tx) AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))
S3_CONFIG_EOF
```


## Bước 7. Tạo 05.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/05.sql' <<'S3_CONFIG_EOF'
SELECT ts AS time, sum(rx)*8/300 AS inbound,sum(tx)*8/300 AS outbound,sum(rx+tx)*8/300 AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts
S3_CONFIG_EOF
```


## Bước 8. Tạo 06.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/06.sql' <<'S3_CONFIG_EOF'
WITH selected AS (
SELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})
), samples AS (
SELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,
 sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob
 FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)
 AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)
 GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)
), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected
SELECT maxOrNull(ib) AS inbound,maxOrNull(ob) AS outbound,maxOrNull(ib+ob) AS total FROM samples
S3_CONFIG_EOF
```


## Bước 9. Tạo 07.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/07.sql' <<'S3_CONFIG_EOF'
WITH selected AS (
SELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})
), samples AS (
SELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,
 sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob
 FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)
 AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)
 GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)
), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected
SELECT quantileExactOrNull(0.95)(ib) AS inbound,quantileExactOrNull(0.95)(ob) AS outbound,quantileExactOrNull(0.95)(ib+ob) AS total FROM samples
S3_CONFIG_EOF
```


## Bước 10. Tạo 08.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/08.sql' <<'S3_CONFIG_EOF'
WITH selected AS (
SELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})
), samples AS (
SELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,
 sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob
 FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)
 AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)
 GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)
), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected
SELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples
S3_CONFIG_EOF
```


## Bước 11. Tạo 10.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/10.sql' <<'S3_CONFIG_EOF'
SELECT site,cluster,user_id,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=400) AS errors FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,cluster,user_id ORDER BY outgoing DESC LIMIT 50
S3_CONFIG_EOF
```


## Bước 12. Tạo 11.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/11.sql' <<'S3_CONFIG_EOF'
SELECT ts AS time,concat(site,' / ',cluster,' / ',user_id) AS series,sum(rx+tx)*8/300 AS bps FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts,series ORDER BY ts
S3_CONFIG_EOF
```


## Bước 13. Tạo 13.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/13.sql' <<'S3_CONFIG_EOF'
SELECT ts AS time,sumIf(requests,intDiv(status,100)=2) AS http_2xx,sumIf(requests,intDiv(status,100)=3) AS http_3xx,sumIf(requests,intDiv(status,100)=4) AS http_4xx,sumIf(requests,intDiv(status,100)=5) AS http_5xx FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts
S3_CONFIG_EOF
```


## Bước 14. Tạo 14.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/14.sql' <<'S3_CONFIG_EOF'
SELECT status,sum(requests) AS hits FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY status ORDER BY hits DESC
S3_CONFIG_EOF
```


## Bước 15. Tạo 16.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/16.sql' <<'S3_CONFIG_EOF'
SELECT method,sum(requests) AS hits,sum(rx+tx) AS bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY method ORDER BY hits DESC
S3_CONFIG_EOF
```


## Bước 16. Tạo 17.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/17.sql' <<'S3_CONFIG_EOF'
SELECT op,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY op ORDER BY hits DESC
S3_CONFIG_EOF
```


## Bước 17. Tạo 19.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/19.sql' <<'S3_CONFIG_EOF'
SELECT ts AS time,sum(requests)/300 AS rps FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts
S3_CONFIG_EOF
```


## Bước 18. Tạo 20.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/20.sql' <<'S3_CONFIG_EOF'
SELECT toStartOfFiveMinutes(ts) AS time,quantile(0.5)(latency) AS p50,quantile(0.95)(latency) AS p95,quantile(0.99)(latency) AS p99,avg(toFloat64OrNull(up)) AS upstream_seconds FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY time ORDER BY time
S3_CONFIG_EOF
```


## Bước 19. Tạo 22.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/22.sql' <<'S3_CONFIG_EOF'
SELECT country,count() AS hits,sum(tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY country ORDER BY hits DESC
S3_CONFIG_EOF
```


## Bước 20. Tạo 23.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/23.sql' <<'S3_CONFIG_EOF'
SELECT country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY country,city ORDER BY hits DESC LIMIT 100
S3_CONFIG_EOF
```


## Bước 21. Tạo 25.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/25.sql' <<'S3_CONFIG_EOF'
SELECT ip,count() AS hits,sum(rx+tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ip ORDER BY bytes DESC LIMIT 50
S3_CONFIG_EOF
```


## Bước 22. Tạo 26.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/26.sql' <<'S3_CONFIG_EOF'
SELECT ip,count() AS errors FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND status>=400 GROUP BY ip ORDER BY errors DESC LIMIT 50
S3_CONFIG_EOF
```


## Bước 23. Tạo 28.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/28.sql' <<'S3_CONFIG_EOF'
SELECT site,gateway,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,gateway
S3_CONFIG_EOF
```


## Bước 24. Tạo 29.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/29.sql' <<'S3_CONFIG_EOF'
SELECT site,domain,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,domain
S3_CONFIG_EOF
```


## Bước 25. Tạo 31.promql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/31.promql' <<'S3_CONFIG_EOF'
up{job="s3-vts",site=~"${site:regex}",cluster=~"${cluster:regex}",gateway=~"${gateway:regex}"}
S3_CONFIG_EOF
```


## Bước 26. Tạo 32.promql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/32.promql' <<'S3_CONFIG_EOF'
nginx_vts_main_connections{job="s3-vts",site=~"${site:regex}",cluster=~"${cluster:regex}",gateway=~"${gateway:regex}",status=~"active|reading|writing|waiting"}
S3_CONFIG_EOF
```


## Bước 27. Tạo 33.promql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/33.promql' <<'S3_CONFIG_EOF'
sum by(gateway,code)(rate(nginx_vts_server_requests_total{job="s3-vts",site=~"${site:regex}",cluster=~"${cluster:regex}",gateway=~"${gateway:regex}",host="*"}[5m]))
S3_CONFIG_EOF
```


## Bước 28. Tạo 34.promql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/34.promql' <<'S3_CONFIG_EOF'
sum by(gateway,code)(rate(nginx_vts_upstream_requests_total{job="s3-vts",site=~"${site:regex}",cluster=~"${cluster:regex}",gateway=~"${gateway:regex}"}[5m]))
S3_CONFIG_EOF
```


## Bước 29. Tạo 36.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/36.sql' <<'S3_CONFIG_EOF'
WITH selected AS (
SELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})
), samples AS (
SELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,
 sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob
 FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)
 AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)
 GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)
), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected
SELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples
S3_CONFIG_EOF
```


## Bước 30. Tạo 37.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/37.sql' <<'S3_CONFIG_EOF'
SELECT gateway,countIf(user_id='unknown') AS unresolved,countIf(user_id='anonymous') AS guest,avg(dateDiff('second',ts,received)) AS delay_s FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY gateway
S3_CONFIG_EOF
```


## Bước 31. Tạo 39.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/39.sql' <<'S3_CONFIG_EOF'
SELECT ts,site,gateway,user_id,ip,method,status,cache,eid,rid FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND (${search:sqlstring}='' OR eid=${search:sqlstring} OR rid=${search:sqlstring} OR ip=${search:sqlstring} OR toString(status)=${search:sqlstring}) ORDER BY ts DESC LIMIT 500
S3_CONFIG_EOF
```


## Bước 32. Tạo 40.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/40.sql' <<'S3_CONFIG_EOF'
SELECT ts,gateway,status,rid,user_id FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND status>=400 ORDER BY ts DESC LIMIT 100
S3_CONFIG_EOF
```


## Bước 33. Tạo 42.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/42.sql' <<'S3_CONFIG_EOF'
SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))
S3_CONFIG_EOF
```


## Bước 34. Tạo 43.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/43.sql' <<'S3_CONFIG_EOF'
SELECT 100*hits/nullIf(total_cache,0) AS hit_pct,100*misses/nullIf(total_cache,0) AS miss_pct FROM (SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})))
S3_CONFIG_EOF
```


## Bước 35. Tạo 44.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/44.sql' <<'S3_CONFIG_EOF'
SELECT ts AS time,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts
S3_CONFIG_EOF
```


## Bước 36. Tạo 45.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/45.sql' <<'S3_CONFIG_EOF'
SELECT cache,sum(requests) AS hits,sum(tx) AS response_bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY cache
S3_CONFIG_EOF
```


## Bước 37. Tạo 46.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/46.sql' <<'S3_CONFIG_EOF'
SELECT gateway,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY gateway
S3_CONFIG_EOF
```


## Bước 38. Tạo 47.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/47.sql' <<'S3_CONFIG_EOF'
SELECT domain,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY domain
S3_CONFIG_EOF
```


## Bước 39. Tạo 48.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p 'queries'
cat > 'queries/48.sql' <<'S3_CONFIG_EOF'
SELECT toFloat64OrNull(lat) AS latitude,toFloat64OrNull(lon) AS longitude,country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND toFloat64OrNull(lat) IS NOT NULL AND toFloat64OrNull(lon) IS NOT NULL GROUP BY latitude,longitude,country,city ORDER BY hits DESC LIMIT 1000
S3_CONFIG_EOF
```


## Bước 40. Tạo s3-overview.json

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '09-grafana'
cat > 's3-overview.json' <<'S3_CONFIG_EOF'
{
  "uid": "s3-two-sites",
  "title": "S3 | Gateway Operations",
  "schemaVersion": 39,
  "version": 1,
  "timezone": "browser",
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "refresh": "1m",
  "templating": {
    "list": [
      {
        "name": "site",
        "type": "custom",
        "query": "hcm,hn",
        "multi": true,
        "includeAll": true,
        "current": {
          "text": "All",
          "value": "$__all"
        }
      },
      {
        "name": "cluster",
        "type": "custom",
        "query": "ceph-hcm,ceph-hn",
        "multi": true,
        "includeAll": true,
        "current": {
          "text": "All",
          "value": "$__all"
        }
      },
      {
        "name": "gateway",
        "type": "custom",
        "query": "gw-a,gw-b",
        "multi": true,
        "includeAll": true,
        "current": {
          "text": "All",
          "value": "$__all"
        }
      },
      {
        "name": "domain",
        "type": "custom",
        "query": "s3-hcm.example.com,s3-hn.example.com",
        "multi": true,
        "includeAll": true,
        "current": {
          "text": "All",
          "value": "$__all"
        }
      },
      {
        "name": "uid",
        "label": "S3 UID",
        "type": "query",
        "datasource": {
          "type": "grafana-clickhouse-datasource",
          "uid": "s3ch"
        },
        "query": "SELECT DISTINCT user_id FROM s3.history WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) ORDER BY user_id",
        "multi": true,
        "includeAll": true,
        "allValue": "'__all'",
        "current": {
          "text": "All",
          "value": "$__all"
        },
        "refresh": 1
      },
      {
        "name": "search",
        "label": "IP / ID / status",
        "type": "textbox",
        "query": "",
        "current": {
          "text": "",
          "value": ""
        }
      }
    ]
  },
  "panels": [
    {
      "type": "row",
      "title": "01 · Overview",
      "id": 1,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 0,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 2,
      "title": "Requests & errors",
      "type": "stat",
      "gridPos": {
        "x": 0,
        "y": 1,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT sum(requests) AS request_count,sumIf(requests,status>=400) AS errors,100*errors/nullIf(request_count,0) AS error_pct FROM (SELECT requests AS requests,status,ts,site,cluster,gateway,domain,user_id FROM s3.history) WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "id": 3,
      "title": "Traffic · IN / OUT / Total",
      "type": "stat",
      "gridPos": {
        "x": 12,
        "y": 1,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT sum(rx) AS inbound,sum(tx) AS outbound,sum(rx+tx) AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bytes"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "type": "row",
      "title": "02 · Traffic & Bandwidth · 5m",
      "id": 4,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 9,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 5,
      "title": "Bandwidth · observed",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 10,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts AS time, sum(rx)*8/300 AS inbound,sum(tx)*8/300 AS outbound,sum(rx+tx)*8/300 AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 6,
      "title": "Peak · complete samples",
      "type": "stat",
      "gridPos": {
        "x": 12,
        "y": 10,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT maxOrNull(ib) AS inbound,maxOrNull(ob) AS outbound,maxOrNull(ib+ob) AS total FROM samples",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "id": 7,
      "title": "P95 · see coverage beside value",
      "type": "stat",
      "gridPos": {
        "x": 0,
        "y": 18,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT quantileExactOrNull(0.95)(ib) AS inbound,quantileExactOrNull(0.95)(ob) AS outbound,quantileExactOrNull(0.95)(ib+ob) AS total FROM samples",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "id": 8,
      "title": "Data Coverage · P95 warning",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 18,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "03 · S3 UID",
      "id": 9,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 26,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 10,
      "title": "Top request users",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 27,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT site,cluster,user_id,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=400) AS errors FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,cluster,user_id ORDER BY outgoing DESC LIMIT 50",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 11,
      "title": "By user · throughput",
      "type": "timeseries",
      "gridPos": {
        "x": 12,
        "y": 27,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts AS time,concat(site,' / ',cluster,' / ',user_id) AS series,sum(rx+tx)*8/300 AS bps FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts,series ORDER BY ts",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "04 · HTTP Status",
      "id": 12,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 35,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 13,
      "title": "Response classes",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 36,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts AS time,sumIf(requests,intDiv(status,100)=2) AS http_2xx,sumIf(requests,intDiv(status,100)=3) AS http_3xx,sumIf(requests,intDiv(status,100)=4) AS http_4xx,sumIf(requests,intDiv(status,100)=5) AS http_5xx FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 14,
      "title": "Status codes",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 36,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT status,sum(requests) AS hits FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY status ORDER BY hits DESC",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "05 · S3 Operations",
      "id": 15,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 44,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 16,
      "title": "HTTP methods",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 45,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT method,sum(requests) AS hits,sum(rx+tx) AS bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY method ORDER BY hits DESC",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 17,
      "title": "RGW operations · 90d",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 45,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT op,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY op ORDER BY hits DESC",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "06 · Performance",
      "id": 18,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 53,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 19,
      "title": "Requests / s",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 54,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts AS time,sum(requests)/300 AS rps FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "reqps"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 20,
      "title": "Latency & upstream · 90d",
      "type": "timeseries",
      "gridPos": {
        "x": 12,
        "y": 54,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT toStartOfFiveMinutes(ts) AS time,quantile(0.5)(latency) AS p50,quantile(0.95)(latency) AS p95,quantile(0.99)(latency) AS p99,avg(toFloat64OrNull(up)) AS upstream_seconds FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY time ORDER BY time",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "s"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "07 · GeoIP2 · 90d",
      "id": 21,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 62,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 22,
      "title": "Countries",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 63,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT country,count() AS hits,sum(tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY country ORDER BY hits DESC",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 23,
      "title": "Cities",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 63,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY country,city ORDER BY hits DESC LIMIT 100",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 48,
      "title": "Phân bố truy cập · 90 ngày",
      "type": "geomap",
      "gridPos": {
        "x": 0,
        "y": 71,
        "w": 24,
        "h": 12
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT toFloat64OrNull(lat) AS latitude,toFloat64OrNull(lon) AS longitude,country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND toFloat64OrNull(lat) IS NOT NULL AND toFloat64OrNull(lon) IS NOT NULL GROUP BY latitude,longitude,country,city ORDER BY hits DESC LIMIT 1000",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {
        "view": {
          "id": "zero",
          "lat": 15,
          "lon": 105,
          "zoom": 2
        },
        "basemap": {
          "type": "default",
          "name": "Basemap",
          "config": {}
        },
        "layers": [
          {
            "name": "Requests",
            "type": "markers",
            "location": {
              "mode": "coords",
              "latitude": "latitude",
              "longitude": "longitude"
            },
            "config": {
              "style": {
                "color": {
                  "fixed": "green"
                },
                "size": {
                  "field": "hits",
                  "fixed": 6,
                  "min": 4,
                  "max": 24
                },
                "opacity": 0.7
              }
            },
            "tooltip": true
          }
        ]
      }
    },
    {
      "type": "row",
      "title": "08 · Client IP · 90d",
      "id": 24,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 83,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 25,
      "title": "Top IPs",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 84,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ip,count() AS hits,sum(rx+tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ip ORDER BY bytes DESC LIMIT 50",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 26,
      "title": "Errors by IP",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 84,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ip,count() AS errors FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND status>=400 GROUP BY ip ORDER BY errors DESC LIMIT 50",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "09 · Gateway",
      "id": 27,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 92,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 28,
      "title": "gateway · summary",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 93,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT site,gateway,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,gateway",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 29,
      "title": "domain · summary",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 93,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT site,domain,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY site,domain",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "10 · Nginx VTS · 90d · gateway scope only",
      "id": 30,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 101,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 31,
      "title": "Targets",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 102,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "prometheus",
        "uid": "s3prom"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "s3prom"
          },
          "expr": "up{job=\"s3-vts\",site=~\"${site:regex}\",cluster=~\"${cluster:regex}\",gateway=~\"${gateway:regex}\"}",
          "legendFormat": "{{gateway}} · {{status}}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 32,
      "title": "Connections",
      "type": "timeseries",
      "gridPos": {
        "x": 12,
        "y": 102,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "prometheus",
        "uid": "s3prom"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "s3prom"
          },
          "expr": "nginx_vts_main_connections{job=\"s3-vts\",site=~\"${site:regex}\",cluster=~\"${cluster:regex}\",gateway=~\"${gateway:regex}\",status=~\"active|reading|writing|waiting\"}",
          "legendFormat": "{{gateway}} · {{status}}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 33,
      "title": "VTS responses",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 110,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "prometheus",
        "uid": "s3prom"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "s3prom"
          },
          "expr": "sum by(gateway,code)(rate(nginx_vts_server_requests_total{job=\"s3-vts\",site=~\"${site:regex}\",cluster=~\"${cluster:regex}\",gateway=~\"${gateway:regex}\",host=\"*\"}[5m]))",
          "legendFormat": "{{gateway}} · {{code}}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 34,
      "title": "Upstream requests",
      "type": "timeseries",
      "gridPos": {
        "x": 12,
        "y": 110,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "prometheus",
        "uid": "s3prom"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "s3prom"
          },
          "expr": "sum by(gateway,code)(rate(nginx_vts_upstream_requests_total{job=\"s3-vts\",site=~\"${site:regex}\",cluster=~\"${cluster:regex}\",gateway=~\"${gateway:regex}\"}[5m]))",
          "legendFormat": "{{gateway}} · {{code}}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "11 · Data Quality",
      "id": 35,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 118,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 36,
      "title": "Data Coverage · full 5m intervals",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 119,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring})\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN (${uid:sqlstring}) OR d.2 IN (${uid:sqlstring})),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 37,
      "title": "Identity & arrival delay · 90d",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 119,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT gateway,countIf(user_id='unknown') AS unresolved,countIf(user_id='anonymous') AS guest,avg(dateDiff('second',ts,received)) AS delay_s FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY gateway",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "12 · Log Explorer · 90d",
      "id": 38,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 127,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 39,
      "title": "Requests · recent 500",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 128,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts,site,gateway,user_id,ip,method,status,cache,eid,rid FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND (${search:sqlstring}='' OR eid=${search:sqlstring} OR rid=${search:sqlstring} OR ip=${search:sqlstring} OR toString(status)=${search:sqlstring}) ORDER BY ts DESC LIMIT 500",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 40,
      "title": "Latest errors",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 128,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts,gateway,status,rid,user_id FROM s3.report WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) AND status>=400 ORDER BY ts DESC LIMIT 100",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "type": "row",
      "title": "13 · Cache Analytics",
      "id": 41,
      "collapsed": false,
      "panels": [],
      "gridPos": {
        "x": 0,
        "y": 136,
        "w": 24,
        "h": 1
      }
    },
    {
      "id": 42,
      "title": "Total Cache · HIT / MISS / BYPASS",
      "type": "stat",
      "gridPos": {
        "x": 0,
        "y": 137,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring}))",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "id": 43,
      "title": "Ratios · denominator Total Cache",
      "type": "stat",
      "gridPos": {
        "x": 12,
        "y": 137,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT 100*hits/nullIf(total_cache,0) AS hit_pct,100*misses/nullIf(total_cache,0) AS miss_pct FROM (SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})))",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "percent"
        },
        "overrides": []
      },
      "options": {
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "values": false
        },
        "textMode": "value_and_name"
      }
    },
    {
      "id": 44,
      "title": "HIT / MISS timeline",
      "type": "timeseries",
      "gridPos": {
        "x": 0,
        "y": 145,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT ts AS time,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY ts ORDER BY ts",
          "queryType": "sql",
          "editorType": "sql",
          "format": 0
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 45,
      "title": "Traffic by status",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 145,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT cache,sum(requests) AS hits,sum(tx) AS response_bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY cache",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 46,
      "title": "Cache by gateway",
      "type": "table",
      "gridPos": {
        "x": 0,
        "y": 153,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT gateway,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY gateway",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    },
    {
      "id": 47,
      "title": "Cache by domain",
      "type": "table",
      "gridPos": {
        "x": 12,
        "y": 153,
        "w": 12,
        "h": 8
      },
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "grafana-clickhouse-datasource",
            "uid": "s3ch"
          },
          "rawSql": "SELECT domain,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN (${site:sqlstring}) AND cluster IN (${cluster:sqlstring}) AND gateway IN (${gateway:sqlstring}) AND domain IN (${domain:sqlstring}) AND ('__all' IN (${uid:sqlstring}) OR user_id IN (${uid:sqlstring})) GROUP BY domain",
          "queryType": "sql",
          "editorType": "sql",
          "format": 1
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "short"
        },
        "overrides": []
      },
      "options": {}
    }
  ]
}
S3_CONFIG_EOF
```


Cài Prometheus từ Ubuntu và Grafana OSS từ [kho Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/). Kiểm tra khóa ký với nguồn tin cậy. Bảo vệ cổng 3000 bằng mạng quản trị, đổi mật khẩu admin và tắt anonymous. Mẫu Prometheus thay file trên máy mới, nếu đã có job khác thì ghép danh sách.


## Bước 41. Cài các gói cần thiết

```bash
apt update && apt install -y prometheus gpg curl
install -d -m 0755 /etc/apt/keyrings
curl -fsSLo /tmp/grafana.asc https://apt.grafana.com/gpg.key
gpg --show-keys --fingerprint /tmp/grafana.asc
gpg --dearmor -o /etc/apt/keyrings/grafana.gpg /tmp/grafana.asc
echo 'deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main' > /etc/apt/sources.list.d/grafana.list
apt update && apt install -y grafana
```



## Bước 42. Kiểm tra cấu hình Prometheus

```bash
promtool check config prometheus/prometheus.yml
install -m 0644 prometheus/*.yml /etc/prometheus/
# Trên VM mới, giữ lại tham số cũ cần thiết khi sửa ARGS
echo 'ARGS="--storage.tsdb.retention.time=90d --web.listen-address=127.0.0.1:9090"' > /etc/default/prometheus
```



## Bước 43. Bật dịch vụ

```bash
systemctl enable --now prometheus
systemctl restart prometheus
curl -fsS http://127.0.0.1:9090/api/v1/targets
grafana cli plugins install grafana-clickhouse-datasource
install -m 0640 -g grafana datasources/s3.yaml /etc/grafana/provisioning/datasources/
install -d /etc/systemd/system/grafana-server.service.d
printf '[Service]\nEnvironmentFile=/etc/grafana/s3.env\n' > /etc/systemd/system/grafana-server.service.d/s3.conf
## Tạo file /etc/grafana/s3.env mode 0600 chứa S3_READ_PASSWORD tương ứng
```



## Bước 44. Nạp lại cấu hình dịch vụ

```bash
systemctl daemon-reload
```



## Bước 45. Bật dịch vụ

```bash
systemctl enable --now grafana-server
systemctl restart grafana-server
```
Đổi host datasource sang VIP ở HA. Kiểm tra hai datasource và retention thực bằng /api/v1/status/flags. Vào Dashboards → New → Import, tải [s3-overview.json](09-giam-sat-grafana-va-prometheus.md). Giữ UID s3ch, s3prom. Chọn 6 giờ gần nhất sau khi đã có snapshot. Đổi biến và danh sách site trong SQL values đồng thời nếu dùng tên riêng. Mỗi gateway mẫu có một domain chuẩn. Khi site và gateway chọn không khớp, kết quả trống. VTS dùng site/cluster/gateway, không thể lọc theo UID. Dữ liệu VTS gián đoạn nếu VM này dừng. Rule chỉ tạo trạng thái cảnh báo trong Prometheus, cần Alertmanager riêng nếu muốn gửi thông báo.
Kiểm tra query theo số ID panel trong queries/. Đối chiếu với [quy ước](09-giam-sat-grafana-va-prometheus.md). Grafana chỉ dành cho đội vận hành tin cậy, biến lọc không phải phân quyền. Khi lui khôi phục dashboard đã export, cấu hình provisioning, ARGS và rules cũ rồi restart.


