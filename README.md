# Wazuh SOC Home Lab

## Project Overview
A hands-on Security Operations Center (SOC) home lab built to practice security monitoring, threat detection, log analysis, and incident investigation using Wazuh SIEM.

The lab uses Windows 10 as the monitored endpoint, Sysmon for endpoint telemetry, and Kali Linux to simulate selected security events in an isolated virtual environment.

## Lab Architecture
- **Wazuh SIEM:** Centralized security monitoring and alert analysis.
- **Windows 10:** Monitored endpoint.
- **Sysmon:** Process creation and network connection monitoring.
- **Kali Linux:** Controlled security event simulation.
- **VirtualBox:** Virtual lab environment.

## Tools & Technologies
- Wazuh SIEM 4.14.11
- Sysmon 15.3
- Windows 10
- Kali Linux
- Oracle VirtualBox
- MITRE ATT&CK Framework
- XML-based Custom Detection Rules

## Detection Use Cases

The following activities were safely simulated and detected in the isolated lab:

1. **Suspicious PowerShell Execution**
   - Detected encoded PowerShell execution.
   - MITRE ATT&CK: T1059.001

2. **Repeated Failed Login Attempts**
   - Detected repeated failed Windows authentication attempts.
   - MITRE ATT&CK: T1110

3. **Administrator Group Modification**
   - Detected adding a test user to the Windows Administrators group.
   - MITRE ATT&CK: T1098

4. **Local Account Creation**
   - Detected creation of a specific test account.
   - MITRE ATT&CK: T1136.001

## Custom Detection Rules

Implemented and tested four custom Wazuh detection rules:

| Rule ID | Detection | Severity |
|---|---|---|
| 100100 | Suspicious PowerShell Execution | 12 |
| 100101 | Repeated Failed Login Attempts | 12 |
| 100102 | Administrator Group Modification | 15 |
| 100103 | Local Account Creation | 15 |

[View Custom Detection Rules (XML)](custom_detection_rules.xml)

**Note:** The Administrator Group Modification rule contains a placeholder SID. Replace it with the appropriate test user SID before deploying the rule.

## Screenshots & Evidence

### 1. Wazuh Overview
![Wazuh Overview](01-Wazuh-Overview.png)

### 2. Threat Hunting Dashboard
![Threat Hunting Dashboard](02-Wazuh-Threat-Hunting-Dashboard.png)

### 3. Custom Detection Rules
![Custom Detection Rules](04-Wazuh-Custom-Detection-Rules.png)

### 4. PowerShell Detection
![PowerShell Detection](06-Wazuh-PowerShell-Detection-Details.png)

### 5. Local Account Creation Detection
![Account Creation Detection](09-Wazuh-Account-Creation-Detection-Details.png)

### 6. Administrator Group Modification Detection
![Administrator Group Detection](11-Wazuh-Administrator-Group-Detection-Details.png)

## Learning Outcomes
- Configuring and managing a Wazuh SIEM environment.
- Monitoring Windows endpoint security events.
- Analyzing Sysmon telemetry.
- Creating and testing custom detection rules.
- Investigating security alerts.
- Mapping detections to MITRE ATT&CK techniques.
## Disclaimer
This project was developed for educational purposes in an isolated home lab environment. All security activities were controlled simulations and did not target real systems.
