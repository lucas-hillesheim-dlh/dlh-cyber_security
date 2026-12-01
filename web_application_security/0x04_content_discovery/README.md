# Content Discovery

<img src="https://hbtn-gallery.s3.eu-central-1.amazonaws.com/F2RRT5SQW6J7GXGQ.png" style="width: max(40%, 220px);" />


## Background Context

Every web application has a surface that is visible to users  and a much larger hidden surface that is not. Directories, backup files, configuration files, admin panels, and forgotten endpoints often exist on web servers without any links pointing to them. These hidden resources are invisible to regular users but can be goldmines for attackers.
Content discovery is the process of finding these hidden resources by systematically probing a web server for files and directories that are not publicly advertised. Security professionals use this technique during penetration testing to map out the full attack surface of a web application before attempting to exploit any vulnerabilities.
In this project, you will learn how to perform content discovery using industry-standard tools such as `Gobuster`, `DirBuster`, `Feroxbuster`, `Nikto`, and Burp Suite. You will use `wordlists` from `SecLists` to brute-force directories and files, fuzz web parameters, and uncover hidden endpoints on the target `Cyber - WebSec 0x04`.
By the end of this project, you will understand how attackers map web applications and how defenders can use the same techniques to identify and secure exposed resources before they are exploited.

> "What you don't know about your web application is exactly what attackers will find first."

## Resources

#### Read or watch:

-   [Content discovery](https://academy.dlh.lu/rltoken/4dKBGD7DLjPuXgjQBhTO6g)
-   [Content Discovery for Web Application Security](https://academy.dlh.lu/rltoken/yhtbr36Nj0RrdeoIKKDPHg)
-   [Content Discovery: Understanding Your Web Attack Surface](https://academy.dlh.lu/rltoken/J6og7oVbNao-XjH5WzdEfQ)
-   [What are the content discovery](https://academy.dlh.lu/rltoken/FDOwt26SDM39HbkxSe2IeQ)
-   [OWASP Testing Guide: Content Discovery](https://academy.dlh.lu/rltoken/gpyeuuZMBYcNL72n1wOf6A)
-	[Exploiting: Content Discovery](https://academy.dlh.lu/rltoken/EmlRpVUnOgNTSd5OdHQrHw)

#### References:

-	[dirb](https://academy.dlh.lu/rltoken/aV_fib1S2MvoIXc7OFErZA)
- [nikto](https://academy.dlh.lu/rltoken/qahRpmkHk9sCIA3I5Uijtw)
-	[sfuzz](https://academy.dlh.lu/rltoken/LVmLwXfBsI4A5AGZ0ePwnw)
-	[wfuzz](https://academy.dlh.lu/rltoken/qYnWfGgRFFc8xe-exVvnmw)
-   [gobuster](https://academy.dlh.lu/rltoken/BnKYJp_5dIyR6gFpC-wtJA)
-   [dirbuster](https://academy.dlh.lu/rltoken/wywUfmG_ZZwnLa3yZqHJIw)
-	[feroxbuster](https://academy.dlh.lu/rltoken/QcdGw7G7rchkJ6uN0_LuMQ)

#### Man or Help

* `man curl` / `curl --help`
* `man seclists`
* `man tftp` / `tftp --help`


## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/v5QXgDcZM7Gmm5VmBG6mJA), **without the help of Google**:

-   What is `content discovery`?
-   Why is content discovery important?
-   How does directory `bruteforcing` work?
-   What is `Gobuster` and how is it used?
-   Explain the use of `Burp Suite` in content discovery.
-   How does `OWASP ZAP` assist in content discovery?
-   What are `wordlists` and how are they used in content discovery?
-   Describe the purpose of tools like `DirBuster`.
-   What are `hidden` directories and files in web security?
-   Explain `fuzzing` in the context of web security.

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/aYdqsR0fvA8czxz9RyLELg))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `Cyber - WebSec 0x04`. 
