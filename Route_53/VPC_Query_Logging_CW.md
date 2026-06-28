# Route 53 VPC Query Logging - CloudWatch Queries

## DNS Query Count per 5 Minutes

```
fields @timestamp, @message, @logStream, @log
| stats count(*) as count by bin(5m)
| sort desc
```

## DNS Queries per Second per Endpoint

> Can use CW Metrics to see this per RNI id

```
fields query_timestamp, query_name
| filter srcids.resolver_endpoint='rslvr-out-43d3f66317264e3a9'
| stats count(query_name) as QPS by query_timestamp
| sort QPS desc
```

## Filter by VPC ID

```
fields @timestamp, vpc_id, srcids.instance, query_name, rcode
| filter vpc_id = 'vpc-0151544ea6fffc541'
| limit 10
```

## Filter Blocked Queries by VPC ID and Source Instance

```
fields @timestamp, vpc_id, srcids.instance, query_name, rcode, firewall_rule_group_id, firewall_domain_list_id
| filter vpc_id = 'vpc-0151544ea6fffc541' and firewall_rule_action = "BLOCK"
| limit 10Co
```

## Total DNS Queries by VPC

```
fields vpc_id
| stats count() as total_queries by vpc_id
| sort total_queries desc
| limit 20
```

## Top Queried Domains Per VPC

```
fields vpc_id, query_name
| stats count() as query_count by vpc_id, query_name
| sort query_count desc
| limit 50
```

## NXDOMAIN Responses Per VPC

```
fields vpc_id, rcode
| filter rcode = "NXDOMAIN"
| stats count() as nxdomain_count by vpc_id
| sort nxdomain_count desc
```

## Query Volume Trending Over Time per VPC

```
fields vpc_id, @timestamp
| stats count() as query_count by vpc_id, bin(1h)
| sort vpc_id asc
```

## Top Query Types per VPC

```
fields vpc_id, query_type
| stats count() as query_count by vpc_id, query_type
| sort vpc_id asc, query_count desc
```

## Most Common Failures per VPC

```
fields vpc_id, rcode
| filter rcode != "NOERROR"
| stats count() as failure_count by vpc_id, rcode
| sort vpc_id asc, failure_count desc
```

## Top 10 Most Queried Domains

```
stats count(*) as numRequests by query_name
| sort numRequests desc
| limit 10
```

## Top 10 Clients Making the Most DNS Requests

```
stats count(*) as numRequests by srcaddr, vpc_id
| sort numRequests desc
| limit 10
```

## DNS Queries Blocked by DNS Firewall

```
filter firewall_rule_action = "BLOCK"
| stats count(*) as numBlocked by query_name
| sort numBlocked desc
| limit 10
```

## Spot SERVFAIL and NXDOMAIN Failures

```
filter rcode in ["SERVFAIL", "NXDOMAIN"]
| stats count(*) by query_name, rcode
| sort query_name, rcode desc
| limit 10
```

## Track DNS Firewall Alerts (Not Just Blocks)

```
filter firewall_rule_action = "ALERT"
| stats count(*) as numAlerts by query_name
| sort numAlerts desc
| limit 10
```

## Identify Most Common Blocked Domain Lists

```
filter firewall_rule_action = "BLOCK"
| stats count(*) as blockCount by firewall_domain_list_id
| sort blockCount desc
| limit 10
```

## Identify Queries from Suspicious Endpoints

```
filter srcaddr != "172.31."
| stats count (*) by srcaddr, query_name
| sort srcaddr, query_name desc
| limit 10
```

## Domains Frequently Responding with Errors

```
filter rcode in ["SERVFAIL", "REFUSED", "FORMERR"]
| stats count(*) as errorCount by query_name, rcode
| sort errorCount desc
| limit 20
```

## Client IPs Triggering Firewall Blocks Most Frequently

```
filter firewall_rule_action = "BLOCK"
| stats count(*) as blockCount by srcaddr
| sort blockCount desc
| limit 10
```

## Count of Queries by DNS Record Type

```
stats count(*) as numRequests by query_type
| sort numRequests desc
```

## Find Domains Always Blocked by Firewall

```
filter firewall_rule_action = "BLOCK"
| stats count(*) as totalBlocks, count_distinct(srcaddr) as uniqueClients by query_name
| sort totalBlocks desc
| limit 20
```

## Detect DNS Tunneling and Data Exfiltration

> DNS tunneling often generates high volumes of queries or queries with unusual domain patterns (e.g., long, random subdomains):

```
stats count_distinct(query_name) as uniqueDomains by srcaddr
| sort uniqueDomains desc
| limit 20
```
