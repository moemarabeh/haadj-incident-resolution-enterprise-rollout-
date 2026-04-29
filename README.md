# Hybrid Azure AD Join — Incident Resolution & Enterprise Rollout

**Organization:** National Insurance Company  
**Infrastructure:** Windows Server 2022, Azure AD (Entra ID), AAD Connect v2.6.3.0  
**Scale:** All domain-joined Windows 11 endpoints across multiple branches  
**Duration:** Investigation + fix in 1 day, rollout ongoing  

---

## Overview

Every domain-joined Windows 11 machine across the organization was silently failing Hybrid Azure AD Join (HAADJ) registration. Devices never appeared in Entra ID as hybrid-joined, meaning Conditional Access policies, device-based SSO, and compliance enforcement were non-functional for all endpoints.

This repository documents the full investigation, root cause discovery, fix applied, and the scripted enterprise rollout — including machine rename to a standardized NIC naming convention as part of the same operation.

---

## Environment

| Component | Detail |
|---|---|
| AD Domain | nic-pal.com |
| Domain Controllers | Windows Server 2022 |
| AAD Connect Version | 2.6.3.0 |
| Sync Mode | Password Hash Sync + Seamless SSO |
| Windows Version | Windows 11 Pro (Build 26200) |
| AZUREADSSOACC | Present — AES128 + AES256 + RC4 |
| SCP | Configured in AD |

---

## Problem Statement

All machines were attempting HAADJ registration and failing with:

```
Join error code: invalid_request
Join error subcode: error_missing_device
Join message: The device object by the given id (...) is not found.
Server operation: DeviceRenew
```

Running `dsregcmd /debug` as SYSTEM also showed Kerberos failures:

```
GetCloudKerbTokenWorker: Failed to get Kerberos ticket for SPN
"adrs/enterpriseregistration.windows.net" — error code: 0x8009030c
GetCloudKerbTokenWorker: Failed ... error code: 0x80090300
```

**Impact:** Zero machines Hybrid Azure AD Joined. No device-based Conditional Access, no device compliance, no Seamless SSO for any endpoint.

---

## Investigation

### Items Ruled Out

The following were investigated and eliminated as root causes before the actual cause was identified:

| Item | Finding |
|---|---|
| MaxTokenSize | Set to 65535 and rebooted — no change |
| Cloud Kerberos Trust | Not configured — not required for standard HAADJ |
| AZUREADSSOACC health | Present and healthy — not the cause |
| SCP configuration | Correctly pointed to tenant — not the cause |
| Machine-specific issue | 3 machines tested, all identical failure |
| Kerberos SSP errors (0x80090300 / 0x8009030c) | Symptoms of missing device, not root cause |
| Realm mapping registry key | Added to wrong path — no effect |
| Azure AD Kerberos Server objects | Not required for standard HAADJ |

### Kerberos ETW Trace

A Kerberos ETW trace was captured using:
- `{BBA3ADD2-C229-4CDB-AE2B-57EB6966B0C4}` — AD Kerberos Client
- `{98E6CFCB-EE0A-41E0-A57B-622D4E1B30B1}` — Microsoft-Windows-Security-Kerberos

Decoded cloud Kerberos attempts showed:
- **Realm = NIC-PAL.COM** on cloud SPN attempts (should route to KERBEROS.MICROSOFTONLINE.COM)
- **Target = NONE** — SSP could not identify the cloud SPN target

This was a symptom, not the root cause. The Kerberos SSP was failing because the device did not exist in Entra — there was nothing to authenticate against.

### AAD Connect Connector Space

Querying the AAD Connect connector space for a test machine returned `Exception code 80230405 — object not found`. The machine account existed in AD but had never been imported or exported by AAD Connect.

---

## Root Cause

> **The OU containing all company computers (`OU=Laptops,OU=Company Computers`) was excluded from the AAD Connect sync scope. No machine accounts were ever synced to Entra ID. HAADJ registration failed organization-wide because Entra had no record of any device.**

This misconfiguration was present from initial AAD Connect setup. Every machine had been attempting `DeviceRenew` (re-registration) against a device record that had never been created in Entra.

---

## Fix

### 1. Add Computer OUs to AAD Connect Sync Scope

