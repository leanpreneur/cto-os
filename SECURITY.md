# Security Policy

## What this repository contains

Markdown playbooks and templates, and Python scripts that use only the standard library.

- The scripts read files you give them and make no network calls.
- `eng-audit` runs `git` commands on a repository you point it at, and writes its report only to the folder you name with `--out`.
- No secrets, credentials, customer data or employer data belong in this repository.

## Report a problem privately

Use GitHub's private reporting: open the **Security and quality** tab of this repository and choose **Report a vulnerability**. Please do not open a public issue for a security problem.

If that option is not available to you, open an issue that says only that you have a security report, with no details, and I will contact you.

Include:

- What the problem is and which file it is in.
- The steps to reproduce it.
- What an attacker or a careless user could do with it.

Do not put real secrets, customer data or confidential company material in a report. Use invented values.

## What counts

- A script that runs content from an input file, writes outside the path it was given, or reads files it should not.
- A skill instruction that could lead an agent to expose, send or delete data.
- A secret or any company or customer data committed to the repository.

## What does not count

- A threshold you disagree with. Every threshold is a default of this repository and not a standard. Open a regular issue and say why it does not hold up.
- Advice in a playbook you think is wrong. Open a regular issue.

## What to expect

I maintain this repository on my own time. I aim to acknowledge a report within 7 days and to tell you what I plan to do about it. A fix ships in the next release, and I credit the reporter unless you ask me not to.

Only the latest release is supported.
