# WAF Logs - CloudWatch Queries

## Filter on a Specific Rule

```
fields terminatingRuleId as Rule, action, terminatingRuleMatchDetails.0.conditionType as ConditionType, terminatingRuleMatchDetails.0.location as Location, terminatingRuleMatchDetails.0.matchedData.0 as MatchedData, terminatingRuleMatchDetails.0.location as MatchedLocation, terminatingRuleMatchDetails.0.matchedFieldName as MatchedFieldName, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI, httpRequest.host as Host
| parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| filter Rule = "AWS-AWSManagedRulesCommonRuleSet"
| display @timestamp, action, Country, ClientIP, ConditionType, MatchedData, MatchedLocation, MatchedFieldName, URI, Host, UserAgent
| sort ConditionType desc
| limit 10
```

## Filter by Blocked Requests

```
fields @timestamp, httpRequest.clientIp as ClientIP, httpRequest.uri as URI, terminatingRuleId as rule
| filter action = "BLOCK"
| sort @timestamp desc
| limit 10
```

## Filter by Allowed Requests (Including Default Action)

```
fields @timestamp, action, @message
| filter action = 'ALLOW'
| sort @timestamp desc
| limit 20
```

## Filter Allowed Requests (Excluding Default Action)

```
fields @timestamp, action, terminatingRuleId as rule, @message
| filter action = 'ALLOW' AND rule != 'Default_Action'
| sort @timestamp desc
| limit 10
```

## Filter on a Specific String

```
fields @timestamp, terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.httpMethod as Method,httpRequest.uri as URI, httpRequest.host as Host
| parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| filter @message like "ldap"
| sort action, URI desc
| limit 2
```

## Filter on Host

```
fields @timestamp, terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI, httpRequest.host as Host
| filter Host != "EXT-ALB-FOR-WAF-WITH-CW-LOG-79170696.eu-west-1.elb.amazonaws.com"
| limit 2
```

## Filter on POST Requests

```
parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| fields terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.httpMethod as Method, httpRequest.uri as URI, httpRequest.host as Host, httpRequest.requestId as RequestID
| filter httpRequest.httpMethod = "POST"
| display @timestamp, Rule, action, Country, ClientIP, Method, URI, Host, UserAgent, RequestID
| sort Rule, action desc
| limit 2
```

## Filter on UserAgent

```
parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| filter UserAgent like "google"
| fields @timestamp, terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI
| limit 2
```

## Filter Requests Not Originating from Country X

```
fields @timestamp, terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI, httpRequest.host as Host
| parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| filter Country != "US"
| sort Country, action desc
| limit 2
```

## Filter for Cross-Site Scripting or SQL Injection

```
fields @timestamp, terminatingRuleId as Rule, action, terminatingRuleMatchDetails.0.conditionType as ConditionType, terminatingRuleMatchDetails.0.location as Location, terminatingRuleMatchDetails.0.matchedData.0 as MatchedData, terminatingRuleMatchDetails.0.location as MatchedLocation, terminatingRuleMatchDetails.0.matchedFieldName as MatchedFieldName, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI, httpRequest.host as Host
| filter ConditionType in ["XSS","SQL"]
| limit 10
```

## Time Series Based on a Terminating Rule (Visualization)

```
filter terminatingRuleId = "AWS-AWSManagedRulesCommonRuleSet"
| stats count(*) as requestCount by bin(30m)
```

## Summarize Blocked Requests by ClientIP, Country, URI and Rule

```
fields httpRequest.clientIp as ClientIP, httpRequest.country as Country, httpRequest.uri as URI, terminatingRuleId as Rule
| filter action = "BLOCK"
| stats count(*) as RequestCount by Country, ClientIP, URI, Rule
| sort RequestCount desc
| limit 5
```

## Top Client IPs

```
stats count(*) as RequestCount by httpRequest.clientIp as ClientIP
| sort RequestCount desc
| limit 5
```

## Top Countries

```
stats count(*) as RequestCount by httpRequest.country as Country
| sort RequestCount desc
| limit 5
```

## Top Hosts

