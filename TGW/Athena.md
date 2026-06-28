# Transit Gateway Flow Logs - Athena Queries

## Create Database

```sql
CREATE DATABASE tgwlogs;
```

## Create Table

```sql
CREATE EXTERNAL TABLE tgw_flow_logs (
    version string,
    resourceType string,
    accountId string,
    tgwId string,
    tgwAttachmentId string,
    tgwSrcVpcAccountId string,
    tgwDstVpcAccountId string,
    tgwSrcVpcId string,
    tgwDstVpcId string,
    tgwSrcSubnetId string,
    tgwDstSubnetId string,
    tgwSrcEni string,
    tgwDstEni string,
    tgwSrcAzId string,
    tgwDstAzId string,
    tgwPairAttachmentId string,
    srcAddr string,
    dstAddr string,
    srcPort int,
    dstPort int,
    protocol string,
    packets bigint,
    bytes bigint,
    start bigint,
    `end` bigint,
    logStatus string,
    type string,
    packetsLostNoRoute bigint,
    packetsLostBlackhole bigint,
    packetsLostMtuExceeded bigint,
    packetsLostTtlExpired bigint,
    tcpFlags bigint,
    region string,
    flowDirection string,
    pktSrcAwsService string,
    pktDstAwsService string
)
PARTITIONED BY (day string)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ' '
LOCATION 's3://my-tgw-flow-logs-bucket/AWSLogs/123456789012/vpcflowlogs/eu-west-1'
TBLPROPERTIES
(
"skip.header.line.count"="1",
"projection.enabled" = "true",
"projection.accid.type" = "enum",
"projection.accid.values" = "123456789012",
"projection.region.type" = "enum",
"projection.region.values" = "eu-west-1",
"projection.day.type" = "date",
"projection.day.range" = "2025/08/07,NOW",
"projection.day.format" = "yyyy/MM/dd",
"storage.location.template" = "s3://my-tgw-flow-logs-bucket/AWSLogs/123456789012/vpcflowlogs/eu-west-1/${day}/"
)
```

---

## Detect Traffic with No Route in TGW Route Table

> - When there is no route in TGW route table packetslostnoroute value is not "0"
> - When there is route in TGW route table, packetslostnoroute value is 0

```sql
SELECT from_unixtime(start) AS start_time,
       tgwid,
       tgwattachmentid,
       tgwsrcvpcid,
       srcaddr,
	  srcport,
       dstaddr,
       dstport,
       packetslostnoroute
FROM tgw_flow_logs
WHERE packetslostnoroute <> 0
ORDER BY start DESC
LIMIT 10;
```

## Detect Traffic Pointing to a Blackhole Route

> - When destination ip route state is blackhole, packetsLostBlackhole value is not "0"
> - When there is proper route, packetsLostBlackhole is 0

```sql
SELECT tgwid,
       tgwattachmentid,
       tgwsrcvpcid,
       srcaddr,
       dstaddr,
       srcport,
       dstport,
       packetslostblackhole
FROM tgw_flow_logs
WHERE packetslostblackhole <> 0
ORDER BY start DESC
LIMIT 10;
```

## Top Data Transfer by TGW Attachment

```sql
SELECT tgwpairattachmentid,
       SUM(bytes) AS data_transferred
FROM tgw_flow_logs
GROUP BY tgwpairattachmentid
ORDER BY data_transferred DESC
LIMIT 10;
```

## Top Data Transfer by TGW Attachment (with Source and Destination)

```sql
SELECT srcaddr,
       dstaddr,
       tgwpairattachmentid,
       tgwdstvpcaccountid,
       tgwdstvpcid,
       SUM(bytes) AS data_transferred
FROM tgw_flow_logs
GROUP BY srcaddr, dstaddr, tgwpairattachmentid, tgwdstvpcaccountid, tgwdstvpcid
ORDER BY data_transferred DESC
LIMIT 10;
```

## Data Transfer Between Source VPC and Destination VPC

```sql
SELECT tgwsrcvpcid,
       tgwdstvpcid,
       SUM(bytes) AS total_transferred
FROM tgw_flow_logs
GROUP BY tgwsrcvpcid, tgwdstvpcid
ORDER BY total_transferred DESC;
```

## Traffic Trend Over Time (per Day)

```sql
SELECT date_trunc('day', from_unixtime(start)) AS day,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY date_trunc('day', from_unixtime(start))
ORDER BY total_bytes DESC;
```

## Traffic by Protocol

```sql
SELECT protocol,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY protocol
ORDER BY total_bytes DESC;
```

## Top Receivers (Destination IPs)

```sql
SELECT dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

## Top Talkers (Source IPs)

```sql
SELECT srcaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY srcaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

## Traffic Volume by Source and Destination IPs

```sql
SELECT srcaddr,
       dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 20;
```

## Cross-Account VPC Traffic Flows

```sql
SELECT tgwsrcvpcaccountid,
       tgwdstvpcaccountid,
       SUM(bytes) AS total_bytes,
       SUM(packets) AS total_packets
FROM tgw_flow_logs
GROUP BY tgwsrcvpcaccountid, tgwdstvpcaccountid
ORDER BY total_bytes DESC
LIMIT 20;
```

## Traffic by Flow Direction (Ingress/Egress)

```sql
SELECT flowdirection,
       srcaddr,
       dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY flowdirection, srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 20;
```

## Traffic per TGW Attachment

```sql
SELECT tgwattachmentid,
       SUM(bytes) AS total_bytes,
       SUM(packets) AS total_packets
FROM tgw_flow_logs
GROUP BY tgwattachmentid
ORDER BY total_bytes DESC
LIMIT 10;
```

## TCP Flags Distribution

```sql
SELECT tcpflags,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY tcpflags
ORDER BY total_bytes DESC
LIMIT 10;
```

## Cross-VPC Traffic Flows (with Account Details)

```sql
SELECT tgwsrcvpcid,
       tgwdstvpcid,
       tgwsrcvpcaccountid,
       tgwdstvpcaccountid,
       SUM(bytes) AS total_bytes,
       SUM(packets) AS total_packets
FROM tgw_flow_logs
GROUP BY tgwsrcvpcid, tgwdstvpcid, tgwsrcvpcaccountid, tgwdstvpcaccountid
ORDER BY total_bytes DESC
LIMIT 20;
```
