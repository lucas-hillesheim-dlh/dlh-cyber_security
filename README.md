# Cybersecurity Projects — Digital Learning Hub (DLH) Luxembourg

Hands-on projects from the **Cybersecurity program at Digital Learning Hub, Belval (Luxembourg)**, completed between **April and December 2026** by **Lucas Hillesheim**.

The program has two tracks: a **Common Core** (Linux, networking, cryptography, web security basics) and an **Offensive Security Specialisation** (web exploitation, Active Directory, privilege escalation, red teaming, reporting). Every project was graded by automated checks and/or manual peer and staff review.

- **74 projects completed** across the whole program (this repository plus the two below), with an **average score of 99.4%**
- Related repositories: [Reverse Engineering](https://github.com/lucas-hillesheim-dlh/dlh-reverse_engineering) · [Mobile Security](https://github.com/lucas-hillesheim-dlh/dlh-mobile_Security)

> All testing was performed in isolated lab environments provided by the school, with explicit authorization. Company names in the reports (e.g. *Nextera Financial Group*, *CyberCorp Industries*, *NexusShop*) are fictional training scenarios.

---

## Highlights

| Project | What I did |
|---|---|
| [Penetration Test Reporting & Remediation](penetration_test_reporting_and_remediation/) | Client-style report for a fully compromised Linux server (Samba CVE-2007-2447, vsftpd 2.3.4 backdoor, CVSS 9.8): executive summary, vulnerability documentation, timed attack narrative, and remediation with secure code and verification steps. |
| [Pentest Networking](network_security/netsec_0x0a/) | Multi-target network lab, 8/8 flags: IoT command injection (CVE-2021-36260), WEP cracking (PTW attack), Kerberoasting, Pass-the-Hash and DCSync, Metasploit buffer overflow with Meterpreter, exposed cloud database, path traversal to RCE via CGI. |
| [Red Team Infrastructure & Covert Communications](Red_Team_Operations/Infrastructure_and_Covert_Communications/) | Sliver C2 behind a multi-hop redirector chain with traffic disguised as Microsoft Graph API calls; APT29 techniques mapped to MITRE ATT&CK; rules of engagement, OPSEC kill-date plan and post-mortem. |
| [XSS](web_application_security/websec_0x0C/) | Penetration test report on a web shop: 7 XSS vulnerabilities (reflected, stored, DOM-based incl. `postMessage` abuse) with impact and remediation. |
| [Insecure Direct Object Reference](web_application_security/0x06_idor/) | Banking API assessment: user ID discovery, balance disclosure and wire-transfer manipulation through IDOR. |
| [Physical Penetration Testing](Physical_Penetration_Testing/) | Full engagement package: authorization letter, scope, RoE, safety plan, reconnaissance (OSINT, camera map, patrol timeline), RFID cloning and tailgating assessment, and a 7-finding final report. |
| [Web Application Forensics](web_application_security/0x0c_web_application_foresics/) & [Fast Incident Response](web_application_security/0x0b_web_application_fast_incident_response/) | Reconstructed an SSH brute-force compromise from a 102,000-line `auth.log`; analysed an HTTP flood (5,000 requests in 132 s) and wrote the mitigation plan. |
| [Adversary Simulation Planning](Adversary_simulation_planning/) | FIN7 emulation plan with Atomic Red Team tests, rules of engagement, red team OPSEC and a purple team exercise. |
| [Metasploit Scripting](vulnerability_research_exploitation/0x04_metasploit_scripting/) | Five custom Metasploit modules in Ruby: exploit launcher, payload generator, port scanner, information gathering and vulnerability checker. |

---

## All projects

### Web application security
| Project | Folder |
|---|---|
| Web Fundamentals | [0x00_web_fundamentals](web_application_security/0x00_web_fundamentals/) |
| OWASP Top 10 | [0x01_owasp_top_10](web_application_security/0x01_owasp_top_10/) |
| Burp Suite Fundamentals | [0x02_burpsuite_fundamentals](web_application_security/0x02_burpsuite_fundamentals/) |
| SQL & NoSQL Injection | [0x03_sql_nosql_injection](web_application_security/0x03_sql_nosql_injection/) |
| Content Discovery | [0x04_content_discovery](web_application_security/0x04_content_discovery/) |
| Upload Vulnerabilities | [0x05_upload_vulnerabilities](web_application_security/0x05_upload_vulnerabilities/) |
| Insecure Direct Object Reference (IDOR) | [0x06_idor](web_application_security/0x06_idor/) |
| File Inclusion (LFI/RFI) | [0x07_file_inclusion](web_application_security/0x07_file_inclusion/) |
| Server-Side Request Forgery (SSRF) | [0x08_ssrf](web_application_security/0x08_ssrf/) |
| Command Injection (Log4Shell, CVE-2021-44228) | [0x09_command_injection](web_application_security/0x09_command_injection/) |
| Advanced Web Attack Techniques | [0x0a_advanced_web_attack_techniques](web_application_security/0x0a_advanced_web_attack_techniques/) |
| Authentication vs Authorization | [0x0B_WEBSEC](web_application_security/0x0B_WEBSEC/) |
| Cross-Site Scripting (XSS) | [websec_0x0C](web_application_security/websec_0x0C/) |
| Web Application Fast Incident Response | [0x0b_web_application_fast_incident_response](web_application_security/0x0b_web_application_fast_incident_response/) |
| Web Application Forensics | [0x0c_web_application_foresics](web_application_security/0x0c_web_application_foresics/) |

### Network security & reconnaissance
| Project | Folder |
|---|---|
| Passive Reconnaissance | [0x01_passive_reconnaissance](network_security/0x01_passive_reconnaissance/) |
| Active Reconnaissance | [0x02_active_reconnaissance](network_security/0x02_active_reconnaissance/) |
| Nmap Live Host Discovery | [0x04_nmap_live_hosts_discovery](network_security/0x04_nmap_live_hosts_discovery/) |
| Network Traffic Monitoring & Analysis (Wireshark, tcpdump) | [0x05_network_traffic_monitoring_analysis](network_security/0x05_network_traffic_monitoring_analysis/) |
| Advanced Network Enumeration with Nmap | [advanced_network_enumeration_nmap](network_security/advanced_network_enumeration_nmap/) |
| Pentest Networking | [netsec_0x0a](network_security/netsec_0x0a/) |

### Active Directory
| Project | Folder |
|---|---|
| AD Fundamentals | [0x01-AD_Basics_And_Concepts](Active_directory/0x01-AD_Basics_And_Concepts/) |
| AD Enumeration & Credential Abuse | [0x02-AD_Enumeration_attack](Active_directory/0x02-AD_Enumeration_attack/) |
| AD LDAP | [0x03-AD_LDAP](Active_directory/0x03-AD_LDAP/) |
| BloodHound Attack Path Analysis | [0x04-AD_BloudHound](Active_directory/0x04-AD_BloudHound/) |
| PowerView | [0x05-AD_PowerView](Active_directory/0x05-AD_PowerView/) |

### Exploitation, privilege escalation & persistence
| Project | Folder |
|---|---|
| Understanding Vulnerabilities (Nmap, Nessus, MS17-010 exploitation, hash cracking) | [0x00_vulnerability](vulnerability_research_exploitation/0x00_vulnerability/) |
| Metasploit — Basic | [0x03_metasploit_basics](vulnerability_research_exploitation/0x03_metasploit_basics/) |
| Metasploit — Scripting | [0x04_metasploit_scripting](vulnerability_research_exploitation/0x04_metasploit_scripting/) |
| Buffer Overflow | [0x04_buffer_overflow](linux_security/0x04_buffer_overflow/) |
| What is the Shell? | [0x00_what_the_shell](privilege_escalation_security_shells/0x00_what_the_shell/) |
| Linux Privilege Escalation | [0x01_linux_privesc](privilege_escalation_security_shells/0x01_linux_privesc/) |
| Windows Privilege Escalation | [windows_privsec](privilege_escalation_security_win/windows_privsec/) |
| Access Persistence Techniques (Windows) | [0x00_acces_persistence_techniques](persistence_in_windows/0x00_acces_persistence_techniques/) |

### Red team, social engineering & engagement management
| Project | Folder |
|---|---|
| Pentesting Contracts | [Pentesting_Contracts](Pentesting_Contracts/) |
| Threat Modeling Fundamentals (STRIDE / DREAD) | [threat-modeling-fundamentals](threat-modeling-fundamentals/) |
| Red Team Infrastructure & Covert Communications | [Infrastructure_and_Covert_Communications](Red_Team_Operations/Infrastructure_and_Covert_Communications/) |
| Adversary Simulation Planning | [Adversary_simulation_planning](Adversary_simulation_planning/) |
| Physical Penetration Testing | [Physical_Penetration_Testing](Physical_Penetration_Testing/) |
| Social Engineering Operations | [social_engineering](social_engineering/) |
| Penetration Test Reporting & Remediation | [penetration_test_reporting_and_remediation](penetration_test_reporting_and_remediation/) |

### Linux security & scripting
| Project | Folder |
|---|---|
| Linux, Shell Basics | [shell_basics](cybersecurity_basics/shell_basics/) |
| Linux Processes and Signals | [processes_and_signals](cybersecurity_basics/processes_and_signals/) |
| Introduction to Cyber Security | [0x00_introduction_cybersecurity](cybersecurity_basics/0x00_introduction_cybersecurity/) |
| Forensic Ethics & Methodologies | [0x02_forensic_methodologies](cybersecurity_basics/0x02_forensic_methodologies/) |
| Cryptography Basics (OpenSSL, John the Ripper, Hashcat) | [0x03_cryptography_basics](cybersecurity_basics/0x03_cryptography_basics/) |
| Linux Security Basics | [0x00_linux_security_basics](linux_security/0x00_linux_security_basics/) |
| Permissions, SUID & SGID | [0x01_permissions_sguid_sgid](linux_security/0x01_permissions_sguid_sgid/) |
| Mandatory Access Control (SELinux) | [0x02_mandatory_access_control](linux_security/0x02_mandatory_access_control/) |
| Network Protocols: Auditing and Securing | [network_protocols](linux_security/network_protocols/) |
| Ruby Scripting | [0x00-ruby_scripting](scripting_cyber/0x00-ruby_scripting/) |
| Python for Cybersecurity | [0x01-python_scripting](scripting_cyber/0x01-python_scripting/) |

---

## Tools & techniques used

**Offensive:** Nmap, Burp Suite, Metasploit / msfvenom, sqlmap, Gobuster, Nessus, OpenVAS, BloodHound, PowerView, Sliver C2, Hashcat, John the Ripper, aircrack-ng, GoPhish, SET
**Defensive & analysis:** Wireshark, tcpdump, log analysis (auth.log, web server logs), iptables, SELinux, SSH/TLS hardening
**Frameworks:** MITRE ATT&CK, OWASP Top 10, PTES, CVSS v3.1 / v4.0, STRIDE, DREAD, Atomic Red Team
**Languages:** Bash, Python, Ruby, PowerShell

## Contact

**Lucas Hillesheim** · lucashillesheim@proton.me