```
fields httpRequest.host as Host
| stats count(*) as RequestCount by Host
| sort RequestCount desc
| limit 10
```

## Top URIs

```
fields httpRequest.uri as URI
| stats count(*) as RequestCount by URI
| sort RequestCount desc
| limit 10
```

## Top Methods

```
fields httpRequest.httpMethod as Method
| stats count(*) as RequestCount by Method
| sort RequestCount desc
| limit 10
```

## Top Terminating Rules

```
stats count(*) as RequestCount by terminatingRuleId
| sort RequestCount desc
| limit 10
```

## Top UserAgents

```
parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<UserAgent>[^\"]*)\"/
| stats count(*) as RequestCount by UserAgent
| sort RequestCount desc
| limit 5
```

## Top 10 User-Agents for Requests Counted by a Rule

```
fields @timestamp, @message
| parse @message '{"name":"User-Agent","value":"*"}' as userAgent
| parse @message ',"nonTerminatingMatchingRules":[{"ruleId":"*","action":"*"' as rule, action
| filter action = "COUNT"
| stats count(*) as requestCount by userAgent
| sort requestCount desc
| limit 10
```

## Top 10 User-Agents for Counted Requests (with uniqueIP, first_seen, last_seen)

```
fields @timestamp, @message
| parse @message /\"name\":\"[Uu]ser\-[Aa]gent\",\"value\":\"(?<userAgent>[^\"]*)\"/
| parse @message /\"clientIp\":\"(?<clientIp>[^\"]*)\"/
| filter @message like /\"nonTerminatingMatchingRules\"/ and @message like /\"action\":\"COUNT\"/
| parse @message /\"nonTerminatingMatchingRules\":\[.*?\"ruleId\":\"(?<ruleId>[^\"]*)\",\"action\":\"(?<action>[^\"]*)\"/
| filter action = "COUNT" and userAgent != "" and ruleId != ""
| stats count(*) as requestCount,
        count_distinct(clientIp) as unique_ips,
        min(@timestamp) as first_seen,
        max(@timestamp) as last_seen
        by userAgent, ruleId, action
| sort requestCount desc
| limit 10
```

## View Non-Terminating Matching Rules (COUNT Action)

```
fields @timestamp, @message | parse @message ',"nonTerminatingMatchingRules":[{"ruleId":"*","action":"*"' as rule, action | filter action = "COUNT" | sort @timestamp desc | limit 20
```

## Entries Counted by a Specific Rule in a Rule Group

```
fields @timestamp
| filter (@message like 'excludedRules":[{"exclusionType":"EXCLUDED_AS_COUNT","ruleId":"NoUserAgent_HEADER"}]}' and @message like 'terminatingRuleId":"Default_Action"')
| parse @message '"ruleId":*}]}' as ruleMatchDetails
| display @timestamp, httpRequest.clientIp, httpRequest.country, ruleMatchDetails, httpRequest.requestId
| limit 10
```

## Top 10 Requests with Invalid Captchas

```
fields @timestamp, httpRequest.clientIp, httpRequest.requestId, captchaResponse.failureReason, @message
|filter captchaResponse.failureReason ='TOKEN_MISSING'
| sort @timestamp desc
| limit 10
```

## Requests with Custom Headers Inserted

```
fields @timestamp, @message
#| filter httpRequest.clientIp = "13.245.55.145"
| filter @message like  '"requestHeadersInserted":['
| parse @message 'requestHeadersInserted":[*]' as requestHeadersInserted
| sort @timestamp desc
| limit 100
```

## Requests with Specific Custom Headers Inserted

```
fields @timestamp
#| filter httpRequest.clientIp = "13.245.55.145" ##uncomment to filter for specific source IP
| filter @message like  /"name":"x-amzn-waf-TestHeader"/ ## Where 'x-amzn-waf-TestHeader' is the specific Header name 
| parse @message 'requestHeadersInserted":[*]' as requestHeadersInserted
| display @timestamp, httpRequest.clientIp, requestHeadersInserted, @message
| sort @timestamp desc
| limit 100
```

## Show Labels for Each Request

