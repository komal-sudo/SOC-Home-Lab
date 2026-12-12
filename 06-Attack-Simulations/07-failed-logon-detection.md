# AS-07: Failed Windows Logon Detection Simulation

**Simulation ID:** AS-03  
**Category:** Failed Logon Detection  
**Platform:** Windows 11  
**Monitoring Tool:** Wazuh  
**Log Source:** Windows Security Event Log (Event ID 4625)  
**MITRE ATT&CK Mapping:** T1531 — Account Access Removal (Wazuh rule mapping)  
**Detection Status:** Successfully Detected

---

## A. Objective

A failed logon occurs when a user or process attempts to access a system using an incorrect username or password. Windows records these events as Security Event ID 4625.

Monitoring failed logons is important for SOC analysts because repeated authentication failures may indicate password guessing or brute-force activity. However, a single failed login can also result from a typing mistake, an expired password, or a misconfigured service. Analysts must investigate the surrounding context before determining whether the activity is suspicious.

The objectives of this simulation were:

- Generate a controlled failed Windows logon.
- Investigate the resulting Security Event ID 4625.
- Verify whether Wazuh collects and detects the event.
- Examine important event details such as username, logon type, failure reason, and source address.
- Understand how a SOC analyst investigates authentication failures.

## B. Lab Environment

### Ubuntu VM — Wazuh Server

The Ubuntu VM hosts the Wazuh Manager, Indexer, and Dashboard. It receives security events from enrolled agents, analyses them using detection rules, and generates alerts for investigation.

### Windows 11 — Monitored Endpoint

The Windows 11 machine acts as the monitored endpoint. The Wazuh Agent (version 4.14.7) collects Windows Security events and forwards them to the Wazuh server.

### Windows Security Log — Event Source

Windows records failed authentication attempts in the Security event log as Event ID 4625. This event provides information about the account, logon type, failure reason, and source of the authentication attempt.

### Kali Linux

Kali Linux was not used in this simulation. The failed logon was generated locally on the Windows endpoint.

## C. Simulation Procedure

For this simulation, I used Windows PowerShell (Run as Administrator) to generate one controlled failed logon using a non-existent username. This avoided affecting any real user account or triggering an account lockout.

### C1. Check the Logon Audit Policy

```powershell
auditpol /get /subcategory:"Logon"
```

**Command Explanation:** This command checks whether Windows is configured to audit successful and failed logon attempts.

**Result:** The Logon audit policy was already configured for Success and Failure. No changes were required.

### C2. Check for Existing Failed Logon Events

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5
```

**Command Explanation:** This command checks the Windows Security log for recent Event ID 4625 records.

**Result:** No matching events were found before the test, providing a clean baseline.

### C3. Generate a Controlled Failed Logon

```powershell
net use \\localhost\IPC$ /user:labfakeuser WrongPassword123
```

**Command Explanation:** This command attempts to connect to the local IPC$ network share using a non-existent username and an incorrect password.

**Result:** Windows rejected the authentication attempt and returned:

`System error 1326 has occurred. The user name or password is incorrect.`

## D. Detection and Investigation

### D1. Windows Security Event ID 4625 — Failed Logon

After generating the failed logon, I checked the Windows Security log for the latest Event ID 4625.

The event was recorded with the following details:

- **Target Account:** `labfakeuser`
- **Logon Type:** 3 (Network)
- **Failure Reason:** Unknown user name or bad password
- **Status:** `0xC000006D`
- **Sub Status:** `0xC0000064` (User name does not exist)
- **Source Network Address:** `::1` (Local machine)
- **Source Port:** `57527`
- **Workstation:** `DESKTOP-9OEMB47`
- **Logon Process:** `NtLmSsp`
- **Authentication Package:** `NTLM`

The source address `::1` indicates that the authentication attempt originated from the local machine rather than Kali Linux.

### D2. Wazuh Alert Analysis

I opened Threat Hunting in the Wazuh Dashboard and searched for Event ID 4625 using:

```text
data.win.system.eventID:4625
```

Wazuh returned one matching alert from the Windows endpoint.

The alert contained the following details:

- **Rule ID:** 60122
- **Description:** Logon Failure - Unknown user or bad password
- **Rule Level:** 5
- **Agent:** Windows-Endpoint
- **Event ID:** 4625
- **Target Account:** `labfakeuser`
- **Logon Type:** 3
- **Source Address:** `::1`

The Wazuh alert appeared approximately six seconds after the Windows event was recorded.

I compared the important fields in the Windows Security event with the Wazuh alert. The account name, logon type, source address, source port, and failure status codes matched.

This confirmed that Wazuh successfully collected and detected the failed logon generated during the simulation.

**MITRE ATT&CK Note:** Wazuh rule 60122 is tagged with T1531 — Account Access Removal. This is the rule's existing mapping, not a technique performed during this simulation.

### D3. SOC Analyst Investigation

From a SOC analyst's perspective, a failed logon alert should be investigated rather than automatically treated as malicious.

The investigation should consider:

- Which account was targeted.
- Whether the account exists.
- What type of logon was attempted.
- Where the authentication attempt originated.
- Whether multiple failed attempts occurred.
- Whether a successful login followed the failures.
- Whether the activity was expected or authorized.

In this simulation, the failed logon was intentionally generated using a non-existent account. The source address was the local machine, and only one failed attempt was identified.

Therefore, the activity was expected and benign.

Repeated failures, unexpected source addresses, attempts against multiple accounts, or a successful login following repeated failures would require further investigation.

### D4. Scope and Limitations

- Only one failed logon attempt was generated.
- The authentication attempt originated locally from `::1`, not from Kali Linux.
- Detection of repeated authentication failures was not tested.
- Remote brute-force detection was not part of this simulation.

## E. Conclusion

The Failed Windows Logon Detection simulation was completed successfully. I generated one controlled failed logon using a non-existent username, and Windows recorded the activity as Security Event ID 4625.

The Wazuh Agent collected the event and forwarded it to the Wazuh server, where rule 60122 generated an alert at level 5. The important fields in the Wazuh alert matched the original Windows Security event.

This simulation demonstrated how Windows authentication events can be monitored through Wazuh and how a SOC analyst can investigate failed logon activity using event details and alert information.

## F. Lessons Learned

Through this simulation, I learned:

- How Windows records failed authentication attempts using Event ID 4625.
- How to check Windows logon audit policies.
- How to establish a baseline before generating test activity.
- How to identify the target account, logon type, failure reason, and source address.
- How the Wazuh Agent collects and forwards Windows Security events.
- How Wazuh rules generate alerts for failed authentication attempts.
- Why a single failed logon does not automatically indicate a brute-force attack.
- Why SOC analysts must investigate authentication alerts in context.

## G. Evidence

The following screenshots document the Failed Windows Logon Detection simulation:

1. **AS07-01-windows-logon-audit-policy.png** — Shows the Windows Logon audit policy configured for Success and Failure.
2. **AS07-02-baseline-4625-events.png** — Shows that no failed logon events existed before the test.
3. **AS07-03-failed-logon-attempt.png** — Shows the controlled failed authentication attempt in PowerShell.
4. **AS07-04-windows-4625-event.png** — Shows the Windows Security Event ID 4625 and its details.
5. **AS07-05-wazuh-alert.png** — Shows the Wazuh alert generated under rule 60122.
6. **AS07-06-wazuh-alert-fields.png** — Shows the source address, logon type, and authentication failure details.
7. **AS07-07-wazuh-alert-fields.png** — Shows the target username and additional event information.

These screenshots provide evidence of the audit policy, test execution, Windows event generation, and Wazuh detection stages of the simulation.
