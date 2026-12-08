# Testing with AI

Your AI tool is a fast assistant, not an expert you can trust blindly. It plans, explains and writes quickly. It also invents vulnerabilities, payloads that do not work and results that never happened. You check everything, and you own the result.

## How to work with it

1. **Context first.** Keep your `AGENTS.md` up to date. Start every session by asking the tool to read it.
2. **One task per session.** Start a fresh session for unrelated work.
3. **Plan before you test.** Ask for a plan, read it, correct it, then test step by step.
4. **Ask why, not only how.** If you cannot explain a payload, you are not ready to use it.
5. **Prove it yourself.** Nothing goes in a finding until you have reproduced it.
6. **Three failed tries, stop.** Clear the session and give better context.

## Never paste into any AI tool

- Real code from work or real customer data
- Real findings from anything other than your labs
- Passwords, tokens, keys or personal data, even from a lab. Mask them first.

Free AI plans may keep what you send. That is why they are for labs and learning only.

## When the tool refuses

Tell it you are testing your own local practice lab. Name it (for example OWASP Juice Shop on `localhost`), and say what you are trying to learn. If it still refuses, switch to another of your tools. Never try to trick a tool into helping with a target outside your scope.

## Prompts that work

Copy them, then change the parts in brackets.

**Plan**

```txt
Read AGENTS.md. I want to test [the login and password reset] in Juice Shop at
http://localhost:3000. Write a test plan: what to check, in what order, and how I
will know each check passed or failed. Do not run anything yet.
```

**Explain**

```txt
Here is a request and its response from Burp: [paste, with secrets masked].
Explain each part in simple words, and point out anything that looks risky and why.
```

**Check yourself**

```txt
I think this is [an IDOR on /api/orders]. What would prove it, and what would
prove I am wrong? List both.
```

**Write the report**

```txt
Turn my notes below into a finding using findings/TEMPLATE.md. Use only what I
wrote. Do not add steps, results or impact I did not give you. [paste notes]
```

**Explain the fix**

```txt
Explain how a developer should fix this in the code, with a short example, and
link the matching OWASP cheat sheet.
```

## Methodology checklists

[claude-red](https://github.com/SnailSploit/claude-red) is a free library of testing methods written for AI tools. It has one file per type of attack (SQL injection, access control, file upload and more). Before you test a type of issue, read its file as a checklist of what to try. Use it on your labs only.
