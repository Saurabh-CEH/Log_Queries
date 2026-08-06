# Network Firewall Alert and Netflow Combined - CloudWatch Queries

## Query 1: Get 20 Most Recent Entries

```
fields @timestamp, @message
| limit 20
```

## Query 2: Find Records by Source Port

> Source port used by client for a unique 5-tuple TCP connection could be collected from e.g., client-side packet capture and then, used in this query.

```
fields @timestamp, @message
| filter event.src_port = '<srcPort>'
| limit 1000
```

## Query 3: All Stateful Logs (Netflows and Alerts) for a Flow ID

> From Query 2 you could collect flow_id value and use it in this query to obtain all NFW stateful log data for a unique flow_id field value.

```
fields @timestamp, @message
| filter event.flow_id = '<flowID>'
| limit 1000
```

## Query 4: Only Netflows (Not Alerts) for a Flow ID

```
fields @timestamp, @message
| filter event.flow_id = '<flowID>' and event.event_type != 'alert'
| limit 20
```

## Query 5: Search for ICMP Flows

```
fields @timestamp, @message
| filter event.proto = 'ICMP'
| filter event.src_ip or event.dest_ip = '<srcOrDstHostIP>'
#| filter event.src_ip = '<srcHostIP>'
#| filter event.dest_ip = '<dstHostIP>'
#| filter event.flow_id = '<flowID>'
| limit 20
```

## Query 6: Netflows for ICMP Between Specific Client-Server Pair

```
fields @timestamp, @message
| filter event.proto = 'ICMP'
| filter (event.src_ip = '<srcHostIP>' or event.src_ip = '<dstHostIP>') and (event.dest_ip = '<srcHostIP>' or event.dest_ip = '<dstHostIP>')
| filter event.event_type = 'netflow'
| limit 20
```

## Query 7: Blocked ICMP Alerts from a Specific Source IP

```
fields @timestamp, @message
| filter event.proto = 'ICMP'
| filter event.src_ip = '<srcHostIP>'
| filter event.alert.action = 'blocked'
| limit 20
```

## Query 8: Blocked Alerts by Source Port and Signature ID

```
fields @timestamp, @message
| filter event.src_port = '<srcPort>'
| filter event.alert.action = 'blocked'
| filter event.alert.signature_id = '<sidId>'
| limit 20
```

## Query 9: Identify Flow IDs with Single Log Event (Asymmetric Flows)

```
stats count() as count by event.flow_id
| filter count = 1
| display event.flow_id
| sort event.timestamp desc
```

## Query 10: Detect Asymmetric Flows on NFW Rule Level (StreamExceptionPolicy)

> NOTE: Depending on cx rule settings it may result in false-positive matches.
> E.g., if you are allowing all traffic out to anywhere using HTTP/HTTPs.
> AND your EC2s/app for some reason sends requests out
> BUT server does not respond (e.g. due to VPC SG ingress rules silent drop) this will generate only single forward netflow event
> AND will match query.
>
> Use event.proto = 'TCP' to decrease no. of false-positives (StreamExceptionPolicy applies only to TCP anyway).

```
fields @timestamp, @message
| stats count(*) as flows by event.flow_id
| filter (event.proto = 'TCP')
| filter (availability_zone = 'ap-southeast-2b')
| filter (flows = 1)
| sort @timestamp desc
```

> **ADDITIONAL NOTE:**
> - Usually, if StreamExceptionPolicy spike is due to let's say asymmetric flows on NFW rule level stateful PacketsDropped should also equally increase.
> - Also, as per my past tests, StreamExceptionPolicy non-zero DPs should not happen for asymmetric routing on e.g., TGW level - bypass on forward path. As NFW GWLB Big Mac will drop it on the return.
> - In case of TGW level bypass on return path I also did not see this increment the StreamExceptionPolicy metric.

## Query 11: Search Netflows/Alerts Between Specific Server IPs and Client IP Range

```
fields @timestamp, @message
| filter (event.dest_ip in ['<dstHostIP1>','<dstHostIP2>','<dstHostIP3>'] and event.src_ip like '<srcHostIPIPrangeEg:10.101.>') or (event.src_ip in ['<dstHostIP1>','<dstHostIP2>','<dstHostIP3>'] and event.dest_ip like '<srcHostIPIPrangeEg:10.101.>')
# Example with actual IPs and IP range:
#| filter (event.dest_ip in ['13.210.200.195','52.62.241.241','3.105.128.39'] and event.src_ip like '10.101.') or (event.src_ip in ['13.210.200.195','52.62.241.241','3.105.128.39'] and event.dest_ip like '10.101.')
| display event.flow_id, event.event_type, event.alert.action, event.verdict.action, event.alert.signature, event.alert.signature_id, event.proto, event.app_proto, event.src_ip, event.src_port, event.dest_ip, event.dest_port
| limit 2000
```

## Query 12: Top 10 Byte Transfers by Source and Destination IP

```
stats sum(event.netflow.bytes) as bytesTransferred by event.src_ip, event.dest_ip
| sort bytesTransferred  desc
| limit 10
```

## Query 13: Custom VPC Flow Logs for NFW GWLBe ENI

> See:
> - [1] https://tiny.amazon.com/lnhnb7eb/wamazbinviewAmazSaleDeveInte | NFW FAQ - HOW TO QUERY VPC FLOW LOGS TO DETERMINE IF FIREWALL ENDPOINT ENI DROPPED ANY TRAFFIC (NO DROPS)
> - [2] https://guide.aws.dev/articles/ARH4Ncr5qiREiTygxxPw5TcA | AWS Network Firewall Logging - VPC Flow Logs section has another example of a query which can achieve the same goal

## Query 14: Summary of Domain Names via TLS Traffic Through Firewall

```
stats count () as Count by event.tls.sni as SNI | filter event.verdict.action = "alert" | sort Count desc | limit 100
```

## Query 15: CW filter that can be used where we parse the ARN to rulegroup name for easier analysis for dropped traffic:
```
fields firewall_name as FW, availability_zone as AZ, event.alert.signature_id as SigID, event.timestamp as Time, event.app_proto as App_Proto, event.src_ip as Src_IP, event.src_port as Src_Port, event.event_type as Type, event.alert.severity as Sev, event.alert.signature as Signature, event.verdict.action as Final_Verdict, event.flow_id as Flow_ID, event.dest_ip as Dst_IP, event.dest_port as Dst_Port, event.proto as Protocol, event.tls.sni as TLS_SNI, event.http.hostname as Host
| parse event.aws_metadata.resource_arn "stateful-rulegroup/*" as RuleGroupName
| display TLS_SNI, Host, SigID, RuleGroupName, Flow_ID, Final_Verdict, Time, Src_IP, Src_Port, Dst_IP, Dst_Port, Protocol, Signature
| sort @timestamp desc
| filter Final_Verdict = "drop"
```