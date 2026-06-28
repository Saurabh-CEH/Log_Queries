# ALB Log Queries

Athena queries for analyzing Application Load Balancer logs.

## Files

| File | Description |
|------|-------------|
| [ALB_Access_Logs.md](./ALB_Access_Logs.md) | Athena table creation and queries for ALB access logs |
| [ALB_Connection_Logs.md](./ALB_Connection_Logs.md) | Athena table creation and queries for ALB connection logs |

## Overview

- **ALB Access Logs** - Capture detailed request-level information including client IP, request processing times, response codes, URLs, and TLS details
- **ALB Connection Logs** - Capture TLS connection-level information including handshake latency, cipher suites, and client certificate details
