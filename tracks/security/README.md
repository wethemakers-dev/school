# Security School: Cybersecurity

Learn to test the security of software with AI, step by step, on safe practice labs.

## What you will learn

You learn three skills:

1. **Method.** You test step by step, with a plan. You cover what matters, and you can repeat it.
2. **Proof.** You show that an issue is real, with steps anyone can follow. A guess is not a finding.
3. **Clear reporting.** You write each finding so a developer knows exactly what to fix and how.

You use AI tools at every step. They help you plan, explain what you see, speed up the boring parts and write. You always check what the AI tells you. You own the result, not the AI.

You also learn the basics underneath: how the web works, Linux and the command line, Git, APIs, and reading code well enough to spot where things go wrong.

## Who it is for

This track is for anyone who wants to start in web and API security. You do not need security experience. You need a laptop that can run Docker, and the will to learn on your own. Every tool and course in this track is free.

## Rules of engagement

Read this before you run any tool. These rules are not optional.

- **Only test systems you own, or systems built for practice.** That means deliberately vulnerable labs such as OWASP Juice Shop, OWASP crAPI, DVWA, HackTheBox and TryHackMe.
- **Never test a real third-party system without written permission from its owner.** Not a company website, not a public site, not "just a quick scan", from any network.
- **Testing a system without permission is illegal in most countries.**
- **Keep your labs on your own laptop.** They listen on 127.0.0.1 only. Never change that.
- **Submissions must never contain real credentials.** Mask every password, token, key and personal detail, even from a lab.
- **Submissions must never name or target a real system.** No real company, no real customer and no real domain or IP address.
- **Submissions must never contain exploit code aimed at real systems.** Lab payloads stay pointed at your labs.

Pull requests that break these rules are closed. Not sure if something is allowed? Stop and ask before you do it. Open a GitHub Discussion or an issue with the question template.

The full list of dos and don'ts is in [Dos and Don'ts](dos-and-donts.md).

## The weeks

Each week has one thing to deliver. Each deliverable has a "done when" list, so you know when you are finished.

| Week | Module | What you deliver |
|---|---|---|
| [Week 1](weeks/week-01.md) | Setup, rules and your first lab | Your repo with `AGENTS.md`, Juice Shop running, and notes on one web request |
| [Week 2](weeks/week-02.md) | Find and report web vulnerabilities with AI | Five Juice Shop findings, written with the finding template |
| [Week 3](weeks/week-03.md) | APIs, secrets and code review | A test plan, three crAPI findings and a triaged code scan |
| [Week 4](weeks/week-04.md) | Quality and checkpoint | A walkthrough of one finding without AI, and a report of all your findings |

Weeks 5 to 12 are being written.

## How each week works

- Open the week's page and follow the steps.
- Before you submit, ask a study partner to check your work against the "done when" list. Check theirs too. Fix what they find first.
- Submit your work with a pull request. A reviewer approves it or asks for changes.
- Changes requested is normal. Read the feedback, fix it and push again.

## Guides

Read these in your first week. Keep them open while you work.

- [Start Here](start-here.md)
- [How to Ask Questions](how-to-ask-questions.md)
- [Dos and Don'ts](dos-and-donts.md)
- [Set Up Your Laptop](set-up-your-laptop.md)
- [FAQ](faq.md)
- [Writing a Finding](writing-a-finding.md)
- [Your Repo and AGENTS File](your-repo-and-agents-file.md)
- [Running Your Labs](running-your-labs.md)
- [Testing with AI](testing-with-ai.md)
- [Glossary](glossary.md)
- [Resources](resources.md)

## How to submit

See [CONTRIBUTING.md](../../CONTRIBUTING.md).
