# Network Firewall Netflow Logs - Athena Queries

## Create Table

```sql
CREATE EXTERNAL TABLE table_nfflow (
  firewall_name string,
  availability_zone string,
  event_timestamp string,
  event struct<
    timestamp:string,
    flow_id:bigint,
    event_type:string,
    src_ip:string,
    src_port:int,
    dest_ip:string,
    dest_port:int,
    proto:string,
    app_proto:string,
    tls_inspected:boolean,
    tcp:struct<
      tcp_flags:string,
        syn:boolean,
        fin:boolean,
        rst:boolean,
        psh:boolean,
        ack:boolean,
        urg:boolean
    >,
    netflow:struct<
      pkts:int,
      bytes:bigint,
      start:string,
      `end`:string,
      age:int,
      min_ttl:int,
      max_ttl:int,
      state:string,
      reason:string,
      alerted:boolean
    >
  >
)
PARTITIONED BY (region string, day string)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://my-network-firewall-logs-bucket/AWSLogs/123456789012/network-firewall/flow/eu-west-1/Test-SMTP/'
TBLPROPERTIES (
    "skip.header.line.count"= "1",
    "projection.enabled" = "true",
    "projection.region.type" = "enum",
    "projection.region.values" = "eu-west-1",
    "projection.day.type" = "date",
    "projection.day.range" = "2025/08/07,NOW",
    "projection.day.format" = "yyyy/MM/dd",
    "storage.location.template" = "s3://my-network-firewall-logs-bucket/AWSLogs/123456789012/network-firewall/flow/${region}/Test-SMTP/${day}/"
)
```

---

## Top Traffic by Source/Destination IP (Sorted by Bytes)

```sql
SELECT
    firewall_name,
    availability_zone,
    event.src_ip,
    event.dest_ip,
    event.netflow.bytes
FROM table_nfflow
ORDER BY event.netflow.bytes DESC
LIMIT 10;
```

## Total Bytes by Source and Destination IP Pairs

```sql
SELECT
    event.src_ip,
    event.dest_ip,
    availability_zone,
    SUM(event.netflow.bytes) AS TotalBytes,
    COUNT(*) AS FlowCount
FROM table_nfflow
GROUP BY event.src_ip, event.dest_ip, availability_zone
ORDER BY TotalBytes DESC
LIMIT 10;
```

## Top Source IP Addresses

```sql
SELECT
    event.src_ip AS src_ip,
    COUNT(*) AS flow_count
FROM table_nfflow
GROUP BY event.src_ip
ORDER BY flow_count DESC
LIMIT 20;
```

## Top Destination IP Addresses

```sql
SELECT
    event.dest_ip AS dest_ip,
    COUNT(*) AS flow_count
FROM table_nfflow
GROUP BY event.dest_ip
ORDER BY flow_count DESC
LIMIT 20;
```

## Traffic Distribution by Protocol

```sql
SELECT
    event.proto AS protocol,
    COUNT(*) AS flow_count
FROM table_nfflow
GROUP BY event.proto
ORDER BY flow_count DESC;
```

## Top Source to Destination Pairs

```sql
SELECT
    event.src_ip,
    event.dest_ip,
    COUNT(*) AS flow_count
FROM table_nfflow
GROUP BY event.src_ip, event.dest_ip
ORDER BY flow_count DESC
LIMIT 10;
```

## Bytes Transferred Summary

```sql
SELECT
    event.src_ip,
    event.dest_ip,
    SUM(event.netflow.bytes) AS total_bytes
FROM table_nfflow
GROUP BY event.src_ip, event.dest_ip
ORDER BY total_bytes DESC
LIMIT 20;
```

## Traffic Filter for Specific Source or Destination Port

```sql
SELECT
    event.src_ip,
    event.src_port,
    event.dest_ip,
    event.dest_port,
    event.proto,
    event.flow_id,
    event.timestamp
FROM table_nfflow
WHERE event.dest_port = 22
  AND event.dest_ip LIKE '172.31.%'
ORDER BY event.timestamp DESC
LIMIT 10;
```

## Filter by Specific Flow ID

```sql
SELECT
  event.timestamp,
  event.src_ip,
  event.src_port,
  event.dest_ip,
  event.dest_port,
  event.proto,
  event.netflow.pkts,
  event.netflow.bytes
FROM table_nfflow
WHERE event.flow_id = 44154732258769
ORDER BY event.timestamp DESC
LIMIT 10;
```

## Top Source IPs by Traffic Volume on a Specific Day

```sql
SELECT
  event.src_ip AS source_ip,
  SUM(event.netflow.bytes) AS total_bytes,
  SUM(event.netflow.pkts) AS total_pkts,
  COUNT(*) AS flows
FROM table_nfflow
WHERE day = '2025/08/15'
GROUP BY event.src_ip
ORDER BY total_bytes DESC
LIMIT 20;
```

