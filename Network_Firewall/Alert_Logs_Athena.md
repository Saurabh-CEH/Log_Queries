# Athena table for Alert log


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
LOCATION 's3://nfw-log-check/AWSLogs/593664021363/network-firewall/alert/eu-west-1/Test-SMTP/'
TBLPROPERTIES (
    "skip.header.line.count"= "1",
    "projection.enabled" = "true",
    "projection.region.type" = "enum",
    "projection.region.values" = "eu-west-1",
    "projection.day.type" = "date",
    "projection.day.range" = "2025/08/07,NOW",
    "projection.day.format" = "yyyy/MM/dd",
    "storage.location.template" = "s3://nfw-log-check/AWSLogs/593664021363/network-firewall/alert/${region}/Test-SMTP/${day}/"
)


Top Alert Signatures Triggered (Most Frequent Threats)
SELECT
  event.alert.signature,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.alert.signature
ORDER BY alert_count DESC
LIMIT 20;
 
 
 
 
Top Blocked Hostnames (Malicious or Denylisted Sites)
SELECT
  event.tls.sni,
  COUNT(*) AS blocked_count
FROM table_nfalert
WHERE event.alert.action = 'blocked'
GROUP BY event.tls.sni
ORDER BY blocked_count DESC
LIMIT 20;
 
 
 
Alerted Source IPs (Potentially Compromised Hosts)
SELECT
  event.src_ip,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.src_ip
ORDER BY alert_count DESC
LIMIT 20;
 
 
 
 
Top Destination Ports in Alert Logs
SELECT
  event.dest_port,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.dest_port
ORDER BY alert_count DESC
LIMIT 20;
 
 
 
 
Investigate Blocked Attempts to Specific Domains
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
 
 
 
 
Alert Counts by Action (Allowed, Blocked, etc.)
SELECT
  event.alert.action,
  COUNT(*) AS alert_count
FROM table_nfalert
GROUP BY event.alert.action
ORDER BY alert_count DESC;
 
 
 
 
View All Recent Alerts With Key Details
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
 
 
 
 
View All Recent Alerts With Key Details with specific action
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





# Below mentioned are few examples of how you can filter data based on the time in Athena

# Filter for events that occurred on a specific day
# This query uses the date_trunc function to truncate the event.timestamp field to the nearest day and compares it with a specific date ('2023-05-15' in this case). The WHERE clause filters for events that occurred on May 15, 2023.

WHERE date_trunc('day', from_iso8601_timestamp(event.timestamp)) = DATE '2023-05-15'


# Filter for events that occurred within a specific time range
# This query uses the BETWEEN operator to filter for events that occurred within a specific time range (12:00 PM to 1:00 PM on May 15, 2023 in this case). The from_iso8601_timestamp function is used to convert the event.timestamp string to a timestamp value that can be compared with the TIMESTAMP values.

WHERE from_iso8601_timestamp(event.timestamp) BETWEEN TIMESTAMP '2023-05-15 12:00:00' AND TIMESTAMP '2023-05-15 13:00:00'


# Filter for events that occurred during a specific hour range
# This query uses the hour function to extract the hour component from the event.timestamp field, and filters for events that occurred between 9:00 AM and 5:00 PM, in this case.

WHERE hour(from_iso8601_timestamp(event.timestamp)) BETWEEN 9 AND 17
