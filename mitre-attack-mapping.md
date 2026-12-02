# MITRE ATT&CK Mapping

This is a high-level mapping for portfolio documentation. Confirm technique applicability against the actual telemetry and observed behavior before using it in a production detection.

| Query | Behavior | Potential ATT&CK technique |
|---|---|---|
| 01 — Brute-force detection | Repeated authentication failures | T1110 — Brute Force |
| 02 — Password spraying | One/few passwords attempted across many accounts | T1110.003 — Password Spraying |
| 03 — Success after failures | Authentication success following repeated failures | T1110 — Brute Force (investigation context) |
| 04 — Suspicious PowerShell | PowerShell used with encoded/hidden/bypass or download patterns | T1059.001 — PowerShell |
| 06 — Suspicious process indicators | Suspicious execution paths and signed system utilities | T1059 — Command and Scripting Interpreter; T1218 — System Binary Proxy Execution (when applicable) |
| 07 — Unusual outbound connections | Potential command-and-control or unusual communications | T1071 — Application Layer Protocol (only when evidence supports it) |
| 09 — Failed logins by source IP | Authentication failure aggregation | T1110 — Brute Force (possible investigation lead) |

## Mapping guidance

- ATT&CK mapping describes a possible behavior, not proof that an attacker used that technique.
- Do not map every unusual event to command and control or malware without supporting evidence.
- Add technique IDs to a detection only after validating the event semantics and investigation findings.
