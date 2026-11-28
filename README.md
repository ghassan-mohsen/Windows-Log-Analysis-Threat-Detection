\# Windows Log Analysis \& Threat Detection Using Wazuh



\## 1. Project Overview



This project demonstrates practical Windows Security Log collection, analysis, and threat detection using PowerShell and Wazuh SIEM.



The objective was to investigate Windows authentication and account-management activities, understand important Windows Security Event IDs, and examine how Wazuh detects security-relevant events.



\## 2. Lab Environment



| Component | Configuration |

|---|---|

| Windows 10 Endpoint | 192.168.174.137 |

| Ubuntu SOC Server | 192.168.174.135 |

| SIEM | Wazuh |

| Windows Agent | Wazuh Agent |

| Log Source | Windows Security Event Log |



\### Architecture



Windows 10 Security Events → Wazuh Agent → Wazuh Manager → Wazuh Indexer → Wazuh Dashboard



The Windows 10 endpoint generates security events. The Wazuh Agent collects the events and forwards them to the central Wazuh server for monitoring and investigation.



\## 3. Tools and Technologies



\- Windows 10

\- PowerShell

\- Windows Security Event Logs

\- Wazuh Agent

\- Wazuh Manager

\- Wazuh Indexer

\- Wazuh Dashboard

\- VMware Workstation

\- GitHub



\## 4. Project Activities



\### Phase 1 — Environment Preparation



\- Verified Wazuh Manager and Dashboard.

\- Verified Windows 10 Wazuh Agent installation and service status.

\- Confirmed communication between the Windows endpoint and Wazuh Manager.

\- Reviewed Windows audit policies.

\- Verified Windows Security Event Log collection.



\### Phase 2 — Windows Log Collection



Generated and investigated security events involving authentication and account management.



| Event ID | Description |

|---|---|

| 4624 | Successful logon |

| 4625 | Failed logon |

| 4720 | User account created |

| 4722 | User account enabled |

| 4724 | Password-reset attempt |

| 4738 | User account changed |



A temporary local account named `P4\_TestUser` was created, enabled, and used for controlled account-management testing. It was deleted after the exercises.



\### Phase 3 — Log Analysis



Investigated Windows Security events using PowerShell and examined:



\- Account names and logon types.

\- Authentication failure reasons.

\- Source network addresses.

\- Account creation and modification activities.

\- Event timestamps and relationships.

\- The difference between normal system activity and potentially suspicious behavior.



A timeline was built using the collected event timestamps.



\### Phase 4 — Threat Detection \& Wazuh Investigation



Investigated Windows Security events through Wazuh Threat Hunting.



\#### Failed Logon Detection



\- Windows Event ID: 4625

\- Wazuh Rule ID: 60122

\- Alert Level: 5

\- Description: Logon Failure - Unknown user or bad password

\- Account: `soc`

\- Logon Type: 2

\- Source Address: `::1`



The event matched the controlled failed-login exercise. The loopback address indicated a local request.



\#### Account Creation Detection



\- Windows Event ID: 4720

\- Wazuh Rule ID: 60109

\- Alert Level: 8

\- Subject Account: `soc`

\- Target Account: `P4\_TestUser`



Wazuh detected the account creation and its initial configuration.



\#### Account Enabled Detection



\- Windows Event ID: 4722

\- Wazuh Rule ID: 60109

\- Alert Level: 8



The temporary account was successfully enabled.



\#### Account Modification Detection



\- Windows Event ID: 4738

\- Wazuh Rule ID: 60110

\- Alert Level: 8

\- Subject Account: `soc`

\- Target Account: `P4\_TestUser`



This event occurred immediately after the password-reset activity recorded by Windows.



\#### Password Reset Investigation



\- Windows Event ID: 4724

\- Subject Account: `soc`

\- Target Account: `P4\_TestUser`



The password-reset attempt was confirmed in the Windows Security log. A corresponding Wazuh alert was not found during the investigation.



\## 5. Key Findings



1\. Windows Security auditing provided useful visibility into authentication and account-management activities.

2\. Event ID 4625 helped identify failed authentication attempts.

3\. Event IDs 4720 and 4722 helped track account creation and enabling.

4\. Event ID 4738 provided additional visibility into account changes.

5\. Wazuh generated alerts for the investigated failed-logon and account-management activities.

6\. Not every security event necessarily appears as a Wazuh alert.

7\. Alert severity and MITRE ATT\&CK mappings require investigation and do not independently prove malicious activity.



\## 6. SOC Analyst Lessons



\- Identify who performed an action and which account was affected.

\- Correlate related events using timestamps and account information.

\- Investigate the source address and logon type.

\- Distinguish authorized administrative activity from suspicious behavior.

\- Validate alerts using original event information.

\- Avoid treating every alert as a confirmed attack.



\## 7. Evidence



Screenshots documenting the lab activities and Wazuh investigations are available in the `screenshots/` directory.



\## 8. Conclusion



This project provided practical experience in Windows Security Log collection, PowerShell-based investigation, authentication monitoring, account-management analysis, and centralized threat detection using Wazuh.



It demonstrates a basic SOC investigation workflow, from collecting endpoint security events to analyzing alerts and documenting findings.



\## 9. Lab Safety



All activities were performed in a controlled virtual lab environment for educational purposes.

