# VPC Flow Log Queries

CloudWatch Logs Insights and Athena queries for analyzing VPC Flow Logs.

## Files

| File | Description |
|------|-------------|
| [Default_Format_CW.md](./Default_Format_CW.md) | CloudWatch queries for default VPC flow log format |
| [Custom_Format_CW.md](./Custom_Format_CW.md) | CloudWatch queries for custom VPC flow log format |
| [Athena.md](./Athena.md) | Athena table creation and queries for VPC flow logs |
| [NAT_GW_CW_and_Athena.md](./NAT_GW_CW_and_Athena.md) | CloudWatch and Athena queries for NAT Gateway traffic analysis |

## Overview

- **Default Format** - Queries using standard VPC flow log fields (srcAddr, dstAddr, action, bytes, packets, etc.)
- **Custom Format** - Queries leveraging custom fields like instanceId, vpcId, subnetId, and AWS service information
- **NAT Gateway** - Specialized queries to identify top talkers through NAT Gateways and analyze upload/download traffic

## Sample Use Cases

- Identify top talkers and byte transfers
- Detect rejected connections to critical ports (SSH, RDP, DB)
- Monitor for potential data exfiltration (large data transfers)
- Analyze traffic by protocol and port
- Track NAT Gateway traffic patterns and costs
