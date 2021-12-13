### How do I enable log delivery?

```weed s3 -auditLogConfig=/etc/seaweedfs/auditLogConfig.json```

#### Example config defaults:
```
{
    "fluent_port": 24224,
    "fluent_host": "127.0.0.1",
    "FluentNetwork": "tcp",
    "Timeout": 3,
    "WriteTimeout": 0,
    "BufferLimit": 8192,
    "RetryWait": 500,
    "MaxRetry": 13,
    "MaxRetryWait": 60000,
    "TagPrefix": "",
    "Async": true
}
```

### Access log format

```
{"requester":"bennu","host_id":"api-698ccd9645-sccv6","status":200,"time":1639395995,"operation":"REST.PUT.OBJECT","remote_ip":"10.106.70.45","signature_version":"SigV4","bucket":"bennu-files","user_agent":"Python/3.8 aiohttp/3.6.2","key":"/2021/12/13/a029a35d-b73c-42f1-9540-7f0370a17f7c","request_id":"c89f2a45eebc63f2b01aca823a1f6cba","host_header":"bennu-files.s3-proxy.svc","error_code":""}
{"requester":"bennu","host_id":"api-698ccd9645-g8fht","status":200,"time":1639395992,"operation":"REST.GET.OBJECT","remote_ip":"10.106.70.45","signature_version":"SigV4","bucket":"bennu-files","user_agent":"Python/3.8 aiohttp/3.6.2","key":"/2021/12/13/69f82cd8-ff31-476d-aa53-5e1e2109b84c","request_id":"570ceb8d3b8c31d51070910a78b26045","host_header":"bennu-files.s3-proxy.svc","error_code":""}
```

