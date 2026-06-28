# WAF Log Queries

CloudWatch Logs Insights and Athena queries for analyzing AWS WAF logs.

## Files

| File | Description |
|------|-------------|
| [CW.md](./CW.md) | CloudWatch Logs Insights queries for WAF logs |
| [Athena.md](./Athena.md) | Athena table creation and queries for WAF logs |

## Overview

AWS WAF logs capture detailed information about web requests including client IP, country, URI, headers, terminating rules, labels, and match details.

## Sample Use Cases

- Filter blocked/allowed requests by rule, IP, country, or URI
- Identify XSS and SQL injection attempts
- Analyze top client IPs, user agents, and countries
- Monitor rate-based rule triggers
- Track bot control and malicious label matches
- Investigate specific headers (Host, User-Agent, Cookie)
- Time-series analysis of request patterns
