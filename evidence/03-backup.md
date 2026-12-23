# E03 — System State backup

Initial check:

```text
[ ] Windows Server Backup  Windows-Server-Backup  Available
ERROR - No backup was found.
```

Feature installation:

```text
Success Restart Needed Exit Code Feature Result
True    No             Success   {Windows Server Backup}
```

New disk after attaching the VDI:

```text
Number  PartitionStyle  OperationalStatus  SizeGB
0       MBR             Online             50
1       RAW             Online             40
```

Provisioning verified:

```text
DriveLetter     : E
FileSystemLabel : AD-Backup
FileSystem      : NTFS
HealthStatus    : Healthy
SizeRemaining   : 42843279360
```

Backup completed successfully. Catalog output:

```text
Backup time: 12/23/2026 1:14 PM
Backup target: Fixed Disk labeled E:
Version identifier: 12/23/2026-21:14
Can recover: Volume(s), File(s), Application(s), System State
```

Snapshot identifier omitted. Recovery capability is catalog-reported, not an independently tested restore. The additional VDI is local to the same host; an independent backup remains recommended.
