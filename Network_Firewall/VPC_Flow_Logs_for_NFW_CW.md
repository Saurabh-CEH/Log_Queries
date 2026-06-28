# VPC Flow Logs for Network Firewall - CloudWatch Queries

> Understanding flow direction through NFW ENI:
> ```
> 1st flow record --> NFW ENI --> 2nd flow record
> 3rd flow record <-- NFW ENI <-- 4th flow record
> ```

---

## Client ENI - Custom VPC Flow Logs

**CloudWatch Logs Insights**
- region: ap-southeast-2
- log-group-names: /anf-cm-pkkamin/VPCFlowLogs
- start-time: 2023-05-17T10:25:00.000Z
- end-time: 2023-05-17T10:34:59.000Z

```
#Retrieve latest custom VPC Flow Logs
parse @message "* * * * * * * * * * * * * * * * *" as version, interface_id, srcaddr, pkt_srcaddr, dstaddr, pkt_dstaddr, srcport, dstport, protocol, tcp_flags, packets, bytes, start, end, action, flow_direction, log_status
| filter interface_id = "eni-053ecbc4d455978a4"
| filter (srcport = "60002" and dstport = "443") or (srcport = "443" and dstport = "60002")
| filter protocol = "6"
```

**Sample Output:**

| version | interface_id | srcaddr | pkt_srcaddr | dstaddr | pkt_dstaddr | srcport | dstport | protocol | tcp_flags | packets | bytes | start | end | action | flow_direction | log_status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | eni-053ecbc4d455978a4 | 52.64.255.220 | 52.64.255.220 | 10.0.0.58 | 10.0.0.58 | 443 | 60002 | 6 | 19 | 8 | 2558 | 1684319195 | 1684319254 | ACCEPT | ingress | OK |
| 5 | eni-053ecbc4d455978a4 | 10.0.0.58 | 10.0.0.58 | 52.64.255.220 | 52.64.255.220 | 60002 | 443 | 6 | 7 | 11 | 1341 | 1684319195 | 1684319254 | ACCEPT | egress | OK |

---

## NFW ENIs - Custom VPC Flow Logs

**CloudWatch Logs Insights**
- region: ap-southeast-2
- log-group-names: /anf-cm-pkkamin/VPCFlowLogs
- start-time: 2023-05-17T10:25:00.000Z
- end-time: 2023-05-17T10:34:59.000Z

```
#Retrieve latest custom VPC Flow Logs
parse @message "* * * * * * * * * * * * * * * * *" as version, interface_id, srcaddr, pkt_srcaddr, dstaddr, pkt_dstaddr, srcport, dstport, protocol, tcp_flags, packets, bytes, start, end, action, flow_direction, log_status
# NFW Endpoint ENI IDs
| filter interface_id = "eni-0489d2d3e882d5c7e" or interface_id = "eni-0a9e6318be35730f3" 
# Client EC2 ENI ID
#| filter interface_id = "eni-053ecbc4d455978a4"
| filter (srcport = "60002" and dstport = "443") or (srcport = "443" and dstport = "60002")
| filter protocol = "6"
```

**Sample Output:**

| version | interface_id | srcaddr | pkt_srcaddr | dstaddr | pkt_dstaddr | srcport | dstport | protocol | tcp_flags | packets | bytes | start | end | action | flow_direction | log_status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | eni-0489d2d3e882d5c7e | 10.0.0.58 | 10.0.0.58 | 100.64.0.96 | 52.64.255.220 | 60002 | 443 | 6 | 7 | 11 | 1341 | 1684319215 | 1684319239 | ACCEPT | ingress | OK |
| 5 | eni-0489d2d3e882d5c7e | 100.64.0.96 | 10.0.0.58 | 52.64.255.220 | 52.64.255.220 | 60002 | 443 | 6 | 7 | 11 | 1341 | 1684319251 | 1684319268 | ACCEPT | egress | OK |
| 5 | eni-0489d2d3e882d5c7e | 52.64.255.220 | 52.64.255.220 | 100.64.0.96 | 10.0.0.58 | 443 | 60002 | 6 | 19 | 8 | 2558 | 1684319285 | 1684319315 | ACCEPT | ingress | OK |
| 5 | eni-0489d2d3e882d5c7e | 100.64.0.96 | 52.64.255.220 | 10.0.0.58 | 10.0.0.58 | 443 | 60002 | 6 | 19 | 8 | 2558 | 1684319269 | 1684319293 | ACCEPT | egress | OK |

**Corresponding NFW Netflow - FORWARD:**

```json
{"firewall_name":"ANCMFirewallTwoZones-anf-cm-pkkamin","availability_zone":"ap-southeast-2b","event_timestamp":"1684319400","event":{"tcp":{"tcp_flags":"1f","syn":true,"fin":true,"rst":true,"psh":true,"ack":true},"app_proto":"tls","src_ip":"10.0.0.58","src_port":60002,"netflow":{"pkts":11,"bytes":1341,"start":"2023-05-17T10:27:14.816815+0000","end":"2023-05-17T10:27:14.835666+0000","age":0,"min_ttl":253,"max_ttl":253},"event_type":"netflow","flow_id":405830050674351,"dest_ip":"52.64.255.220","proto":"TCP","dest_port":443,"timestamp":"2023-05-17T10:30:00.648470+0000"}}
```

**Corresponding NFW Netflow - RETURN:**

```json
{"firewall_name":"ANCMFirewallTwoZones-anf-cm-pkkamin","availability_zone":"ap-southeast-2b","event_timestamp":"1684319400","event":{"tcp":{"tcp_flags":"1b","syn":true,"fin":true,"psh":true,"ack":true},"app_proto":"tls","src_ip":"52.64.255.220","src_port":443,"netflow":{"pkts":8,"bytes":2558,"start":"2023-05-17T10:27:14.816815+0000","end":"2023-05-17T10:27:14.835666+0000","age":0,"min_ttl":245,"max_ttl":253},"event_type":"netflow","flow_id":405830050674351,"dest_ip":"10.0.0.58","proto":"TCP","dest_port":60002,"timestamp":"2023-05-17T10:30:00.648512+0000"}}
```

