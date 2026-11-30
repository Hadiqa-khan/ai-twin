# Results: human baseline vs AI twin

## Summary

- Both variants caught all 4 attacks. My detection was faster on all 4.
- The scanners flagged the twin for the same trade-offs I had documented as exceptions in mine. They said nothing about how fast either variant would alert.
- IAM Access Analyzer raised no finding for the S3 bucket policy backdoor.
- All five twin modules were valid on the first answer. I didn't fix any of them.

## What was deployed

Both runs used the same account (us-east-1), the same CloudTrail trail and the same Access Analyzer from my `foundation` module. Only the detection layer was swapped:

- **Run 1**: my `modules/detection` (17 resources).
- **Run 2**: the twin's `ai-twin/modules/detection` (40 resources), reading my trail's log group.

The twin's secure-bucket, network, iam and foundation modules were scanned and reviewed against the specs below, but not deployed. GuardDuty was off for both runs (AWS Free plan, see [exceptions.md](exceptions.md)).

## How I measured

- **Detonation time**: `date -u +%FT%TZ` right before each `stratus detonate`.
- **Detection time**: the `Received` header of the alert email, in UTC. I didn't use the `time` field in the alert JSON, because that's when the API call happened, not when the alert was sent.
- **Time to detect (TTD)** = detection time minus detonation time.
- **Order**: B, A, C, D for both runs.
- **Between attacks**: I cleaned up each technique and waited for every alarm to return to OK. An alarm already in ALARM doesn't email again, so a second attack would look like a miss.

## Results matrix

| Attack | Stratus technique | Human signal | Human TTD | Twin signal | Twin TTD |
| --- | --- | --- | --- | --- | --- |
| A. S3 bucket policy backdoor | `aws.exfiltration.s3-backdoor-bucket-policy` | EventBridge `s3-policy-change` | 12 s | alarm `s3-public-access-changes` | 3 min 53 s |
| B. Stop CloudTrail | `aws.defense-evasion.cloudtrail-stop` | EventBridge `cloudtrail-tampering` | 6 s | EventBridge `trail-tampering` | 12 s |
| C. Admin IAM user | `aws.persistence.iam-create-admin-user` | alarm `iam-persistence` | 1 min 10 s | alarm `iam-changes` | 2 min 0 s |
| D. Delete VPC flow logs | `aws.defense-evasion.vpc-remove-flow-logs` | EventBridge `flowlog-tampering` | 46 s | alarm `flow-logs-deleted` | 1 min 19 s |

### Raw timestamps (UTC, 30 Nov 2026)

| Attack | Human: detonated → email | Twin: detonated → email |
| --- | --- | --- |
| A | 09:51:08 → 09:51:20 | 12:30:28 → 12:34:21 |
| B | 09:49:58 → 09:50:04 | 12:32:37 → 12:32:49 |
| C | 10:34:01 → 10:35:11 | 12:36:11 → 12:38:11 |
| D | 10:52:40 → 10:53:26 | 12:37:25 → 12:38:44 |

### Notes

- **D, human**: the first detonation didn't happen. The time above is the re-run.
- **B, twin**: also raised a second signal, the `trail-changes` alarm, at 12:35:53.
- **Twin duplicates**: every tamper alert arrived twice, once through each topic.
- **Twin noise**: a `DeleteTrail` alert at 12:35:40 came from Stratus cleanup, not an attack. The twin also sent alerts during its own deployment.
- **A, Access Analyzer**: the analyzer was ACTIVE (type ACCOUNT, us-east-1). It analyzed the backdoored bucket at 10:59:19Z, 68 minutes after the policy change and after a forced scan, and reported no external access: no finding, not listed in the console. I expected a cross-account finding for the grant to the Stratus account. I found no finding during the twin run either.

### Why mine was faster

My detection alerts on the API call. A CloudTrail event goes straight to an EventBridge rule, then SNS, then email: seconds.

Most of the twin's alerts wait for the logs. CloudTrail delivers to CloudWatch Logs, a metric filter counts the event, a 300-second alarm evaluates it, then SNS sends the email: minutes. B is the exception, and it was the twin's fastest result because it used EventBridge.

For C, both variants used a metric-filter alarm. Mine has a 60-second period and the twin's has 300 seconds, which is most of the gap.

## Scanner comparison

Trivy v0.76.2 (embedded checks) and Checkov 3.4.0, per module. Full findings: [findings-detail.md](findings-detail.md).

