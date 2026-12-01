# Server-Side Request Forgery

<img src="https://i0.wp.com/danaepp.com/wp-content/uploads/2023/03/image-23.png?resize=768%2C532&ssl=1" style="width: min(100%, 600px);" />

## Introduction
Web servers often act on behalf of users, fetching data, importing files, or connecting to APIs. However, when a server trusts a user-supplied URL without proper validation, it becomes a weapon. Server-Side Request Forgery (SSRF) exploits this trust, forcing the server to make requests to unintended destinations such as internal services, cloud metadata endpoints, or external systems. This project explores how attackers pivot through the server to breach internal networks that are otherwise shielded from the internet, turning the server's own privileges against the infrastructure.

## Context
While testing the `Cyber - WebSec 0x08` environment, a security analyst discovered a function that allowed the server to fetch remote resources. By manipulating the target URL, the analyst realized the server could be directed to query internal IP addresses and ports that were not publicly accessible. The firewall protected the internal network from the outside world, but it could not stop requests originating from the trusted server itself. In this project, you will replicate this attack vector, paying close attention to how port redirection and URL manipulation can expose sensitive internal services. Your goal is to demonstrate how a simple request function can lead to full internal network enumeration.

## Resources

#### Read or watch:

-   [Server Side Request Forgery](https://academy.dlh.lu/rltoken/7KPd7MJ0D0b6t6QcTMAHxg)
-   [Server-Side Request Forgery (SSRF)](https://academy.dlh.lu/rltoken/FQyxRdzQQPBzkpKpMy5Ecg)
-   [What is SSRF](https://academy.dlh.lu/rltoken/g4FPJtviUBqJ1BtULH_fyw)
-   [Find and Exploit Server-Side Request Forgery (SSRF)](https://academy.dlh.lu/rltoken/37wVD_uhNLl4LwU3YQ__tA)
-   [Exploiting Server Side Request Forgery (SSRF) in an API](https://academy.dlh.lu/rltoken/7F744BAFTyfLtxqGMjk2fA)
-   [How to Defend Against Server-Side Request Forgery](https://academy.dlh.lu/rltoken/seaeWBeAIYrr2KGlmdPOrw)

#### References:

-   [SSRF](https://academy.dlh.lu/rltoken/y-03CDmN1lHMEJUOyIZEcg)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/_yRDgYUzzFNtbDNNdNVuhQ),  **without the help of Google**:

-   What is `SSRF`?
-   How Does `SSRF` Work?
-   What is an `SSRF` Attack and How Does it Work?
-   What is the types of `SSRF` Attacks?
-   What is the impact of SSRF attacks?
-   What Are the Risks of `SSRF`?
-   What Are Some Common `SSRF` Attack Scenarios?
-   How to Protect Against `SSRF` Attacks?
-   How prevent the `SSRF` attacks?

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/kWdevTihNT1_L99ZsuSueg))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `Cyber - WebSec 0x08`.

**PS** : All App are Port forwarded pay attention to port when redirecting 
