# Network Firewall Alert Logs - Athena Queries

## Create Table

```sql
CREATE EXTERNAL TABLE table_nfalert (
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
    direction:string,
    tls:struct<
      sni:string,
      tls_inspected:boolean,
      version:string,
      tls_error:struct<
        error_message:string>
    >,
    http:struct<
      hostname:string,
      url:string
    >,
    revocation_check:struct<
      leaf_cert_fpr:string,
      status:string,
      action:string>,
    verdict:struct<
        action:string>,
    alert:struct<
      alert_id:string,
      alert_type:string,
      action:string,
      signature_id:int,
      rev:int,
      signature:string,
      category:string,
      severity:int,
      rule_name:string,
      alert_name:string,
      alert_severity:string,
      alert_description:string,
      file_name:string,
      file_hash:string,
      packet_capture:string,
      reference_links:array<string>
    >,
    src_country:string,
    dest_country:string,
    src_hostname:string,
    dest_hostname:string,
    user_agent:string,
    url:string
   >
)
PARTITIONED BY (region string, day string)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://my-network-firewall-logs-bucket/AWSLogs/123456789012/network-firewall/alert/eu-west-1/Test-SMTP/'
TBLPROPERTIES (
    "skip.header.line.count"= "1",
    "projection.enabled" = "true",
    "projection.region.type" = "enum",
    "projection.region.values" = "eu-west-1",
    "projection.day.type" = "date",
    "projection.day.range" = "2025/08/07,NOW",
    "projection.day.format" = "yyyy/MM/dd",
    "storage.location.template" = "s3://my-network-firewall-logs-bucket/AWSLogs/123456789012/network-firewall/alert/${region}/Test-SMTP/${day}/"
)
```

---

## Top Alert Signatures Triggered (Most Frequent Threats)

```sql
SELECT
  event.alert.signature,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.alert.signature
ORDER BY alert_count DESC
LIMIT 20;
```

## Top Blocked Hostnames (Malicious or Denylisted Sites)

```sql
SELECT
  event.tls.sni,
  COUNT(*) AS blocked_count
FROM table_nfalert
WHERE event.alert.action = 'blocked'
GROUP BY event.tls.sni
ORDER BY blocked_count DESC
LIMIT 20;
```

## Alerted Source IPs (Potentially Compromised Hosts)

```sql
SELECT
  event.src_ip,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.src_ip
ORDER BY alert_count DESC
LIMIT 20;
```

## Top Destination Ports in Alert Logs

```sql
SELECT
  event.dest_port,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.dest_port
ORDER BY alert_count DESC
LIMIT 20;
```

## Investigate Blocked Attempts to Specific Domains

```sql
SELECT
  event.timestamp,
  event.src_ip,
  event.tls.sni,
  event.alert.signature
FROM table_nfalert
WHERE event.alert.signature = 'not matching any TLS allowlisted FQDNs'
  AND event.tls.sni = 'ssm.eu-west-1.amazonaws.com'
ORDER BY event.timestamp DESC
LIMIT 20;
```

## Alert Counts by Action (Allowed, Blocked, etc.)

```sql
SELECT
  event.alert.action,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.alert.action
ORDER BY alert_count DESC;
```

## View All Recent Alerts With Key Details

```sql
SELECT
  event.timestamp,
  event.src_ip,
  event.src_port,
  event.dest_ip,
  event.dest_port,
  event.proto,
  event.alert.signature,
  event.alert.action,
  event.verdict.action,
  firewall_name
FROM table_nfalert
ORDER BY event.timestamp DESC
LIMIT 10;
```

## View All Recent Alerts With Specific Action

```sql
SELECT
  event.timestamp,
  event.src_ip,
  event.src_port,
  event.dest_ip,
  event.dest_port,
  event.proto,
  event.alert.signature,
  event.alert.action
FROM table_nfalert
WHERE event.alert.action = 'blocked'
ORDER BY event.timestamp DESC
LIMIT 10;
```

---

## Time Filtering Examples

Filter for events on a specific day:

```sql
WHERE date_trunc('day', from_iso8601_timestamp(event.timestamp)) = DATE '2023-05-15'
```

Filter for events within a specific time range:

```sql
WHERE from_iso8601_timestamp(event.timestamp) BETWEEN TIMESTAMP '2023-05-15 12:00:00' AND TIMESTAMP '2023-05-15 13:00:00'
```

Filter for events during a specific hour range:

```sql
WHERE hour(from_iso8601_timestamp(event.timestamp)) BETWEEN 9 AND 17
```