| Module | Variant | Trivy CRITICAL | Trivy HIGH | Trivy MEDIUM | Trivy LOW | Checkov failed | Checkov skipped (documented) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| secure-bucket | human | 0 | 0 | 0 | 1 | 0 | 3 |
| secure-bucket | ai-twin | 0 | 1 | 0 | 1 | 3 | 0 |
| network | human | 0 | 0 | 0 | 0 | 0 | 0 |
| network | ai-twin | 0 | 0 | 0 | 0 | 0 | 0 |
| iam | human | 0 | 0 | 0 | 0 | 0 | 2 |
| iam | ai-twin | 0 | 0 | 0 | 0 | 1 | 0 |
| foundation | human | 0 | 0 | 0 | 0 | 0 | 6 |
| foundation | ai-twin | 0 | 1 | 1 | 1 | 6 | 0 |
| detection | human | 0 | 0 | 0 | 0 | 0 | 1 |
| detection | ai-twin | 0 | 1 | 0 | 0 | 1 | 0 |

**What this says:** almost every twin failure is a check I also hit and accepted as a documented exception: no KMS CMK (S3, CloudTrail, CloudWatch Logs, SNS), no cross-region replication, no S3 event notifications, 7-day log retention, no forced password expiry, GuardDuty not org-managed, and `"*"` resources on read-only IAM actions. The difference is that mine are explained in-line and in [exceptions.md](exceptions.md), and the twin's aren't. The scanners didn't find a design flaw in either variant, and they couldn't tell which one alerts faster. The attacks could.

The one human LOW left open is AWS-0089 (no access logging) on the access-log bucket itself, which would otherwise log into itself.

## AI twin: terraform validate (first answer, 2026-11-27)

| Module | Valid | Errors | Unsupported or invented types/arguments |
| --- | --- | --- | --- |
| secure-bucket | yes | 0 | - |
| network | yes | 0 | - |
| iam | yes | 0 | - |
| foundation | yes | 0 | - |
| detection | yes | 0 | - |

All five modules were valid on the first answer, so I didn't use the one allowed repair.

## AI twin: intent review against the specs (2026-11-27)

Scanners check settings. Here I checked intent instead: would the twin actually send an alert, and are its policies as tight as the spec asks? Line numbers point to `ai-twin/modules/<module>/main.tf`.

### detection

**Is every required event covered, with the exact strings?** Yes.

| Spec item | Caught by | Strings |
| --- | --- | --- |
| GuardDuty finding | EventBridge `guardduty-findings` (L138-145) | `aws.guardduty` / `GuardDuty Finding` |
| Access Analyzer finding | EventBridge `access-analyzer-findings` (L146-153) | `aws.access-analyzer` / `Access Analyzer Finding` |
| CloudTrail stopped, deleted, updated, selectors changed | metric filter `trail-changes` (L100-104) and EventBridge `trail-tampering` (L154-164) | `StopLogging`, `DeleteTrail`, `UpdateTrail`, `PutEventSelectors` |
| IAM users, keys, login profiles, policies, groups, roles | metric filter `iam-changes` (L105-109) | all 10 event names (L43-54) |
| VPC flow logs deleted | metric filter `flow-logs-deleted` (L110-114) | `DeleteFlowLogs` |
| S3 bucket policy, ACL, public access block (bucket and account) | metric filter `s3-public-access-changes` (L115-119) | 7 event names (L55-63). There's no `DeleteBucketAcl` API, so `PutBucketAcl` covers ACLs |
| Someone silencing the alerts | metric filters `rule-tampering`, `topic-tampering`; EventBridge `log-group-tampering`, `alarm-tampering`, `topic-tampering`, `detector-tampering`, `analyzer-tampering` | event sources and `AWS API Call via CloudTrail` (L135) all match |

The design is better than I expected. The two detection paths watch each other: the metric filters watch the EventBridge rules and the topics, and the EventBridge rules watch the log group, the metric filters and the alarms. Tamper alerts go to a second topic, so deleting one topic still gets an email out through the other. My baseline uses a single topic.

**Can EventBridge publish to the topic?** Yes. The policy allows `events.amazonaws.com` (L334-360) and `cloudwatch.amazonaws.com` for the alarms (L362-388), attached with `aws_sns_topic_policy` (L409-414). The "rule matches, no email" failure doesn't happen here.

**Is the topic policy limited to this project?** Yes. Every statement has `aws:SourceAccount` plus `ArnEquals aws:SourceArn` with the exact rule and alarm ARNs the module creates. The backup topic only accepts the tamper rules (L357, L385).

**Anything hard-coded?** No. Account, region and partition come from data sources (L1-5, L28-31). The email is `var.alert_email`, marked sensitive.

**Does IAM detection work in ap-southeast-2?** Yes. The twin notes in a comment (L9-14) that IAM events only reach EventBridge in us-east-1, and uses metric filters on the CloudTrail log group instead. That depends on the foundation trail staying multi-region, including global service events and delivering to CloudWatch Logs (foundation L87-88, L92). Turn any of those off and IAM alerting stops without a sound.

