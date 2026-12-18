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
- File metadata changes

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
<directories realtime="yes">C:\SOC-Lab\FIM-Test
