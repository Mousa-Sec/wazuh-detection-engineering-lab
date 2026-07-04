# MITRE ATT&CK Mapping

## Techniques Selected
- T1059 - Command and Scripting Interpreter
- T1003 - Credential Dumping
- T1547 - Persistence
- T1021 - Lateral Movement

## Event ID Mapping
| Technique | Event ID | Description |
|----------|----------|-------------|
| T1059    | 1        | Sysmon Process Creation |
| T1059    | 4104     | PowerShell Script Block Logging |
| T1003    | 10       | Sysmon Process Access (LSASS) |
| T1547    | 13       | Registry Modification |
| T1021    | 5140     | SMB Share Access |
