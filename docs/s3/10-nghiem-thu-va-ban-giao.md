# Nghiệm thu và bàn giao

!!! info "Phạm vi tài liệu"
    Nhập ngày 2026-12-18 từ ghi chú cá nhân. Phiên bản và lệnh theo nội dung nguồn; chưa kiểm chứng lại trên hệ thống thực tế. Địa chỉ và thông tin xác thực đã thay bằng giá trị mẫu. Kiểm tra tài liệu chính thức trước khi áp dụng.


**Thực hiện trên Máy thử nghiệm riêng.** Đọc theo thứ tự các bước. Các lệnh cài đặt hệ thống chạy trong Bash với quyền root. Điền thông tin thực tế thay cho giá trị mẫu trước khi chạy.

Mục lục (tài nguyên ngoài tập nhập)

Dùng shell Bash với quyền root cho các lệnh cài đặt hệ thống. Thay IP, domain, tên site, mật khẩu mẫu trước khi chạy. Chạy các lệnh dưới đây trên máy đích của thành phần này. Thư mục làm việc phải giữ cùng cấu trúc để các đường dẫn tương đối hoạt động.



## Bước 1. Chuẩn bị thư mục làm việc

```bash
mkdir -p /opt/S3-Gateway/10-operations
cd /opt/S3-Gateway/10-operations
```

Sao chép các khối tạo file trong phần nội dung đầy đủ bên dưới trước khi chạy lệnh sử dụng chúng.

# Ma trận
1. Site A và B tạo cùng tên UID nhưng khác credential. Ghi object A, kiểm tra không tự xuất hiện ở B. Đối chiếu host, FSID, TLS và đường dẫn.
2. Chạy smoke trên HTTP và HTTPS upstream, Public và Advanced. Dùng [ca cache](05-bat-https-va-cache.md). Thử thêm aws s3 cp file trên multipart_threshold và đối chiếu checksum. Dùng presign ngắn hạn, tuyệt đối không bật trace khi có bí mật.
3. Test thời điểm 0, 59, 61 giây, 23 giờ, 25 giờ và ngày thứ 89. Mỗi lần kiểm tra cả count và sum theo site. Gửi trùng cùng ID. Không có thông tin nhận dạng thì unknown.
4. Tại lab cô lập dừng đường truyền một gateway, chờ quá hai khoảng. Kiểm tra cảnh báo, coverage và buffer. Mở lại và so sánh tập eid. Với HA dừng từng node một sau khi đã đồng bộ, kiểm tra ghi qua LB, phục hồi và đợi queue_size=0 trước ca tiếp theo.
5. Grafana kiểm tra 13 hàng, P95 khi 0/288, 282/288, 288/288 và khi không có traffic. Tìm IP, ID, lỗi. Không hiển thị bucket hay chữ ký. Ghi bằng chứng đã làm sạch.


## Bước 2. Tạo ceph-sandbox.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'ceph-sandbox.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
# Only in ephemeral, disconnected Ceph container. Never run on a Ceph host.
set -euo pipefail
[[ -f /.dockerenv && ! -e /sys/class/net/eth0 && "$HOSTNAME" == s3-scratch && ! -e /etc/ceph/ceph.conf ]] || exit 3
mkdir -p /etc/ceph /var/run/ceph /var/log/ceph /var/lib/ceph/{mon/ceph-a,mgr/ceph-a,osd/ceph-0}
fsid=$(cat /proc/sys/kernel/random/uuid)
cat > /etc/ceph/ceph.conf <<EOF
[global]
fsid = $fsid
mon initial members = a
mon host = 127.0.0.1
public network = 127.0.0.0/8
cluster network = 127.0.0.0/8
auth cluster required = none
auth service required = none
auth client required = none
mon allow pool size one = true
osd pool default size = 1
osd pool default min size = 1
osd pool default pg num = 4
osd pool default pgp num = 4
osd pool default pg autoscale mode = off
osd crush chooseleaf type = 0
osd memory target = 1073741824
bluestore block size = 6442450944
bluestore block create = true
bluestore block preallocate file = false
mon allow pool delete = false
mon clock drift allowed = 5
mon warn on insecure global id reclaim = false
mon data avail warn = 1
mgr initial modules =
EOF
cat /kit/03-rgw/ceph.conf.example | sed 's/192.0.2.11/127.0.0.1/g' >>/etc/ceph/ceph.conf
monmaptool --create --fsid "$fsid" --add a 127.0.0.1:6789 /tmp/monmap
ceph-mon --mkfs -i a --monmap /tmp/monmap
ceph-mon -i a
sleep 3
ceph -s
ceph-mgr -i a
uuid=$(cat /proc/sys/kernel/random/uuid)
ceph osd create "$uuid" 0
ceph-osd -i 0 --mkfs --osd-uuid "$uuid"
ceph osd crush add osd.0 1.0 root=default host=s3-scratch
ceph-osd -i 0
for i in {1..30};do
 if ceph osd stat | grep -q '1 up';then break;fi
 sleep 1
done
ceph -s
radosgw-admin user create --uid=lab-reader --display-name=Reader --access-key=DEMOACCESS --secret-key=DEMOSECRET >/dev/null
radosgw -n client.rgw.gw-a --rgw-thread-pool-size=32
for i in {1..18}; do
 if curl -sS http://127.0.0.1:7480/ >/dev/null 2>&1;then break;fi
 sleep 1
done
python3 /kit/10-operations/rgw-client.py
sleep 2
python3 - <<'PY'
import json
rows=[json.loads(x) for x in open('/var/log/ceph/ops.json') if x.strip()]
rid=open('/tmp/expected').read()
valid=False
for r in rows:
 print({k:r.get(k) for k in ['user','bucket','trans_id','http_status','operation']})
 if r.get('trans_id')==rid and r.get('user')=='lab-reader':valid=True
assert valid
PY
echo 'PASS real RGW'
if [[ ${THROUGH_PROXY:-0} == 1 ]];then
 touch /tmp/ready
 for t in {1..90};do [[ -e /tmp/chain.pem ]] && break;sleep 1;done
 python3 /kit/10-operations/signed-proxy.py
fi
S3_CONFIG_EOF
```


## Bước 3. Tạo check-package.py

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'check-package.py' <<'S3_CONFIG_EOF'
"""Run with Python 3.10+, pyyaml and luaparser."""
from pathlib import Path
import re, json, ast, xml.etree.ElementTree as ET
from luaparser import ast as lua
import yaml
root=Path(__file__).resolve().parents[1]
files=[p for p in root.rglob('*') if p.is_file()]
for p in files:
    if p.suffix not in {'.json','.md','.xml','.yaml','.yml','.py','.lua','.sh'}:continue
    s=p.read_text('utf-8')
    if p.suffix=='.md':
        for name in re.findall(r'\]\(([^)]+)\)',s):
            if not name.startswith(('https://','http://','#')):
                assert (p.parent/name.split('#')[0]).is_file(),(p,name)
    if p.suffix in {'.yaml','.yml'}:yaml.safe_load(s)
    if p.suffix=='.json':json.loads(s)
    if p.suffix=='.xml':ET.fromstring(s)
    if p.suffix=='.py':ast.parse(s)
    if p.suffix=='.lua':lua.parse(s)
    if p.suffix=='.sh':assert b'\r' not in p.read_bytes()
panels=json.loads((root/'09-grafana/s3-overview.json').read_text('utf-8'))['panels']
assert len(set(p['id'] for p in panels))==len(panels)
assert sum(p['type']=='row' for p in panels)==13
for p in panels:
    if p['type']=='row':continue
    q=p['targets'][0]
    ext='.promql' if 'expr' in q else '.sql'
    script=root/'09-grafana/queries'/(str(p['id']).zfill(2)+ext)
    assert script.read_text('utf-8').strip()==q.get('expr',q.get('rawSql')).strip(),p['id']
print('PASS',len(files),'files, 13 rows,',len(panels)-13,'panels')
S3_CONFIG_EOF
```


## Bước 4. Tạo fixture.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'fixture.sql' <<'S3_CONFIG_EOF'
INSERT INTO s3.edge(site,cluster,gateway,ts,received,eid,rid,domain,status,cache,rx,tx,method)
SELECT 'hcm','ceph-hcm','gw-a',toStartOfFiveMinutes(now())-600,now()-120,toString(number),concat('tx',toString(number)),'s3-hcm.example.com',200,['HIT','MISS','BYPASS'][number+1],10,100,'GET' FROM numbers(3);
INSERT INTO s3.ops(site,cluster,gateway,ts,rid,uid,bucket,operation)
SELECT 'hcm','ceph-hcm','gw-a',toStartOfFiveMinutes(now())-600,'tx0','user01','demo','GET';
INSERT INTO s3.audit(site,cluster,gateway,ts,expected,verified)
SELECT 'hcm','ceph-hcm','gw-a',toStartOfFiveMinutes(now())-600,3,1;
INSERT INTO s3.inventory SELECT 'hcm','ceph-hcm','demo','owner',now()-3600,now()+3600;
S3_CONFIG_EOF
```


## Bước 5. Tạo grafana-queries.json

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'grafana-queries.json' <<'S3_CONFIG_EOF'
{
  "from": "now-6h",
  "to": "now",
  "queries": [
    {
      "refId": "P2",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT sum(requests) AS request_count,sumIf(requests,status>=400) AS errors,100*errors/nullIf(request_count,0) AS error_pct FROM (SELECT requests AS requests,status,ts,site,cluster,gateway,domain,user_id FROM s3.history) WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all'))",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P3",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT sum(rx) AS inbound,sum(tx) AS outbound,sum(rx+tx) AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all'))",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P5",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts AS time, sum(rx)*8/300 AS inbound,sum(tx)*8/300 AS outbound,sum(rx+tx)*8/300 AS total FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ts ORDER BY ts",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P6",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com')\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT maxOrNull(ib) AS inbound,maxOrNull(ob) AS outbound,maxOrNull(ib+ob) AS total FROM samples",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P7",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com')\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT quantileExactOrNull(0.95)(ib) AS inbound,quantileExactOrNull(0.95)(ob) AS outbound,quantileExactOrNull(0.95)(ib+ob) AS total FROM samples",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P8",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com')\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P10",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT site,cluster,user_id,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=400) AS errors FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY site,cluster,user_id ORDER BY outgoing DESC LIMIT 50",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P11",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts AS time,concat(site,' / ',cluster,' / ',user_id) AS series,sum(rx+tx)*8/300 AS bps FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ts,series ORDER BY ts",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P13",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts AS time,sumIf(requests,intDiv(status,100)=2) AS http_2xx,sumIf(requests,intDiv(status,100)=3) AS http_3xx,sumIf(requests,intDiv(status,100)=4) AS http_4xx,sumIf(requests,intDiv(status,100)=5) AS http_5xx FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ts ORDER BY ts",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P14",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT status,sum(requests) AS hits FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY status ORDER BY hits DESC",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P16",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT method,sum(requests) AS hits,sum(rx+tx) AS bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY method ORDER BY hits DESC",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P17",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT op,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY op ORDER BY hits DESC",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P19",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts AS time,sum(requests)/300 AS rps FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ts ORDER BY ts",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P20",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT toStartOfFiveMinutes(ts) AS time,quantile(0.5)(latency) AS p50,quantile(0.95)(latency) AS p95,quantile(0.99)(latency) AS p99,avg(toFloat64OrNull(up)) AS upstream_seconds FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY time ORDER BY time",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P22",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT country,count() AS hits,sum(tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY country ORDER BY hits DESC",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P23",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY country,city ORDER BY hits DESC LIMIT 100",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P25",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ip,count() AS hits,sum(rx+tx) AS bytes FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ip ORDER BY bytes DESC LIMIT 50",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P26",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ip,count() AS errors FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) AND status>=400 GROUP BY ip ORDER BY errors DESC LIMIT 50",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P28",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT site,gateway,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY site,gateway",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P29",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT site,domain,sum(requests) AS hits,sum(rx) AS incoming,sum(tx) AS outgoing,sumIf(requests,status>=500) AS failed FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY site,domain",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P36",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "WITH selected AS (\nSELECT site,cluster,gateway,domain FROM values('site String,cluster String,gateway String,domain String',('hcm','ceph-hcm','gw-a','s3-hcm.example.com'),('hn','ceph-hn','gw-b','s3-hn.example.com')) WHERE site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com')\n), samples AS (\nSELECT ts, sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.7,0),data))*8/300 AS ib,\n sum(arraySum(d -> if(('__all' IN ('__all') OR d.2 IN ('__all')),d.8,0),data))*8/300 AS ob\n FROM s3.snap FINAL WHERE (site,cluster,gateway) IN (SELECT site,cluster,gateway FROM selected)\n AND ts>=toDateTime($__fromTime) AND ts+INTERVAL 300 SECOND<=toDateTime($__toTime)\n GROUP BY ts HAVING min(valid)=1 AND count()=(SELECT count() FROM selected)\n), greatest(0,intDiv(toInt64(toUnixTimestamp($__toTime)),300)-intDiv(toInt64(toUnixTimestamp($__fromTime))+299,300)) AS expected\nSELECT count() AS observed,expected AS slots,round(100*count()/nullIf(expected,0),2) AS coverage_pct,multiIf(count()=0,'NO DATA',count()<expected,'WARNING: P95 provisional','COMPLETE') AS state FROM samples",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P37",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT gateway,countIf(user_id='unknown') AS unresolved,countIf(user_id='anonymous') AS guest,avg(dateDiff('second',ts,received)) AS delay_s FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY gateway",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P39",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts,site,gateway,user_id,ip,method,status,cache,eid,rid FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) AND (''='' OR eid='' OR rid='' OR ip='' OR toString(status)='') ORDER BY ts DESC LIMIT 500",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P40",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts,gateway,status,rid,user_id FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) AND status>=400 ORDER BY ts DESC LIMIT 100",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P42",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all'))",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P43",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT 100*hits/nullIf(total_cache,0) AS hit_pct,100*misses/nullIf(total_cache,0) AS miss_pct FROM (SELECT sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')))",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P44",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT ts AS time,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY ts ORDER BY ts",
      "queryType": "sql",
      "editorType": "sql",
      "format": 0,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P45",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT cache,sum(requests) AS hits,sum(tx) AS response_bytes FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY cache",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P46",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT gateway,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY gateway",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P47",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT domain,sumIf(requests,cache IN ('HIT','MISS','EXPIRED','STALE','UPDATING','REVALIDATED')) AS total_cache,sumIf(requests,cache='HIT') AS hits,sumIf(requests,cache='MISS') AS misses,sumIf(requests,cache='BYPASS') AS bypass FROM s3.history WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) GROUP BY domain",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    },
    {
      "refId": "P48",
      "datasource": {
        "type": "grafana-clickhouse-datasource",
        "uid": "s3ch"
      },
      "rawSql": "SELECT toFloat64OrNull(lat) AS latitude,toFloat64OrNull(lon) AS longitude,country,city,count() AS hits FROM s3.report WHERE $__timeFilter(ts) AND site IN ('hcm') AND cluster IN ('ceph-hcm') AND gateway IN ('gw-a') AND domain IN ('s3-hcm.example.com') AND ('__all' IN ('__all') OR user_id IN ('__all')) AND toFloat64OrNull(lat) IS NOT NULL AND toFloat64OrNull(lon) IS NOT NULL GROUP BY latitude,longitude,country,city ORDER BY hits DESC LIMIT 1000",
      "queryType": "sql",
      "editorType": "sql",
      "format": 1,
      "intervalMs": 300000,
      "maxDataPoints": 1000
    }
  ]
}
S3_CONFIG_EOF
```


