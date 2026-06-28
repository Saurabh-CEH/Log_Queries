Values that appear in DNS query logs
edgeLocation, hostZoneId, protocol, queryName, queryTimestamp, queryType, resolverIp, responseCode, version, ednsClientSubnet




To find the Route 53 edge location that responded to most number of DNS queries for a given domain:
filter queryName="sausgpt.people.aws.dev"
|stats count(*) as numRequests by edgeLocation
| sort numRequests desc
| limit 10



To find the Resolver IP address that submitted most number of DNS queries:
stats count(*) as numRequests by resolverIp
| sort numRequests desc
| limit 10




To find the distribution of records per hour by query type:
stats count(*) by queryType, bin(1h)



To find the EDNS client subnetfrom which most number of DNS queries originated from:
- EDNS client subnet**:** A partial IP address for the client that the request originated from, if available from the DNS resolver.
filter ispresent(ednsClientSubnet)
|stats count(*) as numRequests by ednsClientSubnet
| sort numRequests desc
| limit 10



To find the number of records by domain and subdomain where there was no error in DNS response:
filter responseCode="NOERROR" 
| stats count(*) by queryName




To find the number of records by domain and subdomain where the server failed (SERVFAIL) to complete the DNS request:
filter responseCode="SERVFAIL" 
| stats count(*) by queryName



To find the number of records by domain and subdomain where the server informed that the domain doesn't exist (NXDOMAIN):
filter responseCode="NXDOMAIN" 
| stats count(*) by queryName



To find the count of all SERVFAIL and NXDOMAIN for a particular domain or subdomain:
filter (responseCode="NXDOMAIN" OR responseCode="NOERROR") and queryName = "sausgpt.people.aws.dev"
| stats count(*) as Hits by responseCode, queryName
| sort Hits desc



To find the total number of unique response code:
filter ispresent(responseCode)
| stats count(*) by queryName, responseCode




To find number of requests for a domain during a specific time frame
fields @message
| stats count(*) as numRequests by queryName
| filter queryName = "sausgpt.people.aws.dev"
| sort numRequests desc



To find number of requests for a domain during a specific time frame and with each query type
fields @message
| stats count(*) as numRequests by queryName, queryType
| filter queryName = "sausgpt.people.aws.dev"
| sort numRequests, queryType desc




To find the requests which got NXDOMAIN for a specific time
fields @timestamp, @message
| filter responseCode not like "NOERROR" and queryName = "sausgpt.people.aws.dev"
| limit 10




Number of queries during the specific timeframe
fields @timestamp, @message
| stats count(*) as numRequests



Number of queries received per record with query type and response code
fields @timestamp, @message
| stats count(*) as numRequests by queryName,queryType,responseCode
| sort numRequests desc



Query to find If there was any type of NXDOMAIN attack
fields @timestamp, @message
| stats count(*) as numRequests by queryName,queryType,responseCode
| filter responseCode = "NXDOMAIN"
| sort numRequests desc



Analyze queries by response code and query type for anomalies:
fields queryType, responseCode
| stats count(*) as numRequests by queryType, responseCode
| sort numRequests desc



Find domains with a sudden spike or high count of queries:
fields queryName
| stats count(*) as numRequests by queryName
| sort numRequests desc
| limit 20
