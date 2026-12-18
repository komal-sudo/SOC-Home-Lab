# AS-05: File Integrity Monitoring (FIM) Simulation

**Simulation ID:** AS-05  
**Category:** File Integrity Monitoring  
**Platform:** Windows 11  
**Monitoring Tool:** Wazuh  
**Endpoint Monitoring:** Wazuh Agent 4.14.7  
**Wazuh Agent Name:** Windows-Endpoint  
**Wazuh Agent ID:** 001  
**MITRE ATT&CK Relevance:** T1565.001 — Stored Data Manipulation  
**Detection Status:** Successfully Detected

---

## A. Objective

File Integrity Monitoring (FIM) is a security monitoring capability used to detect changes to files and directories on a system. These changes can include file creation, modification, and deletion.

Attackers may modify, replace, or delete files to alter system behavior, tamper with application data, remove evidence, or disrupt normal operations. Monitoring file changes helps security analysts identify potentially unauthorized activity and investigate suspicious modifications.

The objective of this simulation was to configure Wazuh File Integrity Monitoring on a Windows 11 endpoint and verify that it could detect file creation, modification, and deletion inside a dedicated test directory.

This exercise also demonstrated how Wazuh records file metadata, timestamps, file sizes, and cryptographic hashes to support security investigations.

## B. Lab Environment

### Ubuntu VM — Wazuh Server

The Ubuntu VM hosts the Wazuh server components, including the Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.

The Wazuh Manager receives events from enrolled agents, analyses the collected data using detection rules, and generates security alerts. The Indexer stores the event data, while the Dashboard provides a graphical interface for searching, monitoring, and investigating security events.

### Windows 11 — Monitored Endpoint

The Windows 11 physical machine acts as the monitored endpoint.

Wazuh Agent 4.14.7 is installed on this machine and is registered with the Wazuh Manager. The agent collects configured endpoint events and forwards them to the server for analysis.

The endpoint appears in the Wazuh Dashboard with the following details:

- **Agent Name:** Windows-Endpoint
- **Agent ID:** 001
- **Operating System:** Microsoft Windows 11
- **Agent Version:** 4.14.7
- **Agent Status:** Active

### Wazuh Syscheck — File Integrity Monitoring

Wazuh Syscheck is the component responsible for File Integrity Monitoring.

It monitors configured files and directories and identifies changes such as:

- File creation
- File modification
- File deletion

Syscheck can record information such as file paths, timestamps, permissions, file sizes, and cryptographic hashes.

For this simulation, real-time monitoring was configured specifically for the dedicated test directory on the Windows endpoint.

## C. FIM Configuration and Simulation Procedure

### C1. Existing Wazuh Configuration

Before making changes, I inspected the existing Wazuh Agent configuration file:

`C:\Program Files (x86)\ossec-agent\ossec.conf`

