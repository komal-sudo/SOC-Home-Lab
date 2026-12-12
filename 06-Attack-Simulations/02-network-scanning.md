# AS-02: Network Scanning Simulation

**Simulation ID:** AS-02  
**Category:** Network Scanning  
**Platform:** Kali Linux, Windows 11 and Ubuntu
**Monitoring Tool:** Wazuh (Manager and Indexer hosted on Ubuntu; Dashboard accessed through Google Chrome on Windows 11)
**Endpoint Monitoring:** Sysmon  
**MITRE ATT&CK Technique:** T1046 — Network Service Discovery  
**Detection Status:** Scan Attempted — No Matching Detection Confirmed

---

## A. Objective

Network scanning is a technique used to identify active hosts, discover open ports, and determine which services are running on a target system. Attackers may use network scanning during reconnaissance to understand the target environment and identify potential entry points.

Monitoring network scanning activity is important for SOC analysts because unexpected connection attempts or port scanning patterns may indicate reconnaissance. However, a scan does not automatically indicate malicious activity. Analysts must investigate the source, target, network configuration, and available security logs to understand what happened.

The objectives of this simulation were:

- Perform a controlled network scan against the Windows endpoint using Kali Linux.
- Identify the target's network configuration and listening TCP ports.
- Examine Windows Firewall settings.
- Investigate whether Sysmon records relevant network activity.
- Check whether Wazuh generates any related alerts.

## B. Lab Environment

### Ubuntu VM — Wazuh Server

The Ubuntu VM hosts the Wazuh Manager, Indexer, and Dashboard. It receives security events from enrolled agents, analyses them using detection rules, and generates alerts for investigation.

### Windows 11 — Monitored Endpoint

The Windows 11 machine acts as the target endpoint. The Wazuh Agent and Sysmon are installed to monitor system activity and forward relevant security events to the Wazuh server.

### Kali Linux — Simulation Machine

Kali Linux was used to perform network scanning against the Windows endpoint. Nmap was used to examine the target's TCP ports and identify their network status.

### Windows Firewall

Windows Firewall was enabled during the simulation. The active network profile was Public, with inbound connections blocked by the effective firewall policy.

## C. Simulation Procedure

For this simulation, I used Kali Linux as the scanning machine and Windows 11 as the target endpoint.

### C1. Check Kali Linux Network Configuration

```bash
ip -4 addr show
```

**Command Explanation:** This command displays the IPv4 addresses assigned to network interfaces on Kali Linux.

**Result:** Kali Linux was assigned the IP address `192.168.0.105`.

### C2. Check Windows Network Configuration

```powershell
ipconfig
```

**Command Explanation:** This command displays the network configuration of the Windows machine, including its IPv4 address, subnet mask, and default gateway.

**Result:** The Windows endpoint had the following configuration:

- **IPv4 Address:** `192.168.0.100`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `192.168.0.1`

Both machines were configured within the same IPv4 subnet.

### C3. Test Network Connectivity

From Kali Linux, I executed:

```bash
ping -c 4 192.168.0.100
```

**Command Explanation:** This command sends four ICMP echo requests to the Windows endpoint to check basic network connectivity.

**Result:** Four packets were transmitted, but no replies were received. The packet loss was 100%.

This result showed that the Windows endpoint did not respond to the ping requests. However, it did not prove that the endpoint was completely unreachable because ICMP traffic may be blocked by the firewall.

### C4. Check Windows Firewall Configuration

On Windows PowerShell, I used:

```powershell
Get-NetConnectionProfile
```

This command checks the active network profile.

**Result:** The active network profile was configured as **Public**.

I then checked the firewall configuration:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-List Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Result:**

- Windows Firewall was enabled for Domain, Private, and Public profiles.
- Effective inbound action: Block.
- Effective outbound action: Allow.

Firewall logging for allowed and blocked connections was also disabled.

### C5. Identify Windows Listening TCP Ports

On the Windows endpoint, I used:

```powershell
Get-NetTCPConnection -State Listen |
Select-Object LocalAddress, LocalPort, OwningProcess,
@{Name='Process';Expression={
    (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName
}} |
Sort-Object LocalPort
```

**Command Explanation:** This command lists TCP ports in the listening state and displays the process associated with each port.

**Result:** Windows displayed multiple listening TCP ports along with their associated process names and process IDs.

This provided a baseline of services listening on the Windows endpoint. However, a listening port does not necessarily mean that it is accessible from another machine.

### C6. Perform Nmap Network Scan

From Kali Linux, I used:

```bash
nmap -Pn -F 192.168.0.100
```

**Command Explanation:**

