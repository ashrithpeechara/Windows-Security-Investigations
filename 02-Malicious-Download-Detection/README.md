<h1 align="center">02 — Malicious Download Detection</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Investigation-Malicious%20Download-DC3545?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Telemetry-Sysmon-00A4EF?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Focus-Threat%20Hunting-6F42C1?style=for-the-badge"/>
</p>

## 1. Investigation Overview

This investigation focuses on detecting suspicious file downloads, identifying disguised executables and analysing their execution using Sysmon telemetry.

The objective is to reconstruct the activity surrounding a simulated phishing-related download and identify the suspicious executable and its associated DNS activity.

## 2. Scenario

A user downloads an archive that appears to contain legitimate content. Following the download, a suspicious executable appears in the user's Pictures directory.

The investigation uses Sysmon logs to trace file creation, process execution and DNS query activity associated with the suspicious executable.

## 3. Investigation Environment

| Component | Details |
|---|---|
| Operating System | Windows |
| Log source | Sysmon Operational Log |
| Evidence format | EVTX |
| Analysis tool | Windows Event Viewer |
| Dataset | Phishing-Sysmon |
| Initial event inventory | 48 events |

## 4. Relevant Sysmon Event IDs

| Event ID | Description | Investigation purpose |
|---|---|---|
| 1 | Process Create | Identify suspicious executable execution |
| 2 | File creation time changed | Examine timestamp manipulation |
| 5 | Process Terminated | Identify process termination |
| 10 | Process Access | Investigate process interaction |
| 11 | File Create | Identify suspicious file creation |
| 13 | Registry Value Set | Examine registry modifications |
| 15 | File Create Stream Hash | Investigate alternate data streams |
| 22 | DNS Query | Identify queried domains |

## 5. Investigation Methodology

### Step 1 — Inspect Sysmon Events

Loaded the provided Sysmon dataset into Windows Event Viewer and reviewed the available event records.

### Step 2 — Identify File Creation Activity

Filtered Event ID 11 to investigate files created during the suspected download and execution sequence.

Identified:
- `top-cats.zip:Zone.Identifier`
- `best-cat.jpg.exe`

The Zone.Identifier entry is an alternate data stream associated with the downloaded archive.

### Step 3 — Investigate Process Execution

Filtered Event ID 1 and examined the suspicious executable.

Recorded process information:

| Field | Value |
|---|---|
| Image | `C:\Users\Administrator\Pictures\best-cat.jpg.exe` |
| Process ID | `5484` |
| Process GUID | `{c5d2b969-d0fa-682c-2b05-000000001801}` |
| Timestamp (UTC) | `2025-05-20 18:59:06.910` |

### Step 4 — Investigate DNS Activity

Filtered Event ID 22 and correlated the DNS event with the suspicious process.

| Field | Value |
|---|---|
| Process ID | `5484` |
| Process GUID | `{c5d2b969-d0fa-682c-2b05-000000001801}` |
| Image | `best-cat.jpg.exe` |
| Query Name | `rjj.store` |
| Query Status | `9003` |
| Query Results | Empty |
| Timestamp (UTC) | `2025-05-20 18:59:05.542` |

### Step 5 — Correlate the Evidence

Correlated process execution and DNS telemetry using the Process ID and Process GUID.

The DNS event and process creation event have different timestamps. The DNS query timestamp precedes the process creation timestamp by approximately 1.37 seconds.

This discrepancy is preserved in the investigation rather than assuming an event sequence that the timestamps do not establish.

## 6. Investigation Findings

| Investigation question | Finding |
|---|---|
| Downloaded archive | `top-cats.zip` |
| Extraction directory | `C:\Users\Administrator\Pictures` |
| Suspicious executable | `best-cat.jpg.exe` |
| Process ID | `5484` |
| Queried domain | `rjj.store` |

### Important Evidence Notes

- The `Zone.Identifier` stream is metadata associated with the downloaded archive, not a separate archive.
- The executable name uses a misleading image-like extension before the actual `.exe` extension.
- Sysmon Event ID 22 establishes that a DNS query was recorded for `rjj.store`.
- Query Status `9003` and empty Query Results do not establish successful DNS resolution.
- A DNS query alone does not establish a successful network connection.
- The timestamp discrepancy between the DNS and process creation events must be considered during timeline reconstruction.

## 7. Evidence Screenshots

The following screenshots document the original Sysmon investigation and event analysis.

### 01 — Phishing Sysmon Dataset
![Phishing Sysmon Dataset](screenshots/phishing_sysmon.png)

### 02 — Event Filtering
![Event Filtering](screenshots/after_filter.png)

### 03 — Process Creation (Event ID 1)
![Process Creation](screenshots/event_id_1.png)

### 04 — File Creation Analysis (Event ID 11)
![File Creation Level 1](screenshots/event_id_11_level1.png)

### 05 — File Creation Analysis (Event ID 11)
![File Creation Level 3](screenshots/event_id_11_level3.png)

### 06 — File Creation Analysis (Event ID 11)
![File Creation Level 4](screenshots/event_id_11_level4.png)

### 07 — DNS Query Analysis (Event ID 22)
![DNS Query Analysis](screenshots/event_id_22.png)

## 8. Key Learning Outcomes

- Analysing Sysmon file creation events.
- Understanding Windows Alternate Data Streams.
- Identifying disguised executable filenames.
- Investigating suspicious process execution.
- Correlating Process IDs and Process GUIDs.
- Analysing DNS query telemetry.
- Preserving timestamp discrepancies during forensic analysis.
- Distinguishing observed activity from conclusions that require additional evidence.

## 9. Conclusion

This investigation demonstrates how Sysmon telemetry can help trace suspicious downloads, identify executable files and investigate associated DNS activity.

By correlating file creation, process execution and DNS query events, an investigator can build an evidence-based account of suspicious endpoint activity.

The available evidence supports the identification of a suspicious executable and a DNS query attempt. It does not independently establish successful DNS resolution, command-and-control communication or a successful external connection.

## 10. Disclaimer

This investigation was conducted for educational purposes using a simulated scenario and provided forensic log data.

All findings are limited to the available evidence and should not be interpreted as confirmation of a real-world compromise.
