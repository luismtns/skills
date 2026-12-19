# Agent skills

A collection of 16 third-party agent skills for engineering, design, security,
analytics, and communication.

## Install

Use the [skills.sh CLI](https://www.skills.sh/docs/cli) to select skills and
agents.

```sh
npx skills add luismtns/skills
```

Add `--skill docs-writer` to install only `docs-writer`. To copy all skills
globally for Codex, Claude Code, and Cursor without prompts, run:

```sh
npx skills add luismtns/skills -g --skill '*' -a codex claude-code cursor --copy -y
```

<details>
<summary>Other installation options</summary>

- **OpenSkills.** Run `npx openskills install luismtns/skills` from your project,
  then `npx openskills sync` to update `AGENTS.md`.
  [OpenSkills quick start](https://github.com/numman-ali/openskills#-quick-start)
- **Skillfish.** Run `npx skillfish add luismtns/skills` to select skills. Add
  `docs-writer` as the last argument to install only that skill.
- **Codex.** Use the [Codex skill installer](https://github.com/openai/skills#installing-a-skill)
  with the URL of the skill you want. For example, paste this into a Codex chat:

  ```text
  $skill-installer install https://github.com/luismtns/skills/tree/main/skills/docs-writer
  ```

</details>

## Skills

Open a skill's `SKILL.md` to see what it does and when to use it.

### Engineering & design

Find skills, reproduce browser workflows, and improve interfaces.

- [code-review](skills/code-review/SKILL.md). Review a diff against repository standards and the originating specification.
- [find-skills](skills/find-skills/SKILL.md). Find an existing skill for a task.
- [grilling](skills/grilling/SKILL.md). Stress-test a plan through rounds of questions and suggested answers.
- [playwright-cli](skills/playwright-cli/SKILL.md). Reproduce browser workflows and capture evidence.
- [impeccable](skills/impeccable/SKILL.md). Refine layout, typography, and interaction design.
- [web-design-guidelines](skills/web-design-guidelines/SKILL.md). Check a UI for accessibility and usability issues.

### Security

Review code, check framework defaults, and assess dependencies.

- [security-audit](skills/security-audit/SKILL.md). Review code and document security findings.
- [security-best-practices](skills/security-best-practices/SKILL.md). Check language and framework security defaults.
- [supply-chain-risk-auditor](skills/supply-chain-risk-auditor/SKILL.md). Assess dependency and maintainer risk.

### Google Analytics

Inspect your Analytics setup and query reporting data.

- [google-analytics-admin-api-basics](skills/google-analytics-admin-api-basics/SKILL.md). Inspect accounts, properties, and settings.
- [google-analytics-data-api-basics](skills/google-analytics-data-api-basics/SKILL.md). Query metrics and dimensions for reports.

### Communication

Write documentation, summarize meetings, and align stakeholders.

- [docs-writer](skills/docs-writer/SKILL.md). Write, review, and audit Markdown documentation.
- [handoff](skills/handoff/SKILL.md). Summarize the current conversation so another agent can continue the work.
- [meeting-notes](skills/meeting-notes/SKILL.md). Extract decisions and action items from meetings.
- [professional-communication](skills/professional-communication/SKILL.md). Adapt a message to its audience.
- [stakeholder-alignment](skills/stakeholder-alignment/SKILL.md). Clarify priorities and surface disagreements.

## Credits

See [sources and licenses](THIRD_PARTY_NOTICES.md) for each skill's upstream
repository, pinned revision, and license.
