# Passive Reconnaissance

## Introduction

Passive reconnaissance is a critical phase in cybersecurity and penetration testing. This project introduces the techniques used to gather information about targets without directly interacting with them. You will explore open-source intelligence (OSINT) methods, footprinting methodologies, and techniques for collecting data from search engines, social media platforms, and public databases without alerting the target. These skills are essential for identifying publicly exposed information and understanding potential security risks for organizations and individuals.


<img src="https://hbtn-gallery.s3.eu-central-1.amazonaws.com/3Y9HL1CRUBULYUWT.png" style="width: min(100%, 600px);" />

## Resources

#### Read or watch:

-	[What is passive reconnaissance ?](https://academy.dlh.lu/rltoken/gEnQUgTg-S11fTMhq6jFFA)
-   [WHOIS](https://academy.dlh.lu/rltoken/hG2wg3tFATap5hiNKD-LUg)
-	[What is DNS?](https://academy.dlh.lu/rltoken/8MlwNqJkKMPbNKSswEWziA)
-	[What is a DNS server?](https://academy.dlh.lu/rltoken/NfBz5tAmOAVmkcsqQyP4tw)
-  [How to Install and Use Subfinder?](https://academy.dlh.lu/rltoken/vrL42dtLZO83F-9OY901iQ)


#### References

-	[Unified Kill Chain](https://academy.dlh.lu/rltoken/GqQyL1O3sg14GdmiM7xU2g)
-	[RFC-3912](https://www.ietf.org/rfc/rfc3912.txt)
-	[whois](https://academy.dlh.lu/rltoken/6lGQN__W4X3m7y9XqdvzpQ)
-	[dig](https://academy.dlh.lu/rltoken/M4GtrEIs13yzu1lq3DssjQ)
-	[dnslookup](https://academy.dlh.lu/rltoken/RL-dKUOOwAwhyqy4mz_JMA)
-	[shodan.io](https://academy.dlh.lu/rltoken/W6H6PoxyfT89fU-3DLrYpA)
-	[DNSDumpster](https://academy.dlh.lu/rltoken/88v5XREnYfB_zOVGeUSzgA)
-	[Google Hacking](https://academy.dlh.lu/rltoken/CoioeSwhbwG78HulIc9n2w)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/TiQ6GeEQ6_OuKvjJoF9lXg),  **without the help of Google**:

- What can we learn about a `Server`
- What is a `DNS server`
- What happens when we type `www.holbertonschool.com` and press `ENTER`
- How can we find the owner information for a `domain name`
- What is `dig`
- What is `nslookup`
- What are the different types of `DNS RECORDS`
- What is `DNS Dumpster`
- What is `Shodan.io`
- How can we find `subdomains`
- What is `subfinder`
- What is the difference between `Active reconnaissance` and `Passive reconnaissance`

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly two lines long (`$ wc -l file`  should print 2)
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/MvhwSZN4WbTjmBqd0oVsXg))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable
-   Ensure that `$1` (or any other args) is used without quotes in your script to prevent unintended argument type alterations.