In Synchronization Service Manager:
- Connectors → nic-pal.com → Properties → Configure Directory Partitions → Containers
- Added `OU=Laptops`, `OU=Workstations`, and all other relevant computer OUs to included containers

### 2. Run Delta Sync

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

### 3. Verify Export to Entra

```powershell
$obj = Get-ADSyncCSObject -ConnectorName "nic-pal.com" `
  -DistinguishedName "CN=<machine>,OU=Laptops,OU=Company Computers,DC=nic-pal,DC=com" `
  -SkipDNValidation

# Expected: IsConnector: True + valid MVObjectId
```

Confirmed two connectors linked in metaverse: AD connector + AAD connector — device exported to Entra.

### 4. Clear Stale State and Re-register

```cmd
dsregcmd /leave
shutdown /r /t 0
```

### 5. Result

```
AzureAdJoined    : YES
DomainJoined     : YES
DeviceAuthStatus : SUCCESS
TpmProtected     : YES
AzureAdPrt       : YES
CloudTgt         : YES
KeySignTest      : PASSED
```

Seamless SSO confirmed — user opened all Microsoft 365 URLs without a password prompt.

---

## Enterprise Rollout

With the root cause fixed, a scripted rollout was designed to:
1. Rename all machines to the NIC naming convention (`CCC-username-LP/PC`)
2. Clear stale HAADJ state
3. Trigger HAADJ re-registration automatically on reboot
4. Log results per machine to CSV

### Approach

- **WinRM** enabled across all machines via Group Policy (firewall rule + service + listener)
- **CSV-driven** — IT admin prepares `CurrentName` (FQDN) and `NewName` per machine
- **Rename + HAADJ in a single reboot** — Rename-Computer, dsregcmd /leave, and a 10-minute user warning, all executed remotely via `Invoke-Command`
- **Delta sync timing** — AAD Connect delta sync is run immediately after the rollout script, within the 10-minute countdown window, so Entra has the device record ready when machines reboot

### Pre-Rollout Workflow (Per Wave)

Before running the rollout script, the following steps are mandatory:

**Step 0 — Resolve device names from IPs**

When only IP addresses are known (e.g. branch devices), retrieve hostnames via WMI — more reliable than DNS since it queries the OS directly regardless of stale DNS records:

```powershell
$ips = @("<branch-IP-1>","<branch-IP-2>","<branch-IP-3>")
$ips | ForEach-Object {
    try {
        $name = (Get-WmiObject -ComputerName $_ -Class Win32_ComputerSystem -ErrorAction Stop).Name
        Write-Host "$_ --> $name"
    } catch {
        Write-Host "$_ --> UNREACHABLE" -ForegroundColor Red
    }
}
```

**Step 1 — Prepare machines.csv**

Fill `CurrentName` (FQDN) and `NewName` for all machines in this wave. NewName must be ≤15 characters.

**Step 2 — Move machines to Temp-HAADJ OU, then run pre-check script**

After moving machines to `OU=Temp-HAADJ` and allowing GPO to apply (`gpupdate /force` on each device or via `Invoke-GPUpdate`), run the pre-check script against all machines in the wave:

