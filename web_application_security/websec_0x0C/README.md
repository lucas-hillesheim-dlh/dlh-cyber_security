# XSS

### Introduction

**"The most dangerous vulnerabilities are not the ones that crash systems, they're the ones that let attackers become the user."  Jeremiah Grossman**

Welcome to the Client-Side Exploitation Layer. In previous modules, you learned how to protect user data and sanitize inputs. Now, you will learn to think like an attacker who does not need to hack the server, they hack the browser instead.

**Before we start, make sure to:**

- Carefully read the concept page [Client-Side Exploitation](https://academy.dlh.lu/rltoken/VxUeCB0QhugvB9utZ4SXgQ)

How to use it:

* **The Goal**: You are a penetration tester hired to exploit NexusShop. Your objective is to capture FLAGS by chaining XSS attacks.
* **The Process**: Do not guess. Follow the 7-Step Attack Loop (Probe → Context → Confirm → Execute) to methodically find vulnerabilities.
* **Troubleshooting**: If your payloads fail, consult the Common Failure Modes table before asking for help.

### Resources

**Read or Watch:**

- [OWASP XSS Prevention Cheat Sheet](https://academy.dlh.lu/rltoken/T0SwzPLipNE2s-SZ6_rckg)
- [PortSwigger Web Security Academy - XSS](https://academy.dlh.lu/rltoken/1wqZgnpYkSdG5xMUkA-RrA)
- [LiveOverflow - XSS Explained (YouTube)](https://academy.dlh.lu/rltoken/apmueP7_tSdGaeKplwP2ZA)
- [Content Security Policy (CSP) - MDN](https://academy.dlh.lu/rltoken/XExx8oP-G-gTfmOM7CHh1w)
- [DOM-based XSS - OWASP](https://academy.dlh.lu/rltoken/rrkaD9Ep4kRcBa_ePqF5Hw)

**Tools Documentation:**
- [Browser Developer Tools](https://academy.dlh.lu/rltoken/HkbZ7MwczvFYr1cmhetQ0g)
- [Burp Suite - XSS Testing](https://academy.dlh.lu/rltoken/ud_1CWgTeVfkCPJ_jWlQ-w)
- [XSS Payload Lists](https://academy.dlh.lu/rltoken/T099S3bXcQXkTd31UkBZ1Q)

**Reference Materials:**
- [OWASP Testing Guide v4.2 - XSS](https://academy.dlh.lu/rltoken/FZc5d6WjZOASZHy_WVNi5w)
- [CWE-79: Improper Neutralization of Input During Web Page Generation](https://academy.dlh.lu/rltoken/V7t5vjUwSWa0ecWFhjptHQ)
- [HackerOne XSS Reports (Public)](https://academy.dlh.lu/rltoken/d-mQIo6t6oYpmLqekbXduA)

---
### Learning Objectives

By the end of this project, you will be able to explain to anyone, **without the help of Google**:

##### XSS Fundamentals

- Differentiate between Reflected, Stored, and DOM-based Cross-Site Scripting.
- Explain how unsanitized input leads to code execution and why output encoding differs from input validation.

##### Reflected XSS Techniques

- **Reflected**: Break out of HTML attributes and JavaScript contexts using URL parameters and filter evasion.
- **Stored**: Persist malicious scripts in user-generated content to harvest credentials and log keystrokes.
- **DOM-based**: Identify and exploit client-side sources (e.g., location.hash, postMessage) and sinks (e.g., innerHTML, eval).

##### Security Bypass Techniques

- Evade filters using case manipulation, encoding schemes, and Unicode normalization.
- Bypass Content Security Policy (CSP) by exploiting misconfigurations like unsafe-inline and JSONP endpoints.

##### Professional Skills

- Document findings, calculate business impact, and recommend effective mitigations within a formal penetration test report.

---

#### Requirements

##### Environment

- Modern web browser with Developer Tools (Chrome/Firefox recommended)
- Access to the NexusShop application at `http://web0x0c.hbtn`
- Access to the C2 Dashboard at `http://web0x0c.hbtn/attacker`

#### **Info**

#####  **Target machine**: `cyber_websec_0x0c`
```
$ sudo bash -c "echo  web0x0c.hbtn >> /etc/hosts"
```

##### Technical Requirements

- All attacks must be performed against the NexusShop application
- You must capture evidence (screenshots, payloads) for your report
- Flags must be submitted exactly as found (case-sensitive)
- Use realistic payloads that demonstrate actual impact, not just `alert(1)`

##### Professional Requirements

- Document each attack with: **Objective → Method → Evidence → Impact**
- Final report must include remediation recommendations for each vulnerability
- Analysis must demonstrate understanding of **WHY** each attack works, not just **HOW**

##### Ethics & Scope

- Only attack the designated lab environment
- All techniques learned here are **illegal without explicit written authorization**

---


#### Hint:

```

Press `F12` and keep `Console` and `Network` ready.

```
---
