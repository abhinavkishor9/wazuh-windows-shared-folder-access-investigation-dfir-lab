# Investigation Timeline

| Time | Activity | Evidence |
|------|----------|----------|
| 06:35 | Created investigation workspace | PrintSpoolLab |
| 06:38 | Created sample documents | Payroll.txt, Employees.txt, IncidentReport.txt |
| 06:45 | Verified Print Spooler service | `Get-Service Spooler` |
| 06:50 | Printed sample documents | Microsoft Print to PDF |
| 06:50 | Generated spool artifacts | `.SPL` and `.SHD` files |
| 07:03 | Reviewed PrintService Operational logs | Event Viewer |
| 07:04 | Validated Event IDs 800, 801, 805, 842, and 307 | PrintService Operational Log |
| 07:05 | Examined spool directory | `C:\Windows\System32\spool\PRINTERS` |
| 07:07 | Correlated Event Logs with spool artifacts | Event Viewer + Spool Files |
| 07:10 | Documented investigation findings | Investigation Notes |
| 07:12 | Removed lab artifacts | PowerShell Cleanup |

---

# Investigation Flow

Investigation Started

↓

Created Investigation Workspace

↓

Generated Sample Documents

↓

Verified Print Spooler Service

↓

Printed Documents

↓

Reviewed PrintService Operational Logs

↓

Validated Print Events

↓

Examined Spool Directory

↓

Correlated Event Logs with Spool Files

↓

Documented Findings

↓

Removed Lab Artifacts

↓

Investigation Completed

---

# Summary

The investigation reconstructed Windows document printing activity using native Windows forensic artifacts. The lab demonstrated successful generation and validation of PrintService Operational events, verification of the Print Spooler service, examination of temporary `.SPL` and `.SHD` spool files, and correlation of multiple evidence sources to accurately reconstruct print job activity during a structured DFIR investigation.
