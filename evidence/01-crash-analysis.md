# E01 — Crash analysis

## Historical July 28, 2026 dump

Selected WinDbg fields:

```text
IRQL_NOT_LESS_OR_EQUAL (a)
BUGCHECK_CODE:  a
BUGCHECK_P2: ff
PROCESS_NAME:  Registry
SYMBOL_NAME:  nt!KiIpiInterrupt+0
IMAGE_NAME:  ntkrnlmp.exe
FAILURE_BUCKET_ID:  AV_nt!KiIpiInterrupt
VIRTUAL_MACHINE:  VirtualBox
```

The stack included NTFS file allocation and registry hive flushing. These identify the execution context, not the cause.

## December 23, 2026 dump

Windows System events recorded a bugcheck 0x0000000a and an unexpected restart. The historical VirtualBox log recorded the same four bugcheck parameters as the Windows event (addresses withheld here).

| Field | July | December |
|---|---|---|
| Bugcheck | 0xA | 0xA |
| IRQL parameter | 0xFF | 0xFF |
| Interrupt context | KiIpiInterrupt | KiDpcInterrupt |
| Process | Registry | svchost.exe |
| Failure bucket | AV_nt!KiIpiInterrupt | AV_msrpc!OICF_POINTER_QUEUE_STATE::Allocate |

The shared bugcheck and unusual IRQL parameter support investigating recurring kernel instability. Different stacks and modules do not prove a single root cause. The raw dumps are private.
