# Investigation Notes

## Lab Summary

This investigation focused on analyzing Windows shared folder access using native Windows Security logs and Wazuh Discover.

The investigation reconstructed shared folder activity by correlating Windows File Sharing, Event Viewer, PowerShell, and Wazuh while validating Security Event IDs 5140 and 5145.

---

## Analyst Methodology

1. Verify Wazuh agent connectivity.
2. Enable File Share auditing.
3. Create a shared folder.
4. Access the shared folder.
5. Review Windows Security logs.
6. Validate events using Event Viewer.
7. Verify events using PowerShell.
8. Search Wazuh Discover.
9. Confirm event ingestion.
10. Correlate evidence.
11. Document findings.

---

## Investigation Scenario

A Windows shared folder was created and accessed.

The investigation aimed to determine:

- Which share was accessed.
- Which user performed the access.
- Whether Windows generated Security events.
- Whether Wazuh collected the activity.
- How the activity could be reconstructed.

---

## Evidence Collected

### Evidence 1 – Shared Folder

Collected:

- Shared folder configuration

Finding:

Established investigation baseline.

---

### Evidence 2 – Event Viewer

Collected:

- Security Event IDs 5140 and 5145

Finding:

Confirmed successful shared folder access.

---

### Evidence 3 – PowerShell Validation

Command Used

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=5140,5145
} -MaxEvents 20
```

Finding:

Validated Windows Security events independently.

---

### Evidence 4 – Wazuh Discover

Collected:

- Security Event IDs 5140 and 5145

Finding:

Confirmed successful event collection.

---

## DFIR Analysis

The investigation demonstrated how Windows Security logs can reconstruct shared folder access without requiring Sysmon.

By correlating Event Viewer, PowerShell, and Wazuh Discover, the investigation successfully validated user access to a shared resource.

---

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|---------|-----------|----|
| Lateral Movement | SMB/Windows Admin Shares | T1021.002 |
| Collection | Data from Network Shared Drive | T1039 |

---

## Analyst Observations

- Event IDs 5140 and 5145 provide valuable network share evidence.
- Event Viewer remains the authoritative Windows source.
- PowerShell provides rapid validation.
- Wazuh successfully collected Windows Security events.
- Multiple evidence sources improve investigation confidence.

---

## Conclusion

The investigation demonstrated how Windows shared folder access can be reconstructed using native Windows Security logs and Wazuh Discover while emphasizing structured validation, evidence correlation, and centralized SIEM analysis.