The existing configuration already had Syscheck enabled:

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
</syscheck>
```

The configuration showed that scheduled FIM scanning was enabled, with a frequency of 43,200 seconds (12 hours).

The existing configuration also contained other monitored directories and registry monitoring entries.

### C2. Dedicated FIM Test Directory

I created a dedicated directory on the Windows endpoint:

`C:\SOC-Lab\FIM-Test`

This directory was used to perform controlled file creation, modification, and deletion tests without intentionally changing unrelated system files.

Before editing the agent configuration, I created a backup of the original configuration file:

`C:\Program Files (x86)\ossec-agent\ossec.conf.backup`

### C3. Real-Time Monitoring Configuration

I added the following entry inside the existing `<syscheck>` configuration section:

```xml
<directories realtime="yes">C:\SOC-Lab\FIM-Test</directories>
```

This configuration instructs Wazuh Syscheck to monitor the specified directory in real time.

The `realtime="yes"` attribute enables real-time monitoring for this directory, allowing Wazuh to detect relevant file changes without waiting for the next scheduled scan.

After saving the configuration, I restarted the Wazuh Agent service so that the updated settings could be loaded.

I verified that the Wazuh Agent service was running and confirmed that the endpoint appeared as active in the Wazuh Dashboard.

**Important configuration detail:** Real-time monitoring was specifically enabled for `C:\SOC-Lab\FIM-Test`. This does not mean that every directory on the Windows endpoint was configured for real-time monitoring.

## D. Detection and Investigation

### D1. File Creation Detection

For the first test, I created a text file inside the monitored FIM test directory.

The Wazuh Dashboard recorded an event with the following details:

- **Rule ID:** 554
- **Rule Description:** File added to the system.
- **Event Field:** `syscheck.event`
- **Observed Event:** `added`
- **Monitoring Mode:** `realtime`
- **File Path:** `c:\soc-lab\fim-test\fim test.txt`

The event details also included file metadata such as:

- `syscheck.md5_after` — MD5 hash recorded for the file.
- `syscheck.sha1_after` — SHA-1 hash recorded for the file.
- `syscheck.sha256_after` — SHA-256 hash recorded for the file.
- `syscheck.size_after` — File size after creation.

The observed file size was 0 bytes because the test file was initially empty.

**Investigation finding:** Wazuh successfully detected the addition of a new file inside the configured real-time monitoring directory and generated a corresponding security event.

### D2. File Modification Detection

For the second test, I modified a text file inside the monitored directory by adding the following content:

`SOC Lab FIM modification test.`

After saving the file, I investigated the resulting event in the Wazuh Dashboard.

The event details showed:

- **Rule ID:** 550
- **Rule Description:** Integrity checksum changed.
- **Event Field:** `syscheck.event`
- **Observed Event:** `modified`
- **Monitoring Mode:** `realtime`
- **File Path:** `c:\soc-lab\fim-test\fim-test.txt`
- **Changed Attribute:** `mtime`
- **File Size After Modification:** 30 bytes

Wazuh also recorded updated file hash information, including the SHA-256 hash.

A cryptographic hash acts as a fingerprint of file contents. A change in file contents normally produces a different hash, which helps an analyst identify possible file tampering or modification.

The `mtime` field represents the file's modification timestamp. Its change provides additional evidence that the file was modified.

**Investigation finding:** Wazuh detected the modification and generated an integrity checksum alert. The event included the affected file path, modification timestamp information, and updated file metadata.

### D3. File Deletion Detection

For the third test, I deleted the test file from the monitored directory using Windows File Explorer.

I then searched the Wazuh Dashboard for the resulting event.

The event details showed:

- **Rule ID:** 553
- **Rule Description:** File deleted.
- **Event Field:** `syscheck.event`
- **Observed Event:** `deleted`
- **Monitoring Mode:** `realtime`
- **File Path:** `c:\soc-lab\fim-test\fim-test.txt`

The event also contained previously recorded file metadata, including hash information and the file size.

This information is useful during an investigation because it helps identify which file was removed and provides metadata associated with the deleted file.

**Investigation finding:** Wazuh successfully detected the deletion of the file inside the monitored directory and generated a corresponding security alert.

### D4. Wazuh Alert Summary

The following detection rules were observed during the FIM tests:

| Rule ID | Rule Description | Observed Event |
|---|---|---|
| 554 | File added to the system. | File creation |
| 550 | Integrity checksum changed. | File modification |
| 553 | File deleted. | File deletion |

The final investigation view showed the relevant FIM events associated with the Windows endpoint.

The alerts demonstrated that Wazuh could identify different types of file-system changes and provide event details for further investigation.

### D5. SOC Analyst Investigation

From a SOC analyst's perspective, file integrity alerts should be investigated in context rather than automatically classified as malicious.

An analyst should consider:

- Which endpoint generated the alert?
- Which file or directory was affected?
- What type of file-system change occurred?
- Which user was associated with the event?
- When did the change occur?
- Did the file's size, timestamps, permissions, or hashes change?
- Was the activity expected, authorized, or suspicious?
- Were there related process execution or security events around the same time?

For example, an unexpected modification to a sensitive application file may require further investigation, especially if it occurs alongside suspicious process execution or unusual account activity.

In this lab, the file changes were intentionally performed as controlled tests. Therefore, the alerts represented expected lab activity rather than confirmed malicious behavior.

**Evidence note:** The creation event screenshot records the filename `fim test.txt` (with a space), whereas the modification and deletion event screenshots record `fim-test.txt` (with a hyphen). These are different filenames. The evidence confirms that Wazuh detected all three types of file-system activity, but it does not establish that the same file underwent all three operations.

## E. Conclusion

The File Integrity Monitoring simulation was completed successfully.

I configured Wazuh Syscheck to monitor a dedicated Windows directory in real time and performed controlled file creation, modification, and deletion tests.

Wazuh successfully generated alerts for the observed activity:

- Rule 554 — File added to the system.
- Rule 550 — Integrity checksum changed.
- Rule 553 — File deleted.

The event details included useful forensic information such as file paths, timestamps, file sizes, monitoring mode, and cryptographic hashes.

This simulation demonstrated how a SOC analyst can use Wazuh File Integrity Monitoring to identify changes to monitored files and investigate potentially unauthorized file-system activity.

## F. Lessons Learned

Through this simulation, I learned:

- How Wazuh Syscheck performs File Integrity Monitoring.
- How to inspect and modify the Wazuh Agent configuration file.
- How to configure a dedicated directory for real-time monitoring.
- The difference between scheduled FIM scanning and real-time monitoring.
- How Wazuh detects file creation, modification, and deletion.
- How to interpret FIM event fields such as `syscheck.event`, `syscheck.path`, and `syscheck.mode`.
- How MD5, SHA-1, and SHA-256 hashes help identify file-content changes.
- How Wazuh rule IDs 554, 550, and 553 represent different file-integrity events.
- Why file-integrity alerts must be investigated in context before determining whether activity is malicious.

## G. Evidence

The following screenshots document the File Integrity Monitoring simulation:

1. **AS05-01-existing-fim-configuration.png** — Shows the original Wazuh Agent Syscheck configuration, including the existing FIM settings and scheduled scan frequency.
2. **AS05-02-fim-directory-configured.png** — Shows the updated configuration with the dedicated `C:\SOC-Lab\FIM-Test` directory configured for real-time monitoring.
3. **AS05-03-fim-agent-operational.png** — Shows the Windows-Endpoint agent (ID 001) in the Wazuh Dashboard with an active status, confirming that the endpoint was connected to the Wazuh Manager.
4. **AS05-04-file-creation-detected.png** — Shows the Wazuh event details for file creation, including the `added` event, file path, real-time monitoring mode, and recorded file hashes.
5. **AS05-05-file-modification-detected.png** — Shows the modification event, including the `modified` event, changed modification timestamp, updated file size, and recorded hashes.
6. **AS05-06-file-deletion-detected.png** — Shows the deletion event, including the `deleted` event, affected file path, and associated file metadata.
7. **AS05-07-fim-alert-investigation-summary.png** — Shows the filtered Wazuh event list containing the file creation, integrity checksum change, and file deletion alerts.

These screenshots provide evidence of the configuration, endpoint connectivity, FIM testing, and investigation stages of the simulation.
