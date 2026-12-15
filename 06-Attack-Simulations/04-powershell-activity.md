# AS-04: PowerShell Activity Simulation

**Simulation ID:** AS-04  
**Category:** PowerShell Activity  
**Platform:** Windows 11 Host  
**Monitoring Tool:** Wazuh  
**Endpoint Monitoring:** Sysmon  
**PowerShell Logging:** Windows PowerShell Operational Log  
**MITRE ATT&CK Technique:** T1059.001 — PowerShell  
**Detection Status:** Successfully Detected by Wazuh Rule 92027  
**Logging Gap:** PowerShell Event ID 4104 was not generated for the controlled execution.

---

## A. Objective

PowerShell is a powerful command-line shell and scripting language used for system administration and automation in Windows environments. However, attackers can also abuse PowerShell to execute commands, run scripts, perform reconnaissance, and carry out other malicious activities.

Monitoring PowerShell activity is important for SOC analysts because suspicious command execution may indicate unauthorized administrative activity or an attempt to execute malicious scripts.

The objective of this simulation was to:

- Execute harmless, controlled PowerShell activity on the Windows 11 host.
- Investigate process creation using Sysmon Event ID 1.
- Examine PowerShell Operational logs, particularly Event ID 4104.
- Verify whether the Wazuh Agent collects the relevant endpoint telemetry.
- Investigate Wazuh alerts and identify the detection rule responsible for the alert.
- Understand the visibility limitations when PowerShell Script Block Logging is not producing the expected events.

## B. Lab Environment

### Ubuntu VM — Wazuh Server

The Ubuntu VM hosts the Wazuh Manager, Indexer, and Dashboard.

The Wazuh Manager receives security events from enrolled agents, analyses events using configured detection rules, and generates alerts. The Wazuh Dashboard provides an interface for monitoring and investigating security events.

### Windows 11 Host — Monitored Endpoint

The Windows 11 machine acts as the monitored endpoint.

The following components are installed:

- Wazuh Agent 4.14.7
- Sysmon 15.22
- Windows PowerShell 5.1

The Wazuh Agent name is `Windows-Endpoint`, and its agent ID is `001`.

### Sysmon — Endpoint Monitoring

Sysmon records detailed Windows system activity, including process creation.

During this simulation, Sysmon captured the controlled PowerShell process as Event ID 1. The event contained information such as the executable path, process ID, command line, user context, and parent process.

### PowerShell Operational Log

The `Microsoft-Windows-PowerShell/Operational` event channel provides PowerShell-related logging information.

Event ID 4104 is associated with PowerShell Script Block Logging and can provide visibility into executed script block content when the relevant logging mechanism records the event.

### Wazuh — Security Monitoring

The Wazuh Agent collects configured Windows event logs and forwards them to the Wazuh server.

Wazuh analyses the collected telemetry and applies detection rules. During this simulation, Rule ID 92027 matched the PowerShell process creation event.

## C. Simulation Procedure

### C1. PowerShell Version Verification

The first step was to identify the PowerShell version installed on the Windows endpoint.

**Command executed:**

```powershell
$PSVersionTable
```

**Result:**

- PowerShell Version: 5.1.26100.7462
- Edition: Desktop

This confirmed that the endpoint was using Windows PowerShell 5.1.

### C2. PowerShell Logging Configuration Check

The next step was to investigate the PowerShell Script Block Logging configuration.

The following registry policy path was checked:

```powershell
HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging
```

The registry policy key was absent, and `Test-Path` returned `False`.

This indicated that the setting was not configured through this particular policy registry path. However, it did not independently prove that Script Block Logging was disabled.

The PowerShell Operational event channel was also checked.

**Result:**

- Log Name: `Microsoft-Windows-PowerShell/Operational`
- IsEnabled: True
- Record Count: 912

Historical Event ID 4104 records were present. One historical event recorded a `Test-Path` command. The reason that historical event was logged was not determined.

### C3. Controlled PowerShell Execution

A harmless PowerShell command was executed on the Windows 11 host to generate controlled process creation activity.

**Command executed:**

```powershell
powershell.exe -NoProfile -Command "Write-Output 'AS04 controlled PowerShell execution'; Get-Date"
```

**Output:**

```text
AS04 controlled PowerShell execution

Tuesday, December 15, 2026 4:24:00 PM
```

The command performed two actions:

- `Write-Output` displayed the unique AS04 simulation marker.
- `Get-Date` displayed the current system date and time.

The command was harmless and did not modify system settings or files.

The unique marker made the process easier to identify during log investigation.

## D. Detection and Investigation

### D1. Sysmon Event ID 1 — Process Creation

Sysmon Event ID 1 records process creation activity on a Windows endpoint.

It provides important investigation fields, including:

- Process image and executable path.
- Process ID.
- Command line.
- Executing user.
- Integrity level.
- Parent process image.
- Parent process ID.
- Parent command line.

During the controlled execution, Sysmon successfully recorded the PowerShell process.

**Recorded event details:**

