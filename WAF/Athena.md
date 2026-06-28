# WAF Logs - Athena Queries

## Create Database

```sql
CREATE DATABASE waf_logs_db
```

## Create Table

```sql
CREATE EXTERNAL TABLE `table_waflogs`(
  `timestamp` bigint,
  `formatversion` int,
  `webaclid` string,
  `terminatingruleid` string,
  `terminatingruletype` string,
  `action` string,
  `terminatingrulematchdetails` array <
                                    struct <
                                        conditiontype: string,
                                        sensitivitylevel: string,
                                        location: string,
                                        matcheddata: array < string >
                                          >
                                     >,
  `httpsourcename` string,
  `httpsourceid` string,
  `rulegrouplist` array <
                      struct <
                          rulegroupid: string,
                          terminatingrule: struct <
                                              ruleid: string,
                                              action: string,
                                              rulematchdetails: array <
                                                                   struct <
                                                                       conditiontype: string,
                                                                       sensitivitylevel: string,
                                                                       location: string,
                                                                       matcheddata: array < string >
                                                                          >
                                                                    >
                                                >,
                          nonterminatingmatchingrules: array <
                                                              struct <
                                                                  ruleid: string,
                                                                  action: string,
                                                                  overriddenaction: string,
                                                                  rulematchdetails: array <
                                                                                       struct <
                                                                                           conditiontype: string,
                                                                                           sensitivitylevel: string,
                                                                                           location: string,
                                                                                           matcheddata: array < string >
                                                                                              >
                                                                   >,
                                                                  challengeresponse: struct <
                                                                            responsecode: string,
                                                                            solvetimestamp: string
                                                                              >,
                                                                  captcharesponse: struct <
                                                                            responsecode: string,
                                                                            solvetimestamp: string
                                                                              >
                                                                    >
                                                             >,
                          excludedrules: string
                            >
                       >,
`ratebasedrulelist` array <
                         struct <
                             ratebasedruleid: string,
                             limitkey: string,
                             maxrateallowed: int
                               >
                          >,
  `nonterminatingmatchingrules` array <
                                    struct <
                                        ruleid: string,
                                        action: string,
                                        rulematchdetails: array <
                                                             struct <
                                                                 conditiontype: string,
                                                                 sensitivitylevel: string,
                                                                 location: string,
                                                                 matcheddata: array < string >
                                                                    >
                                                             >,
                                        challengeresponse: struct <
                                                            responsecode: string,
                                                            solvetimestamp: string
                                                             >,
                                        captcharesponse: struct <
                                                            responsecode: string,
                                                            solvetimestamp: string
                                                             >
                                          >
                                     >,
  `requestheadersinserted` array <
                                struct <
                                    name: string,
                                    value: string
                                      >
                                 >,
  `responsecodesent` string,
  `httprequest` struct <
                    clientip: string,
                    country: string,
                    headers: array <
                                struct <
                                    name: string,
                                    value: string
                                      >
                                 >,
                    uri: string,
                    args: string,
                    httpversion: string,
                    httpmethod: string,
                    requestid: string
                      >,
  `labels` array <
               struct <
                   name: string
                     >
                >,
  `captcharesponse` struct <
                        responsecode: string,
                        solvetimestamp: string,
                        failureReason: string
                          >,
  `challengeresponse` struct <
                        responsecode: string,
                        solvetimestamp: string,
                        failureReason: string
                        >,
  `ja3Fingerprint` string,
  `oversizefields` string,
  `requestbodysize` int,
  `requestbodysizeinspectedbywaf` int
)
PARTITIONED BY
(accid string, region string, day STRING
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
STORED AS INPUTFORMAT 'org.apache.hadoop.mapred.TextInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://my-waf-logs-bucket/AWSLogs/123456789012/WAFLogs/eu-west-1/New-Test/'
TBLPROPERTIES
(
 "projection.enabled" = "true",
 "projection.day.type" = "date",
 "projection.day.range" = "2025/06/18,NOW",
 "projection.day.format" = "yyyy/MM/dd",
 "projection.accid.type" = "enum",
"projection.accid.values" = "123456789012",
"projection.region.type" = "enum",
"projection.region.values" = "eu-west-1",
 "projection.day.interval" = "1",
 "projection.day.interval.unit" = "DAYS",
 "storage.location.template" = "s3://my-waf-logs-bucket/AWSLogs/${accid}/WAFLogs/${region}/New-Test/${day}"
)
```

---

## Count Matched IPs with Excluded Rules (Last 10 Days)

