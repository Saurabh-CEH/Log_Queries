# VPC Flow Logs (Custom Format) - CloudWatch Queries

> Most of the Default field queries work with custom field as well unless we include custom fields in the query

## Find Top Instances by Accepted Traffic Volume

```
fields @timestamp, instanceId, srcAddr, dstAddr, bytes, action
| filter action = "ACCEPT"
| stats sum(bytes) as totalBytes by instanceId
| sort totalBytes desc
| limit 10
```

## Find Top Talkers by Any Custom Field

```
fields @timestamp, srcAddr, dstAddr, bytes, action, instanceId, vpcId
| filter action = "ACCEPT"
| stats sum(bytes) as totalBytes by instanceId, vpcId
| sort totalBytes desc
| limit 10
```

## Observe Rejected Connections by Subnet

```
fields @timestamp, subnetId, action
| filter action="REJECT"
| stats count() as rejects by subnetId
| sort rejects desc
```

## Identifying AWS Service Traffic Through NAT Gateways Using VPC Flow Logs

```
fields @timestamp, srcAddr, dstAddr, bytes, pktSrcAwsService, pktDstAwsService
| filter interfaceId = "eni-0ef8a1ea6bdc14a22" and (pktSrcAwsService != '-' or pktDstAwsService != '-')
| stats sum(bytes) as bytesTransferred, count(*) as requestCount by pktSrcAwsService, pktDstAwsService, srcAddr, dstAddr
| sort bytesTransferred desc
| limit 20
```

**curl https://[IP-ADDRESS] -Ivk**
