# Permissions, SUID & SGID

# Introduction

Understanding Linux file permissions is fundamental for system security and access control. Permissions determine who can read, write, or execute files and directories, ensuring that users only access resources appropriate to their roles.

This module explores standard permission models in Unix/Linux systems, including ownership (user, group, others) and permission types (read, write, execute). It also introduces special permission bits such as SUID (Set User ID) and SGID (Set Group ID), which allow executable files to run with elevated privileges under specific conditions.

While these mechanisms are essential for legitimate system operations, improper configuration can create serious security vulnerabilities. Therefore, understanding how permissions, SUID, and SGID work is critical for both system administration and cybersecurity professionals, especially in privilege escalation analysis and forensic investigations.

<img src="https://hbtn-gallery.s3.eu-central-1.amazonaws.com/8DGJ9APC5NZU19J8.png" style="width: min(400px, 65%);" />

## Resources

#### Read or watch:
-   [Permissions](https://academy.dlh.lu/rltoken/L81jTZxoWumzWg0cMXUUNw)
-	[Linux permissions](https://academy.dlh.lu/rltoken/BE3ezOOmmZU3A3k_QSV3HQ)
-   [Finding Files With SUID and SGID](https://academy.dlh.lu/rltoken/w7XOpQghFJk6u2bh5vo1Tg)
-   [How to Use SUID and SGID on Linux](https://academy.dlh.lu/rltoken/MjBVslEvosZgrMjMaEbQUw)
-	[Understanding Linux Special permissions](https://academy.dlh.lu/rltoken/jSKd9gCHA9zWbdyxzxwndA)
-   [What Is Umask and How to Use it Effectively](https://academy.dlh.lu/rltoken/-MTOEIciTBPQUyAp5k_r9A)

#### man or help:
-   `chmod`
-   `sudo`
-   `su`
-   `chown`
-   `chgrp`
-   `id`
-   `groups`
-   `adduser`
-   `useradd`
-   `addgroup`

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/cKoHg1kq7UVAjIkN8kVdRA),  **without the help of Google**:


-   What are the three user-based permission groups in Linux
-   What are the Linux commands `chmod`, `sudo`, `su`, `chown`, and `chgrp` used for
-	What is the purpose of the `setuid` and `setgid` in Linux file permissions, and how do you use them
-	What is the difference between the `chown` and `chgrp` commands
-	What are some best practices for managing file permissions on Linux
-	How can you audit file permissions changes on your system
-   What is Umask in Linux


### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/2ZpUA8C3maF9fi4Oxdhj4A))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   You are not allowed to use backticks,  `&&` or `||`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable
