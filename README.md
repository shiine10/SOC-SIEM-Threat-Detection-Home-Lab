# SOC Detection & Incident Response Lab

**Abdullahi Nadir Mohamed**  
Master of Cybersecurity (2022–2024), Üsküdar University, Istanbul  
[LinkedIn](https://www.linkedin.com/in/abdullahi-nadir) | [GitHub](https://github.com/shiine10)

## Project overview

Current scope: security monitoring and alert investigation are documented below. Additional incident-response scenarios are planned and will be added after testing.

I built a small security monitoring lab in VMware Workstation using Wazuh, Windows 10 and Kali Linux. My goal was to understand how endpoint logs are collected, sent to a SIEM, analyzed and displayed as security alerts. I also practised reviewing remote logon activity in the Wazuh dashboard.

## 1. Lab architecture

![Wazuh home lab architecture and event flow](diagrams/wazuh-lab-architecture.svg)

The diagram shows the main lab network and the logical flow of events. Windows 10 runs both Sysmon and the Wazuh agent. Sysmon records system activity in Windows Event Log; the agent collects the configured logs and sends them to the Wazuh manager. The manager analyzes events, and alerts are indexed and displayed in the dashboard. Kali Linux is the separate security testing machine.

| Machine | Primary lab IP | Role |
|---|---|---|
| Wazuh server | 192.168.10.128 | Manager, indexer and dashboard |
| Windows 10 Pro | 192.168.10.131 | Monitored endpoint with Sysmon and Wazuh agent |
| Kali Linux | 192.168.10.129 | Security testing VM |

All three primary addresses are in the 192.168.10.0/24 network. The screenshots also show additional network interfaces; the diagram focuses on the primary addresses used for this lab.

## 2. Set up the Wazuh server

I used `ip a` to check the server address and started and restarted the Wazuh manager service. The dashboard was accessed at the server's IP address.

![Wazuh server IP address and manager service commands](screenshots/01-wazuh-server.jpg)

*Figure 01 — Wazuh server IP address and manager service commands.*

## 3. Prepare the Windows endpoint

I installed the Wazuh agent on Windows 10 and configured it to communicate with the Wazuh server at 192.168.10.128. I also installed Microsoft Sysmon to record more detailed endpoint activity.

Sysmon writes events to the Windows Event Log channel `Microsoft-Windows-Sysmon/Operational`. The Wazuh agent is responsible for collecting configured event channels and forwarding their logs to the manager. Sysmon does not send logs directly to the dashboard.

I checked the Windows IP configuration using `ipconfig`. The screenshot below shows the endpoint address; it does not show the Sysmon installation or the agent's event-channel configuration.

![Windows 10 endpoint network configuration](screenshots/02-windows-endpoint.jpg)

*Figure 02 — Windows 10 endpoint network configuration.*

## 4. Prepare Kali Linux

I used a separate Kali Linux VM for authorized security testing in my home lab. I checked its network interfaces with `ip a` and identified 192.168.10.129 as its address on the main lab network.

![Kali Linux network configuration](screenshots/03-kali-linux.jpg)

*Figure 03 — Kali Linux network configuration.*

## 5. Verify the Wazuh agent connection

I opened the Endpoints page in the Wazuh dashboard to confirm that the Windows agent was connected.

| Field | Observed value |
|---|---|
| Agent ID | 002 |
| Agent name | Admin |
| IP address | 192.168.10.131 |
| Operating system | Windows 10 Pro |
| Agent version | 4.14.5 |
| Status | Active |

![Wazuh dashboard showing one active Windows agent](screenshots/04-active-wazuh-agent.jpg)

*Figure 04 — Wazuh dashboard showing one active Windows agent.*

## 6. Review a remote logon alert

I reviewed an alert for a successful remote logon involving NTLM authentication. Wazuh flagged possible pass-the-hash or RDP activity.

| Alert field | Observed value |
|---|---|
| Rule ID | 92657 |
| Rule level | 6 |
| Account | Admin |
| Event date | 19 July 2026 |
| Detection | Successful remote logon, possible NTLM/RDP or pass-the-hash activity |

The alert is a detection signal, not proof that a pass-the-hash attack occurred. Further investigation would be needed to confirm the source, authentication details and whether the activity was authorized.

![Remote logon alert details and MITRE ATT&CK mapping](screenshots/05-remote-logon-alert.jpg)

*Figure 05 — Remote logon alert details and MITRE ATT&CK mapping.*

## 7. Threat hunting in the dashboard

I used the Threat Hunting Events view to filter the Windows agent's security events. The screenshot shows a filter for rule levels greater than 5 and one matching event in the selected time window. I reviewed the event timestamp, agent name and rule description.

![Threat Hunting view filtered to higher-level alerts](screenshots/06-threat-hunting.jpg)

*Figure 06 — Threat Hunting view filtered to higher-level alerts.*

## 8. Results and lessons learned

- Verified the network configuration of three virtual machines.
- Confirmed that the Windows Wazuh agent was active.
- Practised reviewing security alerts and MITRE ATT&CK mappings.
- Learned the difference between Sysmon event generation, agent forwarding, manager analysis and dashboard visualization.
- Learned that a security alert needs investigation before it can be treated as a confirmed incident.

## Next steps

I plan to capture direct evidence of Sysmon installation and its event-channel collection, verify a Sysmon event in the dashboard, and document additional controlled detection tests with their actual results. Failed-logon and suspicious PowerShell detection are useful future test cases; the supplied screenshots do not establish their results.

This project is a personal home lab for learning and portfolio purposes. All security testing is limited to authorized lab systems.
