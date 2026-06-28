# Route 53 Hosted Zone Query Logging - CloudWatch Queries

**Available fields:** edgeLocation, hostZoneId, protocol, queryName, queryTimestamp, queryType, resolverIp, responseCode, version, ednsClientSubnet

---

## Top Edge Locations for a Specific Domain

```
filter queryName="sausgpt.people.aws.dev"
|stats count(*) as numRequests by edgeLocation
| sort numRequests desc
| limit 10
```

## Top Resolver IPs by Request Count

```
stats count(*) as numRequests by resolverIp
| sort numRequests desc
| limit 10
```

## Distribution of Records per Hour by Query Type

```
stats count(*) by queryType, bin(1h)
```

## Top EDNS Client Subnets

> EDNS client subnet: A partial IP address for the client that the request originated from, if available from the DNS resolver.

```
filter ispresent(ednsClientSubnet)
|stats count(*) as numRequests by ednsClientSubnet
| sort numRequests desc
| limit 10
```

## Successful Records (NOERROR) by Domain

```
filter responseCode="NOERROR" 
| stats count(*) by queryName
```

## SERVFAIL Records by Domain

```
filter responseCode="SERVFAIL" 
| stats count(*) by queryName
```

## NXDOMAIN Records by Domain

```
filter responseCode="NXDOMAIN" 
| stats count(*) by queryName
```

## Count SERVFAIL and NXDOMAIN for a Specific Domain

```
filter (responseCode="NXDOMAIN" OR responseCode="NOERROR") and queryName = "sausgpt.people.aws.dev"
| stats count(*) as Hits by responseCode, queryName
| sort Hits desc
```

## Total Unique Response Codes by Domain

```
filter ispresent(responseCode)
| stats count(*) by queryName, responseCode
```

## Request Count for a Specific Domain (Time Frame)

```
fields @message
| stats count(*) as numRequests by queryName
| filter queryName = "sausgpt.people.aws.dev"
| sort numRequests desc
```

## Request Count by Domain and Query Type

```
fields @message
| stats count(*) as numRequests by queryName, queryType
| filter queryName = "sausgpt.people.aws.dev"
| sort numRequests, queryType desc
```

## NXDOMAIN Responses for a Specific Domain

```
fields @timestamp, @message
| filter responseCode not like "NOERROR" and queryName = "sausgpt.people.aws.dev"
| limit 10
```

## Total Number of Queries During a Timeframe

```
fields @timestamp, @message
| stats count(*) as numRequests
```

## Queries by Record Name, Query Type, and Response Code

```
fields @timestamp, @message
| stats count(*) as numRequests by queryName,queryType,responseCode
| sort numRequests desc
```

## Detect NXDOMAIN Attacks

```
fields @timestamp, @message
| stats count(*) as numRequests by queryName,queryType,responseCode
| filter responseCode = "NXDOMAIN"
| sort numRequests desc
```

## Analyze Queries by Response Code and Query Type

```
fields queryType, responseCode
| stats count(*) as numRequests by queryType, responseCode
| sort numRequests desc
```

## Find Domains with High Query Count (Spike Detection)

```
fields queryName
| stats count(*) as numRequests by queryName
| sort numRequests desc
| limit 20
```
