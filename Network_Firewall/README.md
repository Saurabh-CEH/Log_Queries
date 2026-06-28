# Network Firewall Log Queries

CloudWatch Logs Insights and Athena queries for analyzing AWS Network Firewall logs.

## Files

| File | Description |
|------|-------------|
| [Alert_Logs_CW.md](./Alert_Logs_CW.md) | CloudWatch queries for Network Firewall alert logs |
| [Alert_Logs_Athena.md](./Alert_Logs_Athena.md) | Athena table creation and queries for alert logs |
| [Netflow_Logs_CW.md](./Netflow_Logs_CW.md) | CloudWatch queries for Network Firewall netflow logs |
| [Netflow_Logs_Athena.md](./Netflow_Logs_Athena.md) | Athena table creation and queries for netflow logs |
| [Alert_and_Netflow_CW.md](./Alert_and_Netflow_CW.md) | Combined CloudWatch queries for both alert and netflow logs |
| [VPC_Flow_Logs_for_NFW_CW.md](./VPC_Flow_Logs_for_NFW_CW.md) | VPC Flow Log queries specific to Network Firewall ENIs |

## Overview

- **Alert Logs** - Capture IDS/IPS rule matches, blocked/allowed actions, TLS inspection events, and threat signatures
- **Netflow Logs** - Capture connection-level flow data including bytes, packets, TCP flags, protocols, and session states
- **VPC Flow Logs for NFW** - VPC Flow Logs filtered for Network Firewall endpoint ENIs to verify traffic processing and identify drops

## Sample Use Cases

- Identify top triggered alert signatures and blocked domains
- Analyze traffic volume by source/destination IP pairs
- Detect asymmetric routing symptoms
- Investigate specific flow IDs across alert and netflow logs
- Verify NFW endpoint is processing traffic correctly using VPC Flow Logs
