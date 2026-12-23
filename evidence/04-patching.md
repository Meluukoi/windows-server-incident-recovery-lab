# E04 — Patch management

Before maintenance:

```text
ProductName                             CurrentBuild  UBR
Windows Server 2022 Standard Evaluation 20348         5256
```

Windows Update Agent offered the December cumulative Windows Server update, .NET update and Malicious Software Removal Tool. On the first restart the base OS build remained unchanged; the event log then recorded automatic installation of KB5143584 again. A second controlled restart succeeded.

After maintenance:

```text
CurrentBuild UBR
20348        6019

Description : Security Update
HotFixID    : KB5143584
InstalledOn : 12/23/2026 12:00:00 AM
```

Other observed successful updates included KB890830, KB5139776 (.NET), KB2267602 (Defender definitions) and servicing stack KB5134643.

This proves the target patch was installed, not that it permanently fixed the crash.
