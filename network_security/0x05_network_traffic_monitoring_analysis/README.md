# Network Traffic Monitoring & Analysis

# Introduction

This project-based module explores how network traffic is captured, filtered, and analyzed in a cybersecurity context. You will work with real packet capture (PCAP) files using industry-standard tools  Wireshark and tcpdump  to identify protocols, detect anomalies, reconstruct TCP streams, and investigate potential attacks. Working directly on Kali Linux, you'll gain hands-on experience that mirrors real-world Security Operations Center (SOC) analyst workflows, from basic packet inspection to identifying malicious RDP brute-force attempts.

**Why It Matters**

Network Traffic Analysis (NTA) is a core skill for every cybersecurity professional. Attackers cannot fully hide their activity at the network layer  traffic analysis lets defenders detect intrusions, data exfiltration, C2 communications, lateral movement, and protocol abuse. Whether you work in SOC, incident response, penetration testing, or forensics, the ability to read and interpret packet captures is non-negotiable.

**Resources**

Read The Concept Page

[Network Traffic Analysis](https://academy.dlh.lu/rltoken/LAhmUVOmDRvSgn_XeV9bYw)

[Wireshark & tcpdump](https://academy.dlh.lu/rltoken/k1Bely1BAPdPQEdjuvM6aw)

# Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, without the help of Google:

**Network Traffic Analysis:**

* What is packet capture and why is it important?
* How does Wireshark display and dissect network packets?
* What is the difference between capture filters and display filters?
* How do you follow TCP streams in Wireshark?
* What is tcpdump and when should you use it over Wireshark?
* How do you construct effective tcpdump filter expressions?
* What are common indicators of network anomalies?
* How can you identify unauthorized connections in packet captures?
* What tools does Wireshark provide for traffic statistics?
* How do you analyze DNS queries in network traffic?
* What are best practices for capturing network traffic?
* How does encryption affect traffic analysis?

**Requirements**

**General**

* All your files will be run on Kali Linux
* Allowed editors: vi, vim, emacs
* The first line of all your files should be exactly #!/bin/bash.
* All your files should end with a new line.
* You are not allowed to use backticks, &&, || or ;.

**Info**

* Target machine: **`cyber_netsec_0x05`**