| Field | Value |
|---|---|
| Event ID | 1 — Process Create |
| Process | `powershell.exe` |
| Process ID | 18168 |
| Image | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| Command Line | Contains the AS04 simulation marker |
| Integrity Level | High |
| Parent Process | `powershell.exe` |
| Parent Process ID | 19516 |
| Local Execution Time | December 15, 2026, 4:24:00 PM |

The parent-child process relationship showed that an existing PowerShell process launched another PowerShell instance.

The High integrity level was consistent with the PowerShell window being opened as Administrator.

**Investigation finding:**

Sysmon successfully captured the controlled PowerShell process creation and its associated command-line information.

### D2. PowerShell Event ID 4104 Investigation

The next step was to investigate whether PowerShell recorded the controlled command through Event ID 4104.

The PowerShell Operational log was searched for an Event ID 4104 containing the AS04 simulation marker.

**Result:**

No matching Event ID 4104 was found for the controlled execution.

Additional checks showed:

- The newest available Event ID 4104 was recorded at 3:46:12 PM.
- The newest event was unrelated to the controlled AS04 execution.
- No Event ID 4104 records were found between 4:20 PM and the final verification at 4:48:40 PM.

**Investigation finding:**

PowerShell did not generate an Event ID 4104 containing the controlled script content.

This represents a logging visibility gap. Although Sysmon recorded the PowerShell process and its command line, the PowerShell Operational log did not provide the expected script block content for this execution.

The absence of Event ID 4104 does not mean the PowerShell command failed. Its successful execution was independently confirmed through Sysmon.

### D3. Wazuh Event Collection and Detection

After confirming the local Sysmon event, the Wazuh Dashboard was used to investigate whether the event had reached the SIEM.

**Dashboard location:**

Threat Hunting → Events

**Search conditions:**

- Agent Name: `Windows-Endpoint`
- Event ID: `1`
- Process ID: `18168`
- Time Range: December 15, 2026, 4:15 PM to 4:35 PM

**Result:**

Wazuh returned one matching event at approximately 4:24:05 PM.

The event was associated with:

- Agent ID: `001`
- Agent Name: `Windows-Endpoint`
- Rule ID: `92027`
- Rule Description: `Powershell process spawned powershell instance`
- Rule Level: `4`

The Wazuh event timestamp was approximately five seconds later than the local Sysmon event timestamp. This small delay is consistent with event forwarding and processing.

**Investigation finding:**

The Wazuh Agent successfully forwarded the Sysmon process creation event to the Wazuh server, and the event matched Rule ID 92027.

### D4. Wazuh Alert Analysis

The generated Wazuh alert was investigated to compare the stored event information with the original Windows Sysmon event.

**Alert details:**

| Field | Value |
|---|---|
| Agent ID | 001 |
| Agent Name | Windows-Endpoint |
| Decoder | `windows_eventchannel` |
| Rule ID | 92027 |
| Rule Level | 4 |
| Rule Description | Powershell process spawned powershell instance |
| Rule Groups | sysmon, sysmon_eid1_detections, windows |
| MITRE Technique | T1059.001 |
| MITRE Technique Name | PowerShell |
| MITRE Tactic | Execution |

The following fields were compared:

| Field | Wazuh | Windows Sysmon |
|---|---|---|
| Process ID | 18168 | 18168 |
| Image | `powershell.exe` | `powershell.exe` |
| Command Line | AS04 marker with `Get-Date` | Same |
| Integrity Level | High | High |
| Parent Process ID | 19516 | 19516 |
| Parent Image | `powershell.exe` | `powershell.exe` |
| UtcTime | 2026-12-15 10:54:00.439 | 2026-12-15 10:54:00.439 |
| Channel | Sysmon/Operational | Sysmon/Operational |
| Event ID | 1 | 1 |

The compared fields matched.

This confirmed that Wazuh received the relevant Sysmon event and retained the important process information.

### D5. Wazuh Rule Investigation — Rule ID 92027

The next step was to investigate the detection logic behind Rule ID 92027.

**Rule details:**

| Item | Value |
|---|---|
| Rule ID | 92027 |
| Description | Powershell process spawned powershell instance |
| Level | 4 |
| Rule File | `0800-sysmon_id_1.xml` |
| Rule Path | `ruleset/rules` |
| Groups | sysmon, sysmon_eid1_detections, windows |
| MITRE Technique | PowerShell |
| MITRE Tactic | Execution |

The rule uses the following conditions:

- It checks for events belonging to `sysmon_event1`.
- The process image must match `\powershell.exe`.
- The parent process image must match `(?i)\\powershell.exe` using PCRE2 matching.

**SOC Analyst Interpretation:**

The rule matched because the controlled PowerShell process was launched by another PowerShell process.

An important limitation is that Rule 92027 does not inspect the command line. The AS04 marker itself did not trigger the rule.

Therefore, this rule can also match legitimate administrative activity where one PowerShell process launches another PowerShell process.

The alert should be treated as an investigation opportunity rather than automatic proof of malicious activity.

