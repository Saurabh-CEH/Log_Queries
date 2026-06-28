# Network Firewall Netflow Logs - CloudWatch Queries

## Total Bytes by Firewall Name or Availability Zone

```
fields @timestamp, firewall_name, availability_zone, event.netflow.bytes
| stats sum(event.netflow.bytes) as TotalBytes by firewall_name, availability_zone
```

## Top Traffic by Source/Destination IP (Sorted by Bytes)

```
fields @timestamp,
       firewall_name,
       availability_zone,
       event.src_ip,
       event.dest_ip,
       event.netflow.bytes
| sort by event.netflow.bytes desc
| limit 10
```

## Total Bytes by Source and Destination IP Pairs

```
fields @timestamp,
       availability_zone,
       event.flow_id,
       event.src_ip,
       event.dest_ip,
       event.netflow.bytes
| stats sum(event.netflow.bytes) as TotalBytes,
        count(*) as FlowCount
  by event.src_ip, event.dest_ip, availability_zone
| sort by TotalBytes desc
| limit 10
```

## Top Source IP Addresses

```
fields @timestamp, event.src_ip as src_ip
| stats count(*) as flow_count by src_ip
| sort flow_count desc
| limit 20
```

## Top Destination IP Addresses

```
fields @timestamp, event.dest_ip as dest_ip
| stats count(*) as flow_count by dest_ip
| sort flow_count desc
| limit 20
```

## Traffic Distribution by Protocol

```
fields @timestamp, event.proto as protocol
| stats count(*) as flow_count by protocol
| sort flow_count desc
```

## Top Source to Destination Pairs

```
fields @timestamp, event.src_ip, event.dest_ip
| stats count(*) as flow_count by event.src_ip, event.dest_ip
| sort flow_count desc
| limit 10
```

## Bytes Transferred Summary

```
fields @timestamp, event.src_ip, event.dest_ip, event.netflow.bytes
| stats sum(event.netflow.bytes) as total_bytes by event.src_ip, event.dest_ip
| sort total_bytes desc
| limit 20
```

## Traffic Filter for Specific Source or Destination Port

```
fields @timestamp, event.src_ip, event.src_port, event.dest_ip, event.dest_port, event.proto, event.flow_id
| filter event.dest_port = 22
  and event.dest_ip like '172.31.'
| sort @timestamp desc
| limit 10
```

## Filter by Specific Flow ID

```
fields @timestamp,
       event.src_ip,
       event.src_port,
       event.dest_ip,
       event.dest_port,
       event.proto,
       event.netflow.pkts,
       event.netflow.bytes
| filter event.flow_id = '437348945150162'
| sort @timestamp desc
| limit 10
```

## Top Source IPs by Traffic Volume

```
fields event.src_ip as source_ip,
       event.netflow.bytes,
       event.netflow.pkts
| stats sum(event.netflow.bytes) as total_bytes,
        sum(event.netflow.pkts) as total_pkts,
        count(*) as flows
  by source_ip
| sort total_bytes desc
| limit 20
```

## Allowed vs Blocked Connections Over Time

```
fields @timestamp, event.netflow.state, event.src_ip, event.dest_ip
| stats count(*) as flow_count,
    count_distinct(event.src_ip) as unique_sources,
    count_distinct(event.dest_ip) as unique_destinations
    by bin(1h) as hourly_bin, event.netflow.state
| sort hourly_bin asc, event.netflow.state asc
```

## Top Destination Ports

```
fields event.dest_port, event.netflow.bytes
| stats count(*) as flow_count,
        sum(event.netflow.bytes) as total_bytes
  by event.dest_port
| sort flow_count desc
| limit 15
```

## List of Flows with Alerts

```
fields event.flow_id,
       event.src_ip,
       event.dest_ip,
       event.src_port,
       event.dest_port,
       event.tcp,
       event.netflow.alerted,
       event.netflow.reason
| filter event.netflow.alerted = true
| sort @timestamp desc
| limit 10
```

## Daily Traffic Trend (All Bytes by Day)

```
fields @timestamp, event.netflow.bytes, event.netflow.pkts
| stats sum(event.netflow.bytes) as total_bytes,
        avg(event.netflow.bytes) as avg_bytes,
        sum(event.netflow.pkts) as total_packets,
        count(*) as total_flows
    by bin(24h) as day
| sort day asc
```

## TCP Flag Usage Analysis

```
fields event.tcp.tcp_flags
| stats count(*) as flag_count
  by event.tcp.tcp_flags
| sort flag_count desc
| limit 10
```

## Top Applications by Protocol

```
fields event.app_proto, event.netflow.bytes
| filter ispresent(event.app_proto) 
    and not isblank(event.app_proto)
| stats count(*) as flow_count,
        sum(event.netflow.bytes) as total_bytes
    by event.app_proto
| sort total_bytes desc
| limit 10
```

## Identify Flows with Asymmetric Routing Symptoms

```
fields event.flow_id,
       event.src_ip,
       event.dest_ip,
       event.src_port,
       event.dest_port,
       event.tcp.syn,
       event.tcp.ack,
       event.tcp.fin
| stats sum(if(event.tcp.syn = true, 1, 0)) as syn_count,
        sum(if(event.tcp.ack = true, 1, 0)) as ack_count,
        count(*) as event_count
  by event.flow_id, event.src_ip, event.dest_ip, event.src_port, event.dest_port,
     event.tcp.syn, event.tcp.ack, event.tcp.fin
| filter syn_count > 0 and ack_count = 0
| sort event_count desc
```

## Detect Flows with Frequent State Drops or Resets

```
fields event.netflow.state,
       event.netflow.reason
| filter event.netflow.state = 'dropped' or event.tcp.rst = true
| stats count(*) as occurrences
  by event.netflow.state, event.netflow.reason
| sort occurrences desc
```

## Traffic with Unusual or Unexpected Protocols

```
fields event.app_proto, event.netflow.bytes
| stats count(*) as flow_count,
        sum(event.netflow.bytes) as total_bytes
  by event.app_proto
| filter not(event.app_proto in ['http', 'https', 'dns', 'smtp', 'tls', 'ftp'])
| sort total_bytes desc
```

## Flow Age and Stale Sessions

```
fields event.src_ip,
       event.dest_ip,
       event.netflow.age
| stats max(event.netflow.age) as max_age,
        count(*) as num_flows
  by event.src_ip, event.dest_ip
| filter max_age > 600
| sort max_age desc
| limit 25
```
