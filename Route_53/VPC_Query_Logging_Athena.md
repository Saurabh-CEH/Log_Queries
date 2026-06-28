# Route 53 VPC Query Logging - Athena Queries

## Create Database

```sql
CREATE DATABASE querylog_db
```

## Create Table

```sql
CREATE EXTERNAL TABLE table_resolverlogs (
  version string,
  account_id string,
  region string,
  vpc_id string,
  query_timestamp string,
  query_name string,
  query_type string,
  query_class string,
  rcode string,
  answers array<
    struct<
      Rdata: string,
      Type: string,
      Class: string>
    >,
  srcaddr string,
  srcport int,
  transport string,
  srcids struct<
    instance: string,
    resolver_endpoint: string
    >,
  firewall_rule_action string,
  firewall_rule_group_id string,
  firewall_domain_list_id string
)
PARTITIONED BY (
day string,
vpc string
)
ROW FORMAT SERDE      'org.openx.data.jsonserde.JsonSerDe'
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT          'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION              's3://my-vpc-dns-query-logs-bucket/AWSLogs/123456789012/vpcdnsquerylogs/'
TBLPROPERTIES(
'projection.enabled' = 'true',
'projection.vpc.type' = 'enum',
'projection.vpc.values' = 'vpc-0151544ea6fffc541,vpc-00f3650a9464c20ec,vpc-047c02deae9f0ba2b',
'projection.day.type' = 'date',
'projection.day.range' = '2025/04/01,NOW',
'projection.day.format' = 'yyyy/MM/dd',
'projection.day.interval' = '1',
'projection.day.interval.unit' = 'DAYS',
'storage.location.template' = 's3://my-vpc-dns-query-logs-bucket/AWSLogs/123456789012/vpcdnsquerylogs/${vpc}/${day}/'
)       
```

---

## DNS Query Count per 5 Minutes

```sql
SELECT date_trunc('minute', from_iso8601_timestamp(query_timestamp)) AS minute_bin,
       COUNT(*) AS count
FROM table_resolverlogs
GROUP BY minute_bin
ORDER BY minute_bin DESC;
```

## DNS Queries per Second per Endpoint

> Can use CW Metrics to see this per RNI id

```sql
SELECT query_timestamp,
       COUNT(query_name) AS qps
FROM table_resolverlogs
WHERE srcids.resolver_endpoint = 'rslvr-out-e64b17be161c4c1ea'
GROUP BY query_timestamp
ORDER BY qps DESC;
```

## Filter by VPC ID

```sql
SELECT query_timestamp, vpc_id, srcids.instance, query_name, rcode
FROM table_resolverlogs
WHERE vpc_id = 'vpc-047c02deae9f0ba2b'
LIMIT 10;
```

## Filter Blocked Queries by VPC ID and Source Instance

```sql
SELECT query_timestamp, vpc_id, srcids.instance, query_name, rcode, firewall_rule_group_id, firewall_domain_list_id
FROM table_resolverlogs
WHERE vpc_id = 'vpc-0151544ea6fffc541'
  AND firewall_rule_action = 'BLOCK'
LIMIT 10;
```

## Total DNS Queries by VPC

```sql
SELECT vpc_id,
       COUNT(*) AS total_queries
FROM table_resolverlogs
GROUP BY vpc_id
ORDER BY total_queries DESC
LIMIT 20;
```

## Top Queried Domains Per VPC

```sql
SELECT vpc_id, query_name,
       COUNT(*) AS query_count
FROM table_resolverlogs
GROUP BY vpc_id, query_name
ORDER BY query_count DESC
LIMIT 50;
```

## NXDOMAIN Responses Per VPC

```sql
SELECT vpc_id,
       COUNT(*) AS nxdomain_count
FROM table_resolverlogs
WHERE rcode = 'NXDOMAIN'
GROUP BY vpc_id
ORDER BY nxdomain_count DESC;
```

## Query Volume Trending Over Time per VPC

```sql
SELECT vpc_id,
       date_trunc('hour', from_iso8601_timestamp(query_timestamp)) AS hour,
       COUNT(*) AS query_count
FROM table_resolverlogs
GROUP BY vpc_id, hour
ORDER BY vpc_id ASC, hour ASC;
```

## Top Query Types per VPC

