# Insecure Direct Object Reference

<img src="https://miro.medium.com/v2/resize:fit:720/format:webp/1*_FH1ngj9OF4jc6O7FJQUpQ.jpeg" style="height: min(100%, 400px); width: min(100%, 500px);" />


## Introduction

Web applications often appear secure but fail to verify if a user is authorized to access specific data. By manipulating object references (URLs, APIs), students learn to detect Insecure Direct Object References (IDOR). This builds analytical skills and highlights the critical difference between input validation and access control.

## Context

While testing the CyberBank simulation, Mary discovered that changing an account ID in a request exposed another user's financial data. The system failed to verify ownership. Mary documented this authorization flaw across multiple endpoints, learning that effective security testing identifies weak access controls to protect users before a breach occurs.

## Resources

#### Read or watch:

-   [Insecure direct object references (IDOR)](https://academy.dlh.lu/rltoken/koZpdwLFrtFDhb8IImLbKA)
-   [All About Insecure Direct Object Reference(IDOR)](https://academy.dlh.lu/rltoken/t6y-NIfrOmVRyxeF3CWzfg)
-   [Insecure Direct Object Reference (IDOR) Explained](https://academy.dlh.lu/rltoken/kkP2tVvwmSOwjmyvKdT_-w)
-   [IDOR ? Ok but what is it finally ?](https://academy.dlh.lu/rltoken/PhK_bqjFNJIPgDKwCCcahg)
-   [OWASP TOP 10: Insecure Direct Object Reference](https://academy.dlh.lu/rltoken/lQ9XT_Abublrf_UMJtiyVg)
-   [Insecure Direct Object Reference (IDOR) - A Deep Dive](https://academy.dlh.lu/rltoken/KkZk04wJs0RTWCLguRU1eg)
-   [Everything You Need to Know About IDOR](https://academy.dlh.lu/rltoken/Q3xq8cJOxNfjrcJqau-y-A)
-   [Types of IDOR](https://academy.dlh.lu/rltoken/KQgbPOYaqFWm29nH0_NYEA)
-   [How to find more IDORs](https://academy.dlh.lu/rltoken/PavnNCkeTZuXZCMtZqen5Q)
-   [IDOR Mitigation Best Practices](https://academy.dlh.lu/rltoken/AjUxfvad3wRrxGeZke70MQ)

#### References:

-   [IDOR](https://academy.dlh.lu/rltoken/koZpdwLFrtFDhb8IImLbKA)
-	[Testing for IDOR](https://academy.dlh.lu/rltoken/nMIOu54fhEyElsucU0Vqtg)
-	[Cheat Sheet](https://academy.dlh.lu/rltoken/HAE5k1H4C9csbc1Zxzn7gg)

## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/v5P-mNMeXTRDtZKMlNLD9A),  **without the help of Google**:

-   What is an `IDOR`?
-   What does insecure direct object reference mean?
-   How `IDOR` works?
-   What is the difference between `IDOR` and other vulnerabilities?
-   How an `IDOR` Attack Happens?
-   What are the types of `IDOR`?
-   What is the impact of `IDOR`?
-   How to detect `IDOR` vulnerabilities?
-   How to prevent `IDOR` attacks?
-   What are the `IDOR` Mitigation Best Practices?


## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/0aB-qm7TN1mkLVM3NxT_MA))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `Cyber - WebSec 0x06`.
