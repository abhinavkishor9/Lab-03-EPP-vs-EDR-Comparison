
# Lab 03 – EPP vs EDR Comparison

## Overview

This lab explores the differences between Endpoint Protection Platforms (EPP) and Endpoint Detection and Response (EDR). The objective is to understand how endpoint prevention, activity monitoring, detection, investigation, and response fit into an endpoint security strategy.

The practical exercise uses a Windows 11 endpoint with Microsoft Defender, Sysmon, PowerShell, and Windows Security event logs.

Rather than assuming that every security feature is active, the lab verifies the endpoint's current configuration and records the capabilities that can actually be observed.

## Environment

| Component | Details |
|---|---|
| Operating System | Windows 11 Pro |
| Shell | PowerShell 7.7.0 |
| Endpoint Antivirus | Microsoft Defender |
| Additional Antivirus | McAfee |
| Telemetry Tool | Sysmon 15.21 |
| Sysmon Service | Sysmon64 |
| Sysmon Configuration | `C:\Tools\Sysmon\sysmonconfig.xml` |
| Lab Date | 07 December 2026 |

## Lab Activities

1. Created the Lab 03 directory structure.
2. Inspected Microsoft Defender's protection status.
3. Identified antivirus products registered with Windows Security Center.
4. Verified the Sysmon service and reviewed its active configuration.
5. Inspected the Windows Security event log.
6. Examined authentication events, including Event ID 4624.
7. Compared EPP and EDR capabilities using the observed endpoint configuration.

## Key Findings

### 1. Microsoft Defender Status

The following values were observed:

| Property | Observed Value |
|---|---|
| AMServiceEnabled | True |
| AMRunningMode | SxS Passive Mode |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| NISEnabled | False |
| AntivirusSignatureVersion | 1.463.633.0 |

Defender was operating in SxS Passive Mode. Although `AntivirusEnabled` returned True, real-time protection and the other listed protection features were disabled.

This demonstrates why endpoint protection status must be evaluated using multiple properties rather than a single Boolean value.

### 2. Registered Antivirus Products

Windows Security Center returned two registered products:

- Windows Defender
- McAfee

The `productState` values were recorded as returned by the system and were not independently decoded.

### 3. Sysmon Configuration

Sysmon 15.21 was running.

The active configuration reported:

- Network connection monitoring: enabled
- DNS lookup: enabled
- Image loading: disabled
- Process creation: configured with exclusion rules
- File creation: configured with inclusion and exclusion rules
- Registry monitoring: configured with inclusion and exclusion rules
- Process termination: configured with inclusion and exclusion rules

The configuration uses filtering rules. Consequently, the presence of an enabled event category does not guarantee that every activity will be recorded.

### 4. Windows Security Event Log

The Security event log was enabled.

| Property | Value |
|---|---|
| Log name | Security |
| Enabled | True |
| Record count | 2267 |
| Maximum size | 20 MB |

The query for Event IDs 4624 and 4625 returned recent matching records from the available log history. The displayed sample contained successful logon events (4624).

The observed 4624 records included:

- Account: `SYSTEM`
- Account domain: `NT AUTHORITY`
- Logon type: `5`
- Process: `C:\Windows\System32\services.exe`
- Authentication package: `Negotiate`

These records are consistent with service logon activity. They should not be classified as suspicious based on the event ID alone.

## EPP vs EDR – Key Learning

| Area | EPP | EDR |
|---|---|---|
| Primary focus | Prevention | Detection and response |
| Main purpose | Prevent or block threats | Provide visibility and investigate suspicious activity |
| Typical capabilities | Antivirus, signatures, behavioral protection | Endpoint telemetry, behavioral detection, investigation |
| Visibility | Protection and threat events | Process, file, registry, and network activity |
| Response | Block, quarantine, remediate | Investigate, contain, isolate, remediate |

Modern endpoint security products can combine both EPP and EDR capabilities.

## Important Distinction

Sysmon is a telemetry collection tool. It records selected system activity based on its configuration.

It does not independently provide a complete EDR platform with centralized behavioral analytics, security alert management, endpoint isolation, or automated response.

Likewise, the presence of antivirus software does not establish that every protection feature is active.

## Evidence Collected

The following files were explicitly saved during the lab:

```text
evidence/
├── defender-status.txt
├── registered-antivirus.txt
└── sysmon-configuration.txt

reports/
└── lab-summary.txt
```

The Security event log query was executed and reviewed, but a separate export of its output was not confirmed in the collected evidence.

## Conclusion

This lab demonstrated the practical difference between endpoint protection status, endpoint telemetry collection, and full EDR capabilities.

The endpoint had registered antivirus products and an operational Sysmon service. However, Defender was in SxS Passive Mode with real-time protection disabled, and no complete EDR alerting or response workflow was established.

The central takeaway is that security tools must be evaluated based on their actual operating state, configuration, collected evidence, and verified capabilities—not merely their installation or presence.

## Lab Status

Evidence collection and comparison completed for the activities documented above.

No malware execution, endpoint isolation, automated remediation, or EDR response test was performed.
