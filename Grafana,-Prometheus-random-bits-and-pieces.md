## Sum rate over multiple series

```
sum by (method, status, uri) (irate(http_server_requests_seconds_count{job="$application", uri!~".*actuator.*"}[5m]))
```