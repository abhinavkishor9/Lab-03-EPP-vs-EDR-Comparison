
# Troubleshooting Notes – Lab 03: EPP vs EDR Comparison

## 1. Microsoft Defender Shows SxS Passive Mode

### Observation

The Defender status query returned:

```text
AMServiceEnabled              : True
AMRunningMode                 : SxS Passive Mode
AntivirusEnabled              : True
RealTimeProtectionEnabled     : False
BehaviorMonitorEnabled        : False
IoavProtectionEnabled         : False
NISEnabled                    : False
```

### Explanation

Defender was operating in SxS Passive Mode.

The `AntivirusEnabled` property returned True, but this did not mean that real-time protection or every other protection feature was active.

Multiple status properties must be reviewed together.

### Recommended Verification

```powershell
Get-MpComputerStatus |
Select-Object AMRunningMode,
    AntivirusEnabled,
    RealTimeProtectionEnabled,
    BehaviorMonitorEnabled,
    IoavProtectionEnabled,
    NISEnabled |
Format-List
```

### Resolution

No configuration change was made during this lab.

The observed Defender state was documented as part of the endpoint assessment.

---

## 2. Multiple Antivirus Products Registered

### Observation

Windows Security Center returned:

```text
Windows Defender
McAfee
```

### Explanation

Both products were registered with Windows Security Center.

The presence of multiple registered products does not, by itself, establish that both products are simultaneously providing active real-time protection.

### Recommended Verification

```powershell
Get-CimInstance -Namespace root/SecurityCenter2 `
    -ClassName AntivirusProduct |
Select-Object displayName, productState, pathToSignedProductExe |
Format-List
```

For Defender-specific status, use:

```powershell
Get-MpComputerStatus
```

### Resolution

No antivirus product was removed, disabled, or reconfigured.

The product registration results were recorded without attempting to decode the raw `productState` values.

---

## 3. Sysmon Is Running but Telemetry Is Filtered

### Observation

The Sysmon service returned:

```text
Status   Name       DisplayName
------   ----       -----------
Running  Sysmon64   Sysmon64
```

However, the active configuration contained inclusion and exclusion rules for several event categories.

### Explanation

A running Sysmon service does not mean that every process, file, network connection, or registry operation will be logged.

The active configuration determines which events are recorded.

### Recommended Verification

```powershell
& "C:\Tools\Sysmon\Sysmon64.exe" -c
```

Review:

- `ProcessCreate`
- `NetworkConnect`
- `FileCreate`
- `RegistryEvent`
- `ProcessTerminate`
- `DnsQuery`

Also review the global feature status, including image loading.

### Resolution

No Sysmon configuration changes were made.

The active configuration was saved for reference and its filtering behavior was documented.

---

## 4. Image Loading Appears in the Rule Configuration

### Observation

The Sysmon output contained an ImageLoad rule section, while the global configuration reported:

```text
Image loading: disabled
```

### Explanation

The existence of an ImageLoad rule section should not be interpreted as proof that image-loading telemetry is active.

The global feature status must also be considered.

### Resolution

Image loading was documented as disabled based on the global configuration output.

No attempt was made to enable it during this lab.

---

## 5. Security Event Log Contains Older Records

### Observation

The Security event log query returned records with timestamps around:

```text
19-10-2026
```

The lab was performed on 07 December 2026.

### Explanation

The query requested the latest ten matching events available in the log.

It did not restrict the results to the current lab session or the current date.

Therefore, older records were returned.

### Recommended Improvement

Use a time-bounded query when investigating activity from a specific period.

Example:

```powershell
$StartTime = Get-Date "2026-12-07 00:00:00"
$EndTime = Get-Date "2026-12-08 00:00:00"

Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624, 4625
    StartTime = $StartTime
    EndTime = $EndTime
} |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

This example limits the query to the specified date range. It does not guarantee that matching events exist.

---

## 6. Event ID 4624 Should Not Automatically Be Treated as Suspicious

### Observation

The displayed records included:

```text
Event ID: 4624
Account Name: SYSTEM
Account Domain: NT AUTHORITY
Logon Type: 5
Process Name: C:\Windows\System32\services.exe
```

### Explanation

Event ID 4624 represents a successful logon.

Logon Type 5 represents a service logon.

The observed fields are consistent with service-related activity. A successful logon event alone is not evidence of compromise.

### Recommended Investigation

Review:

- Account identity
- Logon type
- Process name
- Authentication package
- Source network information
- Related events and surrounding timeline

Correlate the event with other evidence before making a security judgment.

---

## 7. No Event ID 4625 in the Displayed Sample

### Observation

The query included Event IDs 4624 and 4625, but the displayed sample contained Event ID 4624 records.

### Explanation

The displayed sample does not establish that failed logon events were absent from the entire Security log.

The query was limited to ten records.

### Recommended Verification

Run a dedicated query:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4625
} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

If no records are returned, that only describes the results available to that query at that time.

---

## 8. Evidence Export Was Not Completed for Every Query

### Observation

The following files were explicitly saved:

```text
defender-status.txt
registered-antivirus.txt
sysmon-configuration.txt
lab-summary.txt
```

The Security event query was displayed in the terminal, but a separate export was not confirmed.

### Recommended Evidence Export

```powershell
$LabPath = "C:\EPP-EDR-Labs\Lab03"

Get-WinEvent -FilterHashtable @{
    LogName = "Security"
    Id = 4624, 4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List |
Out-File "$LabPath\evidence\security-authentication-events.txt"
```

This command saves the query output for later review.

It should be executed if a persistent copy of the Security event sample is required.

---

## 9. Key Troubleshooting Lessons

1. Do not rely on one Defender status property to assess protection.
2. Antivirus registration does not prove active real-time protection.
3. A running Sysmon service does not guarantee complete telemetry collection.
4. Review both global feature status and event filtering rules.
5. Use time-bounded event queries during investigations.
6. Interpret Windows authentication events in context.
7. Save command output as evidence instead of relying only on terminal history.
8. Distinguish missing evidence from evidence that something did not happen.

## Final Note

No antivirus configuration, Sysmon configuration, or endpoint security setting was modified during this lab.

The troubleshooting work focused on interpreting the existing configuration and identifying the limitations of the collected evidence.
