# Threat Modeling Fundamentals

# Introduction

This module teaches the fundamentals of threat modeling, guiding you through the process of identifying potential vulnerabilities, assessing their impact, and designing defenses proactively. You will learn to map out attack scenarios, evaluate risks, and prioritize mitigations in a structured way. By applying these concepts, you gain practical skills to anticipate threats and protect systems before they are exploited in real-world scenarios.

## Why This Matters

In real-world web applications, attackers actively look for weaknesses such as file upload flaws or misconfigured authentication. Threat modeling equips you to anticipate these attacks, identify critical assets, and prioritize defenses before a breach occurs. For instance, analyzing a banking platform’s file upload feature can reveal how attackers might exploit it to gain unauthorized access. By mapping threats and assessing risk, you learn to think like an attacker while implementing targeted, effective security measures.

<img src="https://binmile.com/wp-content/uploads/2023/05/Threat-Modeling-process.png" />

## Resources

### Concepts: 

- [Threat modeling fundamentals](https://academy.dlh.lu/rltoken/SCRhwKbHGviTGfi5ZBimCA)

- [Threat Model Template](https://academy.dlh.lu/rltoken/Nif0acYYXyk1WOy_zrUPLA)


###  Read or watch:

* [What is threat modeling?](https://academy.dlh.lu/rltoken/m0pfkDGdgRjR2GqwHi76SA)

* [Threat Modeling Cheat Sheet](https://academy.dlh.lu/rltoken/1ZESg9UBbul0Rz0cl-r9lQ)

* [Threat Modeling Process](https://academy.dlh.lu/rltoken/1OmOzBIYis_fwRG0chYcxQ)

* [Threat modeling methods and tools](https://academy.dlh.lu/rltoken/TQdE7Bz-dGTp8SHFg2wiyw)

* [Learn Threat Modeling with microsoft](https://academy.dlh.lu/rltoken/nFNX2tEIOl39DV0kUIRiwQ)

* [NIST SP 800-30: Risk Management Guide](https://academy.dlh.lu/rltoken/WnalEpMFvDqEyXaaP52oKQ)

* [Microsoft SDL: Trust Boundaries](https://academy.dlh.lu/rltoken/LtXFNHRKgsFjoit3EZo_PA)

* [Threat Intelligence in Cybersecurity](https://academy.dlh.lu/rltoken/Nxk9hHbgVTXNdhH3GPZY6w)


**Methodologies Deep Dive:**

* [STRIDE Methodology Explained](https://academy.dlh.lu/rltoken/Z2AKz37yStgtZP2uW3oX0Q)

* [DREAD Risk Assessment](https://academy.dlh.lu/rltoken/b0yMIA77dlxRux5rGx9FJA)

* [PASTA Process Overview](https://academy.dlh.lu/rltoken/xUPZd79ibnRGsHfegZYTvg)

* [OCTAVE Methodology](https://academy.dlh.lu/rltoken/6FH-JAxVEd2c-T3ybk7Dng)

**Optional but Recommended:**

* [Threat Modeling: Designing for Security by Adam Shostack](https://academy.dlh.lu/rltoken/pAfeVQs3UI1l8NZ63yaiuA)

* [Security Engineering by Ross Anderson - FREE](https://academy.dlh.lu/rltoken/ByT70t6WF8fZqm-CPctuZQ)


### Threat Modeling Frameworks:

* [ OWASP Threat Modeling](https://academy.dlh.lu/rltoken/POqDZwqZeFExXa4OTVQspQ)

* [The Microsoft Threat Modeling Tool ](https://academy.dlh.lu/rltoken/mmypKLHjNXCcoWecU9oxVQ)

### Reference Materials:

* [MITRE ATT&CK Framework-Threat actor tactics and techniques](https://academy.dlh.lu/rltoken/zW41gl9IPqsBssDIH0IJqg)

* [NIST Cybersecurity-Standards and guidelines](https://academy.dlh.lu/rltoken/lIWYSc05YkuezW_6rcf2YQ)

* [CWE (Common Weakness Enumeration)](https://academy.dlh.lu/rltoken/-J51Zq0VK3CxAfAReizgdw)

* [CVE (Common Vulnerabilities and Exposures)](https://academy.dlh.lu/rltoken/xb4It4B2MBOy4O5-TMzcNw)


### Tools:

**Diagramming & Visualization:**

* [Draw.io](https://academy.dlh.lu/rltoken/fWjIPZUfPr36o4V4CQLj-Q)

* [Mermaid](https://academy.dlh.lu/rltoken/6VhFBZ2Rc13NnCMHcWYTQw)

* [OWASP Threat Dragon ](https://academy.dlh.lu/rltoken/I-_wuxKk3DSxh2SQGuKm6g)

* [GitHub Threat Dragon](https://academy.dlh.lu/rltoken/pQ432M3xSDzq-Vw5FfjS8w)

**Security Testing Tools (for validation):**

* [OWASP ZAP: Web application security scanner](https://academy.dlh.lu/rltoken/0uSJRsIgop7o6b1uVaOuWg)

* [Burp Suite Community: Web security testing](https://academy.dlh.lu/rltoken/5U5a76S8UKRBbj-eZMRkIw)

* [Nessus Essentials: Vulnerability scanner ](https://academy.dlh.lu/rltoken/P-dEL-zaoisj1w-_lcAE3w)

* [Metasploit Framework: Penetration testing ](https://academy.dlh.lu/rltoken/dDuOtua6KrERT5kZJoSfng)

* [Wireshark: Network protocol analyzer](https://academy.dlh.lu/rltoken/4KL3Jzzt0fR5UxTs04cc9g)

* [SQLMap: SQL injection testing](https://academy.dlh.lu/rltoken/HRhlxB95U_CcVjqaFX5_ng)


### Additional Threat Modeling Tools


| Tool | Type | Cost | Platform | Best Use Case |
|------|------|------|----------|---------------|
| IriusRisk | Commercial | Paid | Web | Enterprise, automated threat modeling |
| ThreatModeler | Commercial | Paid | Web | Large organizations, compliance focus |
| Threagile | Open-source | Free | CLI | DevSecOps, code-based threat models |
| PyTM | Open-source | Free | Python | Programmatic threat modeling |
| Cairis | Open-source | Free | Web | Research, academic projects |
| SD Elements | Commercial | Paid | Web | Secure development lifecycle |

## Learning Objectives
At the end of this project, you are expected to be able to [explain to anyone](https://academy.dlh.lu/rltoken/TyIjyWQtfu7yk-ovsTEETA), **without the help of Google**:

* Explain the CIA Triad and why it matters in cybersecurity
* Distinguish between assets, threats, vulnerabilities, and risks
* Identify trust boundaries in system architectures
* Calculate basic risk scores using industry-standard methods
* Apply STRIDE methodology to analyze system components
* Use DREAD scoring to prioritize security threats
* Understand PASTA process fundamentals for risk-centric threat analysis
* Create a prioritized threat list for remediation
* Propose specific, actionable mitigations for identified threats
* Follow a structured steps threat modeling process


## Requirements
### General

**Documentation Standards:**

* Each threat analysis must include: description, attack scenario, impact, likelihood, and mitigation
* All risk scores must be calculated using the DREAD methodology (formula provided in tasks)
* Citations and references must be included when using external resources
* Use proper markdown syntax for tables, lists, and code blocks
* Include visual diagrams for all architecture and trust boundary analyses

**Quality Standards:**

* All threat descriptions must include realistic attack scenarios
* Mitigations must be specific and actionable (avoid generic recommendations like "improve security")
* Risk calculations must show your work (include formulas and reasoning)
* All analyses must consider real-world constraints (budget, resources, time)
* Professional language and presentation (suitable for executive stakeholders)