# Tái hiện thử nghiệm cục bộ
Chạy từ thư mục S3-Gateway trên Linux x86_64. Không mount thư mục chứa key hoặc dữ liệu thật. Tất cả địa chỉ lab đều là loopback hoặc mạng Docker nội bộ. Chỉ chạy với Docker daemon của máy thử. Các script có thể tải image nếu chưa có sẵn. Kiểm tra checksum phần mềm, giới hạn dung lượng và sao lưu trước khi thử trên máy có dịch vụ khác.
## Bước 6. Công cụ
- ClickHouse 25.8.3.66 dạng binary đa lệnh, Vector 0.49.0, Prometheus/promtool 3.5.0. Đặt các biến CH, VECTOR, PROM thành đường dẫn tuyệt đối trước khi chạy.
- Docker images ubuntu:24.04, quay.io/ceph/ceph:v20.2.0, clickhouse/clickhouse-server:25.8 và grafana/grafana:11.6.0. Các phiên bản dùng cho tái hiện thử nghiệm, không phải khuyến nghị bảo mật.
- PLUGIN_DIR chứa thư mục grafana-clickhouse-datasource giải nén plugin 4.8.2 Linux amd64. Cấp quyền thực thi gpx_clickhouse_linux_amd64. Nếu bỏ biến này, test-ha chỉ kiểm tra DB.
- SDK_DIR chứa module Boto3 và các phụ thuộc cho Python 3.9. Dùng đường dẫn tuyệt đối, chỉ cấp quyền đọc. Không dùng profile AWS thật.



## Bước 7. Thực hiện lệnh và kiểm tra kết quả

```bash
python3 -m venv /tmp/s3-verify
. /tmp/s3-verify/bin/activate
pip install pyyaml luaparser playwright
pip install --target /tmp/s3-lab-sdk boto3==1.34.162 urllib3==1.26.20
export SDK_DIR=/tmp/s3-lab-sdk
python 10-operations/check-package.py
# Đặt BROWSER trỏ tới trình duyệt Chromium có sẵn, hoặc cài trình duyệt của Playwright
playwright install chromium
python 10-operations/test-web.py
export CH VECTOR PROM PLUGIN_DIR
bash 10-operations/test-db.sh
bash 10-operations/test-clock.sh
bash 10-operations/test-panels.sh
bash 10-operations/test-ingest.sh
bash 10-operations/test-ha.sh
docker build -f 10-operations/Proxy.Dockerfile -t s3-gw-build:check012 .
docker run --rm --network none -v "$PWD:/kit:ro" s3-gw-build:check012 bash /kit/10-operations/test-proxy.sh
docker run --rm --network none -v "$PROM:/bin/prometheus-local:ro" -v "$PWD:/kit:ro" s3-gw-build:check012 bash /kit/10-operations/test-prometheus.sh
bash 10-operations/test-real-stack.sh
```
Bài cuối đòi hỏi image Ceph, CPU và RAM cho một MON, MGR, một OSD dạng file và RGW. Không truyền thiết bị thật, không dùng privileged. Ceph trong container chỉ có loopback và không dùng CephX. Các thiết lập này bị giới hạn trong lab, tuyệt đối không lấy ceph-sandbox.sh làm mẫu cho host thật. Chứng chỉ tự ký chỉ dùng tại lab. Tài khoản DEMOACCESS tồn tại trong container tạm. Dữ liệu ghi vào bucket mới trong cluster tạm. Container được hủy khi kết thúc. File chứng cứ nằm trong thư mục tạm do từng script in ra. Không phát hành ops log thô vì có thể chứa thông tin ký request.
Grafana test nhập JSON, kiểm tra datasource và gọi API cho 31 câu SQL với biến đã điền sẵn trong grafana-queries.json. Test Prometheus thay hai target bằng cùng một endpoint cục bộ, nhãn khác nhau, rút ngắn chu kỳ còn một giây. Không đại diện cho độ trễ mạng hai site.


## Bước 8. Tạo mock-rgw.py

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'mock-rgw.py' <<'S3_CONFIG_EOF'
"""Test double only, never a substitute for S3 authorization."""
from http.server import BaseHTTPRequestHandler,HTTPServer
class Origin(BaseHTTPRequestHandler):
    def do_GET(self):
        state=open('/tmp/object').read().strip()
        code={'denied':403,'gone':404,'broken':503}.get(state,200)
        body=state.encode()*4096 if code==200 else b'error'
        self.send_response(code)
        self.send_header('Content-Length',str(len(body)))
        self.send_header('Content-Type','text/x-version-'+state)
        self.send_header('ETag','"id-'+state+'"')
        self.send_header('x-amz-request-id','tx-'+state)
        if state!='null':self.send_header('x-amz-version-id',state)
        self.end_headers()
        self.wfile.write(body)
