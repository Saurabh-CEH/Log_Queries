Below is some sample VPC flow log queries that will provide information about the bytes transferred along with the source and destination IPs.
fields @timestamp,
       srcAddr as source_ip,
       dstAddr as destination_ip,
       bytes
| stats sum(bytes) as total_bytes by source_ip, destination_ip
| sort total_bytes desc
| limit 10




REJECT on particular ENI
fields @timestamp, interfaceId, srcAddr, dstAddr, action| filter (interfaceId = 'eni-01b87bfe61468c882' and action = 'REJECT')
| sort @timestamp desc
| limit 5



fields @timestamp, interfaceId, srcAddr, dstAddr, action, flowDirection
| filter (srcAddr = '144.54.100.64' and action = 'REJECT')
| sort @timestamp desc
| limit 10


Report on a particular ENI
fields @timestamp, @message | stats count(*) as records by dstPort, srcAddr, dstAddr as Destination
 | filter interfaceId="eni-01b87bfe61468c882"
 | filter dstPort="80" or dstPort="443" or dstPort="22" or dstPort="25"
 | sort HitCount desc
 | limit 10



To list IP addresses that try to connect to a specific IP address, run the following query:
fields @timestamp, srcAddr, dstAddr | sort @timestamp desc
 | limit 5
 | filter srcAddr like "172.31."



To list IP addresses that try to connect to a specific CIDR, run the following query:
fields @timestamp, srcAddr, dstAddr | sort @timestamp desc
 | limit 5
 | filter isIpv4InSubnet(srcAddr,"172.31.0.0/16")



We can find the top 15 packet transfers across hosts:
stats sum(packets) as packetsTransferred by srcAddr, dstAddr
| sort packetsTransferred  desc
| limit 15




Traffic between our public and private EC2 instances:
fields @timestamp, srcAddr, dstAddr, @message
| sort @timestamp desc
| filter srcAddr = "<INTERNAL_IP_OF_EC2_IN_PUBLIC_SUBNET>" and dstAddr = "<INTERNAL_IP_OF_EC2_IN_PRIVATE_SUBNET1>"


Find the top 15 byte transfers for hosts on a given subnet.
filter isIpv4InSubnet(srcAddr, "172.31.0.0/16")
    | stats sum(bytes) as bytesTransferred by dstAddr
    | sort bytesTransferred desc
    | limit 15


fields @timestamp, srcPort, dstPort, srcAddr, dstAddr, flowDirection, action
 | filter (dstAddr = "172.31.1.94" and srcAddr = "37.228.204.143") or (srcAddr = "172.31.1.94" and dstAddr = "37.228.204.143")
 | filter (dstPort="22" or dstPort="443"or srcPort="22" or srcPort="443")
 | sort timestamp desc
 | limit 10



Find the IP addresses that use TCP as a data transfer protocol.
filter protocol=6 
| stats count(*) as Count by srcAddr
| sort Count desc
| limit 10



Find the IP addresses where flow records were skipped during the capture window.
filter logStatus="SKIPDATA"
    | stats count(*) by bin(1h) as t
    | sort t



Find a single record for each connection, to help troubleshoot network connectivity issues.
fields @timestamp, srcAddr, dstAddr, srcPort, dstPort, protocol, bytes 
| filter interfaceId = 'eni-05dc19741ab8df307' 
| sort @timestamp desc 
| dedup srcAddr, dstAddr, srcPort, dstPort, protocol 
| limit 20



Detect Rejected Traffic to Critical Ports
fields @timestamp, srcAddr, dstPort, action
| filter action = "REJECT" and (dstPort = '22' or dstPort =  '3389' or dstPort =  '3306' or dstPort = '5432')
| stats count(*) as rejectionCount by srcAddr, dstPort
| filter rejectionCount > 10
| sort rejectionCount desc



Identify Repeated Failed SSH or RDP Access Attempts
fields @timestamp, srcAddr, dstPort, action
| filter dstPort = 22 and action = "REJECT"
| stats count(*) as attemptCount by srcAddr
| filter attemptCount > 10
| sort attemptCount desc



Spot Unusual Large Data Transfers (Possible Data Exfiltration)
fields @timestamp, srcAddr, dstAddr, bytes, action
| filter bytes > 1000000 and action = "ACCEPT"
| sort bytes desc
| limit 20


Detect Traffic Using Non-Standard or Suspicious Ports
fields @timestamp, srcAddr, dstPort, action
| filter (dstPort != '22' or dstPort != '80' or dstPort != '443' or dstPort != '3389' or dstPort != '3306') and action = "ACCEPT"
| stats count(*) by srcAddr, dstPort
| sort count desc
| limit 20


Monitor Remote Administrative Access
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter (dstPort = '22' or dstPort = '3389') and action = "ACCEPT"
| filter srcAddr != '2a02:8084:922:bf80:d56:6c65:750d:2482' or srcAddr!= '37.228.246.14']
