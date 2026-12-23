# E05 — Server health checks

Selected PowerShell output:

```text
Status   Name       DisplayName
Running  DNS        DNS Server
Running  Netlogon   Netlogon
Running  NTDS       Active Directory Domain Services
```

Selected DCDiag output (server name generalized):

```text
[DC] passed test Connectivity
[DC] passed test Advertising
[DC] passed test NetLogons
[DC] passed test Services
```

Most recent boot observed: December 23, 2026, 2:37:30 PM (local).

The System event query for IDs 41, 1001 and 6008 since that boot returned no matching events in the provided output. This was an initial check only; it is not proof of permanent stability and does not exclude other event types or historical failures.