HTTPServer(('127.0.0.1',7480),Origin).serve_forever()
S3_CONFIG_EOF
```


## Bước 9. Tạo Proxy.Dockerfile

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'Proxy.Dockerfile' <<'S3_CONFIG_EOF'
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive OR_SHA256=74f076f7e364b2a99a6c5f9bb531c27610c78985abe956b442b192a2295f7548
COPY 04-openresty/build.sh 04-openresty/versions.env /src/
WORKDIR /src
RUN bash build.sh && apt-get install -y python3 openssl
RUN curl -fsSLo /src/test.mmdb https://raw.githubusercontent.com/maxmind/MaxMind-DB/main/test-data/GeoIP2-City-Test.mmdb
S3_CONFIG_EOF
```


# Chạy lại an toàn
Giữ bản log nguồn và checkpoint Vector. Ghi khoảng UTC gián đoạn, dừng thay đổi cấu hình. Kiểm tra đĩa, quorum rồi khôi phục luồng gửi. Đợi backlog giảm. So sánh eid trong log với edge FINAL, nạp lại bản sao file còn thiếu qua nguồn Vector riêng giữ nguyên ID. Không xóa checkpoint để ép đọc lại. Backup trước khi chạy reconcile.sh cho đúng khoảng còn log. So sánh count, byte, UID và coverage. Ghi nhận phần mất vĩnh viễn. Dữ liệu VTS đã bỏ lỡ không phục hồi từ log. Xem rollback DB (tài nguyên ngoài tập nhập).


# Biên bản
| UTC | Site | Cấu hình | Ca | Dự kiến | Thực tế | Trạng thái | Bằng chứng đã lọc |
|---|---|---|---|---|---|---|---|
| | | | | | | Chưa chạy | |


## Bước 10. Tạo rgw-client.py

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'rgw-client.py' <<'S3_CONFIG_EOF'
"""AWS SDK for disposable, loopback-only Ceph lab."""
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError
from urllib.request import urlopen
from urllib.error import HTTPError
s3=boto3.client('s3',endpoint_url='http://127.0.0.1:7480',region_name='us-east-1',
                config=Config(signature_version='s3v4',s3={'addressing_style':'path'}),
                aws_access_key_id='DEMOACCESS',aws_secret_access_key='REPLACE_ME')
bucket='demo-bucket'
k=dict(Bucket=bucket,Key='hello')
s3.create_bucket(Bucket=bucket)
s3.put_object(**k,Body=b'sample-data')
result=s3.get_object(**k)
assert result['Body'].read()==b'sample-data'
with open('/tmp/expected','w') as out:out.write(result['ResponseMetadata']['RequestId'])
try:
    urlopen('http://127.0.0.1:7480/demo-bucket/hello')
    raise AssertionError('private object visible')
except HTTPError as exc:assert exc.code==403
print('PASS signed upload, download and anonymous denial')
S3_CONFIG_EOF
```


## Bước 11. Tạo signed-proxy.py

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'signed-proxy.py' <<'S3_CONFIG_EOF'
"""Signed requests to the companion proxy in the same disposable network namespace."""
from urllib.request import urlopen
from urllib.error import HTTPError
import ssl,boto3,os,json,time
from botocore.config import Config
from botocore.exceptions import ClientError
def client(style):
    return boto3.client('s3',endpoint_url='https://s3-hcm.example.com',verify='/tmp/chain.pem',region_name='us-east-1',
        config=Config(signature_version='s3v4',s3={'addressing_style':style}),
        aws_access_key_id='DEMOACCESS',aws_secret_access_key='REPLACE_ME')
c=client('path')
v=client('virtual')
bucket='demo-bucket'
c.put_bucket_versioning(Bucket=bucket,VersioningConfiguration={'Status':'Enabled'})
k=dict(Bucket=bucket,Key='sample.txt')
obj=c.put_object(**k,Body=b'RGW proxy test',ContentType='text/plain')
assert obj.get('VersionId') not in ('null','',None)
ids=[]
for s in [c,c,v,v]:
    r=s.get_object(**k)
    assert r['Body'].read()==b'RGW proxy test'
    ids.append(r['ResponseMetadata']['RequestId'])
context=ssl.create_default_context(cafile='/tmp/chain.pem')
url=c.generate_presigned_url('get_object',Params=k,ExpiresIn=60)
assert urlopen(url,context=context).read()==b'RGW proxy test'
try:
    urlopen('https://s3-hcm.example.com/demo-bucket/sample.txt',context=context)
    raise AssertionError('permission')
except HTTPError as exc:assert exc.code==403
c.put_object(**k,Body=b'RGW proxy test',ContentType='application/octet-stream')
r=c.get_object(**k)
assert r['ContentType']=='application/octet-stream'
assert r['Body'].read()==b'RGW proxy test'
c.put_object(**k,Body=b'v2')
assert c.get_object(**k)['Body'].read()==b'v2'
c.delete_object(**k)
try:
    c.get_object(**k)
    raise AssertionError('stale')
except ClientError as exc:assert exc.response['ResponseMetadata']['HTTPStatusCode']==404
time.sleep(2)
matched={json.loads(x)['trans_id'] for x in open('/var/log/ceph/ops.json') if x.strip()}
assert set(ids)<=matched
print('PASS path, virtual, presigned, private, metadata, overwrite, delete, ID match')
S3_CONFIG_EOF
```


