# A Robust Behavioral Framework for Ransomware Detection: Insights from WannaCry and CryptoLocker

**Final Year Project | Bachelor of Computer Science (Cyber Security) (Hons.), Universiti Tenaga Nasional (UNITEN)**

## 📌 Project Overview
Traditional signature-based defenses struggle to detect polymorphic and obfuscated ransomware variants. This research investigates the behavioral patterns of two high-impact ransomware families—**CryptoLocker** (asymmetric C2-dependent) and **WannaCry** (worm-like self-propagating)—through hybrid reverse engineering (static and dynamic analysis) in an isolated virtual environment. Validated by academic and industry experts, the findings were synthesized into **Framework 2.0**, a parallel behavioral detection architecture powered by a **Centralized Correlation Engine** to intercept ransomware at critical pre-encryption choke points while minimizing false positives.

---

## 🛠️ Analysis Environment & Instrumentation Tools
- **Virtualization & Isolation:** Oracle VM VirtualBox (Windows 7 Victim VM & Kali Linux Analysis Server on an isolated Host-Only network)
- **Static Analysis (Pre-Execution):** Detect It Easy (DIE v3.21), PEStudio (v9.61), GNU Strings
- **Dynamic & Behavioral Monitoring:** Process Monitor (Procmon), Process Hacker, RegShot
- **Network Traffic & Sinkholing:** Wireshark, INetSim (DNS/HTTP Network Sinkhole)

---

## 🔍 Methodology & Key Findings

### 1. Static Artifact Extraction
- **CryptoLocker:** Identified as a .NET (C#) binary packed with **Confuser 1.9.0.0** (entropy `6.97`–`6.99`) masquerading as `Microsoft Windows Auto Update.exe` with `requireAdministrator` privileges. Static string extraction returned null due to code obfuscation.
- **WannaCry:** Identified as a native C++ **dropper** masquerading as `diskpart.exe`, concealing a heavily compressed **PKZIP** payload inside its `.rsrc` section (entropy `7.99`) that evaded static string extraction for its Kill-Switch URL.

### 2. Dynamic Behavioral Monitoring (Isolated Sandbox)
- **C2 Dependency & Key Exchange Choke Point (CryptoLocker):** Captured persistence via `HKCU\...\Run` and `RunOnce` pointing to a randomized executable in `%AppData%\Roaming`, alongside binary self-deletion (`PendingFileRenameOperations`). Using **INetSim** to sinkhole outbound DNS/HTTP requests forced CryptoLocker to save a fake HTML response as its RSA public key, completely halting file encryption.
- **System Sabotage & Worm Propagation (WannaCry):** With INetSim disabled to bypass the Kill-Switch domain check, WannaCry silently executed `cmd.exe /c vssadmin delete shadows /all /quiet` to destroy backups, performed high-velocity `SetRenameInformationFile` operations appending `.WNCRY`, and flooded **TCP Port 445 (SMB)** to propagate across shared network folders.

### 3. Framework 2.0 Architecture & Expert Validation
- Evaluated the initial sequential model (*Framework 1.0*) with **4 domain experts** (2 UNITEN lecturers and 2 IT industry practitioners) and refined it into a **parallel processing architecture (*Framework 2.0*)** comprising four real-time interceptors:
  1. **Outbound Traffic Interceptor:** Blocks unsolicited DNS/HTTP C2 key-exchange requests.
  2. **VSS Process Monitor:** Locks Volume Shadow Copy pathways and blocks unauthorized `Run` registry persistence.
  3. **High-I/O File Analyzer:** Detects anomalous kernel-level `SetRenameInformationFile` velocity spikes.
  4. **SMB Traffic Interceptor:** Applies micro-segmentation to contain abnormal Port 445 worm scanning.
- **Centralized Correlation Engine:** Aggregates multi-vector telemetry into a unified risk score before executing containment (process termination and network isolation), preventing false positives during routine tasks like cloud syncing or file compression.

---

## 📂 Repository Contents
- `Report_FYP_FAHMI_CS01084282.pdf` – Complete Final Year Project thesis, empirical logs, framework architecture, and expert evaluation results
- `Slides Presentation FYP_Degree_Fahmi.pdf` – Final defense presentation deck summarizing methodology, lab findings, and Framework 2.0

---

## ⚠️ Disclaimer
All malware analysis was conducted strictly within an isolated, offline virtual sandbox using academic research samples (*theZoo*) for defensive cybersecurity research. No live malware binaries are hosted in this repository.
