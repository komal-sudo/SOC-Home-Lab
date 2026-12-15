# AS-03: SMB Brute-Force Simulation and Detection

## 1. Objective

The objective of this lab was to simulate a controlled SMB password-guessing attack from Kali Linux against a Windows 11 endpoint and investigate whether the failed authentication attempts were recorded by Windows Security auditing and detected by Wazuh SIEM.

The exercise focused on:

- Executing controlled SMB authentication attempts using Hydra.
- Generating Windows Security Event ID 4625.
- Identifying the source IP, target account, logon type, and authentication failure details.
- Verifying that Wazuh received and generated alerts for the failed logon events.
- Evaluating the visibility of repeated failed authentication attempts.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | Windows 11 |
| SIEM platform | Wazuh |
| Wazuh agent | Windows-Endpoint |
| Wazuh agent ID | 001 |
| Attacker IP | 192.168.80.102 |
| Windows target IP | 192.168.80.2 |
| Target service | SMB (TCP 445) |
| Simulation tool | Hydra 9.7 |
| Test account | SOC-Lab-Test |

A dedicated local Windows account named `SOC-Lab-Test` was used for the simulation. The primary Windows user account was not used for the Hydra test.

## 3. Security Precautions

The simulation was conducted in an isolated home lab environment.

The following precautions were applied:

- A dedicated test account was created.
- Three dummy passwords were prepared for the Hydra password list.
- Hydra was configured to use one parallel task.
- Only three password attempts were executed.
- The Windows account lockout threshold was configured at 10 failed attempts.
- SMB1 remained disabled, and SMB2 remained enabled.
- No Windows security controls were weakened.

## 4. Simulation Procedure

### Step 1: Verify SMB Connectivity

Connectivity between Kali Linux and the Windows endpoint was verified using Netcat.

The target SMB port, TCP 445, was reachable from Kali.

**Result:** The SMB service was reachable over the host-only lab network.

### Step 2: Prepare the Password List

A password list containing three deliberately incorrect passwords was created on Kali Linux:

- LabWrong-01!
- LabWrong-02!
- LabWrong-03!

These passwords were used exclusively for the controlled simulation.

### Step 3: Execute the Hydra Simulation

Hydra's initial legacy SMB module returned an invalid reply from the target.

The SMB2 module was subsequently used:

`hydra -l SOC-Lab-Test -P /tmp/as03-passwords.txt -t 1 -V smb2://192.168.80.2`

The output confirmed:

- Hydra version: 9.7
- Target: 192.168.80.2
- Service: SMB2
- Target account: SOC-Lab-Test
- Total login attempts: 3
- Parallel tasks: 1
- Valid passwords found: 0

**Result:** Hydra completed all three configured authentication attempts. No valid password was discovered.

## 5. Detection and Investigation

### 5.1 Windows Security Event Investigation

Windows Security logs were examined for Event ID 4625, which records failed logon attempts.

Three matching events were identified following the Hydra execution.

| Timestamp | Event ID | Target account | Source IP |
|---|---:|---|---|
| 21:06:57 | 4625 | SOC-Lab-Test | 192.168.80.102 |
| 21:07:00 | 4625 | SOC-Lab-Test | 192.168.80.102 |
| 21:07:02 | 4625 | SOC-Lab-Test | 192.168.80.102 |

The event details showed:

| Field | Observed value |
|---|---|
| Event ID | 4625 |
| Logon Type | 3 (Network) |
| Workstation | KALI |
| Authentication Package | NTLM |
| Failure Reason | Unknown user name or bad password |
| Status | 0xC000006D |
| Substatus | 0xC000006A |

The substatus `0xC000006A` indicates an incorrect password.

**Finding:** Windows successfully recorded all three failed authentication attempts originating from Kali Linux.

### 5.2 Wazuh SIEM Investigation

The Wazuh Dashboard was accessed through Threat Hunting → Events.

A search for `SOC-Lab-Test` returned four matching events.

The results included:

- Three failed-login events associated with the Hydra simulation.
- One earlier failed-login event associated with the separate SMB authentication test.

The Wazuh events showed the following information:

| Field | Observed value |
|---|---|
| Agent | Windows-Endpoint |
| Rule ID | 60122 |
| Rule Level | 5 |
| Rule Description | Logon Failure - Unknown user or bad password |
| Matching events | 4 |

**Finding:** Wazuh successfully collected and generated alerts for the failed authentication events from the Windows endpoint.

The three Hydra-generated attempts were individually visible in the Wazuh Dashboard.

### 5.3 Detection Assessment

The investigation established the following:

1. Kali successfully executed three controlled SMB authentication attempts.
2. Windows generated three corresponding Event ID 4625 records.
3. Wazuh received the failed-logon events.
4. Wazuh generated individual failed-login alerts using Rule ID 60122, Level 5.

However, this exercise did not establish that Wazuh generated a dedicated brute-force correlation alert.

Individual failed-login alerts demonstrate failed authentication detection, but they should not be interpreted as proof of automated brute-force pattern detection.

## 6. Conclusion

The controlled SMB password-guessing simulation was successfully executed using Hydra 9.7 and its SMB2 module.

All three authentication attempts failed as intended and were recorded by Windows Security auditing under Event ID 4625.

Wazuh successfully collected the corresponding endpoint events and generated individual alerts under Rule ID 60122, Level 5.

This exercise demonstrated the importance of endpoint authentication auditing and SIEM visibility when investigating repeated failed network logons.

Although individual failed-login detection was verified, dedicated brute-force correlation detection was not confirmed during this exercise.

## 7. Lessons Learned

- Hydra's SMB2 module was required for compatibility testing with the Windows SMB configuration.
- Windows Event ID 4625 provides useful authentication failure evidence.
- Logon Type 3 identifies network logon activity.
- NTLM authentication details help investigate SMB authentication attempts.
- Wazuh provides centralized visibility into endpoint authentication failures.
- Individual failed-login alerts and brute-force correlation alerts represent different detection capabilities.
- Dedicated test accounts and controlled password lists help reduce risk during security testing.

## 8. Evidence

The following screenshots document the simulation and investigation:

| Evidence | Screenshot filename |
|---|---|
| Account lockout policy | AS03-01-windows-account-lockout-policy.png |
| Test account verification | AS03-02-test-account-verification.png |
| Kali-Windows connectivity | AS03-03-kali-windows-connectivity.png |
| Hydra execution | AS03-04-hydra-brute-force-execution.png |
| Windows failed-logon events | AS03-05-windows-failed-logon-events.png |
| Windows event details | AS03-06-windows-event-details.png |
| Wazuh detection investigation | AS03-07-wazuh-detection-investigation.png |

All evidence screenshots are stored in the `08-Screenshots/` directory.
