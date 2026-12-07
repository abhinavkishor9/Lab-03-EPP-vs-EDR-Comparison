# Lab-03-EPP-vs-EDR-Comparison
## Overview
### 1. Introduction

Endpoints such as laptops, desktops, and servers are common targets for cyberattacks.

Attackers may attempt to execute malware, steal credentials, establish persistence, access sensitive files, or communicate with external infrastructure.

Endpoint security technologies help organizations prevent these activities, monitor endpoint behavior, investigate suspicious events, and respond to threats.

Two important concepts in endpoint security are:

- Endpoint Protection Platform (EPP)
- Endpoint Detection and Response (EDR)

They address different parts of the endpoint security problem, although modern products often combine both.

### 2. What Is EPP?

An Endpoint Protection Platform primarily focuses on preventing threats from compromising an endpoint.

It provides protective controls that can identify or block known and suspicious activity.

Common EPP capabilities include:

- Signature-based antivirus detection.
- Malware prevention.
- File and application scanning.
- Behavioral protection.
- Potentially unwanted application detection.
- Quarantine and remediation.

#### Example

A user downloads a file.

An antivirus engine scans the file and identifies it as malicious based on an available detection method.

The product may block execution or quarantine the file.

The primary objective is to prevent the threat from affecting the endpoint.

### 3. What Is EDR?

Endpoint Detection and Response focuses on visibility into endpoint activity, threat detection, investigation, and response.

Instead of looking only at whether a file is malicious, EDR can examine how processes, files, registry operations, and network activity relate to one another.

Common EDR capabilities include:

- Process activity monitoring.
- File and registry activity monitoring.
- Network connection visibility.
- Behavioral detection.
- Process and event correlation.
- Investigation timelines.
- Endpoint containment and isolation.
- Response and remediation workflows.

#### Example

A process launches PowerShell.

PowerShell creates a script, modifies a registry location, and establishes a network connection.

An EDR platform can correlate these activities and identify a suspicious behavior pattern.

An analyst can then investigate the process chain, determine the scope, and take appropriate response actions.

The primary objective is to detect and investigate suspicious activity and support an effective response.

### 4. EPP vs EDR

| Area | EPP | EDR |
|---|---|---|
| Primary objective | Prevent threats | Detect, investigate, and respond |
| Main focus | Protection | Visibility and response |
| Typical detection | Signatures and behavioral protection | Behavioral analytics and activity correlation |
| Data | Threat and protection events | Process, file, registry, and network telemetry |
| Investigation | Protection-event review | Detailed endpoint investigation |
| Response | Block, quarantine, remediate | Investigate, contain, isolate, remediate |

EPP and EDR are complementary capabilities.

Prevention reduces the likelihood of compromise, while detection and response help identify and manage threats that bypass preventive controls.

### 5. What Is Endpoint Telemetry?

Endpoint telemetry is the activity data collected from a system.

It can include:

- Process creation and termination.
- File creation and modification.
- Registry changes.
- Network connections.
- DNS queries.
- Authentication events.
- Driver and image activity.

Security analysts use this information to reconstruct activity and identify relationships between events.

However, telemetry collection alone does not establish that a threat has been detected.

The data must be analyzed and interpreted.

### 6. Understanding Sysmon

Sysmon is a Windows system service and driver that records selected system activity in the Windows Event Log.

It is useful for security monitoring, threat hunting, and digital forensics.

Common Sysmon event IDs include:

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 2 | File creation time changed |
| 3 | Network connection |
| 5 | Process termination |
| 7 | Image loaded |
| 11 | File created |
| 12 | Registry object create/delete |
| 13 | Registry value set |
| 22 | DNS query |

The actual events collected depend on the active Sysmon configuration.

#### Important Configuration Consideration

Sysmon can use inclusion and exclusion rules.

For example, a FileCreate rule may record selected file extensions or directories while ignoring other activity.

Therefore:

- An enabled service does not guarantee complete telemetry.
- An enabled event category does not guarantee every matching activity is recorded.
- Configuration filters must be reviewed before interpreting missing events.

### 7. Windows Security Authentication Events

Windows Security logs provide useful authentication information.

Two important event IDs are:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

Logon types provide additional context.

Examples:

| Logon Type | Meaning |
|---|---|
| 2 | Interactive |
| 3 | Network |
| 5 | Service |
| 10 | Remote Interactive |

A successful logon does not automatically indicate legitimate activity, and a failed logon does not automatically indicate an attack.

The account, logon type, process, source address, timing, and surrounding activity must be considered together.

### 8. Antivirus Registration vs Active Protection

An antivirus product may be installed or registered with Windows Security Center without every protection feature being active.

For example, Microsoft Defender can report different operating modes and individual protection states.

Useful properties include:

- `AMRunningMode`
- `AntivirusEnabled`
- `RealTimeProtectionEnabled`
- `BehaviorMonitorEnabled`
- `IoavProtectionEnabled`
- `NISEnabled`

These properties should be reviewed together.

A single status field is not sufficient to establish the complete protection state of an endpoint.

### 9. Is Sysmon an EDR?

No.

Sysmon collects selected endpoint activity and writes events to the Windows Event Log.

It does not independently provide the full set of capabilities normally associated with an EDR platform.

A complete EDR solution may add:

- Centralized telemetry collection.
- Behavioral analytics.
- Detection rules and alerts.
- Process relationship analysis.
- Investigation workflows.
- Endpoint containment.
- Response and remediation actions.

Sysmon can provide valuable telemetry to a monitoring platform, but it should not be described as a complete EDR product by itself.

### 10. Practical SOC Analyst Perspective