```sql
WITH test_dataset AS (
    SELECT *
    FROM waf_logs
    CROSS JOIN UNNEST(rulegrouplist) AS t(allrulegroups)
)
SELECT 
    COUNT(*) AS count,
    httpRequest.clientIp,
    allrulegroups.excludedRules,
    allrulegroups.ruleGroupId
FROM test_dataset
WHERE allrulegroups.excludedRules IS NOT NULL 
  AND from_unixtime(timestamp / 1000) > now() - INTERVAL '100' DAY
GROUP BY httpRequest.clientIp, allrulegroups.ruleGroupId, allrulegroups.excludedRules
ORDER BY count DESC
```

## Return Records for a Specific Date Range and IP Address

```sql
SELECT * FROM waf_logs 
WHERE httpRequest.clientIp = '101.32.218.31' AND "day" >= '2025/08/07' AND "day" < '2025/08/08'
```

## Count Blocked Requests Grouped by Specific Attributes

```sql
SELECT   COUNT(*) AS count,
  webaclid,
  terminatingruleid,
  httprequest.clientip,
  httprequest.uri
FROM waf_logs
WHERE action='BLOCK'
GROUP BY webaclid, terminatingruleid, httprequest.clientip, httprequest.uri
ORDER BY count DESC
LIMIT 100;
```

## Group All Custom Rules by Number of Times Matched (COUNT)

```sql
SELECT  count(*) AS count,
         httpsourceid,
         httprequest.clientip,
         t.ruleid,
         t.action
FROM "waf_logs" 
CROSS JOIN UNNEST(nonterminatingmatchingrules) AS t(t) 
WHERE action <> 'BLOCK' AND cardinality(nonTerminatingMatchingRules) > 0 
GROUP BY t.ruleid, t.action, httpsourceid, httprequest.clientip 
ORDER BY "count" DESC
Limit 50
```

## Filter by IP Address

```sql
SELECT * FROM "waf_logs" 
WHERE httprequest.clientip = '18.203.18.124' 
LIMIT 10;
```

## Filter on a Specific Rule

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
action as Action, httprequest.country as Country, httprequest.clientip as ClientIP, terminatingrulematchdetails as MatchedDetails, httprequest.uri as URI, 
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value AS Host,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent
from "waf_logs"
WHERE terminatingruleid = 'New-Test_IPV4_Allow'
LIMIT 10
```

## Filter by Blocked Requests

```sql
SELECT
  from_unixtime(timestamp / 1000) AS Event_Time,
  httprequest.clientip AS ClientIP,
  httprequest.uri AS URI,
  terminatingruleid AS rule
FROM waf_logs
WHERE action = 'BLOCK'
ORDER BY timestamp DESC
LIMIT 10;
```

## Filter by Blocked Requests for Specific IP and Date

```sql
SELECT
  from_unixtime(timestamp / 1000) AS Event_Time,
  httprequest.clientip AS ClientIP,
  httprequest.uri AS URI,
  terminatingruleid AS rule
FROM waf_logs
WHERE action = 'BLOCK' AND httprequest.clientip = '13.203.120.131' AND "day" >= '2025/09/29' AND "day" < '2025/09/29'
ORDER BY timestamp DESC
LIMIT 10;
```

## Filter by Allowed Requests (Including Default Action)

```sql
SELECT
  from_unixtime(timestamp / 1000) AS Event_Time,
  action,
  -- You can include more fields as needed, @message not available in schema
  terminatingruleid, httprequest
FROM waf_logs
WHERE action = 'ALLOW'
ORDER BY timestamp DESC
LIMIT 20;
```

## Filter Allowed Requests (Excluding Default Action)

```sql
SELECT
  from_unixtime(timestamp / 1000) AS Event_Time,
  action,
  terminatingruleid AS rule,
  httprequest
FROM waf_logs
WHERE action = 'ALLOW'
  AND terminatingruleid != 'Default_Action'
ORDER BY timestamp DESC
LIMIT 10;
```

## Filter on a Specific String in URI or Args

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
terminatingruleid as Rule, action as Action, httprequest.country as Country, httprequest.clientip as ClientIP, httpRequest.httpMethod as Method, httprequest.uri as URI, 
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value AS Host,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent
from "waf_logs"
WHERE lower(coalesce(httprequest.uri, ''))  LIKE '%ldap%'
   OR lower(coalesce(httprequest.args, '')) LIKE '%ldap%'
LIMIT 10
```

## Filter on Host

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
terminatingruleid as Rule, action as Action, httprequest.country as Country, httprequest.clientip as ClientIP, httprequest.uri as URI, 
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value AS Host
from "waf_logs"
WHERE element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value != 'EXT-ALB-FOR-WAF-WITH-S3-LOG-836431639.eu-west-1.elb.amazonaws.com'
LIMIT 10
```

## Filter on POST Requests

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent,
terminatingruleid as Rule, action as Action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.httpMethod as Method, httpRequest.uri as URI, 
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value AS Host
from "waf_logs"
WHERE httpRequest.httpMethod = 'POST'
AND day >= '2025/08/06'
LIMIT 10
```