```powershell
$computers = @("PC1.nic-pal.com","PC2.nic-pal.com")

foreach ($pc in $computers) {
    Write-Host "`n=== $pc ===" -ForegroundColor Cyan

    # DNS vs actual IP — detects stale DNS records
    try {
        $dnsIP    = (Resolve-DnsName $pc -ErrorAction Stop | Where-Object { $_.Type -eq "A" }).IPAddress
        $actualIP = (Get-WmiObject -ComputerName $pc -Class Win32_NetworkAdapterConfiguration |
                     Where-Object { $_.IPAddress -and $_.DefaultIPGateway }).IPAddress[0]
        $match    = if ($dnsIP -eq $actualIP) { "MATCH" } else { "MISMATCH" }
        $color    = if ($dnsIP -eq $actualIP) { "Green" } else { "Red" }
        Write-Host "DNS IP    : $dnsIP | Actual: $actualIP | $match" -ForegroundColor $color
    } catch { Write-Host "DNS/IP check failed: $_" -ForegroundColor Red }

    # Domain joined — must be YES for HAADJ to work
    try {
        $joined = (Get-WmiObject -ComputerName $pc -Class Win32_ComputerSystem).PartOfDomain
        $color  = if ($joined) { "Green" } else { "Red" }
        Write-Host "Domain    : $(if ($joined) {'YES'} else {'NO - not domain joined'})" -ForegroundColor $color
    } catch { Write-Host "Domain check failed: $_" -ForegroundColor Red }

    # Device type — confirms LP or PC suffix for NewName
    try {
        $cs   = Get-WmiObject -ComputerName $pc -Class Win32_ComputerSystem -ErrorAction Stop
        $type = if ($cs.PCSystemType -eq 2) { "Laptop" } elseif ($cs.PCSystemType -eq 1) { "Desktop" } else { "Unknown" }
        Write-Host "Model     : $($cs.Model) | Type: $type"
    } catch { Write-Host "WMI failed: $_" -ForegroundColor Red }

    # Port 5985
    $tnc  = Test-NetConnection -ComputerName $pc -Port 5985 -WarningAction SilentlyContinue
    $color = if ($tnc.TcpTestSucceeded) { "Green" } else { "Red" }
    Write-Host "Port 5985 : $(if ($tnc.TcpTestSucceeded) {'OPEN'} else {'BLOCKED'})" -ForegroundColor $color

    # WinRM
    try {
        Test-WSMan $pc -ErrorAction Stop | Out-Null
        Write-Host "WinRM     : OK" -ForegroundColor Green
    } catch {
        Write-Host "WinRM     : FAILED - $($_.Exception.Message)" -ForegroundColor Red
    }
}
```

All checks must pass before running the rollout script. Fix any failures using the troubleshooting section below.

**Step 3 — Run Delta Sync, then run rollout script**

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
# Wait 3-5 min, verify machines appear in Entra as Pending, then:
.\HAADJ_Rollout.ps1
```

**Step 4 — Immediately run Delta Sync again after rollout script completes**

Do this within the 10-minute reboot countdown — see rollout timing section.

### Key Technical Detail — FQDN Requirement

`Invoke-Command` must use the machine's FQDN (e.g., `pc-name.nic-pal.com`), not the short NetBIOS name. Kerberos SPN resolution fails with short names, causing WinRM authentication to break even when the machine is reachable by ping.

### Rollout Script (simplified)

```powershell
$domainCred = Get-Credential -Message "Enter Domain Admin credentials"
$machines   = Import-Csv "C:\machines.csv"

foreach ($m in $machines) {
    Invoke-Command -ComputerName $m.CurrentName -ScriptBlock {
        param($newName, $cred)
        Rename-Computer -NewName $newName -DomainCredential $cred -Force -ErrorAction Stop
        dsregcmd /leave
        shutdown /r /t 600 /c "IT Maintenance: Device restarts in 10 min."
    } -ArgumentList $m.NewName, $domainCred
}
```

---

## Rollout Phase — Issues Encountered & Fixes

These issues were discovered during the live branch rollout and are documented here to prevent recurrence.

---

### Issue 1: WinRM Firewall Rule Not Applied via GPO

**Symptom:** `Test-NetConnection <device> -Port 5985` fails even after GPO applied and confirmed in `gpresult /r`. WinRM service running, listener configured correctly (`Source="GPO"`), but port blocked.

**Diagnosis:**
```powershell
# Remote check via WMI (port 135 — works before WinRM)
Invoke-WmiMethod -ComputerName <device> -Class Win32_Process -Name Create `
  -ArgumentList 'cmd /c netsh advfirewall firewall show rule name="Windows Remote Management (HTTP-In)" verbose > C:\winrm_rule.txt'
