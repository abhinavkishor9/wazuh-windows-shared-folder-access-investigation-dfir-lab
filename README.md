# wazuh-windows-shared-folder-access-investigation-dfir-lab
## Overview

This Digital Forensics and Incident Response (DFIR) lab demonstrates how Windows shared folder access can be investigated using native Windows Security logs and Wazuh.

Unlike Sysmon-based investigations, this lab relies entirely on Windows Security Event Logs, Event Viewer, PowerShell, Windows File Sharing, and Wazuh Discover to reconstruct network share access activity.

The investigation also demonstrates how Windows records network share access through Security Event IDs 5140 and 5145 and how analysts validate event collection before performing SIEM analysis.

---

# Executive Summary

This investigation focused on analyzing Windows shared folder access using native Windows Security logging and Wazuh.

The investigation included:

- Creating and sharing a Windows folder
- Accessing the shared folder
- Investigating Security Event IDs 5140 and 5145
- Validating events using Event Viewer
- Verifying events using PowerShell
- Searching events in Wazuh Discover
- Confirming successful event ingestion
- Correlating Windows and Wazuh evidence

The investigation emphasizes structured DFIR methodology by validating endpoint evidence before relying solely on SIEM results.

---

# Learning Objectives

- Understand Windows shared folder auditing.
- Investigate Windows network share access.
- Validate Security events using Event Viewer.
- Verify events using PowerShell.
- Investigate shared folder activity using Wazuh Discover.
- Confirm successful log ingestion.
- Reconstruct a network share access timeline.

---

# Skills Demonstrated

- Windows DFIR Investigation
- Windows Security Log Analysis
- Windows Shared Folder Investigation
- Event Viewer Analysis
- PowerShell Event Validation
- Wazuh Discover Investigation
- Windows Event Correlation
- Timeline Reconstruction
- Digital Evidence Documentation
- DFIR Troubleshooting
- MITRE ATT&CK Mapping

---

# Tools Used

- Wazuh Dashboard (Discover)
- Windows Event Viewer
- Windows PowerShell
- Windows File Sharing
- Windows Security Event Log
- Wazuh Agent

---

# Lab Environment

| Component | Details |
|-----------|---------|
| SIEM | Wazuh 4.12 |
| Endpoint | Windows 11 Pro |
| Server | Oracle Linux 9 |
| Investigation Type | Windows DFIR |
| Event Source | Windows Security Log |
| Sysmon | Not Used |

---

# Investigation Scenario

A Windows shared folder was created and accessed.

As the DFIR analyst, the objectives were to determine:

- Which shared resource was accessed
- Which user accessed the share
- Whether Windows generated Security events
- Whether Wazuh collected the activity
- How the access timeline could be reconstructed

---

# Investigation Workflow

1. Verify Wazuh agent connectivity.
2. Enable File Share auditing.
3. Create and share a Windows folder.
4. Access the shared folder.
5. Review Windows Security logs.
6. Validate events using PowerShell.
7. Investigate activity using Wazuh Discover.
8. Confirm event ingestion.
9. Correlate investigative findings.

---

# MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---------|-----------|----|
| Lateral Movement | SMB/Windows Admin Shares | T1021.002 |
| Collection | Data from Network Shared Drive | T1039 |

### Why Shared Folder Investigations Matter

Windows shared folders are frequently used for administrative collaboration, but they are also commonly abused during lateral movement, internal reconnaissance, and data collection. Monitoring network share access enables analysts to distinguish legitimate administrative activity from potentially malicious behavior.

---

# Evidence Collected

- Shared Folder Configuration
- Windows Security Event Log
- Event Viewer
- PowerShell Validation
- Wazuh Discover
- archives.json (ingestion verification)

---

# Evidence Correlation

| Evidence Source | Information Obtained | Investigation Value |
|-----------------|---------------------|--------------------|
| Shared Folder | Share configuration | Investigation baseline |
| Event Viewer | Security Events 5140 & 5145 | Primary evidence |
| PowerShell | Event validation | Independent verification |
| Wazuh Discover | Collected events | SIEM validation |

---

# Investigation Findings

- File Share auditing was enabled successfully.
- A Windows shared folder was created and accessed.
- Windows generated Security Event IDs 5140 and 5145.
- Event generation was validated using Event Viewer and PowerShell.
- Wazuh successfully collected the network share access events.
- The investigation successfully reconstructed the shared folder access timeline.

---

# Key Takeaways

- Windows Security logs provide valuable evidence for network share investigations.
- Event IDs 5140 and 5145 are essential for monitoring shared folder activity.
- Event Viewer and PowerShell should always validate Windows event generation.
- Wazuh Discover centralizes network share investigation.
- Correlating multiple evidence sources improves DFIR accuracy.

---
