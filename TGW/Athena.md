Create Database

CREATE DATABASE tgwlogs;

Create Table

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
LOCATION 's3://tgw-flow-logs-all-to-s3/AWSLogs/593664021363/vpcflowlogs/eu-west-1'
TBLPROPERTIES
(
"skip.header.line.count"="1",
"projection.enabled" = "true",
"projection.accid.type" = "enum",
"projection.accid.values" = "593664021363",
"projection.region.type" = "enum",
"projection.region.values" = "eu-west-1",
"projection.day.type" = "date",
"projection.day.range" = "2025/08/07,NOW",
"projection.day.format" = "yyyy/MM/dd",
"storage.location.template" = "s3://tgw-flow-logs-all-to-s3/AWSLogs/593664021363/vpcflowlogs/eu-west-1/${day}/"
)




Below query provides the output for source/destination that don’t have route in TGW route table.
	• When there is no route in TGW route table packetslostnoroute value is not “0”
	• When there is route in TGW route table, packetslostnoroute value is 0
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
 
 
 
The below query provides an output when there is a route pointing to a blackhole.
	• When destination ip route state is blackhole, packetsLostBlackhole value is not “0”
	• When there is proper route, packetsLostBlackhole is 0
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
 
 
 
 
Below query finds top data transfer by TGW Attachment.
SELECT tgwpairattachmentid,
       SUM(bytes) AS data_transferred
FROM tgw_flow_logs
GROUP BY tgwpairattachmentid
ORDER BY data_transferred DESC
LIMIT 10;
 
 
Below Query will help find top data transfer from TGW attachment including source and destination information.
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
 
 
 
 
Below Query provides Data transfer between source vpc and destination vpc
SELECT tgwsrcvpcid,
       tgwdstvpcid,
       SUM(bytes) AS total_transferred
FROM tgw_flow_logs
GROUP BY tgwsrcvpcid, tgwdstvpcid
ORDER BY total_transferred DESC;
 
 
 
 
 
Traffic Trend Over Time (per day)
SELECT date_trunc('day', from_unixtime(start)) AS day,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY date_trunc('day', from_unixtime(start))
ORDER BY total_bytes DESC;
 
 
 
 
Traffic by Protocol
SELECT protocol,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY protocol
ORDER BY total_bytes DESC;
 
 
 
 
Top Receivers (Destination IPs)
SELECT dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
 
 
 
 
Top Talkers (Source IPs)
SELECT srcaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY srcaddr
ORDER BY total_bytes DESC
LIMIT 10;
 
 
 
 
Traffic Volume by Source and Destination IPs
SELECT srcaddr,
       dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 20;
 
 
 
 
Identify traffic flows between VPCs in different AWS accounts:
SELECT tgwsrcvpcaccountid,
       tgwdstvpcaccountid,
       SUM(bytes) AS total_bytes,
       SUM(packets) AS total_packets
FROM tgw_flow_logs
GROUP BY tgwsrcvpcaccountid, tgwdstvpcaccountid
ORDER BY total_bytes DESC
LIMIT 20;
 
 
 
 
Analyze traffic flows by flow direction to understand ingress and egress traffic patterns:
SELECT flowdirection,
       srcaddr,
       dstaddr,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY flowdirection, srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 20;
 
 
 
 
 
Drill down on specific Transit Gateway attachments to analyze traffic per attachment:
SELECT tgwattachmentid,
       SUM(bytes) AS total_bytes,
       SUM(packets) AS total_packets
FROM tgw_flow_logs
GROUP BY tgwattachmentid
ORDER BY total_bytes DESC
LIMIT 10;
 
 
 
 
View TCP flags distribution to identify suspicious or abnormal TCP traffic:
SELECT tcpflags,
       SUM(bytes) AS total_bytes
FROM tgw_flow_logs
GROUP BY tcpflags
ORDER BY total_bytes DESC
LIMIT 10;
 
 
 
Identify traffic flows between different VPCs (including cross-account) with byte and packet counts:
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
