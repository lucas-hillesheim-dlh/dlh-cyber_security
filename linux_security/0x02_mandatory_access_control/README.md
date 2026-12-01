# Mandatory Access Control

## Resources

#### Read or watch:

-   [Introduction to Mandatory Access Control (MAC)](https://academy.dlh.lu/rltoken/stbOwUkfkItdTPE_ikOcfA)
-   [Your visual how-to guide for SELinux policy enforcement](https://academy.dlh.lu/rltoken/oOoGfzp_9yFX-PV_qK67mg)
-   [5 security technologies to know in Red Hat Enterprise Linux](https://academy.dlh.lu/rltoken/1UsPey78rYXG0ZlG43Pcig)
-   [AppArmor: An alternative to SELinux](https://academy.dlh.lu/rltoken/CLuo9874Gb4E2Dji1YzWpg)
-    [Linux Security: DAC MAC RBAC ABAC](https://academy.dlh.lu/rltoken/hhuFbDV-CJMjNkr-IpzTCg)
-   [Security-Enhanced Linux for mere mortals](https://academy.dlh.lu/rltoken/Gj4YkUCIT-4VPayYb1LwVA)
-   [AppArmor vs SELinux: What's the Difference?](https://academy.dlh.lu/rltoken/s-ObHwA-z0qXTPolbvV0jg)
-   [semanage Command with Examples](https://academy.dlh.lu/rltoken/wMOJuPUSW-6V5qvFAckbzQ)
-   [Access Control Models](https://academy.dlh.lu/rltoken/zTd34If-fhtdK4aH3nfR3g)

#### References:

-   [National Institute of Standards and Technology (NIST) on MAC](https://academy.dlh.lu/rltoken/oHufHmV7azJuBy3HEBwKAQ)
-   [SELinux](https://academy.dlh.lu/rltoken/6STMdb_lGdqjqpyBOujEVw)
-   [SELinux Project Wiki](https://academy.dlh.lu/rltoken/8HNXxRGZLCYnTDDxwwuaLQ)
-   [AppArmor Project Wiki](https://academy.dlh.lu/rltoken/eKXkKT0sPUUi-mHVySzAJw)
-   [CentOS Documentation on SELinux](https://academy.dlh.lu/rltoken/zBAHmmU9xipu3Ugrrdu7Zg)
-   [Arch Linux Wiki on Security](https://academy.dlh.lu/rltoken/WYWkteADEob-FNJlZXRDgw)
-   [Linux Kernel Capabilities and MAC](https://academy.dlh.lu/rltoken/OBODJToIqeaWs4zKIHCaCA)
-   [semanage](https://academy.dlh.lu/rltoken/wJY9RXmcaejENn6sLgSL2g)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/M2K5bANXsSBsng399HqMKg), **without the help of Google**:

-   What is `MAC` in Linux?
-   How does SELinux enforce MAC?
-   What are the differences between SELinux and AppArmor?
-   What is the purpose of `policy` in MAC systems?
-   How do labels work in SELinux?
-   What are `Type Enforcement`, `Role-Based Access Control`, and `Multi-Level Security` in SELinux?
-   How can you check the status of SELinux on a system?
-   What are common SELinux management commands?
-   How do you set file contexts in SELinux?
-   What is an `AppArmor profile`?
-   How do you reload AppArmor profiles?
-   What is the concept of `least privilege` in MAC?
-   How do you troubleshoot SELinux issues?
-   What is the significance of `audit logs` in MAC systems?
-   Can you explain the concept of `capabilities` in Linux security?
-   How to use semanage

## Requirements

### General

-   All your files will be run on `Kali Linux 2023.2`
-   Allowed editors:  `vi`,  `vim`,  `emacs`
-   You must substitute the IP range for  `$1`.
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   All your files should end with a new line.
-   All your scripts should be 2 lines long `$ wc -l file` should print 2.
-   Not allowed to use `printf`
-   You are not allowed to use backticks,  `&&`,  `||`  or  `;`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/master/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/master/betty-doc.pl)
