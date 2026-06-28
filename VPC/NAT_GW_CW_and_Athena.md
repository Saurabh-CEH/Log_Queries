CloudWatch

To identify instances that send the most traffic through your NAT gateway, run the following command:
filter (dstAddr like '172.31.1.10' and isIpv4InSubnet(srcAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10


To identify traffic that goes to and from the instances, run the following command:
filter (dstAddr like '172.31.1.10' and isIpv4InSubnet(srcAddr, '172.31.0.0/16')) or (srcAddr like '172.31.1.10' and isIpv4InSubnet(dstAddr, '172.31.0.0/16'))
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10


To identify the internet destinations that the instances in your Amazon VPC communicate the most with, run the following commands.

For uploads:
filter (srcAddr like '172.31.1.10' and not isIpv4InSubnet(dstAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10

For downloads:
filter (dstAddr like '172.31.1.10' and not isIpv4InSubnet(srcAddr, '172.31.0.0/16')) 
| stats sum(bytes) as bytesTransferred by srcAddr, dstAddr
| sort bytesTransferred desc
| limit 10


Athena

To identify instances that send the most traffic through your NAT gateway, run the following command:
SELECT srcaddr, dstaddr, sum(bytes) as total_bytes
FROM table_vpclogs 
WHERE srcaddr like '172.31.%' AND dstaddr like '172.31.1.10' 
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;



To identify traffic that goes to and from the instances, run the following command:
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs 
WHERE (srcaddr like '172.31.%' AND dstaddr like '172.31.1.10') or (srcaddr like '172.31.1.10' AND dstaddr like '172.31.%') 
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;



To identify the internet destinations that the instances in your Amazon VPC communicate the most with, run the following commands.

For uploads:
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs  
WHERE (srcaddr like '172.31.1.10' AND dstaddr not like '172.31.%')
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;


For downloads:
SELECT srcaddr,dstaddr,sum(bytes) as total_bytes
FROM table_vpclogs  
WHERE (srcaddr not like '172.31.%' AND dstaddr not like '172.31.1.10')
GROUP BY srcaddr, dstaddr
ORDER BY total_bytes DESC
LIMIT 10;





CloudWatch Custom VPC Flow Logs

To identify instances that send the most traffic through your NAT gateway to internet destinations, run the following command.

For upload traffic:
parse @message "* * * * * * * * * * * * * * * " as version, account_id, interface_id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log_status, pkt_srcaddr, pkt_dstaddr
| filter (dstaddr like 'example-NAT-private-IP' and isIpv4InSubnet(pkt_srcaddr, 'example-VPC-CIDR')) 
| stats sum(bytes) as bytesTransferred by pkt_srcaddr, pkt_dstaddr
| sort bytesTransferred desc
| limit 10

For download traffic:
parse @message " * * * * * * * * * * * * * * *" as version, account_id, interface_id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, log_status, pkt_srcaddr, pkt_dstaddr
| filter (srcaddr like 'example-NAT-private-IP' and !isIpv4InSubnet(pkt_srcaddr, 'example-VPC-CIDR')) 
| stats sum(bytes) as bytesTransferred by pkt_srcaddr, pkt_dstaddr
| sort bytesTransferred desc
| limit 10
