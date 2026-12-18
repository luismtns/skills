# Agent Skills

12 third-party skills I use for engineering, design, security, analytics, and communication.

## Install

Pick skills and agents interactively with [skills.sh](https://skills.sh/).

```sh
npx skills add luismtns/skills
```

Install all 12 globally for Codex, Claude Code, and Cursor.

```sh
npx skills add luismtns/skills -g --skill '*' -a codex claude-code cursor --copy -y
```

For the full set of 13, install [technical-writing](https://skills.sh/frappe/skills/technical-writing) directly from Frappe.

```sh
npx skills add frappe/skills -g --skill technical-writing -a codex claude-code cursor --copy -y
```

## Skills

### Engineering & design

- [find-skills](skills/find-skills/SKILL.md) — Find an existing skill for a task.
- [playwright-cli](skills/playwright-cli/SKILL.md) — Reproduce browser workflows and capture evidence.
- [impeccable](skills/impeccable/SKILL.md) — Refine layout, typography, and interaction design.
- [web-design-guidelines](skills/web-design-guidelines/SKILL.md) — Check a UI for accessibility and usability issues.

### Security

- [security-audit](skills/security-audit/SKILL.md) — Review code and document security findings.
- [security-best-practices](skills/security-best-practices/SKILL.md) — Check language and framework security defaults.
- [supply-chain-risk-auditor](skills/supply-chain-risk-auditor/SKILL.md) — Assess dependency and maintainer risk.

### Google Analytics

- [google-analytics-admin-api-basics](skills/google-analytics-admin-api-basics/SKILL.md) — Inspect accounts, properties, and settings.
- [google-analytics-data-api-basics](skills/google-analytics-data-api-basics/SKILL.md) — Query metrics and dimensions for reports.

### Communication

- [meeting-notes](skills/meeting-notes/SKILL.md) — Extract decisions and action items from meetings.
- [professional-communication](skills/professional-communication/SKILL.md) — Adapt a message to its audience.
- [stakeholder-alignment](skills/stakeholder-alignment/SKILL.md) — Clarify priorities and surface disagreements.

## Credits

Each skill belongs to its original authors. See [sources and licenses](THIRD_PARTY_NOTICES.md) for pinned revisions and attribution.