## Allowed vs Blocked Connections Over Time

```sql
SELECT
  SUBSTR(event.timestamp, 1, 13) AS hour,
  event.netflow.state,
  COUNT(*) AS flow_count
FROM table_nfflow
WHERE day >= '2025/08/14' AND day <= '2025/08/15'
GROUP BY SUBSTR(event.timestamp, 1, 13), event.netflow.state
ORDER BY hour, event.netflow.state;
```

## Top Destination Ports

```sql
SELECT
  event.dest_port,
  COUNT(*) AS flow_count,
  SUM(event.netflow.bytes) AS total_bytes
FROM table_nfflow
WHERE day BETWEEN '2025/08/07' AND '2025/08/15'
GROUP BY event.dest_port
ORDER BY flow_count DESC
LIMIT 15;
```

## List of Flows with Alerts

```sql
SELECT
  event.flow_id,
  event.src_ip,
  event.dest_ip,
  event.src_port,
  event.dest_port,
  event.tcp,
  event.netflow.alerted,
  event.netflow.reason
FROM table_nfflow
WHERE event.netflow.alerted = true
  AND day = '2025/08/15'
ORDER BY event.timestamp DESC
LIMIT 10;
```

## Daily Traffic Trend (All Bytes by Day)

```sql
SELECT
  day,
  SUM(event.netflow.bytes) AS total_bytes,
  COUNT(*) AS total_flows
FROM table_nfflow
GROUP BY day
ORDER BY day ASC;
```

## TCP Flag Usage Analysis

```sql
SELECT
  event.tcp.tcp_flags,
  COUNT(*) as flag_count
FROM table_nfflow
WHERE day >= '2025/08/14'
GROUP BY event.tcp.tcp_flags
ORDER BY flag_count DESC
LIMIT 10;
```

## Top Applications by Protocol

```sql
SELECT
  event.app_proto,
  COUNT(*) AS flow_count,
  SUM(event.netflow.bytes) AS total_bytes
FROM table_nfflow
WHERE LENGTH(event.app_proto) > 0
  AND day >= '2025/08/14'
GROUP BY event.app_proto
ORDER BY total_bytes DESC
LIMIT 10;
```

## Identify Flows with Asymmetric Routing Symptoms

```sql
SELECT
  event.flow_id,
  event.src_ip,
  event.dest_ip,
  event.src_port,
  event.dest_port,
  event.netflow.tcp.syn,
  event.netflow.tcp.ack,
  event.netflow.tcp.fin,
  COUNT(*) AS event_count
FROM table_nfflow
WHERE day = '2025/08/15'
GROUP BY event.flow_id, event.src_ip, event.dest_ip, event.src_port, event.dest_port, event.netflow.tcp.syn, event.netflow.tcp.ack, event.netflow.tcp.fin
HAVING SUM(CASE WHEN event.netflow.tcp.syn = true THEN 1 ELSE 0 END) > 0
   AND SUM(CASE WHEN event.netflow.tcp.ack = true THEN 1 ELSE 0 END) = 0
ORDER BY event_count DESC;
```

## Detect Flows with Frequent State Drops or Resets

```sql
SELECT
  event.netflow.state,
  event.netflow.reason,
  COUNT(*) AS occurrences
FROM table_nfflow
WHERE day = '2025/08/15'
  AND (event.netflow.state = 'dropped' OR event.tcp.rst = true)
GROUP BY event.netflow.state, event.netflow.reason
ORDER BY occurrences DESC;
```

## Traffic with Unusual or Unexpected Protocols

```sql
SELECT
  event.app_proto,
  COUNT(*) as flow_count,
  SUM(event.netflow.bytes) as total_bytes
FROM table_nfflow
WHERE day >= '2025/08/13'
GROUP BY event.app_proto
HAVING event.app_proto NOT IN ('http', 'https', 'dns', 'smtp', 'tls', 'ftp')
ORDER BY total_bytes DESC;
```

## Flow Age and Stale Sessions

```sql
SELECT
  event.src_ip,
  event.dest_ip,
  MAX(event.netflow.age) as max_age,
  COUNT(*) as num_flows
FROM table_nfflow
WHERE day = '2025/08/15'
GROUP BY event.src_ip, event.dest_ip
HAVING MAX(event.netflow.age) > 600 -- 10min
ORDER BY max_age DESC
LIMIT 25;
```

## Flow Volume by Availability Zone/Region

```sql
SELECT
  availability_zone,
  COUNT(*) as flow_count,
  SUM(event.netflow.bytes) as total_bytes
FROM table_nfflow
WHERE day = '2025/08/15'
GROUP BY availability_zone
ORDER BY flow_count DESC;
```
