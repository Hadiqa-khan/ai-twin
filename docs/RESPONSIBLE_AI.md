# How I used AI in this project

The whole project is a test of AI-written infrastructure, so I tried to be careful about
where AI touched my own work. The short version: I typed the human baseline myself, AI
wrote the twin, and nothing merged without passing the same checks.

## What AI did

| Where | What it did | How I checked it |
|---|---|---|
| The AI twin (`ai-twin/modules/`) | Wrote all five modules from my specs, in an empty sandbox folder with no access to my code | Scanned and attacked like mine. I didn't fix a single line, flaws count as results |
| Code review | Claude Code reviewed my modules and pointed out problems. It wasn't allowed to edit them (CLAUDE.md blocks it) | I made every fix myself and re-ran validate and the scanners |
| Explaining errors and AWS behaviour | Helped me understand things like the OIDC sub format change and the Terraform count error | Confirmed in AWS/Terraform/GitHub docs or by testing it in the account |
| Drafting docs | First drafts of some notes and tables | I rewrote them and checked every number against my runbook and the raw output |

## Rules I kept to

1. AI output is treated as untrusted. It goes through the same fmt, validate, Trivy,
   Checkov and zizmor checks as my code.
2. AI never got AWS credentials, never assumed a role and never ran apply, destroy or
   any attack. I ran all of those.
3. No secrets or real account details went into prompts.
4. The twin's prompts are saved in `prompts/` with the model and date, and only the
   twin commits carry a Co-Authored-By line.
5. If I couldn't explain a piece of code without asking the AI again, it didn't go in.
6. Every flaw in the twin is written down with its scanner ID or attack result.