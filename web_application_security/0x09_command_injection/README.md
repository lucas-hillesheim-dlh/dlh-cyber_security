# Command Injection (CVE-2021-44228 Explained)

<img src="https://securityidiots.com/post_images/addslashes.png" style="height: min(100%, 400px); width: min(100%, 500px);" />

### Introduction

**"In cybersecurity, knowledge is power: knowing how systems can be broken is the first step to defending them."**

 Command Injection, like the infamous` CVE-2021-44228 (Log4Shell)`, shows how even a tiny mistake in code can give attackers full control over systems. Learning about this vulnerability helps students understand how input, when mishandled, can turn into a weapon. It’s not just theory this is real digital detective work, seeing how a single line of code can affect millions of users worldwide. Understanding these attacks builds the mindset of a cybersecurity professional: thinking ahead, spotting weak points, and protecting critical systems before they’re exploited.
 
 
#### Context 


In December 2021, attackers discovered a serious flaw in Log4j, a widely used Java logging library. By sending one carefully crafted input, they could make systems execute commands remotely. This meant that everything from small business servers to large enterprise systems was at risk.
This case shows how even small mistakes in code can have huge consequences. Students can learn how attackers think, how vulnerabilities spread, and why quick updates and secure coding practices are critical.
Command Injection is not just a theory it is real and dangerous. Understanding every input and every line of code can mean the difference between a safe system and a serious breach. Sometimes, the smallest detail is all an attacker needs, but it’s also where a defender can find their advantage.


### Resources

#### Read or watch:

-   [Command Injection](https://academy.dlh.lu/rltoken/FWGVceVblafyq0T6PLmDNw)
-   [Command Injection Overiew](https://academy.dlh.lu/rltoken/rgf1tRpJLrLnRuxLQLTU6Q)
-   [BashGuide](https://academy.dlh.lu/rltoken/jO1u-98qwjP4WXR5__0rqQ)
-   [Playload For Command Injection](https://academy.dlh.lu/rltoken/f-cm8EsLjI6Nv-jHay3cYA)
-   [Bash Special Variables ](https://academy.dlh.lu/rltoken/0ZSyAvd0BzRFnbE59tgXnQ)
-   [Difference Between Executing Multiple Commands with && and ;](https://academy.dlh.lu/rltoken/7SgA5XePTeZIpLxoN2blRQ)
-   [The Meaning of IFS in Bash Scripting](https://academy.dlh.lu/rltoken/4VZ2zG87loJ0utvCbOblXA)
-   [Hackers Triks](https://academy.dlh.lu/rltoken/a50NZ5LxEoQpVQif5QFvGA)
-   [How To Prevent Command Injection Vulnerability?](https://academy.dlh.lu/rltoken/MWD3FXRHudyW-73CR6g61Q)
-   [Log4j Remote Code Execution (RCE)](https://academy.dlh.lu/rltoken/CBgGg6aO__J_37Tt5blrdg)


#### If you don’t have Burp Suite pro version you can use interactsh docker image to create a client that will receive the request:

-   [interactsh](https://academy.dlh.lu/rltoken/ef2PENHJ39GBQ8WheCV2GA)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/sAoPWH1ztXVAy9dCVsjPcg),  **without the help of Google**:

-   What is command injection?
-   How does command injection work?
-   What are the common payloads used for command injection?
-   What are some of the most common attack vectors for command injection?
-   What are Bash special variables and how are they used?
-   What is the difference between executing multiple commands with `&&` and `;` in Bash?
-   What does `IFS` (Internal Field Separator) mean in Bash scripting?
-   How can you manipulate `IFS` to affect command execution?
-   What are some common tricks hackers use to exploit command injection vulnerabilities?
-   What are the potential impacts of a successful command injection attack on a system?
-   What steps can you take to secure your web applications against command injection?


## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly two lines long (`$ wc -l file`  should print 2)
-   You must substitute the IP range for  `$1`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/iu_q6vFglyWxwTXZo843qQ))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