Get-Content \\<device>\c$\winrm_rule.txt
```

**Finding:** Both WinRM firewall rules showed `Enabled: No` and `Rule source: Local Setting`. GPO was configuring the WinRM service and listener but not managing the firewall rules. The GPO did not contain a Windows Firewall inbound rule — only the Administrative Template settings.

**Fix:** Add a predefined inbound firewall rule to the WinRM GPO:
- `GPMC → WinRM GPO → Computer Config → Windows Settings → Security Settings → Windows Firewall with Advanced Security → Inbound Rules`
- New Rule → Predefined → **Windows Remote Management** → enable HTTP-In rule
- Profiles: Domain + Private (add Public if devices connect from public networks)

After adding, rules show `Rule source: Group Policy` and `Enabled: Yes` on next GPO refresh.

**Note:** GPO creates a new rule entry — it does not enable the existing local rules. Both can coexist.

---

### Issue 2: FortiGate Blocking WinRM Between HQ and Branch Sites

**Symptom:** `Test-NetConnection <branch-device> -Port 5985` fails from HQ DC. Port 135 (WMI/RPC) is reachable, WMI queries work, but port 5985 is blocked. Telnet from branch FortiGate to device:5985 succeeds.

**Diagnosis — FortiGate flow debug on HQ firewall:**
```
diagnose debug flow filter addr <branch-device-ip>
diagnose debug flow filter port 5985
diagnose debug flow trace start 20
diagnose debug enable
```

**Finding:**
```
func=fw_forward_handler line=839 msg="Denied by forward policy check (policy 0)"
```

Traffic from HQ DC (`<internal-LAN-interface>` interface) was routed correctly toward branch via `<VPN-tunnel-interface>` tunnel, but no firewall policy permitted the forward. The branch FortiGate already had a policy allowing HQ → branch (`From HUB to LAN`, `service=ALL`) — the block was entirely on the HQ side.

**Fix — Add policy on HQ FortiGate:**

First create address objects and service:
```
config firewall address
    edit "DC1-HQ"
        set subnet <DC1-IP> 255.255.255.255
    next
    edit "DC2-HQ"
        set subnet <DC2-IP> 255.255.255.255
    next
end

config firewall addrgrp
    edit "HQ-DCs"
        set member "DC1-HQ" "DC2-HQ"
    next
end

config firewall service custom
    edit "WinRM"
        set tcp-portrange 5985 5986
    next
end
```

Then create the policy:
```
config firewall policy
    edit 0
        set name "HQ-DCs-to-Branch-WinRM"
        set srcintf "<internal-LAN-interface>"
        set dstintf "<VPN-tunnel-interface>"
        set srcaddr "HQ-DCs"
        set dstaddr "<branch-subnet>/24"
        set action accept
        set schedule "always"
        set service "WinRM"
        set logtraffic all
    next
