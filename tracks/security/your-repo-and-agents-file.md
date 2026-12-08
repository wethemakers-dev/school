# Your Repo and AGENTS File

All your work lives in one Git repo on GitHub: notes, plans, scripts and findings. If it is not in the repo, it did not happen. Each week you copy that week's deliverable into this school repo with a pull request.

## Create your repo

1. Log in to GitHub and click **New repository**.
2. Name it `security-notes`. Private or public is your choice. Either way, it holds lab work only.
3. Clone it to your laptop: `git clone git@github.com:YOUR-USERNAME/security-notes.git ~/projects/security-notes`
4. Write `AGENTS.md` first, before anything else. Commit it.

## How to lay it out

```txt
security-notes/
  AGENTS.md          context for your AI tools (write it first)
  README.md          what is in the repo, one line per folder
  notes/             what you learned, one file per topic
  plans/             test plans, written before you test
  findings/          one file per finding, plus TEMPLATE.md
  scans/             scanner results you triaged (real or false alarm)
  scripts/           any script you wrote or adapted
  reports/           your reports
```

## A starting `AGENTS.md`

Your AI tools read this file automatically. Good context gives good answers. Copy this and make it yours. Update **Current task** every week.

```markdown
# AGENTS.md

## Who I am
I am learning cybersecurity with the WeTheMakers School security track. I am
learning to test the security of web applications and APIs, and to report what
I find clearly.

## Scope
Allowed targets, all running on my own laptop:
- OWASP Juice Shop at http://localhost:3000
- OWASP crAPI at http://localhost:8888
Nothing else. Never suggest testing any other domain, host or IP address.

## How to help me
- Explain why something works before you give me a payload or a command.
- Never invent results. If you are not sure, say so.
- Give me one step at a time, and wait for my result.
- Write findings with the template in findings/TEMPLATE.md.

## Rules
- Never write real passwords, tokens or personal data into this repo.
- Plans go in plans/ before testing starts.

## Current task
Week 1: set up my lab and learn how a web request works in Burp.
```

## Commit rules

- Commit after every step that works. Small commits are easier to review.
- Write messages that say what changed: `Add finding: SQL injection in login`.
- Push at the end of every day, even if the work is not finished.
- Keep raw scanner output out of the repo. Commit your triaged list instead: each result with "real" or "false alarm" and a one-line reason.

Never commit real secrets. Deleting the file does not remove it from Git history. If it happens, treat that secret as leaked and change it the same day.

## Submitting your work

Each week ends with a "Submit" section. To submit:

1. Fork this school repo on GitHub.
2. Create a branch, for example `security-week-01`.
3. Copy that week's deliverable into `submissions/security/week-0N/<your-github-username>/`.
4. Open a pull request.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the details.
