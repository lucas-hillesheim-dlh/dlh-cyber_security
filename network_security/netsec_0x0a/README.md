# Pentest Networking

## Introduction

**"A patch was available for two months. WannaCry still infected 230,000 machines in 72 hours."**

Welcome to the internal ACME Corp infrastructure penetration test. As an external Red Team contractor, you will be placed on a virtual management subnet and must map, compromise, and pivot through a realistically flawed enterprise network. This is not theory, you will experience the full lifecycle of an infrastructure assessment: silent network reconnaissance, exploiting legacy protocols, compromising cloud databases, and taking control of an Active Directory domain through cryptographic flaws.


## Context

`ACME Corp` is a five-floor enterprise with 15 years of "organic" infrastructure growth, a polite way of saying forgotten patches and legacy systems. You start with only a network jack in the lobby and a Kali Linux machine. No one knows you are there. Your job is to prove that "it hasn't happened to us yet" is a matter of luck, not security.

From the lobby, the building is yours to explore.


## Learning Objectives

By the end of this project, you will be expected to functionally deploy and understand:
- **Reconnaissance Methodology**: Differentiating between host discovery, version fingerprinting, and service enumeration using the Nmap scripting engine and SNMP querying.
- **Exploit the Internet of Things (IoT)**: Exploiting unsanitized XML endpoints, extracting configuration files, and recovering hardcoded system credentials.
- **Wireless Cryptanalysis**: Understanding how statistical analysis (PTW attacks) on weak Initialization Vectors mathematically breaks flawed encryption, rather than relying on brute force.
- **Active Directory Exploitation**: Extracting TGS hashes for Kerberoasting, bypassing authentication via Pass-the-Hash, and abusing MS-DRSUAPI for full DCSync domain replication.
- **Metasploit Fundamentals**: Arming, configuring, and deploying remote buffer overflow exploits, followed by Meterpreter post-exploitation methodologies.
- **Cloud Database Misconfigurations**: Accessing untethered datastores, parsing non-relational document trees, and exfiltrating PII.
- **Web Server Escapes**: Bypassing URL-encoding protections to force path traversal and upgrading file-reads to complete Remote Code Execution via CGI interfaces.


---
## Resources

*Read or watch the following material before attempting the tasks. The validators are strict and expect professional command methodologies.*

### Network Mapping & SNMP
- [Nmap Network Exploration and Security Auditing](https://academy.dlh.lu/rltoken/XdNNutrZuSq1l4sYoMUhYw)
- [Pentesting SNMP (HackTricks)](https://academy.dlh.lu/rltoken/o9WpnwE8h0Tz-FNMX5RDgQ)
- **Concept:** *Always perform a lightweight `-sn` discovery sweep before a heavy version map.*

### IoT & Command Injection 
- [CVE-2021-36260: Hikvision Command Injection Detailed Writeup](https://academy.dlh.lu/rltoken/pJaKqgVg6p9CRuhzIQuMpA)
- [OWASP: Command Injection](https://academy.dlh.lu/rltoken/JFXQBGC7FKDAI6VZli5BMA)
- **Concept:** *Understand how blind injection works; even if a web server returns a `500 Server Error`, the underlying OS still processes bash substitutions like `$(...)`.*

### Wireless Security & PTW 
- [Aircrack-ng Complete Tutorial (Official Docs)](https://academy.dlh.lu/rltoken/vxF0w5wZ_Xh2mTjpJ33ITQ)
- [Understanding the PTW Statistical Attack](https://academy.dlh.lu/rltoken/mE-LHFFeh-ABX2S6m0okGA)
- **Concept:** *Modern Wi-Fi cracking uses statistical math to analyze collisions in IVs rather than guessing passwords.*

### Buffer Overflows & Metasploit
- [The EternalBlue Exploit Explained (CheckPoint)](https://academy.dlh.lu/rltoken/CrUNbQpVYPlGWTweE5zeaA)
- [Offensive Security: Metasploit Unleashed](https://academy.dlh.lu/rltoken/NTzdtImivhR6iKRAtGMjVA)
- **Concept:** *Differentiate between an Exploit (the delivery vehicle pushing a buffer overflow) and a Payload (the reverse shell executing on the target).*

### Active Directory: Kerberoasting
- [Harmj0y: Kerberoasting Without Mimikatz](https://academy.dlh.lu/rltoken/5LgFbBcDTcrzlan5y90r-A)
- [Kerberoasting Attacks](https://academy.dlh.lu/rltoken/pZCDJDcweAjR9hetAimQ7g)
- **Concept:** *Service SPNs tied to domain user accounts represent the largest offline-cracking attack surface in modern Windows networks.*

### Active Directory: Zerologon & DCSync 
- [Secura: Zerologon Whitepaper (CVE-2020-1472)](https://academy.dlh.lu/rltoken/FS-k93XWo5X1bMEWv37ilg)
- [Pass-the-Hash Attacks Explained (CrowdStrike)](https://academy.dlh.lu/rltoken/r0yHjLLq_JZPEWFYQwb9Cw)
- **Concept:** *Windows relies on Hashes, not plaintext passwords. If you extract an NT Hash, you can execute code directly without ever cracking it.*

### Cloud Security: MongoDB
- [MongoDB Basic CRUD Operations & Shell](https://academy.dlh.lu/rltoken/fofPficSLe0-FW6TaNHeFQ)
- [Ransomware Attacks on Open MongoDBs](https://academy.dlh.lu/rltoken/56XqaFvzex6LGTX0l4zJ7w)
- **Concept:** *Failing to bind an internal service to `127.0.0.1` and lacking auth drops the database straight onto the public internet.*

### Apache Path Traversal & CGI 

- [CVE-2021-41773 & CVE-2021-42013: Apache HTTP Server Path Traversal](https://academy.dlh.lu/rltoken/KJQhaWGIS8c_YhwKjKXOdw)
- [Understanding URL Encoding Bypasses](https://academy.dlh.lu/rltoken/zDxG0vP09sZPVpQzyKd3bg)


---

**Concept:** *Firewalls blocking `../` can often be bypassed by applying double encoding like `.%2e/`. Mod_cgi endpoints will execute any injected data directly as root processes.*


---

## Requirements

- **Environment**: A Kali Linux environment or an attacker-oriented Debian installation.
- **Networking Tools**: `nmap`, `curl`, `wget`, `snmpwalk`, `onesixtyone`.
- **Wireless Tools**: the complete `aircrack-ng` suite (optional, for theory understanding in simulation).
- **Exploitation Frameworks**: `metasploit-framework` (`msfconsole`), `impacket` (`GetUserSPNs.py`, `secretsdump.py`, `psexec.py`, `wmiexec.py`).
- **Cryptography**: `hashcat` or `john`.

---


Target Machine: ` cyber_netsec_0x0a`

Main Domain: `http://net0x0a.hbtn:5000`

Need Help: `http://net0x0a.hbtn:5000/intranet/M01`
