# Evidence index

These are curated, text-only excerpts transcribed from actual console output shared during the lab. They are not synthetic screenshots or complete logs. Omitted identifiers include raw kernel addresses, GUIDs, account names, exact internal networking details and host paths. Raw dumps, logs and backups remain private.

| ID | Evidence | What it establishes |
|---|---|---|
| E01 | [Crash analysis](evidence/01-crash-analysis.md) | Two 0xA bugchecks; differing execution contexts |
| E02 | [Hypervisor diagnostics](evidence/02-virtualization.md) | VM configuration and NEM fallback, matched bugcheck and responsiveness delays |
| E03 | [Backup verification](evidence/03-backup.md) | Backup feature, dedicated storage, successful backup catalog |
| E04 | [Patching](evidence/04-patching.md) | Initial and final OS build, confirmed KB installation |
| E05 | [Server validation](evidence/05-server-validation.md) | Service state, DCDiag and brief event observation |
| E06 | [Client validation](evidence/06-client-validation.md) | SRV resolution, LDAP reachability and DC discovery |

No raw memory dumps or full log files are included. Evidence supports service restoration and maintenance, not a proven crash root cause or tested disaster recovery.