## Filter for Specific User Agent String

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
day,
terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent
from "waf_logs"
where element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value like '%google%'
LIMIT 10
```

## Filter for Specific Headers (User-Agent, Host, Cookie)

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
day,
httprequest.clientip,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'cookie'), 1).value AS Cookie,
terminatingruleid
from "waf_logs"
where day >= '2025/08/08'
AND element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value = '108.128.21.171'
AND element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/106.0.0.0 Safari/537.36'
AND httprequest.uri = '/Core/Skin/Login.aspx'
AND httprequest.httpmethod = 'HEAD'
order by 1 desc
```

## Filter Requests Not Originating from Country X

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
terminatingRuleId as Rule, action, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value as Host
from "waf_logs"
where httpRequest.country != 'IE'
LIMIT 10
```

## Filter for Cross-Site Scripting or SQL Injection

```sql
SELECT
from_unixtime(timestamp / 1000) AS Event_Time,
terminatingRuleId as Rule, action, terminatingRuleMatchDetails, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value as UserAgent,
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value as Host
from "waf_logs"
where day >= '2025/07/31' AND day < '2025/08/08'
  AND cardinality(terminatingrulematchdetails) > 0
  AND (terminatingrulematchdetails[1].conditiontype LIKE '%XSS%'
   OR terminatingrulematchdetails[1].conditiontype LIKE '%SQL%')
LIMIT 20
```

## Time Series Based on a Terminating Rule

```sql
SELECT
from_unixtime( (cast(timestamp/1000 AS bigint) / 1800) * 1800 ) AS time_bin, -- 1800 sec = 30 min
count(*) AS requestCount
FROM waf_logs
WHERE terminatingruleid = 'AWS-AWSManagedRulesCommonRuleSet'
GROUP BY 1
ORDER BY time_bin;
```

## Summarize Blocked Requests by ClientIP, Country, URI and Rule

```sql
SELECT
terminatingRuleId as Rule, httpRequest.country as Country, httpRequest.clientIp as ClientIP, httpRequest.uri as URI,
count(*) AS RequestCount
From waf_logs
WHERE action = 'BLOCK'
GROUP BY httpRequest.country, httpRequest.clientIp, httpRequest.uri, terminatingRuleId
ORDER BY RequestCount DESC
```

## Top Client IPs with Date Filter

```sql
SELECT
  httprequest.clientip AS ClientIP,
  count(*) AS RequestCount
FROM waf_logs
WHERE day >= '2025/06/20' AND day < '2025/06/30'
GROUP BY httprequest.clientip
ORDER BY RequestCount DESC
LIMIT 5;
```

## Top Countries

```sql
SELECT
httpRequest.country as Country,
count(*) AS RequestCount
From waf_logs
GROUP BY httpRequest.country
ORDER BY RequestCount DESC
LIMIT 10
```

## Top Hosts

```sql
SELECT
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value AS Host,
count(*) AS RequestCount
From waf_logs
GROUP BY element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'host'), 1).value
ORDER BY RequestCount DESC
LIMIT 10
```

## Top Talker with Additional Details

```sql
SELECT count(*) AS countRequests,httprequest.clientip, terminatingruleid, httprequest.uri
FROM "waf_logs" 
WHERE 
 day >=date_format(current_date - interval '7' day, '%Y/%m/%d')  
GROUP BY httprequest.clientip,terminatingruleid, httprequest.uri
ORDER BY count(*) DESC
LIMIT 10
```

## Top URIs

```sql
SELECT
httpRequest.uri as URI,
count(*) AS RequestCount
From waf_logs
GROUP BY httpRequest.uri
ORDER BY RequestCount DESC
LIMIT 10
```

## Top Methods

```sql
SELECT
httpRequest.httpMethod as Method,
count(*) AS RequestCount
From waf_logs
GROUP BY httpRequest.httpMethod
ORDER BY RequestCount DESC
LIMIT 10
```

## Top Terminating Rules

```sql
SELECT
terminatingruleid as Rule,
count(*) AS RequestCount
From waf_logs
GROUP BY terminatingruleid
ORDER BY RequestCount DESC
LIMIT 10
```

## Top UserAgents

```sql
SELECT
element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value AS UserAgent,
count(*) AS RequestCount
From waf_logs
GROUP BY element_at(filter(httprequest.headers, headers -> lower(headers.name) = 'user-agent'), 1).value
ORDER BY RequestCount DESC
LIMIT 10
```

## Top 10 User-Agents for Requests Counted by a Rule

```sql
WITH user_agents AS (
  SELECT 
    w.timestamp,
    w.nonterminatingmatchingrules,
    MAX(CASE WHEN LOWER(h.name) = 'user-agent' 
             THEN h.value END) as user_agent
  FROM waf_logs w
  CROSS JOIN UNNEST(w.httprequest.headers) AS t(h)
  GROUP BY w.timestamp, w.nonterminatingmatchingrules
),
filtered_rules AS (
  SELECT 
    ua.user_agent
  FROM user_agents ua
  CROSS JOIN UNNEST(ua.nonterminatingmatchingrules) AS t(rule)
  WHERE rule.action = 'COUNT'
    AND ua.user_agent IS NOT NULL
)
SELECT 
    user_agent,
    COUNT(*) as requestCount
