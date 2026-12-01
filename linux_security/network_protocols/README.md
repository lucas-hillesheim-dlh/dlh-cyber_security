# Network Protocols: Auditing and Securing

## Background Context

In the world of cybersecurity, understanding how network protocols work  and how they can be exploited is an essential skill. Every time data travels across a network, it relies on protocols to define how that data is sent, received, and protected.
In this project, you will explore the landscape of secure and insecure network protocols. You will learn how SSL/TLS secures web traffic, how SSH replaced vulnerable protocols like Telnet, and how VPN technologies like IPSec and WireGuard protect sensitive communications. You will also investigate common misconfigurations in services like NFS, SNMP, and SMTP that attackers frequently exploit.
Beyond understanding protocols, you will develop hands-on skills in auditing and hardening Linux systems  configuring firewalls with iptables, identifying SSH weaknesses, and using tools like lynis, hping3, and nmap to assess system security.

> "Security is only as strong as the weakest protocol running on your system."


<img src="https://leader-network.com/wp-content/uploads/2022/11/Cifrado02.jpg" />

## Read or watch:

**Before we start, make sure to read the concept pages carefully.**

- [Web & Application Layer Protocols](https://academy.dlh.lu/rltoken/syRtdWdRsMy2cwW5PsomUg)
- [Network Layer & VPN Protocols](https://academy.dlh.lu/rltoken/Aq1hMWU3qlADOnjRMUSN2g)
- [SSL/TLS](https://academy.dlh.lu/rltoken/nPflbg0gAJXKj_6V1sSNMA)

### man or help

**Commands**

* ` man grep` / `grep --help`
* `man find` / `find --help`
* `man showmount` / `showmount --help`
* `man hping3` / `hping3 --help`
* `man lynis` / `lynis --help`
* `man iptables` / `iptables --help`

**Configuration Files**

* `man sshd_config` - SSH server configuration (`/etc/ssh/sshd_config`)
* `man snmpd.conf `- SNMP daemon configuration (`/etc/snmp/snmpd.conf`)
* `man postconf` - Postfix mail server configuration (`/etc/postfix`)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/QrsbGw7TZ_WOCVYPXpXYQg),  **without the help of Google**:

**Core Security Principles & Protocol Differentiation**

- What are the three core security goals that secure protocols aim to achieve.
- What is the main difference between application-layer protocols and network-layer protocols.
- Explain the concept of port numbers and their significance in network communication.

**Secure Web & Remote Access Protocols**

- What is the difference between SSL and TLS, and which one is actually used today.
- How the TLS handshake works when visiting a secure website.
- What problem did SSH solve that older protocols like Telnet couldn't handle.
- How does SSH authentication with public keys work.
- Differentiate between secure protocols like HTTPS, SFTP and their insecure counterparts HTTP, FTP.
- Explain why HTTPS is mandatory for user trust, data protection, and modern web features.

**Network Layer & VPN Protocols**

- What is the difference between Transport Mode and Tunnel Mode in IPSec, and which is used for VPNs.
- What is the difference between the AH (Authentication Header) and ESP (Encapsulating Security Payload) protocols in IPSec.
- Why should PPTP never be used for security-sensitive tasks.
- What makes the modern WireGuard protocol faster and more efficient than traditional VPN protocols like OpenVPN.

**Common Protocol Auditing & Risk Assessment**

- Explain the purpose of the Network File System (NFS) protocol and how misconfigurations can lead to exposed shares.
- Describe how the SMTP commands VRFY and EXPN can be exploited for user enumeration on a mail server.
- Explain the purpose of SNMP and the security risks associated with unencrypted data and default community strings.

**System Hardening & Vulnerability Management**

- Explain the importance of keeping network protocols and server configurations up-to-date and patched.
- Explain the need for setting up basic firewall rules (like using iptables) to control network access.
- Identify common SSH configuration weaknesses that require hardening (permitting root login, password authentication).


## Requirements

### General

-   All your files will be run on `Kali Linux 2023.2`
-   Allowed editors:  `vi`,  `vim`,  `emacs`
-   You must substitute the IP range for  `$1`.
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   All your files should end with a new line.
-   All your scripts should be 2 lines long `$ wc -l file` should print  2.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/master/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/master/betty-doc.pl)
