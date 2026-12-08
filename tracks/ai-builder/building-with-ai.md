# Building with AI

Your AI tool is a fast builder, not an expert you can trust blindly. It plans, explains and writes code quickly. It also invents functions that do not exist, skips edge cases and says things work when they do not. You check everything, and you own the result.

## How to work with it

1. **Context first.** Keep your `AGENTS.md` file up to date (see [Your Repo and AGENTS File](repo-and-agents-file.md)). Start every session by asking the tool to read it.
2. **One task per session.** Start a fresh session for unrelated work.
3. **Plan before you build.** Ask for a plan, read it, correct it, then build step by step.
4. **Ask why, not only how.** If you cannot explain a line, you are not ready to commit it.
5. **Run it yourself.** Nothing is done until you have run it and the tests pass.
6. **Three failed tries, stop.** Clear the session and give better context.

## Never paste into any AI tool

- Work code or client data
- Passwords, tokens, keys or personal data. Mask them first.

Free AI plans may keep what you send. That is why they are for your own learning projects only.

## Don't let it run what you have not read

Read every command before you approve it, especially ones that delete, overwrite or install. If you do not understand a command, ask the tool to explain it first.

## Prompts that work

Copy them, then change the parts in brackets.

**Plan**

```txt
Read AGENTS.md. I want to build [a notes API with create, list and delete].
Write a plan: the files, the endpoints, the data, and the tests, in the order
you would build them. Do not write any code yet.
```

**Explain**

```txt
Explain this code line by line in simple words. Point out anything that could
break, and why: [paste your own code]
```

**One step**

```txt
Do only step [2] of PLAN.md. Then stop and tell me how to test it.
```

**Debug**

```txt
This is the exact error: [paste]. This is what I ran: [command]. Explain what
the error means before you suggest a fix.
```

**Review**

```txt
Review this change as a strict senior developer. List bugs, missing tests and
anything you would not accept. Do not rewrite the code. [paste the diff]
```
