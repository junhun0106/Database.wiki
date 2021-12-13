```
SELECT S.SPID, S.hostname, S.LOGINAME, S.LOGIN_TIME, S.LAST_BATCH, S.status, C.CLIENT_NET_ADDRESS
FROM sys.sysprocesses S, sys.dm_exec_connections C
WHERE S.spid = C.SESSION_ID and s.hostname='LAPULAS';
```