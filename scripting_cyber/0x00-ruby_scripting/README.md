# Ruby Scripting (Cyber)

### Introduction

**"In cybersecurity, knowledge is power: knowing how systems can be broken is the first step to defending them."**

Ruby is the programming language at the core of Metasploit the most widely used penetration testing framework in the industry. Custom exploits, payloads, and post-exploitation modules are written in Ruby daily by security professionals around the world. This module does not just teach you syntax; it teaches you how security tools are built, how they interact with systems at a low level, and how defenders can recognize and neutralize them.


### Context

Each script in this module translates code into real-world security insight. By building tools like port scanners and password testers, you will understand both attacker techniques and necessary defenses. This practical approach fosters a proactive security mindset and builds the technical foundation required for professional certifications like `OSCP` and `PenTest+`.


### Resources

#### Read or watch:

##### General Ruby Resources

- [Ruby Official Documentation](https://academy.dlh.lu/rltoken/-I65QvNiIW8UQ0yJ4-BLEw)
- [Ruby Course](https://academy.dlh.lu/rltoken/7wFoutR0A1h9ZpJg2oiO1Q)
- [Learn Ruby the Hard Way](https://academy.dlh.lu/rltoken/sq4YSOUQR1Wx79pnzCm3pw)

##### Task-Specific Resources
- Hello World with Function and Class:
 - [Ruby Functions](https://academy.dlh.lu/rltoken/Zi5jCBdD6cViGpmLTt7FNA)
 - [Ruby Classes](https://academy.dlh.lu/rltoken/z52AVuIHEea8u3JDJex1vg)

- Factorial Function (Recursive and Iterative):
 - [Ruby Functions](https://academy.dlh.lu/rltoken/178CDVsmc9Sbbad_r4E07g)
 - [Ruby Classes](https://academy.dlh.lu/rltoken/XYYXrBT_r9GguEJuof2A3g)

- Prime Number Checker:
 - [Prime Class in Ruby](https://academy.dlh.lu/rltoken/R3actuj_txTo14yw8S81cg)

- Reading from a File, Writing to a File, File Copy
 - [File I/O in Ruby](https://academy.dlh.lu/rltoken/Zs77_EZUp6sJF89yTs-0HA)

- Class Inheritance:
	-  [Ruby Inheritance](https://academy.dlh.lu/rltoken/VgOor-USnP4ko_61JFghcQ)

- Simple HTTP Request, HTTP POST Request, Using a Gem (HTTParty):
 - [Net::HTTP Documentation](https://academy.dlh.lu/rltoken/sWNXc_pik87SfDE5hKytYQ)
 - [HTTParty Gem](https://academy.dlh.lu/rltoken/Fd7E6846BFht-piWZq8yEg)

- Downloading a File:
 - [File Downloading in Ruby](https://academy.dlh.lu/rltoken/kXUdT16JZrAF3_YsLEnhKw)

- Network Ping:
 - [Net::Ping Documentation](https://academy.dlh.lu/rltoken/Ma6dYBUneVF_GhzweEpILg)
 
- Port Scanner, Banner Grabbing, Basic Vulnerability Scanner:
 - [Socket Programming in Ruby](https://academy.dlh.lu/rltoken/vATb6q8FTZhR6YbeNdYWvw)
 - [Basic Vulnerability Scanning](https://academy.dlh.lu/rltoken/WEYtGYNqQjqR2nrKZ4Y55A)

- Password Cracker:
 - [Digest Library](https://academy.dlh.lu/rltoken/DOUShRKigBLKFeCrXPZlpg)

- SSH Brute Force Attack:
 - [Net::SSH Documentation](https://academy.dlh.lu/rltoken/tPIwHcYeLT4rbfmKm3npfg)

- SQL Injection Detection, XSS Detection, Directory Traversal Detection:
 - [OWASP Foundation](https://academy.dlh.lu/rltoken/pRKcTUDEuYxdOS2iRB1zNw)

- Man-in-the-Middle Attack Simulation, Packet Sniffing:
 - [Ruby Packet Capture](https://academy.dlh.lu/rltoken/VuDWHkcL6TMKUxgiQS02Jg)

- Malware Analysis, Creating a Reverse Shell, Exploiting a Buffer Overflow, Building a Keylogger:
 - [Metasploit Unleashed](https://academy.dlh.lu/rltoken/3xA72vvmLU3jOMVKHSn43A)

- Automating Phishing Attacks:
- [Net::SMTP Documentation: ](https://academy.dlh.lu/rltoken/H7ZrU5TZrd-V5JLJgaVI-w)

- Interacting with a Database (SQLite):
 - [SQLite3 Gem](https://academy.dlh.lu/rltoken/--LLgUUxByNqIWJ65R3d0w)

- JSON Parsing:
 - [JSON Module Documentation](https://academy.dlh.lu/rltoken/rv9mADzX5do53R_vew0VIQ)

- Consuming a REST API:
 - [REST APIs in Ruby](https://academy.dlh.lu/rltoken/ZCp-AVN1eCn_nI4EvlzjrQ)

- Multithreading:
 - [Thread Class](https://academy.dlh.lu/rltoken/HIiCIxT3fBM3Xk003r5GVg)

- Creating a Simple Sinatra Web App:
 - [Sinatra](https://academy.dlh.lu/rltoken/aLnazTyJHwz0APV_LA1WSQ)

- RSpec Testing:
 - [RSpec](https://academy.dlh.lu/rltoken/dvS1aZX_n6nf6QXze1AaLA)

- Creating Command-Line Applications in Ruby: 
 - [RSpec](https://academy.dlh.lu/rltoken/N4ykpxtxvGxTtXFDuLtIBA)

- Advanced Web Scraping with Mechanize
 - [Mechanize Gem](https://academy.dlh.lu/rltoken/1A6IjHhRXDwQlItgdm0otg)
- Handling Exceptions
 - [Exception Handling](https://academy.dlh.lu/rltoken/brano713GZcufNDYoZZWtw)

### Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/RkjLciVXaHHV8LN_WVR8sQ),  **without the help of Google**:

### General

#### Why Learn Ruby in Cybersecurity

- **Metasploit Framework:**
  - Core language of Metasploit, a key penetration testing tool.
  - Essential for writing custom Metasploit modules and payloads.

- **Automation and Scripting:**
  - Automate repetitive security tasks.
  - Integrate various security tools and systems.

- **Custom Exploits and Payloads:**
  - Develop custom exploits for new vulnerabilities.
  - Customize payloads to evade detection.

- **Security Research:**
  - Write proof-of-concept code for vulnerabilities.
  - Contribute to and improve open-source security tools.

- **Community and Resources:**
  - Access to a vibrant community of developers and security professionals.
  - Extensive learning resources available.

- **Flexibility and Readability:**
  - Easy to learn with clean and readable syntax.
  - Rapid development and prototyping.

- **Versatility in Cybersecurity:**
  - Applicable in web application security, network security, and forensic analysis.
  - Adaptable for a wide range of cybersecurity challenges.

### Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/uctgHM6Ep9HMWH4D6HKMwQ))
-   The first line of all your files should be exactly  `#!/usr/bin/env ruby`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   You are not allowed to use backticks,  `&&`,  `||`  or  `;`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable
-   Ensure that `$1` is used without quotes in your script to prevent unintended argument type alterations.