## Bước 12. Tạo smoke-test.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'smoke-test.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
: "${ENDPOINT:?https URL}" "${BUCKET:?dedicated test bucket}" "${AWS_PROFILE:?profile}"
[[ $ENDPOINT == https://* ]] || exit 2
d=$(mktemp -d)
key="test-$(date +%s)-$RANDOM"
s3() { aws --endpoint-url "$ENDPOINT" s3api "$@" --bucket "$BUCKET" --key "$key"; }
head -c 4096 /dev/urandom > "$d/input"
s3 put-object --body "$d/input"
for n in 1 2; do s3 get-object "$d/f$n"; cmp "$d/input" "$d/f$n"; done
s3 head-object
s3 get-object --range bytes=0-9 "$d/range"
test "$(wc -c < "$d/range")" = 10
printf updated > "$d/new"
s3 put-object --body "$d/new"
s3 get-object "$d/updated"
cmp "$d/new" "$d/updated"
s3 delete-object
if s3 get-object "$d/deleted" 2>"$d/error"; then exit 1; fi
grep -Eq 'NoSuchKey|404|AccessDenied|403' "$d/error"
echo "PASS $key"
S3_CONFIG_EOF
```


## Bước 13. Tạo test-clock.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-clock.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
d=$(mktemp -d)
now=$(date +%s)
{
 cat 06-clickhouse/standalone/schema.sql 10-operations/test-clock.sql
 cat 08-reconciliation/match.sql 08-reconciliation/match.sql
 echo "SELECT throwIf(count()!=5 OR countIf(user_id='user2')!=1 OR countIf(user_id='unknown')!=2 OR sum(tx)!=100) FROM s3.events WHERE site='lab';"
} | "${CH:-clickhouse}" local --path "$d/db" --multiquery --param_lo=$((now-200000)) --param_hi=$now --param_manual=1
echo 'PASS late UID and coverage'
S3_CONFIG_EOF
```


## Bước 14. Tạo test-clock.sql

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-clock.sql' <<'S3_CONFIG_EOF'
-- Separate synthetic site. Fixed events on the ingestion time axis.
INSERT INTO s3.edge (site,cluster,gateway,ts,received,eid,rid,status,rx,tx)
SELECT 'lab','c','gw',now()-100000,now()-if(number=0,5,100000),concat('id',toString(number)),concat('rid',toString(number)),200,10,20 FROM numbers(6);
INSERT INTO s3.ops (site,cluster,gateway,ts,received,rid,uid,anonymous)
SELECT 'lab','c','gw',now()-100000,now()-multiIf(number=1,99910,number=2,1000,99999),concat('rid',toString(number)),if(number=3,'',concat('user',toString(number))),toUInt8(number=3) FROM numbers(4) WHERE number>0;
SELECT throwIf(count()!=5 OR countIf(user_id='user1')!=1 OR countIf(user_id='anonymous')!=1 OR countIf(user_id='unknown')!=3 OR countIf(user_id='user2')!=0)
FROM s3.events WHERE site='lab';
INSERT INTO s3.snap (site,cluster,gateway,ts,rev,valid,data)
SELECT 'coverage','cov','cov',toStartOfDay(now())-86400+number*300,1,number>=6,
 if(number>=276,[tuple('test','user','GET',toUInt16(200),'HIT',toUInt64(1),toUInt64(0),toUInt64(3750000000))],[])
FROM numbers(288);
SELECT throwIf(count()!=282 OR round(100*count()/288,2)!=97.92 OR quantileExact(0.95)(arraySum(x->x.8,data)*8/300)!=0)
FROM s3.snap FINAL WHERE site='coverage' AND valid=1;
S3_CONFIG_EOF
```


## Bước 15. Tạo test-db.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-db.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
now=$(date +%s)
d=$(mktemp -d)
export TMPDIR=$d
{
 cat 06-clickhouse/standalone/schema.sql 10-operations/fixture.sql
 cat 08-reconciliation/{audit,match,audit}.sql
 cat 06-clickhouse/sql/snapshot.sql 06-clickhouse/sql/snapshot.sql
 echo "SELECT * FROM s3.history; SELECT throwIf(sum(requests)!=3 OR sum(tx)!=300 OR min(valid)!=1 OR sumIf(requests,cache IN ('HIT','MISS'))!=2) FROM s3.history; SELECT throwIf(countIf(bucket_owner='owner')!=1) FROM s3.events;"
} | "${CH:-clickhouse}" local --path "$d/db" --multiquery --param_lo=$((now-3600)) --param_hi=$now --param_manual=1
S3_CONFIG_EOF
```


## Bước 16. Tạo test-ha.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-ha.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
# Isolated docker network, random lab name. No host ports or existing database mounts.
set -euo pipefail
cd "$(dirname "$0")/.."
lab="s3check-$$"
base=$(mktemp -d)
echo "$lab $base"
docker network create --internal "$lab" >/dev/null
cleanup() {
 for c in "$lab"-{grafana,ch1,ch2,ch3}; do
  if [[ $(docker inspect -f '{{index .Config.Labels "s3.lab"}}' "$c" 2>/dev/null || true) == "$lab" ]];then docker rm -fv "$c" >/dev/null; fi
 done
 docker network rm "$lab" >/dev/null || true
}
trap cleanup EXIT
q() { docker exec -i "$lab-ch$1" clickhouse-client --multiquery; }
for i in 1 2 3;do
 sed -e 's|<listen_host>127.0.0.1</listen_host><listen_host>[^<]*</listen_host>|<listen_host>0.0.0.0</listen_host><background_schedule_pool_size>8</background_schedule_pool_size>|' -e 's/REPLACE_SHARED_CLUSTER_SECRET/only-in-internal-lab/' "06-clickhouse/ha/ch$i.xml" >"$base/ch$i.xml"
 docker run -d --network "$lab" --network-alias "ch$i" --hostname "ch$i" --label "s3.lab=$lab" --name "$lab-ch$i" --memory=1300m --cpus=1 -e CLICKHOUSE_SKIP_USER_SETUP=1 -v "$base/ch$i.xml:/etc/clickhouse-server/config.d/zz-s3.xml:ro" clickhouse/clickhouse-server:25.8 >/dev/null
done
for i in 1 2 3;do
 for t in {1..50}; do
  if echo "SELECT count() FROM system.zookeeper WHERE path='/'" | q "$i" >/dev/null 2>&1; then break; fi
  sleep 1
 done
 echo "SELECT hostName(),count() FROM system.clusters WHERE cluster='s3ha'" | q "$i"
done
q 1 < 06-clickhouse/ha/schema.sql
for i in 1 2 3;do
 sed 's/REPLACE_INGEST/dummy/g;s/REPLACE_GRAFANA/readtest/g' 06-clickhouse/sql/users.sql | q "$i"
done
q 1 < 10-operations/fixture.sql
now=$(date +%s)
sed "s/{lo:UInt32}/$((now-3600))/g;s/{hi:UInt32}/$now/g" 06-clickhouse/sql/snapshot.sql | q 1
for i in 1 2 3;do
 echo 'SYSTEM SYNC REPLICA s3.edge; SELECT throwIf(count()!=3) FROM s3.edge FINAL;' | q "$i"
done
docker stop -t 15 "$lab-ch3" >/dev/null
echo "INSERT INTO s3.edge (site,cluster,gateway,ts,eid) VALUES ('hn','ceph-hn','gw-b',now(),'failover');" | q 2
docker start "$lab-ch3" >/dev/null
for t in {1..40};do
 if echo 'SYSTEM SYNC REPLICA s3.edge' | q 3 >/dev/null 2>&1;then break;fi
 sleep 1
done
for i in 1 2 3; do
 echo 'SYSTEM SYNC REPLICA s3.edge; SELECT hostName(),count(),throwIf(count()!=4) FROM s3.edge FINAL;' | q "$i"
done
echo "PASS HA"
if [[ -n ${PLUGIN_DIR:-} ]];then
 sed 's/192.0.2.15/ch1/' 09-grafana/datasources/s3.yaml > "$base/s3.yaml"
 docker run -d --network "$lab" --label "s3.lab=$lab" --name "$lab-grafana" --memory=768m -e S3_READ_PASSWORD=readtest -e GF_SECURITY_ADMIN_PASSWORD=localtest -e GF_ANALYTICS_REPORTING_ENABLED=false -v "$base/s3.yaml:/etc/grafana/provisioning/datasources/s3.yaml:ro" -v "$PLUGIN_DIR:/var/lib/grafana/plugins:ro" grafana/grafana:11.6.0 >/dev/null
 api() { docker exec -i "$lab-grafana" wget -qO- "$@" ; }
 url=http://REDACTED:REDACTED@127.0.0.1:3000
 for t in {1..50};do if api "$url/api/health" >/dev/null 2>&1;then break;fi;sleep 1;done
 api "$url/api/datasources/uid/s3ch/health"
 { echo '{"dashboard":'; cat 09-grafana/s3-overview.json; echo ',"overwrite":true}'; } | docker exec -i "$lab-grafana" sh -c 'cat >/tmp/db.json'
 api --header='Content-Type: application/json' --post-file=/tmp/db.json "$url/api/dashboards/db" | grep '"status":"success"'
 echo 'PASS Grafana import'
 docker exec -i "$lab-grafana" sh -c 'cat >/tmp/queries.json' <10-operations/grafana-queries.json
 docker exec "$lab-grafana" curl -sS -H 'Content-Type: application/json' --data-binary @/tmp/queries.json "$url/api/ds/query" > "$base/responses.json"
 if grep -q '"error":' "$base/responses.json";then grep -o '"error":"[^"]*"' "$base/responses.json" | head -c 1000;exit 1;fi
 grep -q '"P47"' "$base/responses.json" || { head -c 500 "$base/responses.json";exit 1; }
 echo 'PASS Grafana queries'
fi
S3_CONFIG_EOF
```


## Bước 17. Tạo test-ingest.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-ingest.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
# Temporary, loopback-only ClickHouse and two Vector instances. No production files.
set -euo pipefail
cd "$(dirname "$0")/.."
root=$PWD
ch=$(realpath "${CH:?absolute path to clickhouse}")
v=$(realpath "${VECTOR:?absolute path to vector}")
work=$(mktemp -d)
cd "$work"
echo "$work"
mkdir -p db nginx rgw s3 ceph
pids=()
cleanup() {
 for pid in "${pids[@]:1}"; do kill "$pid" 2>/dev/null || true; done
 for pid in "${pids[@]:1}"; do wait "$pid" || true; done
 if [[ ${#pids[@]} -gt 0 ]]; then kill "${pids[0]}" 2>/dev/null || true; wait "${pids[0]}" || true; fi
}
trap cleanup EXIT
port=$((24000 + RANDOM%5000))
native=$((port+5001))
cat > config.xml <<EOF
<clickhouse>
<logger><level>warning</level><console>true</console></logger>
<access_control_path>$work/db/access/</access_control_path><path>$work/db/</path><tmp_path>$work/db/tmp/</tmp_path>
<listen_host>127.0.0.1</listen_host>
<http_port>$port</http_port><tcp_port>$native</tcp_port>
<background_schedule_pool_size>8</background_schedule_pool_size>
<profiles><default><max_threads>3</max_threads></default></profiles>
<users><default><password></password><networks><ip>127.0.0.1</ip></networks><profile>default</profile><quota>default</quota><access_management>1</access_management></default></users>
<quotas><default/></quotas>
</clickhouse>
EOF
"$ch" server --config-file="$work/config.xml" >ch.log 2>&1 &
pids+=($!)
export SITE=hcm CLUSTER=ceph-hcm GATEWAY=gw-a CH_URL=http://127.0.0.1:$port CH_PASSWORD=dummy BUFFER_BYTES=536870912
for i in {1..30}; do
 if ! kill -0 "${pids[0]}" 2>/dev/null;then tail ch.log; exit 1; fi
 if curl -fsS "$CH_URL/ping" 2>/dev/null; then break;fi
 sleep 1
done
query() { "$ch" client --host 127.0.0.1 --port "$native" --multiquery "$@"; }
query < "$root/06-clickhouse/standalone/schema.sql"
sed 's/REPLACE_INGEST/dummy/g;s/REPLACE_GRAFANA/readtest/g' "$root/06-clickhouse/sql/users.sql" | query
stamp=$(date -u +%Y-%m-%dT%H:%M:%S+00:00)
echo '{"ts":"'$stamp'","eid":"e001","rid":"tx001","domain":"s3-hcm.example.com","ip":"192.0.2.1","country":"ZZ","city":"Unknown","method":"GET","status":200,"rx":52,"tx":128,"latency":0.08,"up":"0.07","cache":"HIT"}' >s3/access.json
echo '{"log_entry":{"user":"demo","trans_id":"tx001","bucket":"demo-bucket","operation":"get_obj","uri":"DO_NOT_INGEST","http_status":"200"}}' >ceph/ops.json
echo '{"ts":'$(date +%s)',"expected":1,"verified":1}' >s3/coverage.json
if [[ -n ${REAL_INPUT:-} ]];then
 cp "$REAL_INPUT/access.json" s3/access.json
 cp "$REAL_INPUT/ops.json" ceph/ops.json
 export RGW_ANON_CONFIRMED=yes
fi
for svc in nginx rgw;do
 sed "s|/var/lib/vector|$work/$svc|g;s|/var/log/|$work/|g" "$root/07-vector/$svc.yaml" > "$svc.yaml"
 "$v" --config "$svc.yaml" >"$svc.log" 2>&1 &
 pids+=($!)
done
for i in {1..15}; do
 if [[ -n ${REAL_INPUT:-} ]];then
  n=$(wc -l <s3/access.json)
  seen=$(query -q "SELECT count() FROM s3.events")
  if [[ $seen == "$n" && $(query -q "SELECT count() FROM s3.audit") == 1 ]];then
   query -q "SELECT user_id,cache,count() FROM s3.events GROUP BY user_id,cache ORDER BY user_id,cache; SELECT throwIf(countIf(user_id='anonymous' AND status=403)!=1 OR countIf(user_id='lab-reader' AND cache='HIT')<1 OR countIf(user_id='unknown')>0 OR uniqExact(eid)!=count()) FROM s3.events"
   echo PASS-real-ingest
   exit 0
  fi
  sleep 1
  continue
 fi
 result=$(query -q "SELECT countIf(user_id='demo' AND tx=128 AND bucket_name='demo-bucket')+(SELECT count() FROM s3.audit) FROM s3.events")
 if [[ $result == 2 ]];then
  "$ch" client --port "$native" --user s3_read --password readtest -q 'SELECT site, gateway,user_id,cache,status,tx FROM s3.report'
  echo 'PASS Vector -> ClickHouse'
  exit 0
 fi
 sleep 1
done
tail -n 6 nginx.log rgw.log
exit 1
S3_CONFIG_EOF
```


## Bước 18. Tạo test-panels.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-panels.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
now=$(date +%s)
d=$(mktemp -d)
{
 cat 06-clickhouse/standalone/schema.sql 10-operations/fixture.sql 08-reconciliation/match.sql 06-clickhouse/sql/snapshot.sql
 for f in 09-grafana/queries/*.sql; do
  echo "SELECT '$f';"
  sed -e 's/$__timeFilter(ts)/ts>=now()-3600/g;s/$__fromTime/now()-3600/g;s/$__toTime/now()/g' -e "s/\${site:sqlstring}/'hcm'/g;s/\${cluster:sqlstring}/'ceph-hcm'/g;s/\${domain:sqlstring}/'s3-hcm.example.com'/g;s/\${gateway:sqlstring}/'gw-a'/g;s/\${uid:sqlstring}/'__all'/g;s/\${search:sqlstring}/''/g" "$f"
  echo ';'
 done
} | "${CH:-clickhouse}" local --path "$d/db" --multiquery --param_lo=$((now-3600)) --param_hi=$now --param_manual=1
S3_CONFIG_EOF
```


## Bước 19. Tạo test-prometheus.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-prometheus.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
# Ephemeral container with no external network. Requires /bin/prometheus-local.
set -euo pipefail
test -f /.dockerenv
cd /kit
mkdir -p /etc/s3/tls /var/log/s3
cp 04-openresty/*.conf 05-proxy-cache/*.lua 05-proxy-cache/proxy.conf /etc/s3/
cp /src/test.mmdb /etc/s3/GeoLite2-City.mmdb
cp 05-proxy-cache/tls/server.conf /etc/s3/tls/
sed 's/192.0.2.11/127.0.0.1/g' 05-proxy-cache/upstream-http.conf >/etc/s3/upstream.conf
cp 05-proxy-cache/cache-public/cache.conf /etc/s3/
(cd /etc/s3/tls && bash /kit/05-proxy-cache/tls/lab.sh s3-hcm.example.com 2>/dev/null)
python3 10-operations/mock-rgw.py >/tmp/origin.log 2>&1 &
echo v1 >/tmp/object
nginx -c /etc/s3/nginx.conf
cp 09-grafana/prometheus/s3.rules.yml /tmp/
sed 's/192.0.2.10/127.0.0.1/;s/192.0.2.12/127.0.0.1/;s/15s/1s/;s/8s/1s/' 09-grafana/prometheus/prometheus.yml >/tmp/prom.yml
/bin/prometheus-local --config.file=/tmp/prom.yml --storage.tsdb.path=/tmp/db --web.listen-address=127.0.0.1:9090 --storage.tsdb.retention.time=90d >/tmp/log 2>&1 &
sleep 4
curl -fsS --cacert /etc/s3/tls/fullchain.pem --resolve s3-hcm.example.com:443:127.0.0.1 -o /dev/null https://s3-hcm.example.com/public-assets/test
sleep 4
curl -fsS http://localhost:9113/status/format/prometheus >/tmp/raw
grep -m1 nginx_vts_upstream_requests_total /tmp/raw
python3 - <<'PY'
import glob,urllib.request,urllib.parse,json
for p in sorted(glob.glob('09-grafana/queries/*.promql')):
 q=open(p).read().strip()
 for k in ['site','cluster','gateway']:q=q.replace('${'+k+':regex}', '.*')
 r=json.load(urllib.request.urlopen('http://127.0.0.1:9090/api/v1/query?'+urllib.parse.urlencode({'query':q})))
 series=r['data']['result']
 print(p,len(series))
 assert series,q
 if q.startswith('up{'):assert len(series)==2 and all(x['value'][1]=='1' for x in series)
PY
echo PASS
S3_CONFIG_EOF
```


## Bước 20. Tạo test-proxy.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-proxy.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
test -f /.dockerenv
cd /kit
mkdir -p /etc/s3/tls /var/log/s3
cp 04-openresty/*.conf 05-proxy-cache/*.lua 05-proxy-cache/proxy.conf /etc/s3/
cp /src/test.mmdb /etc/s3/GeoLite2-City.mmdb
cp 05-proxy-cache/tls/server.conf /etc/s3/tls/
sed 's/192.0.2.11/127.0.0.1/g' 05-proxy-cache/upstream-http.conf >/etc/s3/upstream.conf
(cd /etc/s3/tls && bash /kit/05-proxy-cache/tls/lab.sh s3-hcm.example.com 2>/dev/null)
python3 10-operations/mock-rgw.py >/tmp/origin.log 2>&1 &
origin=$!
sleep 1
check(){
 local state=$1 status=$2 expected=$3
 shift 3
 echo "$state" >/tmp/object
 local code
 code=$(curl -sS --cacert /etc/s3/tls/fullchain.pem --resolve s3-hcm.example.com:443:127.0.0.1 -o /tmp/body -w '%{http_code}' "$@" https://s3-hcm.example.com/public-assets/test)
 tail -1 /var/log/s3/access.json
 test "$code" = "$status"
 tail -1 /var/log/s3/access.json | grep -q "\"cache\":\"$expected\""
 if [[ $code == 200 ]];then python3 -c 'import sys;assert open("/tmp/body","rb").read()==sys.argv[1].encode()*4096' "$state";fi
}
for mode in public advanced; do
 cp "05-proxy-cache/cache-$mode/cache.conf" /etc/s3/cache.conf
 nginx -t -c /etc/s3/nginx.conf
 nginx -c /etc/s3/nginx.conf
 sleep 1
 curl -fsS http://127.0.0.1:9113/status/format/prometheus >/tmp/vts
 grep -q nginx_vts_main_connections /tmp/vts
 check v1 200 MISS
 check v1 200 HIT
 if [[ $mode == public ]];then check v1 200 BYPASS -H 'Authorization: lab';else check v1 200 HIT -H 'Authorization: lab';fi
 check v2 200 MISS
 check v2 200 HIT
 check null 200 BYPASS
 check denied 403 BYPASS
 check gone 404 BYPASS
 check broken 503 BYPASS
 if [[ $mode == advanced ]];then kill "$origin";sleep 1;check broken 502 BYPASS;fi
 nginx -c /etc/s3/nginx.conf -s quit
 sleep 1
done
echo PASS
S3_CONFIG_EOF
```


## Bước 21. Tạo test-real-stack.sh

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-real-stack.sh' <<'S3_CONFIG_EOF'
#!/usr/bin/env bash
set -euo pipefail
cd "$(dirname "$0")/.."
sdk=${SDK_DIR:?absolute path to boto3 modules for python 3.9}
base=$(mktemp -d)
lab="s3stack-$$"
echo "$base"
cleanup() {
 for name in "$lab-proxy" "$lab-ceph";do
  if [[ $(docker inspect -f '{{index .Config.Labels "s3.lab"}}' "$name" 2>/dev/null || true) == "$lab" ]];then docker rm -fv "$name" >/dev/null;fi
 done
}
trap cleanup EXIT
docker run -d --name "$lab-ceph" --label "s3.lab=$lab" --network none --hostname s3-scratch --add-host=s3-hcm.example.com:127.0.0.1 --add-host=demo-bucket.s3-hcm.example.com:127.0.0.1 --memory=3500m --cpus=3 --pids-limit=1500 -v "$sdk:/sdk:ro" -e PYTHONPATH=/sdk -e PYTHONDONTWRITEBYTECODE=1 -e THROUGH_PROXY=1 -v "$PWD:/kit:ro" --entrypoint /bin/bash quay.io/ceph/ceph:v20.2.0 /kit/10-operations/ceph-sandbox.sh >/dev/null
for n in {1..100};do
 if docker exec "$lab-ceph" test -e /tmp/ready;then break;fi
 if [[ $(docker inspect --format '{{.State.Running}}' "$lab-ceph") != true ]];then docker logs "$lab-ceph" 2>&1 | tail -10;exit 1;fi
 sleep 1
done
docker run -d --name "$lab-proxy" --label "s3.lab=$lab" --network "container:$lab-ceph" -v "$PWD:/kit:ro" s3-gw-build:check012 bash -ec '
 cd /kit
 mkdir -p /etc/s3/tls /var/log/s3
 cp 04-openresty/*.conf 05-proxy-cache/*.lua 05-proxy-cache/proxy.conf /etc/s3/
 cp /src/test.mmdb /etc/s3/GeoLite2-City.mmdb
 cp 05-proxy-cache/tls/server.conf /etc/s3/tls/
 sed s/192.0.2.11/127.0.0.1/g 05-proxy-cache/upstream-http.conf >/etc/s3/upstream.conf
 cp 05-proxy-cache/cache-advanced/cache.conf /etc/s3/
 cd /etc/s3/tls
 bash /kit/05-proxy-cache/tls/lab.sh s3-hcm.example.com
 exec nginx -c /etc/s3/nginx.conf -g "daemon off;"
' >/dev/null
sleep 3
docker cp "$lab-proxy:/etc/s3/tls/fullchain.pem" "$base/chain.pem"
docker cp "$base/chain.pem" "$lab-ceph:/tmp/chain.pem"
rc=$(timeout 100 docker wait "$lab-ceph")
docker logs "$lab-ceph" 2>&1 | tail -12
docker cp "$lab-ceph:/var/log/ceph/ops.json" "$base/ops.json"
docker exec "$lab-proxy" curl -fsS http://127.0.0.1:9113/status/format/prometheus >"$base/vts.prom"
docker cp "$lab-proxy:/var/log/s3/access.json" "$base/access.json"
grep -o '"cache":"[A-Z]*"' "$base/access.json" | sort | uniq -c
grep -q '"cache":"HIT"' "$base/access.json"
if grep -qi 'signature=' "$base/access.json"; then exit 1; fi
test "$rc" = 0
if [[ -n ${CH:-} && -n ${VECTOR:-} ]];then
 REAL_INPUT="$base" bash 10-operations/test-ingest.sh
fi
echo PASS
S3_CONFIG_EOF
```


## Bước 22. Tạo test-web.py

Chạy trong thư mục của bước này. Khối lệnh dưới đây tạo file trước khi sử dụng.

```bash
mkdir -p '10-operations'
cat > 'test-web.py' <<'S3_CONFIG_EOF'
from pathlib import Path
from playwright.sync_api import sync_playwright
import os
with sync_playwright() as w:
    browser=w.chromium.launch(executable_path=os.getenv('BROWSER') or None,headless=True)
    p=browser.new_page(viewport={"width":1360,"height":940})
    errors=[]
    p.on('pageerror',lambda e: errors.append(str(e)))
    p.goto((Path(__file__).resolve().parents[1]/'web-lab/index.html').as_uri())
    def click(i):p.locator('#'+i).click(timeout=3000)
    def select(k,v):p.select_option('#'+k,v)
    def wait(t):p.click('[data-sec="'+str(t)+'"]')
    def check(s):assert s in p.inner_text('#rows'),(s,p.inner_text('#rows'))
    click('send');check('MISS');click('send');check('HIT')
    select('actor','user02');select('obj','private');click('send');click('allow');click('send');check('403')
    select('actor','user01');select('delay','90');click('send');check('Chờ')
    wait(60);check('unknown');wait(30);assert 'unknown' not in p.inner_text('#rows')
    select('delay','90000');click('send');wait(90000);check('unknown');click('replay');assert 'unknown' not in p.inner_text('#rows')
    click('b');check('Chưa có');click('link');click('send');check('Buffer');click('buffer');click('send');check('BLOCK')
    wait(300);assert 'tạm tính' in p.inner_text('#p95')
    click('link');assert 'BLOCK' not in p.inner_text('#rows')
    click('rgw');click('send');check('502')
    click('reset');click('send');select('qty','10');click('send')
    if os.getenv('PREVIEW'):p.screenshot(path=os.environ['PREVIEW'],full_page=True)
    for width in (390,768,1360):
        p.set_viewport_size({'width':width,'height':900})
        assert p.evaluate('document.documentElement.scrollWidth<=innerWidth'),width
    assert not errors,errors
    print('PASS cache, permission, late events, isolation, outage, buffer, mobile')
    browser.close()
S3_CONFIG_EOF
```


# Khoanh vùng theo triệu chứng
| Hiện tượng | Kiểm tra trước | Hành động |
|---|---|---|
| 403 SignatureDoesNotMatch | UTC, Host kèm port, URI gốc, method | So sánh request đã làm sạch với RGW trực tiếp |
| 502 | CA upstream, SAN, DNS, TCP | Khôi phục đúng chain và tên máy chủ |
| Không có HIT | version khác null, checksum, size, quyền, no-store | Giữ BYPASS nếu thiếu bằng chứng |
| Unknown tăng | ID đầy đủ, ops format, Vector errors | Khắc phục parser rồi đối chiếu lại |
| P95 thấp | Data Coverage và UID trùng site | Kiểm tra heartbeat và khoảng thiếu |
| Read-only replica | Keeper quorum, disk, replication queue | Phục hồi quorum trước khi gửi bù |
| VTS trống | /targets và ACL 9113 | Kiểm tra nhãn, port và retention |


Trên máy thử có AWS CLI v2, cấu hình profile riêng bằng aws configure. Tạo bucket dành riêng cho lab, không chạy với dữ liệu người dùng. Đặt AWS_CA_BUNDLE cho chứng chỉ lab. Dùng aws configure set s3.addressing_style path --profile lab, đổi sang virtual cho bucket không có dấu chấm. Thử cả hai site.


## Bước 23. Thực hiện lệnh và kiểm tra kết quả

```bash
export AWS_PROFILE=lab ENDPOINT=https://s3-hcm.example.com BUCKET=example-lab-unique
aws --endpoint-url "$ENDPOINT" s3api create-bucket --bucket "$BUCKET"
bash smoke-test.sh
```
Script chỉ xóa key ngẫu nhiên do nó tạo. Với versioning, các version cũ còn lưu. Cần policy dọn lab riêng. Lặp lại theo [ma trận](10-nghiem-thu-va-ban-giao.md). Chạy test-db.sh và test-panels.sh với ClickHouse Local trên máy tách biệt, không dùng clickhouse-client cho fixture. Biến CH chỉ đến binary clickhouse. Các script tạo DB tạm riêng trong thư mục mktemp. Dùng [mẫu kết quả](10-nghiem-thu-va-ban-giao.md), [chẩn đoán](10-nghiem-thu-va-ban-giao.md), [phục hồi](10-nghiem-thu-va-ban-giao.md).

[Tái hiện lab WSL và Docker](10-nghiem-thu-va-ban-giao.md). Các script lab không phải cấu hình chạy trên production.


