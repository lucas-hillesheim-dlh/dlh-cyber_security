# Adversary Simulation Planning

### Description

Adversary Simulation is a threat-informed, behavior-driven methodology that emulates the precise tactics of a specific threat actor to evaluate whether a Blue Team can detect and respond effectively unlike traditional penetration testing, which focuses on finding as many vulnerabilities as possible.
This project uses the [ MITRE ATT&CK](https://academy.dlh.lu/rltoken/6G8_83mY-N971VDPhRpEtA) framework and [NIST SP 800-115](https://academy.dlh.lu/rltoken/wwk9glUcbnYZz3DVxDYfEw) to build a complete adversary simulation plan targeting **FIN7**, a financially motivated threat group known for attacks on retail, hospitality, and financial sectors.

### Project Context

You are the **Red Team Lead** for a financial institution that wants to know whether their Blue Team can detect FIN7's specific behaviors not a generic vulnerability scan. Your mission covers the full engagement lifecycle: threat profiling, emulation planning, atomic testing, OSINT awareness, OpSec, metrics, and Purple Team reporting.

### Resources

**Read or watch:**

For this project, we expect you to look at this concept:

* [OpSec Handbook: Adversary Simulation Planning](https://academy.dlh.lu/rltoken/jhU0CeTBdYQKguSJUjw72g)

**References**:

* [MITRE ATT&CK](https://academy.dlh.lu/rltoken/6G8_83mY-N971VDPhRpEtA)
* [FIN7 Group Page](https://academy.dlh.lu/rltoken/HqIcM7_A8jEgFkO1X379jg)
* [Atomic Red Team](https://academy.dlh.lu/rltoken/yOhSbgSKWZJgtn_fIplwsw)
* [NIST SP 800-115](https://academy.dlh.lu/rltoken/wwk9glUcbnYZz3DVxDYfEw)

### Learning Objectives

At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/i55ZY2peqRrmpuRUvbOfDA), without the help of Google:

* What **Threat-Informed Defense** is and how it differs from standard penetration testing
* How to **profile a threat actor** and map them to a target industry
* How to translate threat intelligence into **MITRE ATT&CK TTP mappings**
* How **Atomic Testing** validates individual detection and response controls
* Why **Rules of Engagement (RoE)** and de-confliction procedures are critical
* How to apply **OSINT techniques** in a red team planning context
* How to assess your own **operational security (OpSec)** as a red teamer
* How to calculate and interpret **Detection Rate, MTTD**, and **ATT&CK Coverage**
* How to produce a professional **Purple Team exercise report**

### Requirements

#### General

-   Allowed editors:  `vi`,  `vim`,  `emacs`.
-   All your files should end with a new line ([Why?](https://academy.dlh.lu/rltoken/p8QA-NTZy7GkFsTd6fzG9A))
-   The first line of all your files should be exactly  `#!/bin/bash`.
-   A  `README.md`  file, at the root of the folder of the project, is mandatory
-   All your files must be executable
-   All scripts must pass `ShellCheck` validation without errors.
