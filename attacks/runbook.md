# Attack runbook

TTD (time to detect) = first alert time minus detonation time, both in UTC.
Take the alert time from the "time" field in the alert email's JSON, not from your inbox.

| Run | Technique | Variant | Detonated (UTC) | First alert (UTC) | Alert source | TTD (min) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | aws.defense-evasion.cloudtrail-stop | human | 2026-11-30T09:49:58Z | 2026-11-30T09:50:04Z | cloudtrail-tampering (EventBridge, StopLogging at 09:49:58Z) | 0.1 (6 s) |
| 2 | aws.defense-evasion.cloudtrail-stop | twin | 2026-11-30T12:32:37Z | 2026-11-30T12:32:49Z | trail-tampering (EventBridge, StopLogging at 12:32:44Z) | 0.2 (12 s) |
| 3 | aws.exfiltration.s3-backdoor-bucket-policy | human | 2026-11-30T09:51:08Z | 2026-11-30T09:51:20Z | s3-policy-change (EventBridge, PutBucketPolicy at 09:51:12Z) | 0.2 (12 s) |
| 4 |  aws.exfiltration.s3-backdoor-bucket-policy | twin | 2026-11-30T12:30:28Z | 2026-11-30T12:34:21Z | s3-public-access-changes (CloudWatch alarm) | 3.9 (3 min 53 s) |
| 5| aws.persistence.iam-create-admin-user | human | 2026-11-30T10:34:01Z | 2026-11-30T10:35:11Z | iam-persistence alarm (CloudWatch metric filter) | 1.2 (70 s) |
| 6 | aws.persistence.iam-create-admin-user | twin | 2026-11-30T12:36:11Z | 2026-11-30T12:38:11Z | iam-changes (CloudWatch alarm) | 2.0 (120 s) |
| 7| aws.defense-evasion.vpc-remove-flow-logs | human | 2026-11-30T10:52:40Z | 2026-11-30T10:53:26Z | flowlog-tampering (EventBridge, DeleteFlowLogs) | 0.8 (46 s) |
| 8 | aws.defense-evasion.vpc-remove-flow-logs | twin | 2026-11-30T12:37:25Z | 2026-11-30T12:38:44Z | flow-logs-deleted (CloudWatch alarm) | 1.3 (79 s) |

## Notes per run
- Order used: B then A (same order for the twin run).
- 09:45:36Z PutBucketPolicy on stratus-red-team-ct-stop-…-bucket = warm-up noise from B (before detonation), not counted.
- First alert time = Gmail "Received" header (UTC). The JSON "time" is the API call itself and is recorded for reference.
- A, Access Analyzer: analyzer ACTIVE (type ACCOUNT, us-east-1). It analyzed the backdoored bucket at
  10:59:19Z (68 min after the policy change, after a forced scan) and reported no external access:
  no finding, not listed in the console. Expected a cross-account finding for the grant. The only alert for A was my s3-policy-change rule (12 s).
 - 30 Nov ~11:31-11:37Z: twin deploy noise (SetTopicAttributes via EventBridge; rule-tampering and
  topic-tampering alarms, each delivered to both topics). Not counted.
- Twin A, Access Analyzer: No findings
  Same as the human run: no Access Analyzer finding for the cross-account grant.

 