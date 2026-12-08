# Writing a Finding

A finding is only as good as its report. A developer who has never seen your work must be able to read it, reproduce the issue and fix it, without asking you a single question.

## The template

Copy this into `findings/TEMPLATE.md` in your repo. Every finding you submit uses it, one file per finding.

```markdown
# [Short title: what is wrong, and where]

- Target: (lab name, URL or API endpoint)
- Date found:
- Severity: Critical / High / Medium / Low / Info
- Why this severity: (one sentence)
- CVSS 4.0: (score and vector)
- OWASP category: (for example A01:2025 Broken Access Control)

## Summary
Two sentences. What the problem is, and what an attacker can do with it.

## Steps to reproduce
1.
2.
3.

## Proof
The exact request and response (trimmed to what matters), or a screenshot.
Mask every real password, token and personal detail.

## Impact
Who is affected and what they lose: data, money, access or trust.

## Fix
What to change in the code or the configuration. Link the OWASP cheat sheet.

## Retest
How to check that the fix works.
```

## A short example

This example is from Juice Shop. It cannot be one of your own findings.

```markdown
# SQL injection in the login form lets anyone log in as admin

- Target: OWASP Juice Shop, http://localhost:3000/#/login
- Severity: Critical
- Why this severity: anyone can take over the admin account without logging in.
- OWASP category: A05:2025 Injection

## Summary
The email field on the login form is put straight into a database query.
Anyone can log in as the first user in the database, the admin, without a password.

## Steps to reproduce
1. Open http://localhost:3000/#/login
2. Type ' OR 1=1-- in the email field and anything in the password field
3. Click Log in. You are logged in as admin@juice-sh.op

## Impact
Full control of the shop: every order, every user and every admin function.

## Fix
Use parameterized queries for the login lookup, never string concatenation.
See the OWASP SQL Injection Prevention Cheat Sheet.
```

## How to rate severity

Start with this plain scale, then confirm it with the [CVSS 4.0 calculator](https://www.first.org/cvss/calculator/4.0).

- **Critical:** an attacker takes over the system or every account, without logging in.
- **High:** an attacker reads or changes other users' data, or uses admin functions.
- **Medium:** a limited data leak, or an attack that needs the victim to click something.
- **Low:** a small information leak that is hard to use on its own.
- **Info:** a good practice is missing, but there is no direct risk.

Write one sentence in the finding that explains why you chose the severity.

## Before you submit

- [ ] A study partner reproduced it from your steps alone.
- [ ] You can reproduce it yourself without AI.
- [ ] The proof shows the issue, not just the page.
- [ ] Every secret and personal detail is masked.
- [ ] The fix says what to change in the code, not only what is wrong.
- [ ] The severity has a one-sentence reason.
