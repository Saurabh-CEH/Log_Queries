# Network Firewall Alert Logs - CloudWatch Queries

## Top Alert Signatures Triggered (Most Frequent Threats)

```
fields @timestamp, event.alert.signature, event.src_ip, event.dest_ip
| stats count() as alert_count by event.alert.signature
| sort alert_count desc
| limit 20
```

## Top Blocked Hostnames (Malicious or Denylisted Sites)

```
fields @timestamp, event.tls.sni, event.alert.signature
| filter event.alert.action = "blocked"
| stats count() as blocked_count by event.tls.sni
| sort blocked_count desc
| limit 20
```

## Alerted Source IPs (Potentially Compromised Hosts)

```
fields @timestamp, event.src_ip, event.alert.signature
| stats count() as alert_count by event.src_ip
| sort alert_count desc
| limit 20
```

## Top Destination Ports in Alert Logs

```
fields @timestamp, event.dest_port, event.alert.signature
| stats count() as alert_count by event.dest_port
| sort alert_count desc
| limit 20
```

## Investigate Blocked Attempts to Specific Domains

```
fields @timestamp, event.src_ip, event.tls.sni, event.alert.signature
| filter event.alert.signature = "not matching any TLS allowlisted FQDNs"
  and event.tls.sni = "ssm.eu-west-1.amazonaws.com"
| sort @timestamp desc
| limit 20
```

## Alert Counts by Action (Allowed, Blocked, etc.)

```
fields @timestamp, event.alert.action
| stats count() as alert_count by event.alert.action
| sort alert_count desc
```

## View All Recent Alerts With Key Details

```
fields @timestamp, event.src_ip, event.src_port, event.dest_ip, event.dest_port, event.proto, event.alert.signature, event.alert.action
| sort @timestamp desc
| limit 10
```

## View All Recent Alerts With Specific Action

```
fields @timestamp, event.src_ip, event.src_port, event.dest_ip, event.dest_port, event.proto, event.alert.signature, event.alert.action
| filter event.alert.action = 'blocked'
| sort @timestamp desc
| limit 10
```
