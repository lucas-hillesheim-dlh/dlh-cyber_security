# BurpSuite - Fundamentals

![](https://hbtn-gallery.s3.eu-central-1.amazonaws.com/7TBPVHGMTL1C13U1.png)


## Background Context

Web applications are among the most targeted assets in cybersecurity. Every form, every login page, and every API endpoint is a potential entry point for an attacker. To find and fix these vulnerabilities before attackers can exploit them, security professionals use specialized tools to intercept, analyze, and manipulate web traffic.
Burp Suite is the industry-standard toolkit for web application security testing. Used by penetration testers and bug bounty hunters worldwide, it allows you to act as a proxy between your browser and the target application  giving you full visibility and control over every request and response.
In this project, you will get hands-on experience with Burp Suite's core components. You will learn how to intercept and modify `HTTP/HTTPS` traffic, crawl web applications with Spider, replay and manipulate requests with Repeater, automate attacks with Intruder, and scan for vulnerabilities with Burp Scanner. You will apply these skills against a real target ` https://web0x02.hbtn`  to identify common web vulnerabilities such as SQL injection, authentication weaknesses, and input validation flaws.
By the end of this project, you will be able to use Burp Suite confidently as part of a professional web application security assessment, following the same methodology used in real-world penetration testing and OWASP testing guidelines.

> "You cannot defend what you cannot see."


## Resources

#### Read or watch:

-   [Burp Suite Tutorial for Beginners](https://academy.dlh.lu/rltoken/XL_7C1TMgT6rneQf5Kye6Q)
-   [Burp Suite Basics](https://academy.dlh.lu/rltoken/JtDYmQR9x74Qp_bTrqSlRQ)
-   [Getting Started with Burp Suite](https://academy.dlh.lu/rltoken/l93Dx35egkoGu2qu2QUiNw)
-   [Using Burp to Test for the OWASP Top Ten](https://academy.dlh.lu/rltoken/hbMoBwo9qYGWEPbVpzeiHA)
-   [How to Use Burp Suite - A Beginners Guide](https://academy.dlh.lu/rltoken/Vtw0bgASHbaokm54ImaGFQ)
-   [How to Use Burp Suite to Audit Web Application](https://academy.dlh.lu/rltoken/kIzdTu2cqSUxBzi_-52IIA)

#### References:

-   [Official Burp Suite Documentation](https://academy.dlh.lu/rltoken/jBUbIiaItSl2HdeYKDG6Mg)
-   [OWASP Testing Guide](https://academy.dlh.lu/rltoken/s_W-kF8Eb_qcc9xjXEZSBw)
-   [Testing for SQL Injection with Burp Suite](https://academy.dlh.lu/rltoken/0xiI18dZIPe9MB7-PMu6nQ)
-   [Burp Suite as a Web Vulnerability Scanner](https://academy.dlh.lu/rltoken/JPRQFYDV9KdBQKxRIMRafg)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/yk12qPjPQJMihXopOX0fqQ), **without the help of Google**:

- What is `Burp Suite`?
- How do you set up a proxy in `Burp Suite`?
- What are `Burp Suite`'s main components?
- How does `Spider` work in `Burp Suite`?
- What is the purpose of `Repeater` in `Burp Suite`?
- How can `Intruder` be used for attacks?
- What is `Burp Scanner` and when to use it?
- How to interpret results from `Burp Suite`?
- What are some common issues that `Burp Suite` can identify?
- How do you configure `Burp Suite` for HTTPS traffic?

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/eesrYGIKuemvpL_K5jPuhg))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `https://web0x02.hbtn`.