FROM filtered_rules
GROUP BY user_agent
ORDER BY requestCount DESC
LIMIT 10;
```

## Top 10 User-Agents for Counted Requests (with uniqueIP, first_seen, last_seen)

```sql
WITH user_agents AS (
  SELECT 
    w.timestamp,
    w.httprequest.clientip,
    w.nonterminatingmatchingrules,
    MAX(CASE WHEN LOWER(h.name) = 'user-agent' 
             THEN h.value END) as user_agent
  FROM waf_logs w
  CROSS JOIN UNNEST(w.httprequest.headers) AS t(h)
  GROUP BY w.timestamp, w.httprequest.clientip, w.nonterminatingmatchingrules
),
filtered_rules AS (
  SELECT 
    ua.user_agent,
    ua.clientip,
    ua.timestamp,
    rule.ruleid,
    rule.action
  FROM user_agents ua
  CROSS JOIN UNNEST(ua.nonterminatingmatchingrules) AS t(rule)
  WHERE rule.action = 'COUNT'
    AND ua.user_agent IS NOT NULL
)
SELECT 
    user_agent,
    ruleid,
    action,
    COUNT(*) as requestCount,
    COUNT(DISTINCT clientip) as unique_ips,
    MIN(from_unixtime(timestamp / 1000)) as first_seen,
    MAX(from_unixtime(timestamp / 1000)) as last_seen
FROM filtered_rules
GROUP BY user_agent, ruleid, action
ORDER BY requestCount DESC
LIMIT 10;
```

## Top Traffic by Rate-Based Rule and URI

```sql
SELECT
  httprequest.clientip AS clientip,
  terminatingruleid,
  to_iso8601(from_unixtime( timestamp /(1000 *5 *60)*5*60)) AS five_minute , -- this for every 5 minutes. You can change from 5 to whatever value you want to change the interval period.
  ratebasedrulelist,
  action,
  httprequest.uri,    ---  My AGGREGATION KEY is based on uri. PUT YOUR AGGREGATION KEY HERE. If You have multiple AGGREGATION KEYS, you add them here and also to the group by clause below
  COUNT(*) AS numberOfRequests
FROM "waf_logs"
WHERE
  day >= date_format(current_date - interval '10' day, '%Y/%m/%d') --- YOU CAN CHANGE THE NUMBER OF DAYS  FROM 7 ==> 1 for viewing only sameday data.
AND terminatingruletype = 'RATE_BASED'
GROUP BY  1,2,3 ,4,5,6
ORDER BY five_minute
```

## Find Requests Marked by Malicious or Bot Labels

```sql
SELECT
  httprequest.clientip,
  httprequest.uri,
  label.name,
  COUNT(*) AS hits
FROM table_waflogs
CROSS JOIN UNNEST(labels) AS t(label)
WHERE day BETWEEN '2025/08/10' AND '2025/08/14'
  AND (
    label.name LIKE 'awswaf:managed:aws:known-bad-inputs:%'
    OR label.name LIKE 'awswaf:managed:aws:bot-control:%'
    OR label.name LIKE 'awswaf:managed:aws:anonymous-ip-list:%'
    OR label.name LIKE 'awswaf:managed:aws:sqli:%'
    OR label.name LIKE 'awswaf:managed:aws:xss:%'
  )
GROUP BY httprequest.clientip, httprequest.uri, label.name
ORDER BY hits DESC
LIMIT 10;
```

## List All Unique Labels Triggered in Recent Traffic

```sql
SELECT DISTINCT label.name
FROM table_waflogs
CROSS JOIN UNNEST(labels) AS t(label)
WHERE day BETWEEN '2025/08/01' AND '2025/08/14'
ORDER BY label.name;
```

## Top IPs Triggering Malicious Labels

```sql
SELECT
  httprequest.clientIp AS ip,
  COUNT(*) AS malicious_requests
FROM table_waflogs
CROSS JOIN UNNEST(labels) AS t(label)
WHERE day = '2025/08/14'
  AND (
    label.name LIKE 'awswaf:managed:aws:known-bad-inputs:%'
    OR label.name LIKE 'awswaf:managed:aws:bot-control:%'
    OR label.name LIKE 'awswaf:managed:aws:anonymous-ip-list:%'
  )
GROUP BY ip
ORDER BY malicious_requests DESC
LIMIT 20;
```
