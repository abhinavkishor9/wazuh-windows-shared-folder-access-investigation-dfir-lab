# Troubleshooting Notes

## Issue 1 — Shared Folder Events Not Generated

### Cause

File Share auditing was not enabled.

### Resolution

Enable **Audit File Share** under Advanced Audit Policy Configuration and verify auditing before repeating the test.

---

## Issue 2 — No Event IDs 5140 or 5145 in Event Viewer

### Cause

The shared folder was not accessed after enabling auditing.

### Resolution

Access the shared folder again using:

```text
\\COMPUTERNAME\DFIRShare
```

or

```text
\\localhost\DFIRShare
```

---

## Issue 3 — No Results in Wazuh Discover

### Cause

Incorrect Event ID search, insufficient time range, or indexing delay.

### Resolution

Validate the events in Event Viewer first, then search:

```text
data.win.system.eventID:5140
```

and

```text
data.win.system.eventID:5145
```

using a wider time range.

---

## Issue 4 — PowerShell Query Returned No Results

### Cause

The Security log did not yet contain the generated events or the query searched an insufficient number of records.

### Resolution

Increase `-MaxEvents` or use `FilterHashtable` with the correct Event IDs.

---

## Issue 5 — Verify Wazuh Agent Health

### Cause

If events do not appear in Discover, the Wazuh agent may not be communicating correctly.

### Resolution

Verify agent status:

```bash
sudo /var/ossec/bin/agent_control -i 001
```

---

## Issue 6 — Confirm Event Ingestion

### Cause

Windows generated the events, but Discover did not display them immediately.

### Resolution

Verify ingestion using:

```bash
grep '"eventID":"5140"' /var/ossec/logs/archives/archives.json
```

Repeat for Event ID **5145** if necessary.

---

# Lessons Learned

- File Share auditing must be enabled before generating Security events.
- Event Viewer should always validate Windows event generation.
- PowerShell provides quick validation of Security logs.
- Confirm event ingestion before assuming a Discover issue.
- Correlating Windows Security logs with Wazuh Discover provides a reliable workflow for investigating shared folder access.