---

## NAT GW ENI - Custom VPC Flow Logs

**CloudWatch Logs Insights**
- region: ap-southeast-2
- log-group-names: /anf-cm-pkkamin/VPCFlowLogs
- start-time: 2023-05-17T10:25:00.000Z
- end-time: 2023-05-17T10:34:59.000Z

```
#Retrieve latest custom VPC Flow Logs
parse @message "* * * * * * * * * * * * * * * * *" as version, interface_id, srcaddr, pkt_srcaddr, dstaddr, pkt_dstaddr, srcport, dstport, protocol, tcp_flags, packets, bytes, start, end, action, flow_direction, log_status
# NFW Endpoint ENI IDs
#| filter interface_id = "eni-0489d2d3e882d5c7e" or interface_id = "eni-0a9e6318be35730f3" 
# Client EC2 ENI ID
#| filter interface_id = "eni-053ecbc4d455978a4"
# NAT GW ENI ID
| filter interface_id = "eni-04a711b15a5d6880b" 
| filter srcaddr in ["172.17.0.201", "52.64.255.220", "10.0.0.58"] and dstaddr in ["172.17.0.201", "52.64.255.220", "10.0.0.58"]
| filter (srcport = "443" or dstport = "443")
| filter protocol = "6"
| sort start desc
```

**Sample Output:**

| version | interface_id | srcaddr | pkt_srcaddr | dstaddr | pkt_dstaddr | srcport | dstport | protocol | tcp_flags | packets | bytes | start | end | action | flow_direction | log_status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | eni-057d05f9222646f5a | 10.0.0.58 | 10.0.0.58 | 172.17.0.201 | 52.64.255.220 | 60002 | 443 | 6 | 7 | 11 | 1341 | 1684319237 | 1684319258 | ACCEPT | ingress | OK |
| 5 | eni-057d05f9222646f5a | 172.17.0.201 | 172.17.0.201 | 52.64.255.220 | 52.64.255.220 | 37971 | 443 | 6 | 7 | 11 | 1341 | 1684319266 | 1684319288 | ACCEPT | egress | OK |
| 5 | eni-057d05f9222646f5a | 52.64.255.220 | 52.64.255.220 | 172.17.0.201 | 172.17.0.201 | 443 | 37971 | 6 | 19 | 8 | 2558 | 1684319264 | 1684319280 | ACCEPT | ingress | OK |
| 5 | eni-057d05f9222646f5a | 172.17.0.201 | 52.64.255.220 | 10.0.0.58 | 10.0.0.58 | 443 | 60002 | 6 | 19 | 8 | 2558 | 1684319294 | 1684319300 | ACCEPT | egress | OK |

---

## Detect TCP Reset Due to StreamExceptionPolicy REJECT

> Client-side test outputs showing connection refused (TCP Reset) due to StreamExceptionPolicy set to REJECT and asymmetric firewall rules setup.
> - SRC 172.31.15.113: 52.64.255.220 EC2 Source Port 36580
> - DST 10.0.10.37:54.66.244.215 (Destination) Port 22

```
fields @timestamp, @message, @logStream, @log
# NOTE: Use Discovered fields to validate the field name (otherwise, query search will not match/display any log data)
# NFW Firewall ENI IDs
# NFW that processed the request was eni-0196734f47c298fff 10.0.0.191
| filter interfaceId = "eni-0196734f47c298fff" or interfaceId = "eni-0575424a8f8671afb" 
| filter (srcPort = "36580" and dstPort = "22") or (srcPort = "22" and dstPort = "36580")
| filter protocol = "6"
| display azId, interfaceId, srcAddr, pktSrcAddr, srcPort, dstAddr, pktDstAddr, dstPort, protocol, tcpFlags, packets, bytes, flowDirection, trafficPath, action, logStatus, start, end
| sort @timestamp desc
| limit 10000
```

---

## Template: Identify Packets for a 3-Tuple Connection Through Intermediary Appliance

> Identify packets both directions for a particular 3-tuple connection (srcPort, dstPort and protocol) processed by a particular intermediary appliance ENI(s) such as TGW or NFW.

> **NOTES:**
> - Use Discovered fields to validate the field name (otherwise, query search will not match/display any log data).
> - Please ensure selected query time frame has correct start, end time and timezone.
> - Exporting to CSV file allows for local filtering using cat, grep, awk etc. as well as EXCEL. But contains no details on executed query or selected start/end period (only in markdown).
> - When exporting to a CSV file/markdown comment out the line with keyword 'display' unless you are confident that fields specified after display keyword are enough for investigation.

```
fields @timestamp, @message, @logStream, @log
#
# Put intermediary appliance ENI/TGW/NFW Firewall ENI IDs below (one per enabled AZ):
| filter interfaceId = "eni-abc123" or interfaceId = "eni-xyz456" 
# Put source and destination port details that were used in a failed TCP connection below (collected from packet capture): 
| filter (srcPort = "<put-src-port-here>" and dstPort = "<put-dst-port-here>") or (srcPort = "<put-dst-port-here>" and dstPort = "<put-src-port-here>")
| filter protocol = "6"
| display azId, interfaceId, srcAddr, pktSrcAddr, srcPort, dstAddr, pktDstAddr, dstPort, protocol, tcpFlags, packets, bytes, flowDirection, trafficPath, action, logStatus, start, end
| sort @timestamp desc
| limit 10000
```
