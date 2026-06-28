# Transit Gateway Flow Log Queries

CloudWatch Logs Insights and Athena queries for analyzing Transit Gateway flow logs.

## Files

| File | Description |
|------|-------------|
| [CW.md](./CW.md) | CloudWatch Logs Insights queries for TGW flow logs |
| [Athena.md](./Athena.md) | Athena table creation and queries for TGW flow logs |

## Overview

Transit Gateway flow logs capture information about the IP traffic going through a Transit Gateway, including source/destination VPC IDs, account IDs, subnet IDs, and packet loss metrics.

## Sample Use Cases

- Identify traffic with no route in TGW route table (`packetslostnoroute`)
- Detect blackhole routes (`packetslostblackhole`)
- Find top data transfers by TGW attachment
- Analyze cross-account VPC-to-VPC traffic
- Monitor traffic trends by protocol and flow direction
- Identify suspicious TCP flag patterns
