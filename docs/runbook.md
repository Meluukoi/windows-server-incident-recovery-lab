# Windows Server incident recovery runbook

This workflow is intended for a non-production lab. Confirm the target VM and permissions before any change. Gather evidence first, perform controlled maintenance, and validate service availability afterward.

## 1. Diagnose the guest

Run in elevated PowerShell on the server:

```powershell
Get-Service NTDS,DNS,Netlogon
dcdiag /test:Advertising /test:Services /test:NetLogons
Get-ChildItem C:\Windows\Minidump
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
    Select-Object ProductName, CurrentBuild, UBR
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
```

Use WinDbg to open a privately copied dump, then run `!analyze -v`. Record bugcheck code, IRQL parameter, module, failure bucket and stack context. Do not publish raw dumps.

## 2. Examine virtualization on the Windows host

```powershell
$VBox = "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe"
& $VBox --version
& $VBox list vms
# Replace with the actual registered VM UUID from the inventory.
$VM = 'REPLACE_WITH_VM_UUID'
& $VBox showvminfo $VM --machinereadable |
    Select-String '^(memory|cpus|paravirtprovider|effparavirtprovider|GuestAdditionsVersion)='
& $VBox showvminfo $VM --log 0 |
    Select-String 'NEM:|HM:|BugCheck|Guest seems to be unresponsive'
```

The registered VM display name may differ from the Windows hostname and can contain trailing whitespace. Use the verified UUID. Preserve relevant log files privately before log rotation.

If console input is unavailable, test services from the client first. Do not infer a guest crash from slow display rendering alone. A clipboard-disable change is reversible; it was used here to eliminate a suspected integration variable, not as a proven fix.

## 3. Backup and change preparation

- Check existing backup records with `wbadmin get versions`.
- Install Windows Server Backup with `Install-WindowsFeature Windows-Server-Backup -IncludeManagementTools` if not installed.
- Under a controlled shutdown, provision an additional virtual disk. Confirm the new RAW disk's size and identity, and exclude boot/system disks before initializing it.
- Format only the newly provisioned disk as NTFS and verify the destination. In this lab it was E:.
- Start backup: `wbadmin start systemstatebackup -backupTarget:E:`
- Check progress in another elevated prompt with `wbadmin get status`.
- Verify catalog: `wbadmin get versions -backupTarget:E:`

Do not format an existing disk or interrupt an active backup. System State is not equivalent to an independently tested bare-metal recovery image. Keep backup components and raw dumps out of version control.

## 4. Maintenance

Use Windows Update to check applicable security updates and confirm prerequisites and known issues against Microsoft documentation. Schedule and perform normal Windows restarts.

If an update seems stalled, check the VM log, actual process CPU/I/O counters and guest reachability if applicable. Short periods without I/O or display changes do not prove that the update has failed. Do not force power off during update configuration. If recovery becomes unavoidable, preserve logs and assess the backup/recovery plan first.

Check Windows Update events before a retry:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='System'
    ProviderName='Microsoft-Windows-WindowsUpdateClient'
    StartTime=(Get-Date).AddHours(-4)
} -MaxEvents 15 | Format-List TimeCreated, Id, LevelDisplayName, Message
```

## 5. Validation

Run the server checks again and confirm the expected KB. Check new System events from the latest boot:

```powershell
$Boot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
Get-WinEvent -FilterHashtable @{
    LogName='System'
    StartTime=$Boot
    Id=41,1001,6008
} -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName, Message
```

An empty result is preliminary evidence only; inspect any query errors and other relevant event types before declaring complete health.

Run on the domain-joined client (replace placeholders with the lab's actual values):

```powershell
$Domain = 'REPLACE_WITH_LAB_DOMAIN'
$DC = 'REPLACE_WITH_INTERNAL_DC_IP'
Resolve-DnsName "_ldap._tcp.$Domain" -Type SRV -Server $DC
Test-NetConnection $DC -Port 389
nltest /dsgetdc:$Domain /force
```

Document results, limitations and remaining checks. Service restoration, verified patching, tested backup restoration and permanent root-cause resolution are separate milestones.
