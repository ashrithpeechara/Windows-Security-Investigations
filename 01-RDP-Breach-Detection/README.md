<h1 align="center">01 — RDP Breach Detection</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Investigation-RDP%20Breach-DC3545?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Focus-Authentication%20Analysis-6F42C1?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Category-SOC%20%7C%20DFIR-0A66C2?style=for-the-badge"/>
</p>

## 1. Investigation Overview

This investigation focuses on identifying suspicious authentication activity and analysing a simulated Remote Desktop Protocol (RDP) compromise.

The objective is to examine Windows Security Event Logs, identify failed and successful logons, determine the remote source IP address and extract relevant workstation information.

## 2. Scenario

A production server was exposed to remote access through RDP. An attacker is suspected of attempting to gain access using a weak Administrator password.

The investigation uses the provided Windows Security EVTX dataset to identify evidence of suspicious authentication activity.

## 3. Investigation Environment

| Component | Details |
|---|---|
| Log source | Windows Security Event Log |
| Evidence format | EVTX |
| Analysis tool | Windows Event Viewer |
| Investigation type | RDP breach detection |
| Dataset | RDP-Security.evtx |

## 4. Relevant Windows Event IDs

| Event ID | Description | Investigation purpose |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Investigate failed authentication |
| 4634 | Logon session ended | Examine session termination |
| 4647 | User initiated logoff | Identify user-initiated logoff |
| 4648 | Explicit credentials used | Investigate explicit credential usage |
| 4672 | Special privileges assigned | Identify privileged logon sessions |

**Important:** Event ID 4624 with Logon Type 10 indicates a RemoteInteractive logon, commonly associated with RDP.

## 5. Investigation Methodology

### Step 1 — Load the Evidence

The provided EVTX file was loaded into Windows Event Viewer.

Evidence file:

`RDP-Security.evtx`

### Step 2 — Identify Failed Logons

Filtered the Security log for Event ID `4625`.

The purpose was to identify failed authentication attempts and determine which accounts were targeted.

### Step 3 — Identify Successful RDP Logons

Filtered for Event ID `4624`.

Examined the Logon Type field to identify RemoteInteractive logons.

### Step 4 — Analyse Source Information

Reviewed relevant event fields, including:

- Target account
- Source IP address
- Workstation name
- Logon Type
- Authentication package
- Logon ID

### Step 5 — Correlate Authentication Activity

Compared relevant successful and failed authentication events to identify suspicious activity and supporting evidence.

## 6. Investigation Findings

| Investigation question | Finding |
|---|---|
| RDP source IP address | `203.205.34.107` |
| Workstation hostname identified in the challenge | `DESKTOP-QNBC4UU` |
| Most brute-forced account | Pending verification |

### Important Evidence Notes

- The RDP source IP was identified from a successful Event ID 4624 record with Logon Type 10.
- The hostname `DESKTOP-QNBC4UU` was identified from a separate authentication event.
- The workstation hostname and the RDP source IP should not be assumed to originate from the same event.
- The most targeted account has not yet been conclusively established through failed-logon aggregation.

## 7. Evidence Screenshots

The following screenshots document the investigation process and supporting evidence.

### Screenshot 01 — Event Overview
![Event Overview](screenshots/01-event-overview.png)

### Screenshot 02 — Failed Logon Analysis
![Failed Logon Analysis](screenshots/02-failed-logon-analysis.png)

### Screenshot 03 — RDP Source IP
![RDP Source IP](screenshots/03-rdp-source-ip.png)

### Screenshot 04 — Workstation Identification
![Workstation Identification](screenshots/04-workstation-identification.png)

## 8. Key Learning Outcomes

- Understanding Windows authentication telemetry.
- Identifying failed and successful logons.
- Recognising RDP authentication through Logon Type 10.
- Extracting source IP and workstation information.
- Understanding Windows Security Event IDs.
- Correlating authentication events during incident investigations.
- Documenting findings with evidence-based conclusions.

## 9. Conclusion

This investigation demonstrates how Windows Security Event Logs can support the identification and analysis of suspicious remote authentication activity.

By examining failed logons, successful RDP sessions and associated event fields, an investigator can extract useful indicators and build an evidence-based understanding of a potential security incident.

Further correlation is required to establish the most targeted account and complete the authentication timeline.

## 10. Disclaimer

This investigation was conducted for educational purposes using a simulated security incident and provided forensic log data.

The findings are limited to the available evidence and do not independently establish a real-world compromise.
