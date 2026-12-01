# Upload Vulnerabilities

# Introduction

This module focuses on unrestricted and unsafe file upload scenarios, covering client-side and server-side validation, bypass techniques, magic number manipulation, and file size restrictions. Through hands-on exercises, you will turn complex web security challenges into practical, real-world workflows. You’ll not only see how attacks occur but also learn how to defend against them effectively. By the end, you will gain practical experience in recognizing vulnerabilities, safely exploiting them in controlled environments, and implementing security measures to protect real systems.

## Why This Matters

Learning about file upload vulnerabilities is essential for anyone assessing web applications for security risks. These vulnerabilities can allow attackers to bypass access controls, execute malicious code, or compromise server data. Understanding them helps you identify critical flaws quickly, test systems safely, and implement effective defenses.

<img src="https://hbtn-gallery.s3.eu-central-1.amazonaws.com/PDENT1656CE2LW4E.png" style="width: 60%;" />

## Resources

#### Read or watch:

- [File upload vulnerabilities](https://academy.dlh.lu/rltoken/Uw1E9QxS4M-spOFmZMdUuw)
- [Unrestricted File Upload](https://academy.dlh.lu/rltoken/jl9A7kJkup9pcGyof7oDpA)
- [File Upload Attacks Explained](https://academy.dlh.lu/rltoken/A9uDpRc19LomBfqtYR7HXA)
- [File Upload Protection – 10 Best Practices](https://academy.dlh.lu/rltoken/8BUyL3B9YPzPWhYmKUuG-w)
- [Preventing File Upload Vulnerabilities](https://academy.dlh.lu/rltoken/mA9fd_Rt988rrMoimMHWwQ)
- [Testing for Upload Vulnerability](https://academy.dlh.lu/rltoken/vQ2QfGdgrthupeVKosyZ4w)
- [Bypass File Upload Restrictions](https://academy.dlh.lu/rltoken/DO5Ka6kiaqMuoD8jbzRETw)
- [Understanding Content-Type and Content-Disposition Headers in File Uploads](https://academy.dlh.lu/rltoken/If0cxRrT665HSZI6kGscyw)

#### References:

- [File Upload Protection Cheat Sheet](https://academy.dlh.lu/rltoken/t8dwQmkhRgc6zxIjV9yUFw)
- [File Upload Security Checklist](https://academy.dlh.lu/rltoken/3HCPK36Z6W0T-kg7aK5EvA)
- [Understanding MIME Types and File Extensions](https://academy.dlh.lu/rltoken/cSV4ceDQJDUOktqgAbHRwQ)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/i9zhvI2oTM5Ayqn7bAw3Ag), **without the help of Google**: (at least 14 questions)

- What is an `unrestricted file upload`?
- Why are file uploads a security risk?
- How can `file upload forms` be exploited?
- What is a `web shell`?
- How do `MIME types` relate to upload security?
- What is `content-type spoofing`?
- How can `server-side validation` mitigate risks?
- What is the importance of `file extension filtering`?
- How can `client-side checks` be bypassed?
- What are some `secure file upload` practices?
- How does file `size limitation` help security?
- What are the `risks` of storing files on the same domain?
- How do `file permissions` affect upload security?
- Why should upload directories not be `executable`?

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/3dimoncdW28IsULCxhsjbQ))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `Cyber - WebSec 0x05`.
