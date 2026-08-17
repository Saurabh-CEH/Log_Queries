
# Route 53 VPC Query Logging - Athena Queries

> [!WARNING]
> **DNS query log format differs when delivered via Route 53 Profiles.**
>
> When query logging is delivered through a Route 53 Profile (rather than a
> standard, directly-associated query logging configuration), the log object
> format in the S3 bucket changes:
>
> - The **`vpc_id`** field is **not present**.
> - It is replaced by **`resource_id`**, which captures the **Profile ID**
>   (not the VPC ID).
>
> Account and object-path layout is also anchored to the Profile owner rather
> than the source VPC/account. Keep this in mind when writing Athena queries or
> parsers — filtering or partitioning on `vpc_id` will fail for Profile-delivered
> logs; use `resource_id` instead.

## Create Database

```sql
CREATE DATABASE querylog_db
```

## Create Table

```sql
CREATE EXTERNAL TABLE table_r53_resolver_logs_via_profiles (
  version string,
  account_id string,
  region string,
  resource_id string,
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
  firewall_domain_list_id string,
  firewall_protection string,
  profile_id string,
  additional_properties string
)
PARTITIONED BY (
day string
)
ROW FORMAT SERDE      'org.openx.data.jsonserde.JsonSerDe'
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT          'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION              's3://my-vpc-dns-query-logs-bucket/AWSLogs/123456789012/dnsquerylogs/rp-1234567890/'
TBLPROPERTIES(
'projection.enabled' = 'true',
'projection.day.type' = 'date',
'projection.day.range' = '2025/04/01,NOW',
'projection.day.format' = 'yyyy/MM/dd',
'projection.day.interval' = '1',
'projection.day.interval.unit' = 'DAYS',
'storage.location.template' = 's3://my-vpc-dns-query-logs-bucket/AWSLogs/123456789012/dnsquerylogs/rp-1234567890/${day}/'
)       
```

---

## DNS Query Count per 5 Minutes

```sql
SELECT date_trunc('minute', from_iso8601_timestamp(query_timestamp)) AS minute_bin,
       COUNT(*) AS count
FROM table_r53_resolver_logs_via_profiles
GROUP BY minute_bin
ORDER BY minute_bin DESC;
```

## DNS Queries per Second per Endpoint

> Can use CW Metrics to see this per RNI id

```sql
SELECT query_timestamp,
       COUNT(query_name) AS qps
FROM table_r53_resolver_logs_via_profiles
WHERE srcids.resolver_endpoint = 'rslvr-out-zdlijqsew4rc'
GROUP BY query_timestamp
ORDER BY qps DESC;
```

## Filter by Instance ID

```sql
SELECT query_timestamp, srcids.instance, query_name, rcode
FROM table_r53_resolver_logs_via_profiles
WHERE srcids.instance = 'i-ybgawex7byf'
LIMIT 10;
```

## Filter Blocked Queries by Source Instance

```sql
SELECT query_timestamp, srcids.instance, query_name, rcode, firewall_rule_group_id, firewall_domain_list_id
FROM table_r53_resolver_logs_via_profiles
WHERE srcids.instance = 'i-ybgawex7byf'
  AND firewall_rule_action = 'BLOCK'
LIMIT 10;
```

## Total DNS Queries by VPC

```sql
SELECT srcaddr, srcids.instance, account_id,
       COUNT(*) AS total_queries
FROM table_r53_resolver_logs_via_profiles
GROUP BY srcaddr, srcids.instance, account_id
ORDER BY total_queries DESC
LIMIT 20;
```

## Top Queried Domains Per VPC

```sql
SELECT srcaddr, srcids.instance, account_id, query_name,
       COUNT(*) AS query_count
FROM table_r53_resolver_logs_via_profiles
GROUP BY srcaddr, srcids.instance, account_id, query_name
ORDER BY query_count DESC
LIMIT 50;
```

## NXDOMAIN Responses Per VPC

```sql
SELECT srcaddr, srcids.instance, account_id,
       COUNT(*) AS nxdomain_count
FROM table_r53_resolver_logs_via_profiles
WHERE rcode = 'NXDOMAIN'
GROUP BY srcaddr, srcids.instance, account_id 
ORDER BY nxdomain_count DESC;
```

## Top Query Types per client

