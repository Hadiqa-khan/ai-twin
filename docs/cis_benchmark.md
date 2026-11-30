# CIS / Security Hub mapping

These are the Security Hub controls (CIS AWS Foundations and FSBP) this baseline is built to meet.
Security Hub itself isn't enabled in this project (it's on the roadmap), so each row points to the command
whose output I saved as evidence instead.

| Security Hub control | What it checks | How this repo meets it | Evidence |
|---|---|---|---|
| Account.1 | Security contact set | Step 2.2 alternate contacts | `day1-account.txt` |
| IAM.4 | No root access keys | Step 1.3 | `get-account-summary` |
| IAM.9 | MFA on root | Step 1.3 | `get-account-summary` |
| IAM.15 / IAM.16 | Password length 14+, reuse prevention | foundation password policy | `get-account-password-policy` |
| IAM.28 | External-access analyzer enabled | foundation | `list-analyzers` |
| CloudTrail.1 | Multi-region trail with management events | foundation | `describe-trails` |
| CloudTrail.4 | Log file validation | foundation | `describe-trails` |
| CloudTrail.2 | Trail encrypted with KMS | **Exception** (roadmap: needs a paid KMS key) | `exceptions.md` |
| S3.1 | Account-level Block Public Access | foundation | `s3control get-public-access-block` |
| S3.5 | Buckets require TLS | secure-bucket `DenyInsecureTransport` | `get-bucket-policy` |
| S3.8 | Bucket-level Block Public Access | secure-bucket | `get-public-access-block` |
| S3.9 | Server access logging | secure-bucket | `get-bucket-logging` |
| EC2.2 | Default SG allows no traffic | network | `describe-security-groups` |
| EC2.6 | VPC flow logging | network | `describe-flow-logs` |
| EC2.7 | EBS default encryption | foundation | `get-ebs-encryption-by-default` |
| EC2.21 | NACL: no 22/3389 from the internet | network default NACL | `describe-network-acls` |
| GuardDuty.1 | GuardDuty enabled | **Not met**: the Free plan refuses it (SubscriptionRequiredException). The code supports it with `enable_guardduty = true` | `exceptions.md` |