```sql
SELECT vpc_id, query_type,
       COUNT(*) AS query_count
FROM table_resolverlogs
GROUP BY vpc_id, query_type
ORDER BY vpc_id ASC, query_count DESC;
```

## Most Common Failures per VPC

```sql
SELECT vpc_id, rcode,
       COUNT(*) AS failure_count
FROM table_resolverlogs
WHERE rcode != 'NOERROR'
GROUP BY vpc_id, rcode
ORDER BY vpc_id ASC, failure_count DESC;
```

## Top 10 Most Queried Domains

```sql
SELECT query_name,
       COUNT(*) AS numRequests
FROM table_resolverlogs
GROUP BY query_name
ORDER BY numRequests DESC
LIMIT 10;
```

## Top 10 Clients Making the Most DNS Requests

```sql
SELECT srcaddr, vpc_id,
       COUNT(*) AS numRequests
FROM table_resolverlogs
GROUP BY srcaddr, vpc_id
ORDER BY numRequests DESC
LIMIT 10;
```

## DNS Queries Blocked by DNS Firewall

```sql
SELECT query_name,
       COUNT(*) AS numBlocked
FROM table_resolverlogs
WHERE firewall_rule_action = 'BLOCK'
GROUP BY query_name
ORDER BY numBlocked DESC
LIMIT 10;
```

## Spot SERVFAIL and NXDOMAIN Failures

```sql
SELECT query_name, rcode,
       COUNT(*) AS numRequests
FROM table_resolverlogs
WHERE rcode IN ('SERVFAIL', 'NXDOMAIN')
GROUP BY query_name, rcode
ORDER BY query_name ASC, rcode DESC
LIMIT 10;
```

## Track DNS Firewall Alerts (Not Just Blocks)

```sql
SELECT query_name,
       COUNT(*) AS numAlerts
FROM table_resolverlogs
WHERE firewall_rule_action = 'ALERT'
GROUP BY query_name
ORDER BY numAlerts DESC
LIMIT 10;
```

## Identify Most Common Blocked Domain Lists

```sql
SELECT firewall_domain_list_id,
       COUNT(*) AS blockCount
FROM table_resolverlogs
WHERE firewall_rule_action = 'BLOCK'
GROUP BY firewall_domain_list_id
ORDER BY blockCount DESC
LIMIT 10;
```

## Identify Queries from Suspicious Endpoints

```sql
SELECT srcaddr, query_name,
       COUNT(*) AS numRequests
FROM table_resolverlogs
WHERE NOT starts_with(srcaddr, '172.31.')
GROUP BY srcaddr, query_name
ORDER BY numRequests DESC
LIMIT 10;
```

## Domains Frequently Responding with Errors

```sql
SELECT query_name, rcode,
       COUNT(*) AS errorCount
FROM table_resolverlogs
WHERE rcode IN ('SERVFAIL', 'REFUSED', 'FORMERR')
GROUP BY query_name, rcode
ORDER BY errorCount DESC
LIMIT 20;
```

## Client IPs Triggering Firewall Blocks Most Frequently

```sql
SELECT srcaddr,
       COUNT(*) AS blockCount
FROM table_resolverlogs
WHERE firewall_rule_action = 'BLOCK'
GROUP BY srcaddr
ORDER BY blockCount DESC
LIMIT 10;
```

## Count of Queries by DNS Record Type

```sql
SELECT query_type,
       COUNT(*) AS numRequests
FROM table_resolverlogs
GROUP BY query_type
ORDER BY numRequests DESC;
```

## Find Domains Always Blocked by Firewall

```sql
SELECT query_name,
       COUNT(*) AS totalBlocks,
       COUNT(DISTINCT srcaddr) AS uniqueClients
FROM table_resolverlogs
WHERE firewall_rule_action = 'BLOCK'
GROUP BY query_name
ORDER BY totalBlocks DESC
LIMIT 20;
```

## Detect DNS Tunneling and Data Exfiltration

> DNS tunneling often generates high volumes of queries or queries with unusual domain patterns (e.g., long, random subdomains):

```sql
SELECT srcaddr,
       COUNT(DISTINCT query_name) AS uniqueDomains
FROM table_resolverlogs
GROUP BY srcaddr
ORDER BY uniqueDomains DESC
LIMIT 20;
```
