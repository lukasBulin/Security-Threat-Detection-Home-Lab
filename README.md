# Security Threat Detection & SOC Home Lab

## Overview

This project documents the design and implementation of a Security Operations Center (SOC) home lab using **Wazuh SIEM** as the central monitoring platform. The objective was to gain hands-on experience with security monitoring, log analysis, threat detection, attack simulation, and incident investigation across Windows and Linux systems.

The lab incorporates endpoint telemetry, antivirus monitoring, threat intelligence enrichment, file integrity monitoring, custom detection rules, and authentication attack detection.

## Architecture

```text
                         Wazuh SIEM
                             |
              +--------------+--------------+
              |                             |
      Windows Endpoint                 Kali Linux
              |                             |
           Sysmon                     Wazuh Agent
      Windows Defender          File Integrity Monitoring
   File Integrity Monitoring      VirusTotal Monitoring
       OpenSSH Server
        Wazuh Agent
```

## Technologies Used

- Wazuh SIEM
- Windows 11
- Kali Linux
- Sysmon
- Windows Defender
- VirusTotal API
- OpenSSH Server
- Hydra
- VirtualBox
- PowerShell
- Linux
- File Integrity Monitoring (FIM)

## Project Goals

- Deploy a centralized SIEM platform.
- Monitor Windows and Linux endpoints.
- Create custom threat detection rules.
- Detect file system changes.
- Collect antivirus telemetry.
- Integrate external threat intelligence.
- Simulate attacker activity in a controlled lab.
- Investigate security events through Wazuh.

## Wazuh Deployment

A Wazuh server was deployed within a virtualized lab environment and configured as the central log collection and analysis platform. Windows and Kali Linux hosts were onboarded using Wazuh agents, providing centralized visibility across multiple endpoints.

## Sysmon Integration

Sysmon was deployed on the Windows endpoint to enrich security telemetry.

Collected event types included:

- Process creation
- Network connections
- DNS queries
- File creation events
- Registry activity

Sysmon telemetry was ingested into Wazuh through the Windows Event Channel integration, enabling more detailed endpoint monitoring and investigation capabilities.

## Custom Detection Rule

A custom Wazuh rule was created to detect PowerShell execution activity.

```xml
<rule id="100500" level="8">
  <if_group>sysmon_event1</if_group>
  <field name="win.eventdata.image">powershell.exe</field>
  <description>Sysmon: PowerShell was launched on the system</description>
</rule>
```

### Detection Flow

```text
PowerShell Execution
        |
        v
Sysmon Event ID 1
        |
        v
Wazuh Agent
        |
        v
Rule 100500
        |
        v
Security Alert
```

This demonstrated basic detection engineering and custom alert development.

## File Integrity Monitoring (FIM)

Wazuh File Integrity Monitoring was configured to monitor a dedicated test directory:

```text
C:\FIM_Test
```

The following activities were successfully detected:

- File creation
- File modification
- File deletion

Testing confirmed that Wazuh generated and indexed alerts for changes made within monitored directories.

## Windows Defender Integration

Windows Defender logs were integrated into Wazuh for centralized monitoring.

To validate the integration, the EICAR antivirus test file was used.

### Validation Workflow

```text
EICAR Test File Created
        |
        v
Windows Defender Detection
        |
        v
Threat Quarantined
        |
        v
Security Event Generated
        |
        v
Wazuh Alert
```

This validated the antivirus monitoring pipeline and confirmed successful ingestion of Defender telemetry.

## VirusTotal Integration

VirusTotal threat intelligence enrichment was integrated into the Wazuh environment.

Files monitored through File Integrity Monitoring were automatically submitted to VirusTotal reputation services using file hashes.

### Workflow

```text
File Created
    |
    v
Wazuh FIM Alert
    |
    v
VirusTotal Lookup
    |
    v
Reputation Result
    |
    v
Enriched Security Alert
```

Testing successfully generated VirusTotal alerts indicating no known malicious detections for the monitored files.

## Linux Endpoint Monitoring

A Kali Linux endpoint was deployed and enrolled into Wazuh.

Completed tasks:

- Linux Wazuh agent installation
- Agent registration
- Connectivity validation
- File Integrity Monitoring configuration
- VirusTotal monitoring directory setup

This expanded the environment into a multi-endpoint monitoring architecture.

## SSH Brute-Force Simulation

An OpenSSH Server was installed and configured on the Windows endpoint. The simulation was conducted within the isolated home lab environment.

### Environment

| Role | System |
| --- | --- |
| Attacker | Kali Linux |
| Target | Windows 11 OpenSSH Server |
| Detection Platform | Wazuh |

## Successful Authentication Detection

A successful SSH login from Kali Linux generated **Windows Event ID 4624**, which was successfully observed and investigated within Wazuh.

## Brute-Force Attack Simulation

Hydra was used to generate multiple failed password attempts against the Windows OpenSSH service in the controlled lab.

Example command:

```bash
hydra -l sshlab -P passwords.txt ssh://192.168.1.214
```

This generated repeated authentication failures against the SSH service.

## Brute-Force Detection

Wazuh successfully detected the simulated attack.

Observed indicators included:

- Windows Event ID 4625
- Failed authentication attempts
- Repeated alert generation
- SSH service activity (`sshd.exe`)
- Multiple failed passwords for the same account

### Detection Workflow

```text
Kali Linux
    |
    v
Hydra
    |
    v
Windows OpenSSH
    |
    v
Failed Authentication Attempts
    |
    v
Windows Event ID 4625
    |
    v
Wazuh Detection
```

This validated the SIEM's ability to detect and surface authentication attacks in near real time.

## Skills Demonstrated

- SIEM Administration
- Detection Engineering
- Security Monitoring
- Threat Hunting
- Log Analysis
- Incident Investigation
- Endpoint Security
- File Integrity Monitoring
- Windows Security Events
- Linux Administration
- Threat Intelligence Integration
- SSH Security
- Brute-Force Detection
- Attack Simulation

## Key Outcomes

Successfully developed a security monitoring environment capable of:

- Monitoring Windows and Linux endpoints
- Detecting PowerShell execution
- Monitoring file integrity changes
- Collecting antivirus telemetry
- Enriching alerts using VirusTotal
- Detecting SSH brute-force activity
- Investigating authentication failures
- Centralizing security telemetry in a SIEM platform

This project demonstrates practical experience with SOC operations, threat detection, investigation workflows, and security monitoring.

## Supporting Documentation

- [SSH Brute-Force Lab Documentation](SSH_Brute_Force.pdf)
- [pfSense Integration Documentation](Pfsense_integration.pdf)
