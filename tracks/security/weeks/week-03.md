# Week 3: APIs, secrets and code review

## Goal

Test an API the way attackers do. Review code with tools and AI without trusting either blindly.

## Your week, step by step

- [ ] Write your test plan for crAPI and commit it before you start testing.
- [ ] Install crAPI with [Running Your Labs](../running-your-labs.md) and send its traffic through Burp.
- [ ] Confirm three API findings. Write each with the template in [Writing a Finding](../writing-a-finding.md).
- [ ] Run Semgrep and Gitleaks on the Juice Shop source code. Mark every result real or false alarm, with a one-line reason.
- [ ] Before you push, check that no real secret or password is in your repo.

## Deliverable

A written test plan, committed before you start. Then three confirmed findings in OWASP crAPI. Plus a Semgrep and Gitleaks scan of the Juice Shop source code (see [Running Your Labs](../running-your-labs.md)), with every result marked real or false alarm.

## Done when

- The plan is in the repo before the first finding.
- Each API finding has proof and a fix.
- Every scanner result has a one-line reason for real or false alarm.
- No real secrets or passwords appear in your repo.

## Backup task

Use this when the main task is stuck for more than an hour.

PortSwigger API testing labs (in the browser). If crAPI will not run, do these first and write two of them in the finding template. If the scanner part is stuck, run Gitleaks on your own repo and explain each result.

## Guides for this week

- [Running Your Labs](../running-your-labs.md)
- [Writing a Finding](../writing-a-finding.md)
- [Testing with AI](../testing-with-ai.md)
- [Glossary](../glossary.md)

## Resources for this week

Gitleaks, grim-prompter, OWASP API Security Top 10, OWASP crAPI and Semgrep. Links are in [Resources](../resources.md#week-3).

## Submit

Open a pull request adding your work under `submissions/security/week-03/<your-github-username>/`. Include your test plan, your three findings and your triaged scan list. Never include raw scanner output or any real secret. See [CONTRIBUTING.md](../../../CONTRIBUTING.md).
