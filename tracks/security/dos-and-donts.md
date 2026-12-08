# Dos and Don'ts

## Rules of Testing

You only test what you are allowed to test: your own lab on your laptop, a lab built for practice, or a target named in a written scope from its owner, with dates. Nothing else. Not a company website, not a public site, not "just a quick scan", from any network. Testing a system without written permission is illegal in most countries.

Pull requests that break this rule are closed. See the [Rules of engagement](README.md#rules-of-engagement).

## Do

- **Check the scope before every test.** Target, dates and what is allowed.
- **Write the context first.** Every repo gets an `AGENTS.md` file that explains the target, the scope and the rules. Most AI tools read it automatically. See [Your Repo and AGENTS File](your-repo-and-agents-file.md).
- **Plan before you test.** Ask the AI for a test plan, read it, correct it, then test.
- **Give the AI one task at a time.**
- **Prove every finding.** Steps to reproduce, a screenshot or the exact request and response.
- **Check every AI answer.** AI tools invent vulnerabilities and payloads that do not work. Confirm it yourself.
- **Commit after every step that works.**
- **Write the fix,** not only the problem. See [Writing a Finding](writing-a-finding.md).
- **Start a fresh session** for unrelated work.
- **Share your work early,** even when it is not finished.

## Don't

- **Don't test anything outside your scope.**
- **Don't run tools you have not read,** especially ones that delete, overwrite or send many requests.
- **Don't paste real code from work, real customer data, real findings or passwords** into an AI tool.
- **Don't use free AI tools on systems you do not own.** Free plans may keep what you send. Use them only on your labs and learning work.
- **Don't put real secrets in your repo.** Mask them in every report and screenshot.
- **Don't report what you cannot reproduce.**
- **Don't publish anything about a real system.** Your public work is about labs only.
- **Don't keep prompting after three failed tries.** Stop, clear the session and fix the context.
- **Don't ask for help before trying the AI, a search and a study partner.**
- **Don't stay stuck for more than an hour.** Write the question down and switch to your backup task.

Not sure if something is allowed? Stop and ask before you do it. See [How to Ask Questions](how-to-ask-questions.md).
