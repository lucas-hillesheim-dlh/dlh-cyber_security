# Web Fundamentals

## Introduction

> **"The web is both the most accessible and the most attacked surface in modern technology."**

Web applications are everywhere from banking and social media to online shopping and cloud services. Understanding how they work, how they communicate, and where they break is essential for anyone in cybersecurity. Before attacking or defending a web application, you must understand its architecture, its data flows, and its potential weaknesses.

In this module, you will explore how the web works, from the basics of HTTP to the evolution of `Web 1.0`, `2.0`, and `3.0`. You will learn how front-end and back-end communicate, the difference between stateful and stateless designs, and how data is structured. Most importantly, you will understand the most common web application security risks covered by the OWASP Top Ten, and how bug bounty programs help organizations find vulnerabilities before attackers do.

`"You cannot secure what you do not understand."`


## Resources

#### Read or watch:

-	[How the Web works ?](https://academy.dlh.lu/rltoken/hl5lYGA63aQsW8eB6m0bBQ)
-	[The Fundamentals of Web Development](https://academy.dlh.lu/rltoken/6OLoQgFZNTwz9e5qIaZvKw)
-	[Web 1.0 Vs. Web 2.0 Vs. Web 3.0](https://academy.dlh.lu/rltoken/8FT0jFP6RBVXhbbcgBiYTg)
-	[What are Progressive Web Apps ?](https://academy.dlh.lu/rltoken/L0uho8TX-shQ6Qx2_f-XSw)
-	[Stateful vs Stateless - Web App Design](https://academy.dlh.lu/rltoken/dcQ8i_tcuHogZqgDQx2yxA)
-	[Structured vs. Unstructured Data](https://academy.dlh.lu/rltoken/k5Gf_sWWeJLMOkCEo1NXVA)
-	[Web Application Security Explained](https://academy.dlh.lu/rltoken/XWIqe4Cu9UpnNcU8rIT97w)
-	[Web Application Security Testing](https://academy.dlh.lu/rltoken/2qe7lybxaRdAheNCU4qgfw)

#### References:

-	[Stateful vs Stateless](https://academy.dlh.lu/rltoken/5ehapwBBmhdlZk9D3D27qQ)
-	[How Does the Frontend Communicate with the Backend ?](https://academy.dlh.lu/rltoken/xhdqZVTSLITndZA8V48Wdw)
-	[OWASP Top Ten](https://academy.dlh.lu/rltoken/_aAdm80YeOcdRH52w6ulGw)
-	[Cross-Origin Resource Sharing (CORS)](https://academy.dlh.lu/rltoken/HkXZmItWns0dijePPeibNA)
-	[Bug bounty program](https://academy.dlh.lu/rltoken/vEiLOnxylbUQW7LQu2NIlw)
-	[TOP Bug Bounty Programs](https://academy.dlh.lu/rltoken/NnWbxiK6wkc0Sbea7z_-gg)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/g_ouOCP8cMgXHX5A75uTYA),  **without the help of Google**:

-	How the `Web` works ?
-	Examples of `Web Applications`
-	`Web 1.0` vs `Web 2.0` vs `Web 3.0`
-	`PWA` - Progressive Web Applications
-	How does the `Front-End` communicate with the `Back-End` ?
-	`Stateful` vs `Stateless`: What's the difference?
-	`Structured` vs  `Unstructured`, What's the difference ?
-	Web Application `Security Risks`
-	`BugBounty` Programs 

## Requirements

### General

-   All your scripts will be tested on  `Kali Linux 2023.3`
-   All your scripts should be exactly two lines long (`$ wc -l file`  should print 2)
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/GRW6f6fjqFVUNsS8QBjCag))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   Your code should use the  `Betty`  style. It will be checked using  [betty-style.pl](https://github.com/hs-hq/Betty/blob/main/betty-style.pl)  and  [betty-doc.pl](https://github.com/hs-hq/Betty/blob/main/betty-doc.pl)
-   All your files must be executable

## More Info


### Install `curl`

<pre>
$ sudo apt install curl
</pre>

### `curl` version

<pre>
$ curl --version                                                                                        
curl 8.3.0 (x86_64-pc-linux-gnu) libcurl/8.3.0 OpenSSL/3.0.11 zlib/1.2.13 brotli/1.0.9 zstd/1.5.5 libidn2/2.3.4 libpsl/0.21.2 (+libidn2/2.3.4) libssh2/1.11.0 nghttp2/1.56.0 librtmp/2.3 OpenLDAP/2.5.13
Release-Date: 2023-09-13
Protocols: dict file ftp ftps gopher gophers http https imap imaps ldap ldaps mqtt pop3 pop3s rtmp rtsp scp sftp smb smbs smtp smtps telnet tftp
Features: alt-svc AsynchDNS brotli GSS-API HSTS HTTP2 HTTPS-proxy IDN IPv6 Kerberos Largefile libz NTLM NTLM_WB PSL SPNEGO SSL threadsafe TLS-SRP UnixSockets zstd
</pre>

### Install `SQLmap`

<pre>
$ sudo apt install sqlmap
</pre>

### `SQLmap` version

<pre>
$ sqlmap --version
1.7.10#stable
</pre>
