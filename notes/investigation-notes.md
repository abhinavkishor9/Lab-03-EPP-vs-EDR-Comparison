
# Investigation Notes – Lab 03: EPP vs EDR Comparison

## 1. Investigation Overview

**Date:** 07 December 2026  
**Endpoint:** Windows 11 Pro  
**Hostname:** DESKTOP-9MMM37V  
**Shell:** PowerShell 7.7.0  
**Primary Tools:** Microsoft Defender, Sysmon 15.21, Windows Event Logs

### Investigation Objective

The objective was to inspect the endpoint's protection and monitoring capabilities and understand how they relate to EPP and EDR.

The investigation focused on three areas:

1. Antivirus protection status.
2. Endpoint activity telemetry.
3. Windows authentication event visibility.

The exercise was intended to establish what was actually configured and observable on the endpoint.

---

## 2. Microsoft Defender Status

Command used:

```powershell
Get-MpComputerStatus |
Select-Object `
    AMServiceEnabled,
    AMRunningMode,
    AntivirusEnabled,
    RealTimeProtectionEnabled,
    BehaviorMonitorEnabled,
    IoavProtectionEnabled,
    NISEnabled,
    AntivirusSignatureVersion,
    AntivirusSignatureLastUpdated |
Format-List
```

### Observed Results

| Property | Value |
|---|---|
| AMServiceEnabled | True |
| AMRunningMode | SxS Passive Mode |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| NISEnabled | False |
| AntivirusSignatureVersion | 1.463.633.0 |
| AntivirusSignatureLastUpdated | 06-12-2026 10:07:19 |

### Analysis

The Defender service was enabled, and the reported antivirus status was True.

However, Defender was operating in SxS Passive Mode. Real-time protection, behavior monitoring, IOAV protection, and network inspection were reported as disabled.

This distinction is important.

A single property such as `AntivirusEnabled` should not be used to conclude that all Defender protection capabilities are actively enforcing protection.

The observed operating mode and individual protection properties provide a more complete picture.

**Finding:** Defender was registered and reported antivirus enabled, but its real-time protection was not active according to the collected status.

---

## 3. Registered Antivirus Products

Command used:

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
    -ClassName AntivirusProduct |
Select-Object displayName, productState, pathToSignedProductExe |
Format-List
```

### Observed Results

| Product | Product State |
|---|---:|
| Windows Defender | 393472 |
| McAfee | 266240 |

Both products were returned by the Windows Security Center query.

### Analysis

The endpoint had two registered antivirus products.

The returned `productState` values were retained as raw observations. They were not independently decoded or treated as definitive evidence of real-time protection status.

**Finding:** Windows Defender and McAfee were registered with Windows Security Center.

---

## 4. Sysmon Service and Configuration

### Service Verification

Command:

```powershell
Get-Service Sysmon64
```

Observed:

```text
Status   Name       DisplayName
------   ----       -----------
Running  Sysmon64   Sysmon64
```

Sysmon was running on the endpoint.

### Configuration Inspection

Command:

```powershell
& "C:\Tools\Sysmon\Sysmon64.exe" -c
```

Observed configuration details:

| Setting | Status |
|---|---|
| Sysmon version | 15.21 |
| Configuration file | `C:\Tools\Sysmon\sysmonconfig.xml` |
| Network connection | Enabled |
| DNS lookup | Enabled |
| Image loading | Disabled |
| Hashing algorithms | MD5, SHA256, IMPHASH |

Configuration hash:

```text
F145B3A3E220375B55790496EF2B2A583C378CE50D0E8F3853CBA7A760AE75CE
```

### Relevant Configuration Rules

The configuration output showed:

- Process creation configured with exclusion rules.
- Network connections configured with inclusion and exclusion rules.
- File creation configured with inclusion and exclusion rules.
- Registry events configured with inclusion and exclusion rules.
- Process termination configured with inclusion and exclusion rules.
- DNS query events configured with exclusion rules.
- Image loading globally disabled.

### Analysis

Sysmon was operational, but its telemetry coverage was selective.

For example, network connection monitoring was enabled, but the configuration applied filters to the processes, destinations, and ports being monitored.

DNS lookup was enabled, but the DNS query rules also excluded selected activity.

