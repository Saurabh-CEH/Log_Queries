# VPC Flow Logs - Athena Queries

> Reference: https://repost.aws/knowledge-center/athena-analyze-vpc-flow-logs

## Create Database

```sql
 CREATE DATABASE test_db_vpclogs;
```

## Create Table

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS table_vpcflowlogs (
  account_id           string,
  action               string,
  az_id                string,
  interface_id         string,
  srcaddr              string,
  srcport              int,
  dstaddr              string,
  dstport              int,
  protocol             int,
  start                bigint,
  `end`                  bigint,
  flow_direction       string,
  pkt_srcaddr          string,
  pkt_dstaddr          string,
  instance_id          string,
  bytes                bigint,
  subnet_id            string,
  tcp_flags            int,
  packets              bigint,
  log_status           string,
  pkt_src_aws_service  string,
  pkt_dst_aws_service  string,
  region               string,
  reject_reason        string,
  sublocation_id       string,
  sublocation_type     string,
  traffic_path         int,
  type                 string,
  version              int,
  vpc_id               string
)
PARTITIONED BY (accid string, region1 string, day string)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ' '
LOCATION 's3://my-vpc-flow-logs-bucket/AWSLogs/'
TBLPROPERTIES
(
"skip.header.line.count"="1",
"projection.enabled" = "true",
"projection.accid.type" = "enum",
"projection.accid.values" = "123456789012",
"projection.region1.type" = "enum",
"projection.region1.values" = "eu-west-1",
"projection.day.type" = "date",
"projection.day.range" = "2024/01/01,NOW",
"projection.day.format" = "yyyy/MM/dd",
"storage.location.template" = "s3://my-vpc-flow-logs-bucket/AWSLogs/${accid}/vpcflowlogs/${region1}/${day}"
)
```

**My S3 Flow log format:**

```
${account-id} ${action} ${az-id} ${interface-id} ${srcaddr} ${srcport} ${dstaddr} ${dstport} ${protocol} ${start} ${end} ${flow-direction} ${pkt-srcaddr} ${pkt-dstaddr} ${instance-id} ${bytes} ${subnet-id} ${tcp-flags} ${packets} ${log-status} ${pkt-src-aws-service} ${pkt-dst-aws-service} ${region} ${reject-reason} ${sublocation-id} ${sublocation-type} ${traffic-path} ${type} ${version} ${vpc-id}
```

---

## View First 100 Flow Logs in Chronological Order

```sql
SELECT *  FROM table_vpclogs   
 WHERE day >= '2021/02/01' AND day < '2021/02/28'   
 ORDER BY day ASC   
 LIMIT 100;
```

## Top 10 Servers Receiving Most HTTP Packets

```sql
SELECT SUM(packets) AS packetcount,  
        dstaddr  
FROM table_vpclogs  
WHERE dstport = 443  
  AND day >= '2021/03/01'  
  AND day < '2021/03/31'  
GROUP BY dstaddr  
ORDER BY packetcount DESC  
LIMIT 10;
```

## List Rejected TCP Connections

```sql
SELECT day,
       interface_id,
       instance_id,
       srcaddr,
       dstaddr,
       action,
       protocol
FROM table_vpclogs
WHERE action = 'REJECT' AND protocol = 6 AND day >= '2025/08/07' AND day < '2025/08/08'
LIMIT 10
```

## Return Logs Created During a Specific Time Period

```sql
SELECT interface_id,         
       srcaddr,  
       action,  
       protocol,  
       to_iso8601(from_unixtime(start)) AS start_time,  
       to_iso8601(from_unixtime("end")) AS end_time  
FROM table_vpclogs  
WHERE DAY >= '2025/08/07'  
  AND DAY < '2025/08/08';
```

## Access Logs for a Specific Source IP

```sql
SELECT *
FROM table_vpclogs
WHERE srcaddr = '172.31.1.94'
  AND DAY >= '2025/08/07'  
  AND DAY < '2025/08/08';
```

## Access Logs for a Specific IP Range (172.31.2.x)

```sql
SELECT *
FROM table_vpclogs
WHERE split_part(dstaddr,'.', 1)='172'
  AND split_part(dstaddr,'.', 2) ='31'
  AND split_part(dstaddr,'.', 3) ='2'
  AND day = '2025/08/08'
```

## Access Logs for a Specific Destination IP

```sql
SELECT *
FROM table_vpclogs
WHERE dstaddr = '172.31.1.94'
  AND DAY >= '2025/08/07'  
  AND DAY < '2025/08/08';
```

## Top Talkers (Most Active Source/Destination IPs)

```sql
SELECT
  srcaddr,
  dstaddr,
  dstport,
  SUM(bytes) AS total_bytes,
  COUNT(*) AS connection_count
FROM table_vpclogs
WHERE day = '2025/08/08'
  AND action = 'ACCEPT'
GROUP BY srcaddr, dstaddr, dstport
ORDER BY total_bytes DESC
LIMIT 20;
```

## Rejected Connections to Critical Ports (SSH, RDP, DB)

```sql
SELECT
  srcaddr,
  COUNT(*) AS rejection_count,
  ARRAY_AGG(DISTINCT dstport) AS attempted_ports
FROM table_vpclogs
WHERE day BETWEEN '2025/08/07' AND '2025/08/08'
  AND action = 'REJECT'
  AND dstport IN (22, 3389, 1433, 3306, 5432)
GROUP BY srcaddr
HAVING COUNT(*) > 50
ORDER BY rejection_count DESC;
```

## Count of Connections by Protocol

```sql
SELECT
  protocol,
  COUNT(*) AS connection_count
FROM table_vpclogs
WHERE day = '2025/08/07'
GROUP BY protocol
ORDER BY connection_count DESC;
```

## Where Did Traffic Get Rejected?

```sql
SELECT
  dstaddr,
  dstport,
  COUNT(*) AS rejected_count
FROM table_vpclogs
WHERE action = 'REJECT'
GROUP BY dstaddr, dstport
ORDER BY rejected_count DESC
LIMIT 10;
```

## Unusually Large Data Transfers (Potential Data Exfiltration)

```sql
SELECT srcaddr, dstaddr, SUM(bytes) AS total_bytes
FROM table_vpclogs
WHERE action = 'ACCEPT' AND bytes > 1000000
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC;
```

## Frequent Rejected Traffic

```sql
SELECT dstaddr, dstport, COUNT(*) AS rejected_count
FROM table_vpclogs
WHERE action = 'REJECT'
GROUP BY dstaddr, dstport
ORDER BY rejected_count DESC
LIMIT 10;
```

## Monitoring Access to Unusual or Unauthorized Ports

```sql
SELECT dstport, COUNT(*) AS access_count
FROM table_vpclogs
WHERE action = 'ACCEPT'
GROUP BY dstport
ORDER BY access_count DESC
limit 10;
```
