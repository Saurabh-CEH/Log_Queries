# Log Queries

A collection of CloudWatch Logs Insights and Athena queries for analyzing AWS service logs. These queries help with troubleshooting, monitoring, and security analysis across various AWS services.

## Directory Structure

| Folder | Description |
|--------|-------------|
| [ALB](./ALB/) | Application Load Balancer access and connection log queries (Athena) |
| [CloudTrail](./CloudTrail/) | AWS CloudTrail log queries (Athena) |
| [Network_Firewall](./Network_Firewall/) | AWS Network Firewall alert and netflow log queries (CloudWatch & Athena) |
| [Route_53](./Route_53/) | Route 53 DNS query logging queries (CloudWatch & Athena) |
| [TGW](./TGW/) | Transit Gateway flow log queries (CloudWatch & Athena) |
| [VPC](./VPC/) | VPC Flow Log queries (CloudWatch & Athena) |
| [WAF](./WAF/) | AWS WAF log queries (CloudWatch & Athena) |

## Query Types

- **CloudWatch Logs Insights (CW)** - Real-time log analysis using CloudWatch Logs Insights query syntax
- **Athena** - SQL-based queries for logs stored in S3, including table creation with partition projection
