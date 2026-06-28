# Transit Gateway Flow Logs - CloudWatch Queries

## Detect Traffic with No Route in TGW Route Table

> - When there is no route in TGW route table packetslostnoroute value is not "0"
> - When there is route in TGW route table, packetslostnoroute value is 0

```
parse @message "* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *" as version, resourcetype, accountid, tgwid, tgwattachmentid, tgwsrcvpcaccountid, tgwdstvpcaccountid, tgwsrcvpcid, tgwdstvpcid, tgwsrcsubnetid, tgwdstsubnetid, tgwsrceni, tgwdsteni, tgwsrcazid, tgwdstazid, tgwpairattachmentid, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, logstatus, type, packetslostnoroute, packetslostblackhole, packetslostmtuexceeded, packetslostttlexpired, tcpflags, region, flowdirection, pktsrcawsservice, pktdstawsservice 
| filter packetslostnoroute not like "0" 
| display @timestamp, tgwid,tgwattachmentid, tgwsrcvpcid, srcaddr, dstaddr, dstport, packetslostnoroute 
| sort @message desc 
| limit 10
```

## Detect Traffic Pointing to a Blackhole Route

> - When destination ip route state is blackhole, packetsLostBlackhole value is not "0"
> - When there is proper route, packetsLostBlackhole is 0

```
parse @message "* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *" as version, resourcetype, accountid, tgwid, tgwattachmentid, tgwsrcvpcaccountid, tgwdstvpcaccountid, tgwsrcvpcid, tgwdstvpcid, tgwsrcsubnetid, tgwdstsubnetid, tgwsrceni, tgwdsteni, tgwsrcazid, tgwdstazid, tgwpairattachmentid, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, logstatus, type, packetslostnoroute, packetslostblackhole, packetslostmtuexceeded, packetslostttlexpired, tcpflags, region, flowdirection, pktsrcawsservice, pktdstawsservice 
| filter packetslostblackhole not like "0" 
| display tgwid, tgwattachmentid, tgwsrcvpcid, srcaddr, dstaddr, dstport, packetslostblackhole 
| sort @message desc 
| limit 10
```

## Top Data Transfer by TGW Attachment

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice 
| stats sum(bytes) as Data_Transferred by tgwpairattid 
| sort by Data_Transferred desc 
| limit 10
```

## Top Data Transfer by TGW Attachment (with Source and Destination)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice 
| stats sum(bytes) as Data_Transferred by srcip, dstip, tgwpairattid, tgwdstvpcaccid, tgwdstvpcid 
| sort by Data_Transferred desc 
| limit 10
```

## Data Transfer Between Source VPC and Destination VPC

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice 
| sort start desc 
| stats sum(bytes) as TotalTransferred by tgwsrcvpcid,tgwdstvpcid 
| sort TotalTransferred desc
```

## Traffic Trend Over Time (15 days)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by bin(15d)
| sort totalBytes desc
```

## Traffic by Protocol

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by protocol
| sort totalBytes desc
```

## Top Receivers (Destination IPs)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by dstAddr
| sort totalBytes desc
| limit 10
```

## Top Talkers (Source IPs)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by srcAddr
| sort totalBytes desc
| limit 10
```

## Traffic Volume by Source and Destination IPs

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by srcAddr, dstAddr
| sort totalBytes desc
| limit 20
```

## Cross-Account VPC Traffic Flows

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes, sum(packets) as totalPackets by tgwsrcvpcaccid,tgwdstvpcaccid
| sort totalBytes desc
| limit 20
```

## Traffic by Flow Direction (Ingress/Egress)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by flowdir, srcaddr, dstaddr
| sort totalBytes desc
| limit 20
```

## Traffic per TGW Attachment

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes, sum(packets) as totalPackets by tgwattid
| sort totalBytes desc
| limit 10
```

## TCP Flags Distribution

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes by tcpflags
| sort totalBytes desc
| limit 10
```

## Cross-VPC Traffic Flows (with Account Details)

```
parse @message '* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *' as Version,restype,accID,tgwid,tgwattid,tgwsrcvpcaccid,tgwdstvpcaccid,tgwsrcvpcid,tgwdstvpcid,tgwsrcsubid,tgwdstsubid,tgwsrceni,tgwdsteni,tgwsrcaz,tgwdstaz,tgwpairattid,srcip,dstip,sport,dport,protocol,pkts,bytes,start,end,status,type,pktlossnort,pktlossblkhol,pktlossmtu,pktlossttl,tcpflags,region,flowdir,pktsrcservice,pktdstservice
| stats sum(bytes) as totalBytes, sum(packets) as totalPackets by tgwsrcvpcid, tgwdstvpcid, tgwsrcvpcaccid, tgwdstvpcaccid
| sort totalBytes desc
| limit 20
```