end
```

**Security note:** Scope source to specific DC IPs (not entire HQ subnet) and service to TCP 5985/5986 only (not ALL). Traffic is encrypted inside the IPSec VPN tunnel so WinRM HTTP is acceptable.

---

### Issue 3: Stale DNS Records Causing Wrong IP Resolution

**Symptom:** Pre-check script or `Test-NetConnection` targets wrong IP. Device unreachable or connecting to wrong machine. `Resolve-DnsName <hostname>` returns an IP that doesn't match the device's actual IP.

**Cause:** Device received a new IP from DHCP but DNS record was not updated. Multiple stale records for the same hostname can also exist if the device had prior registrations.

**Diagnosis:**
```powershell
Resolve-DnsName <hostname>        # shows DNS-registered IP
# Compare against actual IP from WMI:
(Get-WmiObject -ComputerName <actual-ip> -Class Win32_ComputerSystem).Name
```

**Fix:**

On the device (run as admin):
```cmd
ipconfig /registerdns
```
This triggers dynamic DNS update — reflects on DC within 30 seconds to 2 minutes.

If multiple stale records exist, delete them manually on the DC first:
```powershell
Remove-DnsServerResourceRecord -ZoneName "nic-pal.com" -RRType A -Name "<hostname>" -Force
```
Then re-run `ipconfig /registerdns` on the device.

Flush DNS cache on the admin machine after:
```powershell
ipconfig /flushdns
Resolve-DnsName <hostname>   # verify correct IP now
```

---

### Issue 4: GPMC "Group Policy Update" (Right-Click OU) Has No Effect

**Symptom:** Right-clicking an OU in GPMC and selecting "Group Policy Update..." completes without error but devices do not receive the GPO. Manually running `gpupdate /force` on each device works.

**Cause:** GPMC's "Group Policy Update" uses **Remote Scheduled Tasks** via RPC — this is a different mechanism from WMI. It requires these inbound firewall rules on target devices:
- `Remote Scheduled Tasks Management (RPC)`
- `Remote Scheduled Tasks Management (RPC-EPMAP)`

Even if WMI (port 135) is reachable, Task Scheduler remote management may be blocked separately.

**Fix — Option 1:** Add the missing firewall rules to the WinRM GPO (same GPO, same method as the WinRM rule):
- New Rule → Predefined → **Remote Scheduled Tasks Management** → enable both RPC rules

**Fix — Option 2:** Use `Invoke-GPUpdate` via PowerShell instead — this uses WMI and works without the Task Scheduler rules:
```powershell
$computers = Get-ADComputer -SearchBase "OU=Temp-HAADJ,OU=Company Computers,DC=nic-pal,DC=com" -Filter *
$computers | ForEach-Object {
    Invoke-GPUpdate -Computer $_.Name -RandomDelayInMinutes 0 -Force
}
```

---

### Issue 5: FortiClient EDR Blocking WinRM on DC

**Symptom:** `Test-WSMan <device>` returns `Code="6" — The handle is invalid` from one DC but works from another DC in the same domain.

**Cause:** FortiClient EDR on the source DC was blocking PowerShell file operations required by the WSMan client stack. The FortiClient notification visible on the DC: `"File Delete blocked for process powershell.exe PID <n>"`. This prevents the WinRM session handle from being created, resulting in error code 6 (`ERROR_INVALID_HANDLE`).

**Note:** This is a source-machine issue, not a target or network issue. The same `Test-WSMan` call from a DC without FortiClient interference succeeds.

**Fix:** Add a FortiClient EDR exclusion for `powershell.exe` WinRM/WSMan operations on the DC, or run all WinRM management operations from the DC that does not have the blocking policy.

---

## Key Learnings

1. **HAADJ fails silently when the device doesn't exist in Entra.** The error `error_missing_device` is definitive — check AAD Connect sync scope before anything else.

2. **Kerberos errors are symptoms, not causes.** `0x80090300` / `0x8009030c` on HAADJ are almost always downstream of a missing device record, not a Kerberos misconfiguration.

3. **ETW traces require exact provider GUIDs.** The KDC Proxy provider `{6B51B4BD...}` captures nothing useful for client-side HAADJ failures. Use `{BBA3ADD2...}` and `{98E6CFCB...}`.

4. **Delta sync timing matters for bulk rollout.** Run sync within the reboot countdown window — if sync runs after machines reboot, registration fails on first boot and requires a second reboot.

5. **Rename-Computer + HAADJ works in a single reboot.** No need for two separate operations. The `objectGUID` — Entra's device anchor — is unchanged by a rename, so the device identity is preserved.

6. **WinRM requires three GPO settings**, not one: firewall inbound rule (TCP 5985/5986, Domain profile only) + WinRM service set to Automatic + "Allow remote server management" Administrative Template (IPv4 filter: `*`).

7. **GPMC "Group Policy Update" and WMI use different firewall rules.** WMI (port 135) being open does not mean GPMC remote GPO push will work. Remote Scheduled Tasks Management rules must also be enabled. Use `Invoke-GPUpdate` via PowerShell as a reliable alternative.

8. **FortiGate inter-site policies are unidirectional.** A policy allowing branch → HQ does not permit HQ → branch. For WinRM-based remote management across sites, a dedicated policy must exist on the HQ firewall for the outbound direction toward each branch VPN tunnel. Scope it to specific DC source IPs and TCP 5985/5986 only.

9. **Always run a pre-check script before the rollout script.** Verify DNS match, domain joined status, port 5985, and WinRM reachability for every machine in the wave. Fixing connectivity issues after the rollout script starts causes partial waves and requires manual recovery.

10. **Use WMI (not DNS) to resolve device names from IPs.** DNS records can be stale. `(Get-WmiObject -ComputerName <ip> -Class Win32_ComputerSystem).Name` queries the OS directly and always returns the current hostname.

---

## Documentation

Full incident report and rollout procedure documented as PDFs (not included in this repo — contain internal infrastructure details).

---

*National Insurance Company — IT Department — 2026*