When assessing endpoint security, an analyst should ask:

1. Which antivirus products are registered?
2. Which protection features are actually active?
3. Is the endpoint generating useful telemetry?
4. Which event categories are enabled?
5. Are inclusion and exclusion rules filtering the activity?
6. Are authentication events available?
7. Is telemetry being analyzed centrally?
8. Are detections and alerts generated?
9. Can the endpoint be isolated or contained?
10. Is there evidence that a response action was performed?

These questions help separate installed tools from verified security capabilities.

### 11. Key Takeaways

- EPP primarily focuses on prevention.
- EDR focuses on detection, investigation, and response.
- Modern endpoint security platforms may combine both.
- Antivirus registration does not prove active real-time protection.
- Sysmon provides configurable endpoint telemetry, not a complete EDR solution.
- Windows authentication events need contextual investigation.
- Missing telemetry does not automatically prove that an activity did not occur.
- Security conclusions should be based on verified evidence and clearly stated limitations.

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

## Lab Objectives

### Purpose

The purpose of this lab is to develop a practical understanding of endpoint prevention and endpoint detection capabilities by examining the configuration and telemetry available on a Windows endpoint.

The exercise focuses on identifying what security controls are registered, which protection features are active, and how endpoint activity can be observed through system and security logs.

### Learning Objectives

By completing this lab, the learner should be able to:

1. **Differentiate EPP and EDR**
   - Explain the primary purpose of endpoint prevention.
   - Describe how endpoint detection and response supports investigation.
   - Understand how the two capabilities complement each other.

2. **Assess Antivirus Protection**
   - Inspect Microsoft Defender operating mode.
   - Review individual protection properties.
   - Identify antivirus products registered with Windows Security Center.
   - Distinguish antivirus registration from active protection.

3. **Understand Endpoint Telemetry**
   - Verify the Sysmon service.
   - Inspect the active Sysmon configuration.
   - Identify important event categories.
   - Understand how inclusion and exclusion rules affect visibility.

4. **Review Windows Authentication Logging**
   - Inspect Security event log availability.
   - Identify successful and failed logon event IDs.
   - Understand the significance of common logon types.
   - Interpret authentication records using their surrounding context.

5. **Develop Investigation Skills**
   - Separate observed facts from assumptions.
   - Recognize the limitations of individual telemetry sources.
   - Avoid classifying routine system activity as malicious without supporting evidence.
   - Record findings in a structured investigation format.

### Expected Learning Outcomes

At the end of the exercise, the learner should be able to explain:

- Why antivirus software and EDR are not interchangeable terms.
- Why a registered antivirus product may not have every protection feature active.
- How Sysmon contributes to endpoint monitoring.
- Why event filtering matters during an investigation.
- How Windows authentication events can support endpoint analysis.
- Why telemetry collection alone does not establish EDR alerting or response capability.

### Scope and Limitations

This lab is limited to configuration inspection and log review.

It does not include:

- Malware execution.
- EICAR or other antivirus detection testing.
- Endpoint isolation.
- Automated remediation.
- EDR alert validation.
- A controlled incident-response exercise.

The objective is to understand and document the endpoint's existing capabilities without making unverified claims about its protection or response state.

## Lab Scenario 

### Scenario: Assessing Endpoint Protection and Detection Visibility

An organization wants to understand whether its Windows endpoints have adequate protection and monitoring capabilities.

A workstation has antivirus software registered with Windows Security Center, and Sysmon is installed to collect selected endpoint activity. However, the security team does not yet have a clear picture of which protection features are active, what telemetry is being collected, or whether the available tools provide complete EDR capabilities.

You are assigned the task of performing an initial endpoint security assessment.

Your role is to inspect the endpoint's existing security configuration, review available monitoring capabilities, and document the findings without changing the system's protection settings.

### Investigation Tasks

#### 1. Assess Endpoint Protection

Inspect Microsoft Defender and identify its current operating mode.

Review the individual protection properties rather than relying on a single status value.

Identify the antivirus products registered with Windows Security Center and record the returned information.

#### 2. Review Endpoint Telemetry

Verify whether Sysmon is running.

Inspect its active configuration to determine which categories of endpoint activity are monitored and whether filtering rules are applied.

Pay particular attention to process, file, network, registry, and DNS activity.

#### 3. Examine Authentication Visibility

Inspect the Windows Security event log.

Review successful and failed logon event categories and understand how logon types provide context about authentication activity.

Avoid treating an event as suspicious based only on its event ID.

#### 4. Compare EPP and EDR Capabilities

Use the collected evidence to distinguish:

- Antivirus registration from active protection.
- Prevention capabilities from detection capabilities.
- Telemetry collection from behavioral analysis.
- Event visibility from confirmed security alerts.
- Investigation support from verified response capability.

### Expected Investigation Outcome

The final assessment should explain what endpoint protection and monitoring capabilities were observed, which features were reported as active or inactive, and what could not be established from the available evidence.

The investigation should also identify any visibility limitations caused by Sysmon configuration filters or the scope of the event queries.

### Evidence and Reporting

Record the command outputs and relevant observations in the lab evidence directory.

Prepare investigation notes that clearly distinguish:

- Confirmed observations.
- Technical interpretation.
- Unverified assumptions.
- Capabilities not tested.

### Success Criteria

The exercise is successful when the analyst can provide an evidence-based comparison of the endpoint's prevention and monitoring capabilities and explain why the presence of antivirus software and Sysmon does not automatically establish a fully operational EDR solution.

No malware execution, endpoint isolation, or automated remediation is required for this scenario.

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

