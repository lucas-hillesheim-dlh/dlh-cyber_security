# SQL, noSQL Injection

## Introduction - Why This Lesson Matters

> **"A database doesn't get hacked because it's big - it gets hacked because it trusted the wrong input."**

A single input field - a login form, a search box, a filter dropdown can become the most dangerous part of a web application if it is not properly secured. Attackers don't need to break through firewalls or exploit complex vulnerabilities. They simply send unexpected input and let the application do the damage itself.
`SQL injection` remains one of the most exploited vulnerabilities in existence, consistently ranked in the `OWASP Top 10`, and it persists for one reason: applications that trust user input without validation. But the threat doesn't stop at relational databases. Modern applications increasingly rely on `NoSQL` databases like `MongoDB`, which introduce their own injection vectors - different syntax, same principle.

This project takes you through the full attack chain. You will start by discovering injection points and extracting database information, then progress to advanced techniques: UNION-based exfiltration, time-based blind injection, and second-order injection where the payload is stored first and executed later, making it one of the hardest variants to detect. From there, the project moves into NoSQL territory: identifying vulnerabilities, bypassing authentication, and enumerating data from MongoDB. You will also learn how defenses like parameterized queries, input validation, ORMs, and stored procedures prevent these attacks at the code level.

Crucially, you will do all of this manually without `sqlmap` because understanding what the tool does for you is the only way to truly understand the vulnerability.
Databases sit at the core of nearly every digital service - storing credentials, personal data, transactions, and business logic. Knowing how to attack and protect them is not optional. It is a foundational skill for anyone working in application security.

## Context

David was assigned to review a company's web platform before its public launch. His manager's direction was straightforward: "Focus on the login and search features - that's where attackers usually start."
He began with basic test inputs and observed how the system responded. Nothing seemed unusual at first. Then he tried a few unexpected characters in the login field. The application's behavior changed - it returned more information than it should have, exposing the structure underneath.
The application was trusting user input without any validation. In the hands of a real attacker, that single oversight could have meant full access to customer records or direct control over the database.
David reported the finding. The development team patched the validation logic the same day. The lesson he took away was simple: the smallest input field can open the biggest door. Thorough testing, done early, stops breaches before they begin


![](https://hbtn-gallery.s3.eu-central-1.amazonaws.com/J54H7V94REZLYMSB.png)

## Resources

#### Read or watch:

-	[SQL vs. NoSQL: What's the difference ?](https://academy.dlh.lu/rltoken/cgoqub0wuNsKcF9DSQ70CQ)
-   [Understanding SQL Injection](https://academy.dlh.lu/rltoken/Wb_szl6ocNgbOZr_i6lu3g)
-   [SQL Injection Knowledge Base](https://academy.dlh.lu/rltoken/8aSZmrSs5JLUkhUzU2AG5Q)
-   [A Comprehensive Guide To NoSQL Injection](https://academy.dlh.lu/rltoken/E98hdaw3KjH4M2Cw7OSfrA)
-   [NoSQL Injections: Overview and Prevention](https://academy.dlh.lu/rltoken/7Ts8_Kgy0ymMLlBFdzNHXg)
-   [SQL vs NoSQL or MySQL vs MongoDB](https://academy.dlh.lu/rltoken/mwZoK-bI6rmxUuJ-BkQFGg)
-   [Preventing SQL Injection Vulnerabilities](https://academy.dlh.lu/rltoken/dNG2qyyov1zE2rusE-fGtg)
-   [SQL injection](https://academy.dlh.lu/rltoken/MIWaV0wdrbhgdRFMQErwzA)

#### References:

-   [OWASP: SQL Injection Prevention Cheat Sheet](https://academy.dlh.lu/rltoken/8RUTNQHUZGqO-a2hdy8HOQ)
-   [Hacker Tricks: SQL Injection](https://academy.dlh.lu/rltoken/-dpPGR_i_M16ZC4Paj6RPw)
-   [Hacker Tricks: NoSQL Injection](https://academy.dlh.lu/rltoken/UTct8ulMj6W4K-ADyaBM9g)
-   [MITRE: CWE-89: SQL Injection](https://academy.dlh.lu/rltoken/Xscdm_Pfj_SCNcXDAT8tyA)
-   [MITRE: CWE-943: Improper Neutralization of NoSQL Query Syntax](https://academy.dlh.lu/rltoken/LaT6YMbcTHaR2sAf2TLA4g)

## Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/Fz_jCEX2lz8rM1kqoADZbA), **without the help of Google**:

-   What is `SQL Injection`?
-   How does `noSQL Injection` differ?
-   What are the risks of `SQL Injection`?
-   Describe a `UNION attack`.
-   Explain `Blind SQL Injection`.
-   How to prevent `SQL Injections`?
-   What is a `Parameterized Query`?
-   What are `Stored Procedures` in SQL?
-   Why is `Input Validation` important?
-   How does `noSQL Injection` occur in MongoDB?
-   What is the role of `ORMs` in preventing injections?
-   Can `noSQL Databases` like MongoDB be injected?
-   What is `Escaping User Input` in SQL queries?
-   Explain the use of `LIMIT` in SQL injection attacks.
-   How to use `Regular Expressions` for input validation?
-   What is a `NoSQL Injection Attack Vector`?

## Requirements

### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your scripts will be tested on  `Kali Linux`.
-   All your scripts should be exactly one line long (`$ wc -l file`  should print 1)
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/Pi4OFaQIo70qM5xU_0FQrQ))
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   For this project, your focus will be on the target `cyber_websec_0x01`.

#### For this Project, you are not allowed to use `sqlmap` 
