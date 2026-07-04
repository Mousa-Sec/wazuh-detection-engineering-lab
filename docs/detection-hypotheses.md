# Detection Hypotheses

## T1059 - Suspicious PowerShell
If PowerShell executes encoded commands (-enc), it indicates potential malicious activity.

## T1003 - Credential Dumping
If LSASS memory is accessed (Event ID 10), credential dumping may be occurring.

## T1547 - Persistence
If registry Run keys are modified (Event ID 13), persistence mechanisms may be present.

## T1021 - Lateral Movement
If unexpected SMB share access occurs (Event ID 5140), lateral movement may be happening.

