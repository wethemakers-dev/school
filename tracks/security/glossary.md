# Glossary

Words you will hear every day, in plain language. If a word you need is missing, write it in `notes/questions.md` and look it up.

## Testing

- **Vulnerability:** a weakness in software that someone can use to do something they should not.
- **Exploit:** the way a vulnerability is used in practice.
- **Payload:** the input you send to trigger a vulnerability, for example a piece of SQL in a form field.
- **Finding:** a vulnerability you proved and wrote up with steps, proof, impact and a fix.
- **Proof of concept (PoC):** the smallest demonstration that shows a finding is real.
- **Scope:** the exact targets, dates and actions you are allowed. Anything outside it is off limits.
- **False positive (false alarm):** a tool says there is a problem, but there is none.
- **Attack surface:** every place a system takes input: pages, forms, APIs, files, headers.
- **Recon:** collecting information about a target before testing it. Only inside your scope.
- **Retest:** checking again after a fix, to confirm the issue is gone.

## Rating and naming

- **Severity:** how serious a finding is: Critical, High, Medium, Low or Info.
- **CVSS:** a standard way to score severity from 0 to 10.
- **CVE:** a public ID for a known vulnerability in a specific product, for example CVE-2021-44228.
- **CWE:** a public ID for a type of weakness, for example CWE-89 for SQL injection.
- **OWASP:** a non-profit that publishes free security guides, such as the OWASP Top 10.

## Tools and methods

- **Static analysis (SAST):** scanning source code for problems without running it. Semgrep does this.
- **Secret scanning:** searching code and Git history for passwords, keys and tokens. Gitleaks does this.
- **Dynamic testing (DAST):** testing the running application from the outside. ZAP and Burp do this.
- **Container (Docker):** a packaged app that runs the same way on any laptop. Your labs are containers.
- **Context (AI):** everything the AI tool knows in the current session. Better context, better answers.
- **Hallucination (AI):** when an AI tool states something false with confidence.

## The web

- **Request and response:** your browser asks the server for something, and the server answers.
- **Status code:** the number in a response. 200 means OK, 401 not logged in, 403 not allowed, 500 server error.
- **Cookie:** a small piece of data the server asks your browser to keep and send back.
- **Session:** how the server remembers that you are logged in.
- **Token (JWT):** a signed piece of text that proves who you are to an API.
- **Proxy:** a tool like Burp that sits between your browser and the server so you can see and change traffic.
- **API:** a way for programs to talk to a server without a web page.
- **localhost (127.0.0.1):** your own laptop. Labs listen here so nobody else can reach them.

## Common vulnerabilities

- **Authentication:** checking who you are (login).
- **Authorization:** checking what you are allowed to do.
- **IDOR (or BOLA):** changing an ID in a request and getting someone else's data.
- **SQL injection:** input that changes the database query the application runs.
- **XSS:** input that runs as script in another user's browser.
- **CSRF:** a page that makes a logged-in user's browser send a request they did not intend.
- **SSRF:** making the server send requests on your behalf, often to its own internal systems.
- **Secret:** a password, key or token. It should never be in code or in Git history.
