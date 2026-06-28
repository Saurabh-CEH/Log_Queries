# Route 53 Log Queries

CloudWatch Logs Insights and Athena queries for analyzing Route 53 DNS query logs.

## Files

| File | Description |
|------|-------------|
| [HZ_Query_Logging.md](./HZ_Query_Logging.md) | CloudWatch queries for Hosted Zone DNS query logging |
| [VPC_Query_Logging_CW.md](./VPC_Query_Logging_CW.md) | CloudWatch queries for VPC Resolver query logging |
| [VPC_Query_Logging_Athena.md](./VPC_Query_Logging_Athena.md) | Athena table creation and queries for VPC Resolver query logs |

## Overview

- **Hosted Zone Query Logging** - Logs queries that Route 53 responds to for public hosted zones (edge location, resolver IP, response code, query type)
- **VPC Query Logging** - Logs DNS queries made by resources within a VPC through Route 53 Resolver (includes firewall actions, source IPs, and answer records)

## Sample Use Cases

- Identify top queried domains and DNS query patterns
- Monitor DNS Firewall blocks and alerts
- Detect DNS tunneling and data exfiltration attempts
- Track NXDOMAIN and SERVFAIL responses
- Analyze query volume per VPC and per endpoint
