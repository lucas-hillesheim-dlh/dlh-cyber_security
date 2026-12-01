# File Inclusion

### Introduction

Web applications often execute instructions blindly, hiding risks in plain sight. This project moves beyond surface-level usage, teaching students to think like investigators. By tracing requests and analyzing unexpected behaviors, you will learn to identify hidden vulnerabilities, transforming simple curiosity into professional security analysis.


#### Context

Web applications often execute instructions blindly, hiding risks in plain sight. This project moves beyond surface-level usage, teaching students to think like investigators. By tracing requests and analyzing unexpected behaviors, you will learn to identify hidden vulnerabilities, transforming simple curiosity into professional security analysis.


### Resources

#### Read or watch

- [Local File Inclusion (LFI) – OWASP](https://academy.dlh.lu/rltoken/Jo-oWJ4OTJ558e9KRpRJfg)
- [Remote File Inclusion (RFI) – OWASP](https://academy.dlh.lu/rltoken/D5ZZtnV2YpXGQCkKcZqelg)
- [LFI to RCE: Basic Exploitation Guide](https://academy.dlh.lu/rltoken/wghsBdA0992jpWUBy5_yOQ)
- [File Inclusion Types, Examples, and Prevention](https://academy.dlh.lu/rltoken/M3vOpIpqErPRLUtohINb0Q)
- [File Inclusion Path Traversal](https://academy.dlh.lu/rltoken/X8JVlAYKMmTWjP8o1TDOZw)

#### References

- [PHP Manual on include() and require()](https://academy.dlh.lu/rltoken/6MOpxcDYuz4vJLngsYfoVQ)
- [File Inclusion Cheat Sheet](https://academy.dlh.lu/rltoken/zlrMkYHW0yKUrjxBaUFHxg)
- [File Inclusion Payload Github](https://github.com/carlospolop/Auto_Wordlists/blob/main/wordlists/file_inclusion_linux.txt)

### Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/7uMZF3tgvk-rLmwbEUB90g), **without the help of Google**:

- What is LFI?
- What is RFI?
- How to prevent FI attacks?
- What is `../../` used for in FI?
- How can LFI lead to RCE?
- What are the mechanisms through which file inclusion vulnerabilities can be exploited?
- What is the potential impact of successful file inclusion attacks on a system?
- What techniques can be used to detect file inclusion vulnerabilities in web applications?
- How can effective mitigation strategies be implemented to safeguard against file inclusion vulnerabilities?

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/b-URpstgTLunQ1ChJE5kcQ))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `Cyber - WebSec 0x07`.
