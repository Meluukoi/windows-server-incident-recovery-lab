# Incident timeline and follow-up

| Phase | Observed outcome |
|---|---|
| July 28, 2026 | Historical 0xA minidump later identified |
| December 23, morning | Domain controller freeze, unexpected restart, bugcheck observed; critical AD services recovered |
| Initial diagnostics | DCDiag core tests passed; DNS warning observed for NAT adapter; internal SRV lookup succeeded |
| Investigation | WinDbg analysis, VirtualBox version/configuration and log checks, private evidence preservation |
| Backup preparation | Windows Server Backup installed; 40 GiB separate virtual disk provisioned and formatted |
| Backup (1:14 PM catalog time) | Intermittent guest console responsiveness; client DNS/LDAP worked; clipboard disabled; System State backup completed and catalog verified |
| Update (first restart) | Prolonged "Getting Windows ready" screen; display distortion; unchanged process I/O counters over sampled intervals; graceful shutdown request was recommended, not independently verified |
| Update (retry) | Server returned to Windows; original OS build remained; Windows Update logs showed new installation at 2:24 PM |
| Final restart | Build 20348.6019 and KB5143584 confirmed |
| Final validation | DNS, NTDS and Netlogon running; DCDiag checks passed; client SRV, LDAP and discovery successful |
| Follow-up | Reassess stability on next working day; investigate NAT-side DNS warning; test independent recovery in isolation |

## Incident status

Jira incident ITSD-3 was used for investigation updates. The lab is operational after maintenance; do not mark the underlying crash mechanism as fixed or claim an SLA outcome not measured. Leave the incident in monitoring/work in progress until follow-up evidence supports resolution.

### Recommended follow-up

- Repeat current-boot event checks and core AD diagnostics.
- Review any new dumps and compare failure buckets.
- Confirm client authentication and Group Policy as separate functional checks.
- Verify DNS configuration on both NICs, without disrupting the working internal zone.
- Test a restore in an isolated recovery environment; consider a separate off-host backup.
- If freezes recur, investigate virtualization backend, guest/host drivers and hardware evidence before changing Hyper-V, Docker, or security settings.
