# Splunk SPL SOC Detection & Investigation Project

A practical portfolio project containing eight Splunk Search Processing Language (SPL) detections and investigation searches for common SOC use cases.

## Included use cases

| # | Use case | Example data source |
|---|---|---|
| 1 | Brute-force login detection | Windows Security Event Code 4625 or authentication logs |
| 2 | Password-spraying detection | Windows Security Event Code 4625 or authentication logs |
| 3 | Successful login after repeated failures | Windows Security Event Codes 4624 and 4625 |
| 4 | Suspicious PowerShell activity | Sysmon Event ID 1 or Windows process creation logs |
| 6 | Malware / suspicious process indicators | Sysmon Event ID 1 or endpoint process logs |
| 7 | Unusual outbound network connections | Sysmon Event ID 3 or network connection logs |
| 9 | Failed login analysis by source IP | Windows Security Event Code 4625 or authentication logs |
| 10 | MITRE ATT&CK mapping and SOC investigation workflow | Documentation |

> **Important:** SPL searches are templates. Adjust `index`, `sourcetype`, field names, and thresholds to match your Splunk environment. The examples use common Windows/Sysmon field names, but field extractions vary by data source.

## Repository structure

- `queries/` — individual SPL searches, each with comments and tuning notes.
- `docs/mitre-attack-mapping.md` — high-level ATT&CK mapping for the use cases.
- `docs/analyst-workflow.md` — repeatable SOC investigation workflow.

## Getting started

1. Confirm that authentication, Windows, Sysmon, or endpoint data is being ingested.
2. In Splunk Search & Reporting, identify the correct `index` and `sourcetype`.
3. Update the placeholders in each query.
4. Run searches over a suitable time range and validate results against known activity.
5. Tune thresholds to your environment before converting any search into an alert.

## Data assumptions

The searches use illustrative field names such as `EventCode`, `TargetUserName`, `IpAddress`, `Computer`, `Image`, `CommandLine`, `ParentImage`, `DestinationIp`, and `DestinationPort`. Your environment may use alternatives such as `EventID`, `user`, `src`, `dest`, `process_name`, or CIM fields. Use `| fieldsummary` or `| table *` on a small sample to inspect available fields.

## Safe-use notes

- A detection result is an investigation lead, not proof of malicious activity.
- Service accounts, vulnerability scanners, NAT, VPNs, admin tools, and software deployment systems can create false positives.
- Do not automatically block accounts or isolate hosts based only on these searches.
- Validate the event details, asset criticality, user context, and business impact before response.
- Do not publish real usernames, IP addresses, hostnames, or customer data in screenshots.

## Suggested portfolio summary

Built eight Splunk SPL searches for SOC monitoring and investigation, covering brute-force activity, password spraying, authentication correlation, suspicious PowerShell, suspicious processes, unusual outbound connections, and source-IP login analysis. Documented MITRE ATT&CK relationships and a repeatable analyst workflow.

## Suggested screenshots

1. Search results for failed logons grouped by source IP.
2. Password-spray search showing distinct targeted accounts.
3. Authentication timeline for a test account.
4. Process search highlighting suspicious PowerShell command-line patterns.
5. Network search showing uncommon outbound destinations.

Use sanitized lab data only.
