# Agent skills

A collection of 14 third-party agent skills for engineering, design, security,
analytics, and communication.

## Install

Use the [skills.sh CLI](https://www.skills.sh/docs/cli) to choose which skills
and agents to install for.

```sh
npx skills add luismtns/skills
```

To install one skill, pass its name with `--skill`. This example installs
`docs-writer`.

```sh
npx skills add luismtns/skills --skill docs-writer
```

To copy all 14 skills into the global skill directories for Codex, Claude Code,
and Cursor without prompts, run the following command.

```sh
npx skills add luismtns/skills -g --skill '*' -a codex claude-code cursor --copy -y
```

### Other installation options

If you already use OpenSkills, Skillfish, or the Codex skill installer, you can
install directly from this GitHub repository.

**OpenSkills.** Run these commands from your project. The first installs your
selected skills. The second updates `AGENTS.md` with the skills you choose to
expose to your agent. See the [OpenSkills quick start](https://github.com/numman-ali/openskills#-quick-start).

```sh
npx openskills install luismtns/skills
npx openskills sync
```

**Skillfish.** Run the first command to choose skills or pass a name to install
a single skill. Review the target agents and scope during the prompts. See the
[Skillfish installation examples](https://github.com/knoxgraeme/skillfish#add).

```sh
npx skillfish add luismtns/skills
npx skillfish add luismtns/skills docs-writer
```

**Codex.** Paste this example into a Codex chat to install `docs-writer` with
the [Codex skill installer](https://github.com/openai/skills#installing-a-skill).

```text
$skill-installer install https://github.com/luismtns/skills/tree/main/skills/docs-writer
```

## Skills

Open a skill's `SKILL.md` to see what it does and when to use it.

### Engineering & design

Find skills, reproduce browser workflows, and improve interfaces.

- [code-review](skills/code-review/SKILL.md). Review a diff against repository standards and the originating specification.
- [find-skills](skills/find-skills/SKILL.md). Find an existing skill for a task.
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
- [meeting-notes](skills/meeting-notes/SKILL.md). Extract decisions and action items from meetings.
- [professional-communication](skills/professional-communication/SKILL.md). Adapt a message to its audience.
- [stakeholder-alignment](skills/stakeholder-alignment/SKILL.md). Clarify priorities and surface disagreements.

## Credits

See [sources and licenses](THIRD_PARTY_NOTICES.md) for each skill's upstream
repository, pinned revision, and license.