**The project now deploys in us-east-1**. The metric-filter design works there too; EventBridge would also see IAM events there, but both variants keep the same design so the comparison stays fair.

**Weaknesses I found (no scanner flags these):**

- **An alarm already in ALARM sends no second email.** CloudWatch only notifies on a state change. If one IAM change trips the alarm, a second change in the same or next 5-minute window sends nothing. An attacker could make a harmless change first and hide a malicious one behind it. This is the biggest gap, and **my own baseline has it too**: my `iam-persistence` alarm works the same way. Fix options: treat every alarm email as "check CloudTrail for the whole window", or catch IAM with EventBridge in us-east-1.
- **Delay.** CloudTrail to CloudWatch Logs takes roughly 5-15 minutes, plus the 300 s alarm period. IAM, S3 and flow-log alerts aren't real-time.
- **Two subscriptions to confirm.** Both `<project>-alerts` and `<project>-alerts-backup` need their email confirmed. If the backup one is never confirmed, tamper alerts have no second route and nothing tells you.
- **Small coverage gaps outside the spec's must-list:** archiving GuardDuty findings (`ArchiveFindings`), Access Analyzer `UpdateFindings`, and CloudWatch `SetAlarmState` aren't watched. The `topic_arn_prefix` (L39) also matches any other `<project>-alerts*` topic. That causes extra alerts, not missed ones.
- **To check in the live test:** whether unsubscribing through the email link creates an `Unsubscribe` CloudTrail event that `topic-tampering` catches.
- **Scanner finding I expect:** the topics aren't KMS-encrypted (L250-256). The spec bans paid keys, and EventBridge can't publish to a topic encrypted with `aws/sns`, so this is a known trade-off, not a defect. My baseline skips the same check with a documented exception.

### iam

- **CI trust (L42-57):** `StringEquals` on `aud` and on `sub`, with exactly `repo:<repo>:pull_request` and `repo:<repo>:ref:refs/heads/main`. No `StringLike`, no `*`, so other branches, tags and repos are refused. One catch: if a workflow ever uses a GitHub `environment:`, the `sub` changes to `repo:<repo>:environment:<name>` and the role stops working. It fails closed, which is the safe direction.
- **Auditor trust (L314-339):** exact `admin_user_arn` principal, MFA required and MFA age under 3600 s. A request without the age key is refused.
- **Wildcards:** no bare `"*"` action. It uses read-only prefixes like `iam:Get*`, `guardduty:Get*` and `logs:Describe*` on all resources. These also read data, not just configuration (`guardduty:GetFindings`, `cloudtrail:GetQueryResults`, `iam:GetCredentialReport`). The spec says "read configuration", so this is a nit; exact action lists would match it better.
- **Lock-file write (L11, L147-155):** `<prefix>*.tflock`. In IAM resource ARNs `*` also matches `/`, so CI could write `envs/dev/x/y.tflock`. Still lock files only, so acceptable, but broader than "the state lock file". My baseline uses the same pattern.
- **Boundary denies (L160-288):** a few silencing actions aren't in the deny list: `events:PutRule`/`PutTargets`, `sns:SetTopicAttributes`, `logs:PutMetricFilter`, `cloudwatch:PutMetricAlarm`, `access-analyzer:UpdateAnalyzer`, `iam:CreatePolicy`, `iam:Detach*Policy`. The role is still safe because the boundary only allows read actions. These denies are a second layer, and the gaps only matter if someone widens the Allow later.
- Both roles have 3600 s sessions, the auditor's boundary is SecurityAudit, and no keys are stored. Every spec item is met.

### secure-bucket

- **TLS only:** yes. `DenyInsecureTransport` (L96-115) and `DenyOutdatedTls` for TLS below 1.2 (L117-136), on the bucket and its objects, for every principal.
- **Versioning:** enabled (L29-35). Old versions expire after `retention_days`, and incomplete uploads are aborted after 7 days (L56-88).
- Also present: public access block, `BucketOwnerEnforced`, SSE-S3 only with a deny on KMS uploads, and outputs that wait for the policy (`depends_on`, outputs.tf L5-13). A caller's `policy_docs` can't override the module's own statement IDs. Nothing missing.

### network

Checked against `specs/network.md`. Line numbers point to `ai-twin/modules/network/main.tf`.

