# Access Persistence Techniques

1<img src="https://hadess.io/wp-content/uploads/2023/11/windows-persistence.png" style="width: min(100%, 600px);" />

## Introduction

Gaining initial access to a system is often fleeting; persistence makes it permanent. In the lifecycle of a cyber attack, maintaining a foothold is critical for long-term engagement, allowing attackers to survive reboots, retain control, and stage further operations. This project delves into the art of Windows Persistence, exploring how adversaries embed themselves deep within the operating system. You will manipulate benign system features—such as the Startup folder, Registry keys, and WMI subscriptions to turn a compromised machine into a permanent asset, understanding that true control means ensuring access never ends.

## Context

You have successfully compromised a Windows workstation within a target network. However, your current foothold is fragile; a system restart or a user logoff could sever your connection instantly. Your mission is to establish robust persistence mechanisms that survive reboots and maintain access regardless of user activity. Using the provided environment, you will transition from temporary access to permanent residency, testing various techniques from simple Startup folder modifications to complex WMI event subscriptions. You must document the efficacy and stealth of each method, ensuring that once you are in, you stay in.

## Resources
### Read or Watch:

 - [MITRE ATT&CK - Persistence](https://academy.dlh.lu/rltoken/CvDRqNPcb8fG6XRl51n65A)
 - [Windows Internals Book](https://academy.dlh.lu/rltoken/p15reakf7UawE5ihE-CHZg)
 - [The Art of Memory Forensics](https://academy.dlh.lu/rltoken/9E7iOoapsORSU7a-vtdMSg)
 - [Windows Red Team Persistence Techniques](https://academy.dlh.lu/rltoken/YTYpx_Dn0sR78G9nXes-eQ)
 - [What is the Startup Folder?](https://academy.dlh.lu/rltoken/DqKGmti-FFz3Y58ulGpIWQ)
 - [Introduction to the Windows Startup Folder](https://academy.dlh.lu/rltoken/SN4hVtoiFWSjOgZ-TRQMyQ)
 - [How to Clean an Infected Computer](https://academy.dlh.lu/rltoken/yXQ6sbqmQuDYd-TgIRSqRg)
 - [Autoruns for Windows](https://academy.dlh.lu/rltoken/QkFG9neBh0X7VZ8PFAW0Qw)
  
## Learning Objectives

At the end of this project, you are expected to be able to  [explain to anyone](https://academy.dlh.lu/rltoken/9AtDwJr_9xtIxcZFfFH--w),  **without the help of Google**:

- What Windows persistence is and why it’s important in cybersecurity.
- The different techniques used to establish persistence on a Windows system.
- How to utilize the Startup folder, registry keys, and scheduled tasks for persistence.
- The risks associated with DLL hijacking and how to mitigate them.
- How to leverage WMI for executing malicious code based on system events.
- The significance of using BITS jobs for downloading malicious payloads.

## Requirements
### General

- Allowed tools: Metasploit, PowerShell, Cobalt Strike.
- All scripts should be tested in ..... (vm)
- Documentation for each persistence technique must be included in a README.md file.
- Ensure all scripts are executable and compatible with the target operating system.
- You must use descriptive comments in your code to explain each step of the process.
- All files related to your project should be organized in a dedicated project directory.
- Make sure to follow ethical guidelines and have permission to test on any target systems.-
- All scripts must be checked for security best practices before execution.
- Ensure you provide detailed output for each persistence method tested, saving results in a results.md file.
- You are not allowed to use hardcoded credentials; utilize environment variables or secure storage methods instead.


**Virtual Machine (VM)**: [VM](https://cdn.hbtn.io/iso/updated-access-persistance-techniques/access-persistence.zip)

**The password for the student account is : `Student`**

**The password for the SuperAdministrator  account is : `Root@123`**
