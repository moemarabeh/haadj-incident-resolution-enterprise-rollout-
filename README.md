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

### Key Technical Detail — FQDN Requirement

`Invoke-Command` must use the machine's FQDN (e.g., `pc-name.nic-pal.com`), not the short NetBIOS name. Kerberos SPN resolution fails with short names, causing `WinRM` authentication to break even when the machine is reachable by ping.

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

## Key Learnings

1. **HAADJ fails silently when the device doesn't exist in Entra.** The error `error_missing_device` is definitive — check AAD Connect sync scope before anything else.

2. **Kerberos errors are symptoms, not causes.** `0x80090300` / `0x8009030c` on HAADJ are almost always downstream of a missing device record, not a Kerberos misconfiguration.

3. **ETW traces require exact provider GUIDs.** The KDC Proxy provider `{6B51B4BD...}` captures nothing useful for client-side HAADJ failures. Use `{BBA3ADD2...}` and `{98E6CFCB...}`.

4. **Delta sync timing matters for bulk rollout.** Run sync within the reboot countdown window — if sync runs after machines reboot, registration fails on first boot and requires a second reboot.

5. **Rename-Computer + HAADJ works in a single reboot.** No need for two separate operations. The `objectGUID` — Entra's device anchor — is unchanged by a rename, so the device identity is preserved.

6. **WinRM requires three GPO settings**, not one: firewall inbound rule (TCP 5985/5986, Domain profile only) + WinRM service set to Automatic + "Allow remote server management" Administrative Template (IPv4 filter: `*`).

---

## Documentation

Full incident report and rollout procedure documented as PDFs (not included in this repo — contain internal infrastructure details).

---

*National Insurance Company — IT Department — 2026*