```
fields @timestamp
| filter @message like '"labels":['
#| filter terminatingRuleId != 'Default_Action' and action != 'ALLOW'  ##uncomment to filter for request terminated by BLOCK/CAPTCHA actions
| parse @message '"labels":[*]' as Labels
| display @timestamp, terminatingRuleId, action, Labels, @message
| sort @timestamp desc
| limit 100
```

## Select Requests with Specific Labels

```
fields @timestamp
#| filter httpRequest.clientIp = "13.245.55.145"  ##uncomment to filter by Client Source IP
| filter @message like '{"name":"awswaf:managed:aws:anti-ddos:challengeable-request"}' ##Where "awswaf:managed:aws:bot-control:signal:non_browser_user_agent" is the label to filter 
#| filter terminatingRuleId != 'Default_Action' and action != 'ALLOW'  ##uncomment to filter for request terminated by BLOCK/CAPTCHA actions
| parse @message '"labels":[*]' as Labels
| display @timestamp, terminatingRuleId, action, httpRequest.clientIp, Labels, @message| sort @timestamp desc
| limit 100
```

## XSS/SQLi Signatures in Terminating Rule (Custom Rule or AWS Managed Rule Group)

> (a). To find pattern that triggered Cross-Site Scripting(XSS) or SQL Injection in terminatingRule for Custom rule or AWS Managed Rule Group
> - The query displays the field "terminatingRuleMatchData" for request that were blocked by XSS and SQLi Rules
> - The query is useful when analyzing for a particular signature that was flagged to contain XSS/SQLi by either Custom rule or AWS Managed Rule Group

```
fields @timestamp
##uncomment to filter for specific WebACL
#| arn:aws:wafv2:eu-west-1:123456789012:regional/webacl/ACL1/34e98896-d3e1-4fa9-ae90-f74c68063c6d" 
| parse @message ',"terminatingRuleMatchDetails":[*],' as terminatingRuleMatchData
| filter (terminatingRuleMatchData like /XSS/ or terminatingRuleMatchData like /SQL/)
## uncomment to filter for specific Client IP
#| filter httpRequest.clientIp = '13.245.55.145'
## uncomment to filter for specific request ID
#| filter httpRequest.requestId = '1-619a95a9-1d93f9bc4b345afa78f8ea54'  
| display @timestamp, httpRequest.clientIp, httpRequest.country, terminatingRuleMatchData, terminatingRuleId ##, @message ##uncomment to include the message
| limit 10
```

## XSS/SQLi Signatures in AWS Managed Rule Group Only

> (b). To find pattern that triggered Cross-Site Scripting(XSS) or SQL Injection in terminatingRule for AWS Managed Rule Group.
> - The query is useful when analyzing for a particular signature that was flagged to contain XSS/SQLi by AWS Managed Rule Group

```
fields @timestamp, @message
#| filter webaclId = "arn:aws:wafv2:us-east-1:332389801648:regional/webacl/waf-test/d3a6c449-b20c-4f1e-8dc3-4393633c4d74" 
##uncomment to filter for specific WebACL
| filter  (terminatingRuleId = "AWS-AWSManagedRulesSQLiRuleSet" or terminatingRuleId = 'AWS-AWSManagedRulesCommonRuleSet')
| parse @message ',"terminatingRuleMatchDetails":[*],' as terminatingRuleMatchData| filter (terminatingRuleMatchData like /XSS/ or terminatingRuleMatchData like /SQL/)
| display @timestamp, httpRequest.clientIp, terminatingRuleId, terminatingRuleMatchData, httpRequest.requestId
| limit 10
```

## Request Count by Client IP

```
fields httpRequest.clientIp
| stats count(*) as requestCount by httpRequest.clientIp
| sort requestCount desc
| limit 100
```

## Request Count by Client IP per Minute

```
fields httpRequest.clientIp
| stats count(*) as requestCount by httpRequest.clientIp, bin(1m)
| sort requestCount desc
| limit 100
```

## Request Count by Client IP per 5 Minutes

```
fields httpRequest.clientIp
| stats count(*) as requestCount by httpRequest.clientIp, bin(5m)
| sort requestCount desc
| limit 100
```
