https://docs.aws.amazon.com/athena/latest/ug/query-examples-cloudtrail-logs.html




CREATE EXTERNAL TABLE IF NOT EXISTS table_cloudtrail (
  eventversion STRING,
  useridentity STRUCT<
    type:STRING,
    principalid:STRING,
    arn:STRING,
    accountid:STRING,
    invokedby:STRING,
    accesskeyid:STRING,
    onbehalfof: STRUCT<
      userid: STRING,
      identitystorearn: STRING>,
    sessioncontext:STRUCT<
      sessionissuer:STRUCT<
        type:STRING,
        principalid:STRING,
        arn:STRING,
        accountid:STRING,
        username:STRING>,
      attributes:STRUCT<
        creationdate:STRING,
        mfaauthenticated:STRING>,
      ec2roledelivery:string,
      webidfederationdata: STRUCT<
        federatedprovider: STRING,
        attributes: map<string,string>>
    >,
    identitystore: STRUCT<
      credentalid: STRING,
      identitystorearn: STRING>
  >,
  eventtime STRING,
  eventsource STRING,
  eventname STRING,
  awsregion STRING,
  sourceipaddress STRING,
  useragent STRING,
  errorcode STRING,
  errormessage STRING,
  requestparameters STRING,
  responseelements STRING,
  additionaleventdata STRING,
  requestid STRING,
  eventid STRING,
  resources ARRAY<STRUCT<
    arn:STRING,
    accountid:STRING,
    type:STRING>>,
  eventtype STRING,
  apiversion STRING,
  readonly STRING,
  recipientaccountid STRING,
  serviceeventdetails STRING,
  sharedeventid STRING,
  vpcendpointid STRING,
  vpcendpointaccountid STRING,
  eventcategory STRING,
  addendum STRUCT<
    reason:STRING,
    updatedfields:STRING,
    originalrequestid:STRING,
    originaleventid:STRING>,
  sessioncredentialfromconsole STRING,
  edgedevicedetails STRING,
  tlsdetails STRUCT<
    tlsversion:STRING,
    ciphersuite:STRING,
    clientprovidedhostheader:STRING>,
  insightdetails STRUCT<
    insighttype: STRING,
    state: STRING,
    eventsource: STRING,
    eventname: STRING,
    statistics: STRUCT<
      baseline: STRUCT<
        average: DOUBLE>,
      insight: STRUCT<
        average: DOUBLE,
        deviation: DOUBLE>
    >
  >,
  managementevent BOOLEAN,
  readwritetype STRING,
  detachedpolicy STRING,
  eventoutcome STRING,
  compliancecheckdetails STRING,
  sessionissuerarn STRING,
  identitytype STRING
)
PARTITIONED BY (region string, day string)
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
STORED AS INPUTFORMAT 'com.amazon.emr.cloudtrail.CloudTrailInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION 's3://cloudtrail-awslogs-593664021363-dhbyzizl-isengard-do-not-delete/AWSLogs/593664021363/CloudTrail/'
TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.region.type' = 'enum',
  'projection.region.values' = 'ap-northeast-1,ap-northeast-2,ap-northeast-3,ap-south-1,ap-southeast-1,ap-southeast-2,ca-central-1,eu-central-1,eu-north-1,eu-west-1,eu-west-2,eu-west-3,sa-east-1,us-east-1,us-east-2,us-west-1,us-west-2',
  'projection.day.type' = 'date',
  'projection.day.range' = '2023/04/01,NOW',
  'projection.day.format' = 'yyyy/MM/dd',
  'projection.day.interval' = '1',
  'projection.day.interval.unit' = 'DAYS',
  'storage.location.template' = 's3://cloudtrail-awslogs-593664021363-dhbyzizl-isengard-do-not-delete/AWSLogs/593664021363/CloudTrail/${region}/${day}/'
);




I want to find which users launched new instances after July 1st 2025 in ap-south-1, and sort it in descending order.
SELECT eventname, useridentity.sessionContext.sessionissuer.username, useridentity.sessionContext, eventtime, requestparameters, responseelements 
FROM table_cloudtrail
WHERE region = 'ap-south-1' AND eventname = 'RunInstances'AND eventtime > '2025-07-01T00:00:00Z'
ORDER BY eventtime DESC
LIMIT 10;



I want to track an Access Key Activity
SELECT eventname, useridentity.sessionContext.sessionissuer.username, sourceIPAddress, eventtime, requestparameters 
FROM table_cloudtrail
WHERE (useridentity.accessKeyID = 'aceessjeuiudscib') AND eventtime > '2025-05-01T00:00:00Z'
ORDER BY eventtime ASC
LIMIT 10



I want to look for new users created after March 25th
SELECT eventname, useridentity.sessionContext.sessionissuer.username, eventtime, requestparameters, responseelements 
FROM table_cloudtrail
WHERE eventname = 'CreateUser'AND eventtime > '2025-01-01T00:00:00Z'
ORDER BY eventtime DESC

