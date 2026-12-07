
# Home SOC Lab – Wazuh SIEM & Windows Security Monitoring

## 1. Project Overview

This project demonstrates a hands-on Security Operations Centre (SOC) home lab built using VirtualBox, Wazuh SIEM, Windows 11 and Kali Linux.

The objective was to create a small virtual security environment, perform network reconnaissance and authentication testing, generate Windows security events, and investigate the resulting security alerts through the Wazuh dashboard.

## 2. Lab Architecture

The lab consists of three virtual machines:

| Virtual Machine | Role | Host-only IP |
|---|---|---|
| Kali Linux | Security testing and reconnaissance | 192.168.56.103 |
| Windows 11 | Monitored endpoint | 192.168.56.102 |
| Ubuntu Server | Wazuh SIEM server | 192.168.56.101 |

![Home SOC Lab Architecture](Diagrams/Home%20SOC%20Lab%20Architecture.png)

### Network Configuration

The lab uses two VirtualBox network adapters:

- NAT: Provides internet connectivity.
- Host-only: Enables communication between the virtual machines within an isolated lab network.

## 3. Tools and Technologies

- Wazuh SIEM
- Windows 11
- Ubuntu Server
- Kali Linux
- Oracle VirtualBox
- Nmap
- SMB / smbclient
- Windows Security Audit Policy
- Sysmon
- PowerShell

## 4. Practical Implementation

### 4.1 Virtual Lab Setup
Created and configured three virtual machines for security testing and monitoring.

### 4.2 Network Configuration
Configured NAT and Host-only networking and verified connectivity between Kali Linux and the Windows endpoint.

### 4.3 Network Reconnaissance
Used Nmap to identify active services on the Windows endpoint.

The scan identified TCP port 445 as open, associated with SMB.

### 4.4 SMB Security Testing
Performed SMB enumeration and authentication testing using smbclient.

Activities included:
- Testing anonymous SMB access.
- Enumerating available SMB shares using a test account.
- Checking access permissions for administrative and IPC shares.
- Observing authentication failures and successful session establishment.

### 4.5 Windows Security Auditing
Configured and verified Windows Logon auditing for successful and failed authentication events.

### 4.6 Wazuh Alert Monitoring
Used the Wazuh dashboard to investigate Windows endpoint security events, including authentication failures, remote logons and Sysmon-related alerts.

### 4.7 Security Event Investigation
Investigated Windows Security Event ID 4625 (failed logon).

The investigation included:
- Source IP address
- Target username
- Workstation information
- Authentication package
- Logon type
- Authentication failure status

This demonstrated how endpoint authentication events can be investigated through a centralised SIEM platform.

## 5. Evidence and Screenshots

Screenshots documenting the practical work are organised in the `Screenshots` directory.

| Folder | Evidence |
|---|---|
| 01 | Lab architecture |
| 02 | VM network configuration |
| 03 | Network connectivity |
| 04 | Nmap reconnaissance |
| 05 | SMB port discovery |
| 06 | SMB anonymous access testing |
| 07 | SMB share enumeration |
| 08 | SMB permission testing |
| 09 | Windows audit policy |
| 10 | Failed login attempts |
| 11 | Wazuh authentication alerts |
| 12 | Detailed event investigation |

## 6. Key Learning Outcomes

Through this project, I gained practical experience in:

- Building and configuring a virtual SOC environment.
- Understanding isolated virtual network configurations.
- Performing network reconnaissance with Nmap.
- Investigating SMB services and access permissions.
- Configuring Windows authentication auditing.
- Monitoring endpoint security events through Wazuh.
- Investigating Windows Security Event ID 4625.
- Understanding the importance of centralised security monitoring.

## 7. Limitations

- This is a small, isolated home lab rather than a production SOC environment.
- The SMB tests were conducted against a deliberately configured test endpoint.
- Wazuh alerts require further investigation and should not automatically be treated as confirmation of malicious activity.
- The project demonstrates selected authentication and network-monitoring scenarios, not comprehensive threat detection coverage.

## 8. Ethical Considerations

All testing was performed within my own virtual lab environment using systems configured for educational purposes.

No external systems were targeted.

## 9. Future Improvements

Potential improvements include:

- Developing custom Wazuh detection rules.
- Integrating automated alert analysis using Python.
- Creating additional attack simulation scenarios.
- Improving alert prioritisation and investigation workflows.

## 10. Author

MSc Computer Science Student  
Aspiring SOC Analyst | Cybersecurity | Blue Team

GitHub: [ECHUMON](https://github.com/ECHUMON)
