# Windows Server Incident & Recovery Lab

Hands-on investigation of recurring Windows Server 2022 domain controller crashes, followed by backup preparation, controlled patching and service validation in an isolated virtual lab.

**Result:** Server operational after maintenance; permanent crash resolution remains unconfirmed.

## Environment

| Component | Lab configuration |
|---|---|
| Server | Windows Server 2022 Standard Evaluation; Active Directory Domain Services, DNS |
| Client | Windows 11, domain joined |
| Hypervisor | Oracle VirtualBox 7.2.8, Guest Additions 7.2.8 |
| Server allocation | 4 vCPUs, 8 GiB RAM, 50 GiB system disk |
| Backup storage | Separate 40 GiB dynamically allocated VDI, GPT/NTFS |
| Tools | PowerShell, WinDbg, Event Viewer, VBoxManage, Windows Server Backup, Jira Service Management |

Hostnames and identifiers in the evidence are generalized or omitted. This is a personal lab, not production employment experience.

## Incident and approach

On December 23, 2026, the domain controller became unresponsive. Windows logged an unexpected restart and a kernel bugcheck. A historical July minidump revealed a recurring bugcheck pattern.

1. Confirmed service availability and performed domain controller diagnostics.
2. Compared two minidumps in WinDbg and correlated the December bugcheck with VirtualBox logs.
3. Audited VM configuration and confirmed NEM operation through the Microsoft host hypervisor.
4. Preserved diagnostic logs and dumps privately.
5. Provisioned a backup disk, installed Windows Server Backup, and completed a System State backup.
6. Investigated intermittent console responsiveness while preserving network services and the active backup.
7. Applied the December Windows Server security update, allowing automatic retry after a prolonged restart.
8. Verified the updated OS build and domain controller health from both the server and the client.

## Results

| Check | Outcome |
|---|---|
| Historical crash pattern | Both dumps reported bugcheck 0xA and parameter 2 = 0xFF; different failure buckets |
| Virtualization | NEM mode confirmed; causal link to guest crashes not established |
| Backup | Successful System State backup; catalog lists System State recovery |
| OS patch level | 20348.5256 → 20348.6019 |
| Cumulative update | KB5143584 verified with Get-HotFix |
| NTDS, DNS, Netlogon | Running |
| DCDiag | Connectivity, Advertising, NetLogons, Services passed |
| Client connectivity | DNS SRV lookup, LDAP TCP 389, DC discovery passed |
| Crash observation | No matching System events returned for IDs 41/1001/6008 since latest boot at the time of testing |
| Incident state | Operational; monitoring and investigation remain open |

## Known limitations

- Neither a kernel driver, VirtualBox NEM, nor clipboard integration was proven to cause the crashes.
- A temporary clipboard-disable change reduced one potential integration variable; recovery of console interaction does not establish causality. Long-term effectiveness was not tested.
- Backup verification was catalog-based; restoration was not tested. The VDI resides on the same host and is not a substitute for independent/off-host or bare-metal recovery.
- An earlier DCDiag DNS test passed with warnings about the NAT-facing adapter and failed LDAP SRV resolution on that interface. Explicit DNS queries to the internal adapter worked. The NAT-side finding remains open.
- Short post-restart observation does not establish permanent stability.
- The prior RDP incident was handled separately in the Jira lab; this project's validation establishes DC reachability and discovery, not a new end-to-end RDP test.

## Documentation

- [Evidence index](EVIDENCE.md) — selected, sanitized output excerpts and interpretation.
- [Troubleshooting runbook](docs/runbook.md) — practical diagnostic and recovery workflow.
- [Incident timeline](docs/incident-timeline.md) — maintenance, validation and follow-up.
- [Reference links](docs/references.md) — vendor documentation.

Related practice: Jira Service Management incident triage, SLA and automation configuration, technical notes, and customer communications.
