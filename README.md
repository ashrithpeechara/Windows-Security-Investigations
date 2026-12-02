<h1 align="center">Windows Security Investigations</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Focus-SOC%20%7C%20DFIR-0A66C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Telemetry-Sysmon-00A4EF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Analysis-Event%20Logs-6C3483?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3000&pause=1000&color=00A4EF&center=true&vCenter=true&width=750&lines=Windows+Endpoint+Security+Investigations;Threat+Hunting+%7C+Sysmon+Analysis;Digital+Forensics+%7C+Incident+Response" />
</p>

A hands-on cybersecurity investigation repository focused on analysing Windows endpoint security events, investigating suspicious activities, detecting malware execution and reconstructing attack timelines using Windows Event Viewer and Sysmon.

This repository documents practical SOC and DFIR investigations through event analysis, evidence correlation, technical findings and structured reporting.

---

## 🎯 Objectives

- Understand Windows event logging and endpoint telemetry.
- Investigate authentication activities and suspicious logon behaviour.
- Analyse Windows Security Event IDs and Sysmon events.
- Identify suspicious process execution and file activity.
- Investigate malicious downloads and executable delivery techniques.
- Detect malware propagation through removable USB media.
- Correlate events using timestamps, Process IDs and Process GUIDs.
- Reconstruct attack timelines from endpoint evidence.
- Develop structured security investigation reports.

---

## 🛠️ Investigation Environment

<p>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" />
  <img src="https://img.shields.io/badge/Sysmon-00A4EF?style=flat-square" />
  <img src="https://img.shields.io/badge/Event%20Viewer-0078D6?style=flat-square" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" />
</p>

| Component | Technology |
|---|---|
| Operating System | Microsoft Windows |
| Log Analysis | Windows Event Viewer |
| Endpoint Telemetry | Microsoft Sysinternals Sysmon |
| Log Format | EVTX |
| Analysis | Event filtering and correlation |
| Documentation | Markdown and GitHub |

---

## 🔍 Practical Investigations

### 01. RDP Breach Detection

**Focus:** Authentication monitoring and Remote Desktop Protocol security.

Investigating a simulated RDP compromise involving exposed remote access and weak credentials.

**Investigation areas:**
- Failed authentication attempts.
- Successful remote interactive logons.
- Source IP identification.
- Workstation name analysis.
- Authentication event correlation.

**Windows Event IDs:** `4624`, `4625`, `4634`, `4647`, `4648`, `4672`.

**Recorded findings:**
- RDP source IP: `203.205.34.107`
- Workstation name: `DESKTOP-QNBC4UU`
- Most targeted account: Pending verification.

---

### 02. Malicious Download Detection

**Focus:** Phishing attachments, suspicious downloads and malware execution.

Investigating a simulated phishing attack involving a downloaded archive containing a disguised executable.

**Investigation areas:**
- Browser download activity.
- Alternate Data Stream analysis.
- Double-extension executable detection.
- Suspicious process execution.
- DNS query investigation.
- Process GUID correlation.

**Sysmon Event IDs:** `1`, `2`, `5`, `10`, `11`, `13`, `15`, `22`.

**Recorded findings:**
- Downloaded archive: `top-cats.zip`
- Extraction directory: `C:\Users\Administrator\Pictures`
- Suspicious executable: `best-cat.jpg.exe`
- Malware Process ID: `5484`
- DNS query: `rjj.store`

---

### 03. USB Malware Detection and Propagation

**Focus:** Removable media threats and malware propagation.

Investigating a simulated USB malware delivery scenario in which an executable launched from one removable drive creates files on the host and another USB device.

**Investigation areas:**
- Executable launch from removable media.
- Suspicious file creation.
- Process identification and correlation.
- Removable drive activity.
- USB-to-USB propagation evidence.

**Sysmon Event IDs:** `1`, `10`, `11`, `13`, `22`.

**Recorded findings:**
- Initial USB executable: `E:\Open Sandisk 4GB USB.exe`
- Malware Process ID: `1108`
- Dropped file: `C:\Users\Public\Documents\winupdate.exe`
- Propagation destination: `F:`
- Destination file: `F:\Open Data Traveler 32 GB USB.exe`

---

## 📚 Windows Event ID Reference

### Windows Security Events

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logon session ended |
| 4647 | User initiated logoff |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned |

### Sysmon Events

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 2 | File creation time changed |
| 5 | Process terminated |
| 10 | Process accessed |
| 11 | File created |
| 12 | Registry object added/deleted |
| 13 | Registry value set |
| 15 | File stream created |
| 22 | DNS query |

*Event IDs must always be interpreted alongside their provider, event fields and surrounding activity.*

---

## 🔬 Investigation Methodology

Each practical investigation follows a structured approach:

1. **Understand the scenario** — Identify the suspected attack technique and investigation objectives.
2. **Identify telemetry sources** — Determine which Windows logs and Sysmon events can provide relevant evidence.
3. **Filter events** — Create custom views to organise relevant event records.
4. **Examine event details** — Analyse timestamps, process information, account details, file paths and network indicators.
5. **Correlate evidence** — Connect related events using Process GUIDs, Process IDs, timestamps and other available identifiers.
6. **Reconstruct the timeline** — Establish the sequence of activities supported by available evidence.
7. **Document findings** — Record observations, technical analysis, conclusions and limitations.

---

## 📈 Investigation Workflow

```mermaid
flowchart TD
    A[Security Event or Alert] --> B[Identify Relevant Event IDs]
    B --> C[Collect Endpoint Evidence]
    C --> D[Analyse Event Fields]
    D --> E[Correlate Related Events]
    E --> F[Reconstruct Attack Timeline]
    F --> G[Document Findings]
    G --> H[Final Investigation Report]
```

---

## 🧠 Skills Developed

<p>
  <img src="https://img.shields.io/badge/Windows%20Event%20Analysis-0078D6?style=flat-square" />
  <img src="https://img.shields.io/badge/Sysmon%20Analysis-00A4EF?style=flat-square" />
  <img src="https://img.shields.io/badge/Threat%20Hunting-DC3545?style=flat-square" />
  <img src="https://img.shields.io/badge/DFIR-6F42C1?style=flat-square" />
  <img src="https://img.shields.io/badge/Incident%20Response-198754?style=flat-square" />
</p>

- Windows endpoint monitoring.
- SOC alert investigation.
- Authentication analysis.
- Sysmon telemetry analysis.
- Threat hunting.
- Malware execution investigation.
- Digital forensic evidence interpretation.
- Incident timeline reconstruction.
- Security investigation reporting.

---

## ⚠️ Disclaimer

This repository contains educational cybersecurity investigations conducted in controlled lab environments using simulated scenarios and provided forensic log datasets.

The findings represent analysis of the available evidence and should not be interpreted as confirmation of real-world compromise unless independently established.

All investigations are intended for defensive security research, learning and professional development.

---

<p align="center">
  <b>Continuous Learning • Evidence-Based Investigation • Defensive Security</b>
</p>