Image loading was disabled, so the presence of an ImageLoad rule section should not be interpreted as proof that image-loading telemetry was being collected.

**Finding:** Sysmon provided configured endpoint telemetry, but its visibility was determined by the active configuration and filtering rules.

---

## 5. Windows Security Event Log

Command:

```powershell
Get-WinEvent -ListLog Security |
Select-Object LogName, IsEnabled, RecordCount, MaximumSizeInBytes |
Format-List
```

### Observed Results

| Property | Value |
|---|---|
| LogName | Security |
| IsEnabled | True |
| RecordCount | 2267 |
| MaximumSizeInBytes | 20971520 |

The Security event log was enabled and contained 2267 records at the time of inspection.

### Authentication Event Query

Command:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624, 4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

The displayed sample contained Event ID 4624 records.

### Observed Event Details

| Field | Observed Value |
|---|---|
| Event ID | 4624 |
| Provider | Microsoft-Windows-Security-Auditing |
| Account Name | SYSTEM |
| Account Domain | NT AUTHORITY |
| Logon Type | 5 |
| Process Name | `C:\Windows\System32\services.exe` |
| Authentication Package | Negotiate |
| Source Network Address | Not provided |

The displayed records had timestamps around 19 October 2026.

### Analysis

Event ID 4624 represents a successful logon.

The observed records showed a service logon (Logon Type 5) associated with the SYSTEM account and the Windows Services process.

This is consistent with service-related authentication activity.

There was no basis in the displayed fields to classify these records as malicious.

The query also included Event ID 4625, but the displayed sample contained 4624 records. This does not establish that no failed logon events existed elsewhere in the Security log.

**Finding:** Windows Security logging was enabled, and successful service logon events were available for inspection.

---

## 6. EPP and EDR Capability Assessment

The practical findings help distinguish prevention from monitoring and investigation.

| Capability | Evidence / Assessment |
|---|---|
| Antivirus product registration | Windows Defender and McAfee observed |
| Defender operating mode | SxS Passive Mode |
| Defender real-time protection | Reported disabled |
| Sysmon service | Running |
| Process telemetry | Configured with filtering |
| Network telemetry | Enabled with filtering |
| DNS telemetry | Enabled with filtering |
| File creation telemetry | Configured with filtering |
| Registry telemetry | Configured with filtering |
| Windows authentication logging | Security log enabled |
| Centralized EDR analytics | Not established |
| EDR alert generation | Not tested |
| Endpoint isolation | Not tested |
| Automated remediation | Not tested |

### Interpretation

The endpoint had antivirus registration and a telemetry collection mechanism.

However, these observations do not establish that a complete EDR solution was deployed or that response capabilities were available.

Sysmon records selected endpoint activity. An EDR platform typically adds capabilities such as centralized telemetry analysis, behavioral detections, investigation workflows, and response actions.

---

## 7. Evidence Inventory

The following files were saved during the exercise:

```text
C:\EPP-EDR-Labs\Lab03\evidence\
    defender-status.txt
    registered-antivirus.txt
    sysmon-configuration.txt

C:\EPP-EDR-Labs\Lab03\reports\
    lab-summary.txt
```

The Security event log query output was reviewed in the terminal. A separate saved export was not confirmed.

---

## 8. Investigation Conclusions

### Confirmed

- Microsoft Defender reported SxS Passive Mode.
- Defender real-time protection was reported as disabled.
- Windows Defender and McAfee were registered with Windows Security Center.
- Sysmon 15.21 was running.
- Sysmon network and DNS monitoring were enabled, subject to filtering.
- Sysmon image loading was disabled.
- The Windows Security event log was enabled.
- The displayed authentication records included successful service logons.

### Not Established

- Whether every Defender protection capability was active.
- Whether a complete EDR platform was deployed.
- Whether the endpoint generated EDR alerts.
- Whether endpoint isolation or automated remediation was available.
- Whether the observed authentication activity represented a security incident.

### Final Assessment

The exercise demonstrated the difference between antivirus registration, active endpoint protection, telemetry collection, and EDR response capabilities.

The endpoint provided useful security visibility through Windows Security logs and Sysmon. However, the available evidence did not establish a complete EDR deployment or response workflow.

The investigation therefore remains limited to the capabilities and observations directly verified during the lab.