### D6. SOC Analyst Investigation

From a SOC analyst's perspective, the alert should be investigated using multiple sources of evidence.

Important investigation questions include:

- Which user executed the PowerShell process?
- What was the command line?
- Which process launched the PowerShell instance?
- Was the process running with elevated privileges?
- Was the activity expected or authorized?
- Did the PowerShell activity generate any suspicious child processes?
- Were there related security events around the same time?
- Did the endpoint record the actual script content?

In this simulation, the PowerShell execution was intentionally generated for testing.

Sysmon provided process creation visibility, while Wazuh collected the event and generated an alert.

However, the absence of a matching Event ID 4104 limited visibility into the script block content.

## E. Conclusion

The AS-04 PowerShell Activity Simulation was successfully completed.

A harmless PowerShell command was executed on the Windows 11 host to generate controlled process creation activity.

Sysmon recorded the execution as Event ID 1, providing the process image, process ID, command line, integrity level, and parent process information.

The Wazuh Agent successfully forwarded the Sysmon event to the Wazuh server. Wazuh generated an alert under Rule ID 92027, with level 4 and MITRE ATT&CK mapping T1059.001 — PowerShell.

However, the investigation also identified a logging visibility gap. No Event ID 4104 was generated for the controlled execution, so the expected PowerShell script block content was not available in the PowerShell Operational log.

This simulation demonstrated the importance of combining endpoint telemetry, SIEM collection, detection rules, and log investigation when analysing PowerShell activity.

The results also showed that a detection rule can identify process behaviour without necessarily proving that the activity is malicious.

## F. Lessons Learned

Through this simulation, I learned:

- How to identify the installed Windows PowerShell version.
- How to inspect PowerShell logging configuration.
- How to generate harmless, controlled PowerShell activity.
- How Sysmon Event ID 1 records process creation.
- How to investigate process IDs, executable paths, and command lines.
- How parent-child process relationships provide investigation context.
- How Windows process IDs can be reused and why they should be correlated with timestamps and process names.
- How to distinguish Sysmon process telemetry from PowerShell Event ID 4104 script block logging.
- How the Wazuh Agent forwards endpoint telemetry to the SIEM.
- How to investigate Wazuh Rule ID 92027 and its detection logic.
- Why a SIEM alert should be investigated in context rather than automatically treated as malicious.
- Why missing logs can create visibility gaps during security investigations.

## G. Recommendations and Future Improvements

Based on the investigation, the following improvements are recommended:

1. Enable PowerShell Script Block Logging through an appropriate Group Policy or registry configuration.
2. Repeat the controlled PowerShell execution after enabling the setting.
3. Verify whether Event ID 4104 records the executed script content.
4. Confirm whether the new PowerShell event is collected by Wazuh.
5. Consider creating a custom Wazuh rule that examines PowerShell command-line activity for more specific detection.
6. Correlate process IDs with timestamps and executable paths to avoid incorrect conclusions caused by Windows PID reuse.

These improvements can provide better visibility into PowerShell activity and strengthen endpoint detection capabilities.

## H. Evidence

The following screenshots document the AS-04 PowerShell Activity Simulation.

| Screenshot | Evidence |
|---|---|
| `AS04-01-powershell-version.png` | Shows the installed Windows PowerShell version and edition. |
| `AS04-02-powershell-logging-policy.png` | Shows the PowerShell Operational event channel status and record count. |
| `AS04-02-powershell-logging-policy-part2.png` | Shows the Script Block Logging registry policy check. |
| `AS04-02-powershell-logging-policy-part3.png` | Shows historical PowerShell Event ID 4104 evidence. |
| `AS04-03-powershell-script-execution.png` | Shows the controlled PowerShell command execution. |
| `AS04-04-powershell-process-details.png` | Shows Sysmon Event ID 1 process creation details. |
| `AS04-05-powershell-event-4104.png` | Documents the absence of a matching Event ID 4104 for the controlled execution. |
| `AS04-06-sysmon-event-id-1.png` | Shows the Sysmon Event ID 1 event in Event Viewer. |
| `AS04-07-sysmon-process-commandline.png` | Shows detailed process and parent-process information. |
| `AS04-08-wazuh-powershell-events.png` | Shows the matching Wazuh event for the controlled PowerShell process. |
| `AS04-09-wazuh-process-details.png` | Shows the stored Wazuh event fields. |
| `AS04-09-wazuh-process-details-part2.png` | Shows additional Wazuh event details with identifying information redacted. |
| `AS04-10-wazuh-alert-investigation.png` | Shows the Wazuh alert, rule level, and MITRE ATT&CK information. |
| `AS04-11-wazuh-rule-investigation.png` | Shows the Rule ID 92027 definition and detection conditions. |
| `AS04-11-wazuh-rule-investigation-part2.png` | Shows related rules from the same rule file. |

These screenshots provide evidence of the simulation procedure, endpoint telemetry, SIEM collection, alert generation, and detection-rule investigation.
