# Linux Security Basics

<img src="https://pbs.twimg.com/media/ESceIFMX0AIocbv.jpg" style="width: min(400px, 65%);" />


## Background Context

Linux is the backbone of modern cybersecurity. From web servers to embedded systems, Linux powers the majority of the world's infrastructure and understanding how to secure it is a fundamental skill for any cybersecurity professional.
In this project, you will dive into the core concepts of Linux security. You will explore the Linux file system hierarchy, learn how to protect files and directories, monitor system activity, manage network traffic, and configure firewalls. You will also get hands-on experience with industry-standard tools such as nmap, tcpdump, iptables, ufw, and lynis  the same tools used by real-world security professionals and penetration testers.
All tasks in this project will be performed on Kali Linux, the industry-leading distribution built specifically for security professionals. By working directly in this environment, you will build the practical skills and confidence needed to tackle real-world security challenges.

> "Knowing your system is the first step to securing it."

## Resources

#### Read or watch:

-	[What is the Shell](https://academy.dlh.lu/rltoken/B-ebXdT32Vp4WIaxc8Z8xA)
- [What is kali linux](https://academy.dlh.lu/rltoken/OIpvnCrPiyPYECy3xG75KA)
- [File System Hierarchy](https://academy.dlh.lu/rltoken/KADSNAsH0t1-JKvF6c9vHQ)
-	[Linux file system](https://academy.dlh.lu/rltoken/kJQK0pl_2rspnksOT6TOXQ)
-	[Linux Security Command](https://academy.dlh.lu/rltoken/ox5oIeDP1WGe0D5PIhpNYQ)
-   [What are the Advantages of Using Linux ) Cybersecurity](https://academy.dlh.lu/rltoken/S3YRE3a1ZeIHLtQoAO_2ZA)
* [Linux Networking](https://academy.dlh.lu/rltoken/mjAlkTLQxVn3sfohSCAVVQ)
* [How to Securely Transfer Files in Linux Using SCP](https://academy.dlh.lu/rltoken/jbx5u8OpXcbtzgCeuRKc8Q)
* [How to Set Up a Firewall with UFW on Ubuntu](https://academy.dlh.lu/rltoken/UBJpqbmeh6pFunQvlt_NVw)
* [Guide to the Linux Firewall ](https://academy.dlh.lu/rltoken/oZ70DUm7TcDm2ou3pXq8CA)
* [Linux Security Basics](https://academy.dlh.lu/rltoken/y0IlzbDJeTd3iYjReWTfKA)
* [Fwbuilder](https://academy.dlh.lu/rltoken/ILSHewXJQL9iHhGJk8AfSQ)
* [UFW](https://academy.dlh.lu/rltoken/MPzf0d1S4GDN4p_1C_xyvA)


## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/6fuI3M45-GRzUe6QmJYOxQ),  **without the help of Google**:

- What is Linux
- What is a Linux Command
- What is the structure of the Linux operating system
- What is the purpose of the FHS and what are the benefits of using it
- What are the different directories in the Linux file system, and what are their purposes
- How to protect files and directories
- How to monitor and investigate system activity
- How to securely transfer files and data
- How to configure and manage a firewall
- How to identify and terminate malicious processes

#### Working with Commands:

- How to use the `ps` and `kill` commands to identify and terminate malicious processes
- How to use the `netstat` and `ss` commands to monitor network traffic for suspicious activity
- How to use the `nmap`, `lynis` and `tcpdump` commands to analyze network traffic for suspicious behavior
- How to use `iptables` and `ufw` to manage the firewall rules on Linux systems
 
## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly two lines long (`$ wc -l file`  should print 2)
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/H8KvuK6LgzYkf3dw8kBVUw))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   You are not allowed to use backticks,  `&&`,  `||`  or  `;`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable
