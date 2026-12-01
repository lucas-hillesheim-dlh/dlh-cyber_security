# OWASP Top 10

# Introduction

Welcome to this module on the OWASP Top 10. You will learn about the most critical web application security risks as defined by the Open Web Application Security Project, including injection, broken authentication, sensitive data exposure, and more.

## Why This Lesson Matters: 

The OWASP Top 10 represents the most important web application security risks and is a global standard for developers and security professionals. Understanding these vulnerabilities helps you identify weaknesses, secure your own code, and assess applications during security testing. Most cyberattacks target web applications, making this knowledge essential for any cybersecurity career.

This module also includes hands-on labs, allowing you to understand critical security flaws quickly and accurately. By applying these skills in practical exercises, you can transform complex web security challenges into manageable, real-world workflows. You will learn how attacks occur and how to defend against them effectively, gaining practical experience in recognizing vulnerabilities and implementing protective measures on real systems.


![](https://hbtn-gallery.s3.eu-central-1.amazonaws.com/D83JMW6UVK83JGL2.png)

## Resources

#### Read or watch:

-   [OWASP Top 10:2021](https://academy.dlh.lu/rltoken/YBs1n6-O5vlboawG0M9kDA)
-   [Explaining the OWASP Top 10](https://academy.dlh.lu/rltoken/diRIyp4IaMy2f__EqUmoUQ)
-   [Understanding the OWASP Top 10 with Examples](https://academy.dlh.lu/rltoken/gxBvuFbfIWil9UUsJe3zGw)
-   [OWASP Top 10: The Big Picture](https://academy.dlh.lu/rltoken/8486PgR5EcJ_rFwhI3He4Q)
-   [OWASP Top 10 Risks – Mitigation Strategies](https://academy.dlh.lu/rltoken/P7VlUTsQRxmZpcN1yTQzxA)
-   [How to Choose a Password](https://academy.dlh.lu/rltoken/CcZHn-GBOIhhbekQ4jcfdg)

#### References:

-   [OWASP Official Website](https://academy.dlh.lu/rltoken/x6EGF70zEXMrwvPTy59APw)
-   [OWASP Top 10 Proactive Controls](https://academy.dlh.lu/rltoken/faYCimMO6ZYMW78tmt8dfw)
-   [OWASP Cheat Sheet Series](https://academy.dlh.lu/rltoken/YrcNNIzfSg-PWG1JBYsMEg)
-   [OWASP ZAP - Web Application Penetration Testing Tool](https://academy.dlh.lu/rltoken/wUUVyExHSduL_zeM6ahQkw)
-   [OWASP Amass - Subdomain Enumeration Tool](https://academy.dlh.lu/rltoken/4CfDC-LEd3CqbyEnlKEnbg)
-   [OWASP Juice Shop - Vulnerable Web Application](https://academy.dlh.lu/rltoken/JmNeKjsOm0lW6nnPB5hjew)
-   [OWASP Dependency-Check - Software Composition Analysis Tool](https://academy.dlh.lu/rltoken/UVWEvRsWhz6Enhjp2K9lEA)
-   [OWASP Top 10:2025 Release.](https://academy.dlh.lu/rltoken/hinSUi9yUFrcrYedsVy6kw)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/x4fMAgkeIheXX9qRkLo-_w), **without the help of Google**:

-   What is the `OWASP Top 10`?
-   Why is injection dangerous?
-   How does `XSS` affect web applications?
-   What is the risk of `broken authentication`?
-   Can you explain sensitive data exposure?
-   Describe a security misconfiguration.
-   What is XML External Entity (`XXE`)?
-   How do `broken access controls` impact security?
-   What are common web application security flaws?
-   How to prevent `Insecure Deserialization`?
-   What is the use of security logging and monitoring?
-   Explain the risks of using components with known vulnerabilities.
-   How can using `APIs` increase security risks?
-   Understand SSRF and modern API-related risks.
-  Explain the importance of Security Logging and Monitoring.
-  Identify risks from Vulnerable and Outdated Components.
-  Analyze common web application security flaws.
- Understand how modern APIs expand the attack surface.

## Requirements

### General

-   All your files will be run on `Kali Linux 2025.4`
-   Allowed editors:  `vi`,  `vim`,  `emacs`
-   You must substitute the IP range for  `$1`.
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   All your files should end with a new line.
-   You are not allowed to use backticks,  `&&`,  `||`  or  `;`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://academy.dlh.lu/rltoken/RKA4gGIWn_GGGxBnALWFpw)  and  [betty-doc.pl](https://academy.dlh.lu/rltoken/MWT6bHAkKB1bgxX5_WR4GA)


### Info

-  Target machine: **`Cyber - WebSec 0x01`**
-  <pre>$ sudo bash -c "echo <target_ip> web0x01.hbtn >> /etc/hosts"</pre>
