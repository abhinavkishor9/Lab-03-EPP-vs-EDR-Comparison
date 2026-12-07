
# Timeline – Lab 03: EPP vs EDR Comparison

## Lab Information

| Field | Details |
|---|---|
| Lab | Lab 03 – EPP vs EDR Comparison |
| Date | 07 December 2026 |
| Endpoint | Windows 11 Pro |
| Hostname | DESKTOP-9MMM37V |
| Shell | PowerShell 7.7.0 |
| Telemetry Tool | Sysmon 15.21 |

## Activity Timeline

| Sequence | Activity | Observation |
|---|---|---|
| 01 | Created Lab 03 directory structure | `evidence`, `logs`, `analysis`, and `reports` directories created |
| 02 | Queried Microsoft Defender status | Defender reported SxS Passive Mode |
| 03 | Reviewed Defender protection properties | Real-time protection and other listed features reported disabled |
| 04 | Identified registered antivirus products | Windows Defender and McAfee returned |
| 05 | Verified Sysmon service | Sysmon64 service was running |
| 06 | Inspected Sysmon configuration | Network and DNS monitoring enabled; image loading disabled |
| 07 | Reviewed Sysmon event filtering | Inclusion and exclusion rules observed across multiple event categories |
| 08 | Inspected Security event log metadata | Security log enabled with 2267 records |
| 09 | Queried authentication events | Displayed sample contained Event ID 4624 records |
| 10 | Reviewed authentication event details | SYSTEM account, Logon Type 5, and services.exe observed |
| 11 | Saved evidence files | Defender, antivirus registration, Sysmon configuration, and lab summary saved |

## Important Event Observations

### Windows Security Event ID 4624

The displayed records included successful service logons.

| Field | Value |
|---|---|
| Event ID | 4624 |
| Account | SYSTEM |
| Logon Type | 5 |
| Process | `C:\Windows\System32\services.exe` |
| Authentication Package | Negotiate |
| Observed Date | 19 October 2026 |

These records were older than the lab date and were not generated as part of a controlled activity during this exercise.

They were reviewed as examples of available Windows authentication telemetry.

## Evidence Collection Timeline

The following evidence files were explicitly saved:

```text
evidence/
├── defender-status.txt
├── registered-antivirus.txt
└── sysmon-configuration.txt

reports/
└── lab-summary.txt
```

The Security event query was reviewed in the terminal. A separate saved export was not confirmed.

## Timeline Interpretation

The exercise followed a configuration-first approach:

1. Establish the endpoint's antivirus operating state.
2. Identify registered antivirus products.
3. Verify the telemetry collection service.
4. Review active event filtering.
5. Inspect Windows authentication logging.
6. Compare observed capabilities with EPP and EDR functions.
7. Record findings and limitations.

No exact timestamps were retained for each individual command execution, so the activity sequence is presented in execution order rather than as a minute-by-minute timeline.

## Final Status

The planned configuration inspection and EPP/EDR comparison activities were completed.

No malware execution, EDR alert validation, endpoint isolation, or automated remediation was performed.
