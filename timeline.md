# Investigation Timeline

| Time | Activity | Evidence |
|------|----------|----------|
| 09:00 | Verified Wazuh agent connectivity | agent_control |
| 09:05 | Enabled File Share auditing | Local Security Policy |
| 09:10 | Created and shared Windows folder | File Sharing |
| 09:15 | Accessed the shared folder | Windows Explorer |
| 09:20 | Reviewed Security Event IDs 5140 and 5145 | Event Viewer |
| 09:25 | Validated events using PowerShell | Get-WinEvent |
| 09:30 | Confirmed Wazuh agent status | agent_control |
| 09:35 | Verified event ingestion | archives.json |
| 09:40 | Investigated Wazuh Discover | Discover |
| 09:45 | Correlated findings | Documentation |

---

# Investigation Flow

Investigation Started

↓

Verified Agent Health

↓

Enabled File Share Auditing

↓

Created Shared Folder

↓

Accessed Shared Folder

↓

Reviewed Event Viewer

↓

Validated Using PowerShell

↓

Confirmed Event Ingestion

↓

Investigated Wazuh Discover

↓

Correlated Evidence

↓

Investigation Completed

---

# Summary

The investigation reconstructed Windows shared folder access using native Windows Security logs and Wazuh Discover. The lab demonstrated successful generation and validation of Security Event IDs **5140** and **5145**, confirmed event ingestion through Wazuh, and correlated multiple evidence sources to build a structured DFIR investigation of Windows network share activity.