```sql
SELECT srcaddr, srcids.instance, account_id, query_type,
       COUNT(*) AS query_count
FROM table_r53_resolver_logs_via_profiles
GROUP BY srcaddr, srcids.instance, account_id, query_type
ORDER BY srcids.instance ASC, query_count DESC;
```

## Most Common Failures per client

```sql
SELECT srcaddr, srcids.instance, account_id, rcode,
       COUNT(*) AS failure_count
FROM table_r53_resolver_logs_via_profiles
WHERE rcode != 'NOERROR'
GROUP BY srcaddr, srcids.instance, account_id, rcode
ORDER BY srcids.instance ASC, failure_count DESC;
```

## Top 10 Most Queried Domains

```sql
SELECT query_name,
       COUNT(*) AS numRequests
FROM table_r53_resolver_logs_via_profiles
GROUP BY query_name
ORDER BY numRequests DESC
LIMIT 10;
```

## Top 10 Clients Making the Most DNS Requests

```sql
SELECT srcaddr, srcids.instance,
       COUNT(*) AS numRequests
FROM table_r53_resolver_logs_via_profiles
GROUP BY srcaddr, srcids.instance
ORDER BY numRequests DESC
LIMIT 10;
```

## DNS Queries Blocked by DNS Firewall

```sql
SELECT query_name,
       COUNT(*) AS numBlocked
FROM table_r53_resolver_logs_via_profiles
WHERE firewall_rule_action = 'BLOCK'
GROUP BY query_name
ORDER BY numBlocked DESC
LIMIT 10;
```

## Spot SERVFAIL and NXDOMAIN Failures

```sql
SELECT query_name, rcode,
       COUNT(*) AS numRequests
FROM table_r53_resolver_logs_via_profiles
WHERE rcode IN ('SERVFAIL', 'NXDOMAIN')
GROUP BY query_name, rcode
ORDER BY query_name ASC, rcode DESC
LIMIT 10;
```

## Track DNS Firewall Alerts (Not Just Blocks)

```sql
SELECT query_name,
       COUNT(*) AS numAlerts
FROM table_r53_resolver_logs_via_profiles
WHERE firewall_rule_action = 'ALERT'
GROUP BY query_name
ORDER BY numAlerts DESC
LIMIT 10;
```

## Identify Most Common Blocked Domain Lists

```sql
SELECT firewall_domain_list_id,
       COUNT(*) AS blockCount
FROM table_r53_resolver_logs_via_profiles
WHERE firewall_rule_action = 'BLOCK'
GROUP BY firewall_domain_list_id
ORDER BY blockCount DESC
LIMIT 10;
```

## Identify Queries from Suspicious Endpoints

```sql
SELECT srcaddr, query_name,
       COUNT(*) AS numRequests
FROM table_r53_resolver_logs_via_profiles
WHERE NOT starts_with(srcaddr, '172.31.')
GROUP BY srcaddr, query_name
ORDER BY numRequests DESC
LIMIT 10;
```

## Domains Frequently Responding with Errors

```sql
SELECT query_name, rcode,
       COUNT(*) AS errorCount
FROM table_r53_resolver_logs_via_profiles
WHERE rcode IN ('SERVFAIL', 'REFUSED', 'FORMERR')
GROUP BY query_name, rcode
ORDER BY errorCount DESC
LIMIT 20;
```

## Client IPs Triggering Firewall Blocks Most Frequently

```sql
SELECT srcaddr,
       COUNT(*) AS blockCount
FROM table_r53_resolver_logs_via_profiles
WHERE firewall_rule_action = 'BLOCK'
GROUP BY srcaddr
ORDER BY blockCount DESC
LIMIT 10;
```

## Count of Queries by DNS Record Type

```sql
SELECT query_type,
       COUNT(*) AS numRequests
FROM table_r53_resolver_logs_via_profiles
GROUP BY query_type
ORDER BY numRequests DESC;
```

## Find Domains Always Blocked by Firewall

```sql
SELECT query_name,
       COUNT(*) AS totalBlocks,
       COUNT(DISTINCT srcaddr) AS uniqueClients
FROM table_r53_resolver_logs_via_profiles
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
FROM table_r53_resolver_logs_via_profiles
GROUP BY srcaddr
ORDER BY uniqueDomains DESC
LIMIT 20;
```