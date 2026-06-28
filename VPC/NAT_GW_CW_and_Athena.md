# NAT Gateway - CloudWatch and Athena Queries

## CloudWatch

### Identify Instances Sending Most Traffic Through NAT Gateway

```
filter (dstAddr like '172.31.1.10' and isIpv4InSubnet(srcAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10
```

### Identify Traffic To and From Instances

```
filter (dstAddr like '172.31.1.10' and isIpv4InSubnet(srcAddr, '172.31.0.0/16')) or (srcAddr like '172.31.1.10' and isIpv4InSubnet(dstAddr, '172.31.0.0/16'))
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10
```

### Top Internet Destinations - Uploads

```
filter (srcAddr like '172.31.1.10' and not isIpv4InSubnet(dstAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10
```

### Top Internet Destinations - Downloads

```
filter (dstAddr like '172.31.1.10' and not isIpv4InSubnet(srcAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10
```

---

## Athena

### Identify Instances Sending Most Traffic Through NAT Gateway

```sql
SELECT srcaddr, dstaddr, sum(bytes) as total_bytes
FROM table_vpclogs 
WHERE srcaddr like '172.31.%' AND dstaddr like '172.31.1.10' 
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

### Identify Traffic To and From Instances

```sql
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs 
WHERE (srcaddr like '172.31.%' AND dstaddr like '172.31.1.10') or (srcaddr like '172.31.1.10' AND dstaddr like '172.31.%') 
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

### Top Internet Destinations - Uploads

```sql
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs  
WHERE (srcaddr like '172.31.1.10' AND dstaddr not like '172.31.%')
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

### Top Internet Destinations - Downloads

```sql
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs  
WHERE (srcaddr not like '172.31.%' AND dstaddr not like '172.31.1.10')
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;
```

---

## CloudWatch - Custom VPC Flow Logs

### Top Instances Sending Traffic Through NAT Gateway (Upload)

```
parse @message "* * * * * * * * * * * * * * * " as version, account_id, interface_id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log_status, pkt_srcaddr, pkt_dstaddr
| filter (dstaddr like 'example-NAT-private-IP' and isIpv4InSubnet(pkt_srcaddr, 'example-VPC-CIDR')) 
| stats sum(bytes) as bytesTransferred by pkt_srcaddr, pkt_dstaddr
| sort bytesTransferred desc
| limit 10
```

### Top Instances Sending Traffic Through NAT Gateway (Download)

```
parse @message " * * * * * * * * * * * * * * *" as version, account_id, interface_id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log_status, pkt_srcaddr, pkt_dstaddr
| filter (srcaddr like 'example-NAT-private-IP' and !isIpv4InSubnet(pkt_srcaddr, 'example-VPC-CIDR')) 
| stats sum(bytes) as bytesTransferred by pkt_srcaddr, pkt_dstaddr
| sort bytesTransferred desc
| limit 10
```
