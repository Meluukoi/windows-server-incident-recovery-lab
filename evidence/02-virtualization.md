# E02 — Virtualization diagnostics

Selected VBoxManage output:

```text
7.2.8r173730
memory=8192
cpuexecutioncap=100
cpus=4
nested-hw-virt="off"
hwvirtex="on"
nestedpaging="on"
ioapic="on"
paravirtprovider="default"
effparavirtprovider="hyperv"
GuestAdditionsVersion="7.2.8 r173730"
```

Runtime log snippets:

```text
HM: HMR3Init: Attempting fall back to NEM: VT-x is not available
NEM: WHvCapabilityCodeHypervisorPresent is TRUE, so this might work...
NEM: NEMR3Init: Snail execution mode is active!
NEM: Successfully set up partition [identifiers omitted]
```

During a later backup session:

```text
VMMDev: vmmDevHeartbeatFlatlinedTimer: Guest seems to be unresponsive. Last heartbeat received 101 seconds ago
```

Repeated clipboard errors and timing lag were observed. LDAP and DNS still responded from the client; Ctrl+Alt+Del restored interaction after the shared clipboard was disabled. The backup was found to be progressing at 55%, then completed. The observations do not isolate a causal relationship.

The guest paravirtualization provider alone is not proof of the host execution backend; the NEM and WHv runtime log lines are the stronger evidence. Raw VBox logs were exported privately before subsequent restarts.