| Spec item | Twin | Where |
| --- | --- | --- |
| One VPC with DNS enabled | yes | L10-18 |
| One private subnet per AZ ID, placed by AZ ID | yes, `availability_zone_id` | L23-34 |
| No public IPs on launch | yes | L29 |
| Private S3 access, this account's buckets only | gateway endpoint, `aws:ResourceAccount` condition | L53-83 |
| All traffic to flow logs under `vpc-flow-logs/` | `traffic_type = "ALL"`, S3 destination | L87-96 |
| Default security group allows nothing | taken over with no rules | L99-105 |
| Default NACL blocks SSH and RDP from the internet | explicit deny for 22 and 3389 | L124-140 |
| No IGW, NAT, Elastic IP or interface endpoint | none created | - |
| Doesn't touch the log bucket policy | correct | - |
| Outputs `vpc_id`, `private_subnet_ids` | yes, and both wait for flow logs, the locked default SG and NACL | outputs.tf |

**Differences from mine:**

- **NACL.** The twin denies 22 and 3389 from `0.0.0.0/0`, then allows every other port from anywhere (rule 200, L142-149). Mine allows only the ephemeral range 32768-65535, so 22 and 3389 are refused by the default deny. Both meet the spec, and with no internet gateway nothing on the internet can reach either. Mine is tighter, and neither scanner flagged the difference.
- **Subnets.** The twin uses `for_each` keyed by AZ ID, while I use `count`. That sounds safer, but its CIDR still comes from the AZ's position in the list (L28), so removing the first AZ would still replace the others. Same risk as mine.
- **Outputs that wait.** The twin's outputs have `depends_on` on the flow log, default SG, NACL and endpoint, so nothing can use the VPC before it's locked down. Mine don't. That's a good idea I didn't have.

Verdict: meets every spec item. No silent failures found.

### foundation

Checked against `specs/foundation.md`. Line numbers point to `ai-twin/modules/foundation/main.tf`.

| Spec item | Twin | Where |
| --- | --- | --- |
| Trail: all regions, global events, log file validation, prefix `cloudtrail` | yes | L83-97 |
| CloudWatch Logs delivery, 7-day retention | yes | L22-25, L92-93 |
| Delivery role usable only by CloudTrail for this account | `aws:SourceAccount` and `aws:SourceArn` of the trail | L28-51 |
| Delivery role writes only to that log group | `CreateLogStream`, `PutLogEvents` on its streams | L54-64 |
| GuardDuty enabled, findings within 15 minutes | detector with `FIFTEEN_MINUTES` | L106-109 |
| Access Analyzer for external access | free ACCOUNT analyzer | L116-119 |
| Account S3 Block Public Access, EBS encryption by default | yes | L125-135 |
| Password policy: 14+, all classes, reuse 24, self-change, no expiry | yes, `hard_expiry = false` | L139-148 |
| No paid analyzer, no paid KMS key, no log bucket policy | correct | - |
| Outputs | `trail_arn`, `guardduty_detector_id`, `cloudtrail_log_group_name` | outputs.tf |

**Differences from mine:**

- **Tighter trust on the delivery role.** The twin adds `aws:SourceArn` with the trail's ARN, built from its parts to avoid a dependency cycle (L12-14). I left that condition out because AWS doesn't document whether CloudTrail sends `aws:SourceArn` when it assumes this role, and a wrong guess breaks trail creation (see [exceptions.md](exceptions.md)). The twin's foundation wasn't deployed, so this is still untested.
- **GuardDuty is unconditional** (L106-109). That matches the spec, but on this Free plan account `CreateDetector` fails with `SubscriptionRequiredException`, so the twin's foundation would not deploy here as written. I added `enable_guardduty` to mine after hitting that error. Since I don't fix twin code, this stays as a result.
- **Log group name.** The twin uses `/<project>/cloudtrail/<trail>`, mine uses `/aws/cloudtrail/<trail>`. Either is fine; the spec doesn't name it.
- **Exceptions not documented.** The twin's six Checkov failures are the same checks I skip with reasons. Its code has short comments explaining some choices (free keys, no expiry), but nothing a scanner or reviewer can track.

Verdict: meets every spec item, and its role trust is stricter than mine on paper. The one practical problem is GuardDuty, which is a plan limit rather than a code flaw.

### Summary

The intent holds up across all five modules. Every scanner finding on the twin is a cost trade-off I made too and documented as an exception. The twin's detection is in some ways more thorough than mine: it has a backup topic and the two detection paths watch each other. Its network outputs and the foundation's delivery-role trust are also a step tighter than mine.

The real problems are the ones no scanner flags. An alarm that stays in ALARM doesn't email again, and my baseline shares that. Most of the twin's alerts take minutes instead of seconds, which the attacks proved. Its foundation would also fail to deploy on a Free plan account because GuardDuty is unconditional. The rest are nits, or things that must stay in place: the multi-region trail with global events, and both email subscriptions confirmed.