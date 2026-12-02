# Contributing

CTO OS is written from experience leading engineering organizations. It gets better when people use it and report what held up and what did not.

## What helps most

1. **Tell me where it breaks.** Open an issue. Name the playbook, template or skill, say what you did, what you expected and what happened.
2. **Send a field note.** Three lines are enough: what you ran it on, what you changed, and what failed or surprised you.
3. **Fix a typo or a broken link.** Send a pull request.
4. **Challenge a threshold.** Open an issue with the number, your reason and, if you have one, a source or a case.

## Keep company data out

Never put employer, customer or personal data in an issue, a pull request or an example. That includes names, numbers, screenshots, rosters, postmortems and plans.

Invent the values or anonymize them until nothing can be traced back. Real incident reports, scorecards, feedback and plans stay in your own private folders.

## Before a large change

Open an issue first if you want to add a playbook, a template or a skill, or change how a script scores something. The repository is kept small on purpose, so I may say no. A short discussion first saves you the work.

## Style

- Plain words. Short sentences. No em dashes, and no buzzwords.
- Say where each number comes from. If it is a default of this repository, say so.
- Cite only sources you have read, and link them. Do not copy text from other resources.
- Label every measure as Measured, Proxy or Unknown.

## How the repository is built

Playbooks and templates are the source of truth. Each skill carries a synced copy of the ones it uses in `references/`, so after you edit a playbook or template, run:

```bash
bash scripts/sync-skill-references.sh
```

That also regenerates `docs/situations.md` and refreshes the script output shown in `examples/`.

If you add a playbook, template or skill, add it to `skills/ask-cto-os/references/routes.json`.

## Check your change

```bash
python3 scripts/build_examples.py --check
python3 skills/ask-cto-os/scripts/check_routes.py check
for t in skills/*/scripts/test_*.py; do
  python3 -m unittest discover -s "$(dirname "$t")" -p "$(basename "$t")"
done
```

All three should finish without errors before you open a pull request.

## License

By contributing you agree that your contribution is released under the repository's [MIT license](LICENSE).

## Security problems

Do not report these in a public issue. See [SECURITY.md](SECURITY.md).
