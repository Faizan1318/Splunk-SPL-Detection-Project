# SOC Analyst Investigation Workflow

## 1. Validate the detection
- Confirm the search time range, index, sourcetype, and field extractions.
- Open representative raw events and verify the event IDs and timestamps.
- Check whether the activity is expected for the account, host, and business process.

## 2. Establish context
- Identify the source IP, user, hostname, process, parent process, and destination.
- Check whether the source is a VPN, proxy, NAT gateway, scanner, or approved admin system.
- Compare activity with the user's normal login and endpoint behavior.

## 3. Determine scope and impact
- Identify other users or hosts affected by the same source.
- For a successful login after failures, review subsequent activity and authentication context.
- For suspicious process execution, inspect parent-child relationships, command line, file path, hash, and network connections.
- Determine whether sensitive systems or privileged accounts are involved.

## 4. Document findings
Record:
- Alert/search name and time range
- Affected user and asset
- Source and destination details
- Relevant event IDs and timestamps
- Evidence supporting benign or suspicious classification
- MITRE ATT&CK technique, if supported
- Actions taken and escalation rationale

## 5. Respond safely
- Follow the organization's incident response process.
- Escalate suspected compromise to the appropriate senior analyst.
- Do not disable accounts, block IPs, or isolate endpoints without authorization and sufficient evidence.
- Preserve relevant logs and evidence according to policy.

## Example triage outcome
**Status:** Needs further investigation  
**Reason:** Multiple failed logons were observed from one source IP. The source reputation, account context, and any subsequent successful authentication must be validated before classifying the activity as malicious.
