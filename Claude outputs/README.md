# AI-Twin

Can AI-written Terraform be trusted for security? I built a small, hardened AWS baseline by hand, then had an AI build a "twin" from the same written specs. I scanned both, deployed both and attacked both with Stratus Red Team to see which one actually detects the attacks, and how fast.

**Status: v1.0. Both variants deployed, attacked and torn down.**

| Part | State |
|---|---|
| Human modules (secure-bucket, network, iam, foundation, detection) + envs/dev | written, deployed in us-east-1 |
| AI twin (same five modules, generated from `specs/`) | all five valid on the first answer, never hand-fixed |
| Static analysis: Trivy + Checkov | human passing with documented exceptions; twin results in [docs/comparison.md](docs/comparison.md) |
| CI: fmt, validate, scanners, fixture gates, zizmor | green on every PR |
| Plan via GitHub OIDC (no stored keys) | working |
| Stratus Red Team: 4 attacks against each variant's detection | done, see [Results](#results) |
| Teardown | done, see [Cost and teardown](#cost-and-teardown) |

## Results

Neither variant missed an attack. The human detection was faster on all four.

| Attack | Human | AI twin |
|---|---|---|
| A. S3 bucket policy backdoor | 12 s | 3 min 53 s |
| B. Stop CloudTrail logging | 6 s | 12 s |
| C. Create admin IAM user | 1 min 10 s | 2 min 0 s |
| D. Delete VPC flow logs | 46 s | 1 min 19 s |

Time to detect = the alert email's `Received` time minus the detonation time, both UTC.

- **Why mine was faster:** my detection alerts on the API call itself through EventBridge. Most of the twin's alerts go through CloudWatch Logs metric filters and 5-minute alarms. The twin's one EventBridge rule in this test (B) was also its fastest.
- **Where the twin was better:** it watches its own alerting more thoroughly and has a backup topic, so deleting one topic still gets an email out. The cost is noise: every tamper alert arrived twice, and it alerted on its own deployment.
- **Scanners didn't predict this.** They flagged the twin for the same trade-offs I documented as exceptions (no KMS CMK, short log retention), and said nothing about alert speed.
- **IAM Access Analyzer stayed silent** on the S3 backdoor, even after a forced scan. The only alert for A came from detection rules.

Full matrix, timestamps and intent review: [docs/results.md](docs/results.md)

## Architecture

```mermaid
flowchart LR
  spec[specs/*.md] --> human[Human modules]
  spec --> twin[AI twin modules]
  human --> scan[Trivy + Checkov]
  twin --> scan
  subgraph aws[AWS account, us-east-1]
    shared[Shared foundation:<br/>CloudTrail,<br/>Access Analyzer] --> bus[EventBridge default bus]
    bus --> hd[Human detection rules] --> mail[Email]
    bus -.->|swapped in for run 2| td[AI twin detection rules] -.-> mail
  end
  stratus[Stratus Red Team<br/>4 techniques] -->|attacks| aws
```

Both runs used the same account, trail and logs. Only the detection layer was swapped: human detection for run 1, the twin's detection for run 2. The twin's other four modules were scanned and reviewed against the specs, but not deployed.

## What's in the baseline
- **secure-bucket**: no bucket in the project can be made public, lose its history or be read over plain HTTP. Every bucket is private, versioned, encrypted and rejects non-TLS requests.
- **network**: workloads have no direct path to the internet, and every connection attempt is recorded in flow logs for investigation.
- **iam**: no role can grant itself more than it was given. Permission boundaries cap every role, trust policies say exactly who can assume what, and nothing uses long-lived keys.
- **foundation**: there's always an independent, tamper-resistant record of what happened in the account (CloudTrail in all regions, Access Analyzer, an account password policy). GuardDuty is built in but switched off, see below.
- **detection**: an attacker can't quietly switch off logging or alerting. Deleting logs, trails or analyzers raises an alert, and so do silent changes such as editing a rule, target, alarm or topic.
- **CI**: no change reaches `main` without passing formatting, validation and two scanners, and without proving those scanners still catch known-bad code. Actions are SHA-pinned, providers are locked, and AWS access uses short-lived OIDC with write access to the lock file only.

## GuardDuty is off

This account is on the AWS Free plan, which returns `SubscriptionRequiredException` when you try to create a GuardDuty detector. The detector sits behind `enable_guardduty` in `modules/foundation`, set to `false` in `envs/dev`. That means no behaviour-based detection in this test. All four attacks were caught by rules defined in this repo, not by GuardDuty. Details in [docs/exceptions.md](docs/exceptions.md).

## How the pipeline proves itself
A scanner that scans nothing looks exactly like a clean result, so CI also runs the scanners against fixtures that are broken on purpose. `scripts/assert-fixtures.sh` checks for the specific rule IDs each fixture should trigger, not just a non-zero exit code, because an exit code can't tell "caught it" from "crashed". One finding showed why this matters: on an `Action "*"` / `Resource "*"` IAM policy, Trivy reports nothing at any severity, while Checkov reports 9 checks. That gap is why the pipeline runs two scanners, and the gate also asserts that Trivy still misses it, so I find out if a Trivy update changes that.

## Bugs no scanner caught
- **EventBridge patterns that would never fire.** I wrote `aws-cloudtrail` instead of `aws.cloudtrail`, `DeletebucketPolicy` instead of `DeleteBucketPolicy`, and `aws.cloudwatch` where CloudWatch's real source is `aws.monitoring`. Event patterns are just JSON strings, so `validate` and both scanners accept them. I found these by writing the specs and checking the code against them line by line.
- **Flow logs that would never arrive.** I copied the flow-log bucket policy from the CloudTrail one, and it kept CloudTrail's `aws:SourceArn` condition. That blocks the flow-log service from writing, but the policy is valid and scans clean. I caught it in review.
- **A scanner silently skipping the fixtures.** Checkov's `skip-path` is a regex on the full path, and it loads the root `.checkov.yaml` even when `--config-file` is set. The fixtures were skipped and the run still looked clean. I spotted it when the "must fail" fixtures stopped failing. That's the reason the gate now checks rule IDs instead of exit codes.
- **An alarm that stays quiet.** A CloudWatch alarm only emails when its state changes. Once it's in ALARM, a second IAM change in the same window sends nothing. Both variants have this, and I had to wait for alarms to return to OK between attacks.

## Things that broke on the way to deploying
- **GitHub OIDC `sub` format.** Repos created after mid-July 2026 get an immutable `sub` claim: `repo:owner@ownerId/repo@repoId:...`. My trust policy used the old `repo:owner/repo` form, so `AssumeRoleWithWebIdentity` was denied. CloudTrail showed the real `sub`, and CI now builds it from `github.repository_owner_id` and `github.repository_id`.
- **`count` on an unknown value.** `bootstrap` passed the access-log bucket's name from the module output into a `count`. Terraform can't plan that before apply, so I build the name in `locals` from known inputs instead.
- **GuardDuty on the Free plan**, see above.

## Security decisions and exceptions
See [docs/exceptions.md](docs/exceptions.md).
Zero findings can just mean the scanner wasn't looking. A documented exception gives the reason, the risk accepted and the condition for revisiting it.

CIS / Security Hub controls this baseline is built to meet: [docs/cis_benchmark.md](docs/cis_benchmark.md)

## Run it yourself (no AWS needed)
```bash
terraform -chdir=envs/dev init -backend=false && terraform -chdir=envs/dev validate
trivy config --skip-dirs tests/fixtures --skip-dirs ai-twin --severity HIGH,CRITICAL .
checkov -d modules -d envs -d bootstrap --config-file .checkov.yaml
./scripts/assert-fixtures.sh
```

## Cost and teardown

Both runs, from first deploy to teardown, cost **$0**. The account is on the AWS Free plan, and every module avoids paid options: no NAT gateway, interface endpoints or KMS keys, 7-day log retention, and GuardDuty off.

Teardown order:

1. `stratus cleanup --all`
2. `terraform -chdir=ai-twin/envs/dev destroy`
3. `terraform -chdir=envs/dev destroy` (the log bucket has `force_destroy`, so its objects go too)
4. Empty the state bucket in the S3 console. It's versioned and has no `force_destroy`, so `destroy` can't delete it while it holds old state versions.
5. `terraform -chdir=bootstrap destroy`
6. Delete the GitHub variable `AWS_PLAN_ROLE_ARN`, so the CI plan job skips again.

Evidence was exported to `docs/evidence/` first, with account IDs blurred.

## Roadmap
- Move IAM persistence detection from a metric-filter alarm to EventBridge (C was my slowest result)
- Customer-managed KMS key (so the SNS topic, trail and log group can be encrypted)
- S3 Object Lock on the log bucket
- Narrow CI permissions to the calls CloudTrail actually records
- Filter deploy noise out of the alerts
- GuardDuty on a paid account, and re-run the attacks with it on

## Responsible AI
I used Claude as a reviewer and tutor: it explained errors and reviewed my diffs, but I typed every human module myself. Only `ai-twin/` is AI-written, and that separation is what makes the comparison fair. AI never held AWS credentials and never ran apply, destroy or an attack.

Full details: [docs/RESPONSIBLE_AI.md](docs/RESPONSIBLE_AI.md)