- `nmap`: Starts the network scanning tool.
- `-Pn`: Skips host discovery and treats the target as online.
- `-F`: Performs a fast scan of commonly used TCP ports.
- `192.168.0.100`: Specifies the Windows endpoint as the target.

**Result:** Nmap reported 100 filtered TCP ports.

Filtered ports indicate that Nmap could not determine whether the ports were open or closed because packet filtering or another network condition prevented a clear response.

No open or closed ports were confirmed by this scan.

## D. Detection and Investigation

### D1. Sysmon Event Investigation

Sysmon Event ID 3 records network connection activity on a Windows endpoint when the relevant event collection is enabled.

During the investigation, I checked Sysmon network connection events for activity related to the Kali Linux address `192.168.0.105`.

**Result:** No matching Sysmon network connection events were identified for the scanning activity.

Therefore, I could not confirm that Sysmon recorded the Nmap scan through Event ID 3.

### D2. Wazuh Alert Analysis

I investigated the Wazuh Dashboard for events related to the network scanning activity.

I checked for relevant network connection events and activity associated with the Kali Linux IP address.

**Result:** No matching Wazuh alerts were identified for the Nmap scanning attempt.

This means that the investigation did not confirm successful detection of the scan by Wazuh.

### D3. SOC Analyst Investigation

From a SOC analyst's perspective, network scanning activity should be investigated by examining the source address, target address, destination ports, connection results, and available endpoint telemetry.

The investigation should consider:

- Which machine initiated the scan.
- Which endpoint was targeted.
- Which ports were scanned.
- Whether the target responded to network requests.
- Whether Windows Firewall blocked inbound connections.
- Whether Sysmon recorded relevant network activity.
- Whether Wazuh generated any related alerts.

In this simulation, Kali Linux was the scanning machine and Windows 11 was the target. Nmap reported 100 filtered ports, while the Windows Firewall was configured to block inbound connections.

No matching Sysmon or Wazuh detection was confirmed during the investigation.

### D4. Scope and Limitations

- The scan was performed against a single Windows endpoint.
- Nmap reported 100 filtered ports, with no confirmed open or closed ports.
- ICMP ping requests received no replies.
- Windows Firewall was enabled with inbound traffic blocked.
- No matching Sysmon Event ID 3 records were identified.
- No matching Wazuh alerts were identified.
- The scan attempt was not confirmed as successfully detected by the monitoring tools.

## E. Conclusion

The Network Scanning simulation was completed as a controlled scanning and investigation exercise. I used Kali Linux and Nmap to scan the Windows 11 endpoint at `192.168.0.100`.

Nmap reported 100 filtered TCP ports, meaning the scan could not determine whether those ports were open or closed. The Windows Firewall was enabled with an effective inbound block policy.

I also investigated Sysmon and Wazuh for related network activity. However, no matching Sysmon network connection events or Wazuh alerts were identified.

This simulation helped me understand how network scanning works, how firewall policies affect scan results, and why SOC analysts must correlate network activity with endpoint telemetry before confirming detection.

## F. Lessons Learned

Through this simulation, I learned:

- How to identify network configurations on Kali Linux and Windows.
- How to use Nmap to perform a basic TCP port scan.
- How to interpret filtered port results.
- How Windows Firewall affects inbound network connections.
- How to identify listening TCP ports and their associated processes.
- How Sysmon Event ID 3 records network connection activity.
- How to investigate network-related events in Wazuh.
- Why a failed ping does not necessarily mean a host is unreachable.
- Why an attempted scan should not be reported as a successfully detected attack without supporting evidence.

## G. Evidence

The following screenshots document the Network Scanning simulation:

1. **AS02-01-windows-listening-ports.png** — Shows the listening TCP ports on Windows and their associated processes.
2. **AS02-02-kali-network-configuration.png** — Shows the Kali Linux network interface and IPv4 configuration.
3. **AS02-03-windows-network-configuration.png** — Shows the Windows IPv4 address, subnet mask, and default gateway.
4. **AS02-04-network-connectivity-test.png** — Shows the ping connectivity test from Kali Linux to Windows.
5. **AS02-05-windows-firewall-profile.png** — Shows the Windows Firewall profile and effective firewall policy.
6. **AS02-06-nmap-scan-results.png** — Shows the Nmap scan results reporting 100 filtered ports.
7. **AS02-07-sysmon-investigation.png** — Shows the Sysmon investigation for relevant network connection events.
8. **AS02-08-wazuh-investigation.png** — Shows the Wazuh investigation for related network scanning alerts.

These screenshots provide evidence of the network configuration, scanning activity, firewall settings, and subsequent security monitoring investigation.
