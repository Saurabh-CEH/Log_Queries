# ALB Connection Logs - Athena Queries

## Create Table

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS table_alb_connection_logs (
         time string,
         client_ip string,
         client_port int,
         listener_port int,
         tls_protocol string,
         tls_cipher string,
         tls_handshake_latency double,
         leaf_client_cert_subject string,
         leaf_client_cert_validity string,
         leaf_client_cert_serial_number string,
         tls_verify_status string,
         conn_trace_id string
         )
            PARTITIONED BY
            (
             day STRING,
             alb STRING
            )
            ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.RegexSerDe'
            WITH SERDEPROPERTIES (
            'serialization.format' = '1',
            'input.regex' =
             '([^ ]*) ([^ ]*) ([0-9]*) ([0-9]*) ([A-Za-z0-9.-]*) ([^ ]*) ([-.0-9]*) \"([^\"]*)\" ([^ ]*) ([^ ]*) ([^ ]*) ?([^ ]*)?( .*)?'
            )
            LOCATION 's3://my-alb-connection-logs-bucket/'
            TBLPROPERTIES
            (
             "projection.enabled" = "true",
             "projection.alb.type" = "enum",
             "projection.alb.values" = 'alb-cw,alb-s3',
             "projection.day.type" = "date",
             "projection.day.range" = "2025/01/01,NOW",
             "projection.day.format" = "yyyy/MM/dd",
             "projection.day.interval" = "1",
             "projection.day.interval.unit" = "DAYS",
             "storage.location.template" = "s3://my-alb-connection-logs-bucket/${alb}/AWSLogs/123456789012/elasticloadbalancing/eu-west-1/${day}"
            )
```
