# Ransomware Behavior Analysis & Defensive Correlation Framework

**Final Year Project | Bachelor of Computer Science (Cyber Security) (Hons), UNITEN | Grade: A**

## 📌 Project Overview
This project investigates the behavioral patterns of notorious ransomware families—specifically **WannaCry** and **CryptoLocker**—through controlled static and dynamic analysis. Based on the extracted multi-vector Indicators of Compromise (IOCs), a defensive framework featuring a **centralized correlation engine** was designed to map attack signatures across host and network layers while minimizing false positives.

---

## 🛠️ Analysis Environment & Tools
- **Virtualization & Isolation:** VirtualBox (Host-Only / Isolated Sandbox Network)
- **Static Analysis:** Detect It Easy (DIE), PEStudio, PEiD, BinText, FLOSS
- **Dynamic & Behavioral Monitoring:** Process monitoring, Registry tracking, File system activity logs
- **Network Traffic Analysis:** Wireshark

---

## 🔍 Methodology & Key Findings

### 1. Static Analysis
- Inspected Portable Executable (PE) headers, section entropy, imported DLLs/APIs, and packer signatures using **PEStudio**, **DIE**, and **PEiD**.
- Extracted embedded and obfuscated strings (e.g., hardcoded URLs, ransom note templates, and cryptographic API calls) using **BinText** and **FLOSS**.

### 2. Dynamic Analysis (Isolated Sandbox)
- **Process Activity:** Monitored suspicious child process creation, privilege escalation attempts, and shadow copy deletion commands (`vssadmin` / `wbadmin`).
- **Registry Persistence:** Identified unauthorized registry modifications under `Run` / `RunOnce` keys to maintain persistence across system reboots.
- **File System Behavior:** Observed rapid file enumeration, cryptographic encryption routines, and ransom note generation.
- **Network Anomalies:** Captured packet traces in **Wireshark** to detect kill-switch domain DNS queries, Command-and-Control (C2) communication attempts, and lateral movement scanning (e.g., SMB port 445).

### 3. Defensive Correlation Engine Design
- Designed a centralized correlation architecture that links host-level telemetry (process trees, registry writes, rapid file changes) with network-level anomalies.
- Improved detection accuracy by requiring multi-stage behavioral correlation rather than relying solely on single static hashes, reducing false positives in enterprise environments.

---

## 📂 Repository Contents
- `FYP_Report_Ransomware_Behavior_Analysis.pdf` – Full thesis / technical documentation *(update filename after upload)*
- `Presentation_Slides.pdf` – Final defense presentation deck *(optional)*
- `screenshots/` – Static analysis, sandbox execution, Wireshark captures, and framework architecture diagrams

---

## ⚠️ Disclaimer
All malware analysis was conducted strictly within an isolated, offline virtual sandbox for academic and defensive research purposes. No live malware binaries are hosted in this repository.
