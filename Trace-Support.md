```bash
# StartTrace
curl -d '{"file": "trace.txt", "filter": "kTraceFilterNone"}' "http://somehost:port/db/mydb?cmd=StartTrace"
# EndTrace
curl -d '{}' "http://somehost:port/db/mydb?cmd=EndTrace"
```

Start | End
-----|-----
StartTrace | EndTrace
StartIOTrace | EndIOTrace
StartBlockCacheTrace | EndBlockCacheTrace
