# Nmap Live Host Discovery

<img src="https://hbtn-gallery.s3.eu-central-1.amazonaws.com/9TAMD978EUX8X4V1.png" style="width: min(100%, 600px);" />


## Resources

#### Read or watch:

-   [Nmap documentation](https://academy.dlh.lu/rltoken/pPySvd9FKOQG5qMlmfM-nw)
-   [Nmap Description](https://academy.dlh.lu/rltoken/EBExB-iJML696ojWK8fzeg)
-   [Nmap Options Summary](https://academy.dlh.lu/rltoken/uMq8QusTd62UCNCRHQ_eeQ)
-   [Target Specification](https://academy.dlh.lu/rltoken/TgdUAwm-r-FqnFNUdmYX5g)

#### References:

-   [Host Discovery](https://academy.dlh.lu/rltoken/LivAd8kNi8PCyYUqn6CE4g)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/4qF98nN31jT1B8mrc6nt7Q),  **without the help of Google**:

-   What is  `nmap`.
-   How to use  `nmap`.
-   How does  `nmap`  scan work
-	What is  `Subnetworks`.
-   How to enumerate  `Targets`.
-   What is ARP Scan
-   What is ICMP  `Echo`  Scan
-   What is ICMP Timestamp Scan
-   What is ICMP Address Mask Scan
-   What is TCP  `SYN`  Ping Scan
-   What is TCP  `ACK`  Ping Scan
-   What is  `UDP`  Ping Scan
-   What can  `nmap`  detect
-   How to scan an IP address with  `nmap`.
-   How to check ports with  `nmap`.

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly two lines long (`$ wc -l file`  should print 2)
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/Z7je8aGGvDOKq1PLneliCg))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   You are not allowed to use backticks,  `&&`,  `||`  or  `;`.
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable
-   Ensure that `$1` is used without quotes in your script to prevent unintended argument type alterations.

#### warning
-  Don't use `"` or `'` surrounding `$1`.
