# ACH Skills

Claude Code skills for authorized security work and quantitative finance. Each
one is a folder under `skills/` with a `SKILL.md` that Claude Code reads when a
session starts, so the knowledge is there when the task calls for it.

## What's here

Security:

- `bloodhound-ad` covers BloodHound CE edge types, how to abuse and fix each, and
  the ATT&CK technique behind it.
- `offensive-tooling-ref` is a working command reference for Impacket, NetExec,
  Rubeus, Certipy, Responder, kerbrute, and hashcat on an engagement.
- `mitre-attack` maps actions to ATT&CK technique IDs and builds Navigator layers.
- `sigma-detection` writes Sigma rules for the defensive side and ties them back
  to log sources and ATT&CK.
- `pentest-report` turns engagement notes into findings and a report that reads
  plainly.

Development:

- `github-prose` writes commits, PRs, READMEs, and issues that read like a person
  wrote them, not a model.
- `git-workflow` keeps git history clean and safe: commits, PRs, and history
  rewrites with guardrails, and it never commits a secret.
- `linux-shell` is bash that fails loudly instead of corrupting things, written
  for Arch.
- `secure-coding` is how to write code that a security review will not flag.
- `python-project` sets up packaging, typing, and tests the way the AutoHound
  project does it.

Finance:

- `sec-edgar` pulls SEC filings and the XBRL numbers behind them.
- `financial-modeling` does valuation, three-statement models, ratios, and risk
  metrics, and writes the workbook.

## Install

Copy a skill into your personal skills directory and it loads next session:

```bash
cp -r skills/bloodhound-ad ~/.claude/skills/
```

Take all of them at once:

```bash
cp -r skills/* ~/.claude/skills/
```

## Scope

The security skills are for authorized testing: pentests you are contracted for,
red-team engagements, CTFs, and detection work. Run them only against systems you
have permission to touch. The finance skills are for analysis, not investment
advice.

## License

MIT. See `LICENSE`.
