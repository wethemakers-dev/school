# Your Repo and AGENTS File

Your work for every week lives in your fork of this repo, in its own folder. Your plan, your code and your tests live there, and reviewers read your work there. If it is not in the repo, it did not happen.

## Set up your fork

1. On GitHub, open this repo and click **Fork**. This makes your own copy.
2. Clone your fork to your laptop: `git clone git@github.com:YOUR-USERNAME/wethemakers-school.git ~/projects/wethemakers-school`
3. Start a new branch for each week: `git checkout -b week-01`
4. Create your folder for the week: `submissions/ai-builder/week-01/YOUR-USERNAME/`
5. Write the `AGENTS.md` file first, before any code. Commit it.
6. When the week is done, push your branch and open a pull request to this repo.

## How to lay it out

```txt
submissions/ai-builder/week-03/YOUR-USERNAME/
  AGENTS.md        context for your AI tools (write it first)
  README.md        what the project is and how to run it
  PLAN.md          your plan, committed before any code
  NOTES.md         what you learned, and what the AI got wrong
  src/             the code
  tests/           the tests
  .env.example     the settings it needs, with empty values
```

## A starting `AGENTS.md` file

Your AI tools read this file automatically. Good context gives good results. Copy this and make it yours. Update **Current task** as you go.

```markdown
# AGENTS.md

## What this project is
A small notes app with an API and a database. It is a learning project
for the WeTheMakers School AI Builder track.

## Tech stack
Node.js, Express, SQLite. Tests with the built-in node test runner.

## How to help me
- Plan before you write code, and wait for me to approve the plan.
- One task at a time. Stop after each step so I can test and commit.
- Explain what the code does in simple words.
- Never invent results. If you are not sure, say so.

## Rules
- No passwords or keys in the code. Use environment variables.
- Every endpoint gets a test.
- Do not delete or overwrite files without asking me.

## Current task
Week 3: write PLAN.md for the notes API.
```

## Commit rules

- Commit after every step that works. Small commits are easier to review.
- Write messages that say what changed: `Add login endpoint with tests`.
- Push at the end of every day, even if the work is not finished.
- Never push directly to the main branch. Work on a branch and open a pull request.

**Never commit real passwords or keys.** If you did, change that password or key the same day. Deleting the file does not remove it from Git history.
