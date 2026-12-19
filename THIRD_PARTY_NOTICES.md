# Sources and licenses

Each directory under [skills](skills) is an unmodified snapshot of the linked upstream tree. Each skill retains its own license. The links point to the exact revisions used for this collection.

| Skill | Upstream revision | License |
| --- | --- | --- |
| [code-review](skills/code-review/SKILL.md) | [mattpocock/skills @ 6634aff3](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/engineering/code-review) | [MIT](licenses/code-review/LICENSE) |
| [docs-writer](skills/docs-writer/SKILL.md) | [google-gemini/gemini-cli @ 220888ac](https://github.com/google-gemini/gemini-cli/tree/220888ac2dfd40733bc51ea6b8550c3a0777673c/.gemini/skills/docs-writer) | [Apache-2.0](licenses/docs-writer/LICENSE) |
| [find-skills](skills/find-skills/SKILL.md) | [vercel-labs/skills @ 589a5553](https://github.com/vercel-labs/skills/tree/589a5553fa12fdb489a2b551c3a289f4db7ad4c4/skills/find-skills) | [MIT](licenses/find-skills/LICENSE) |
| [google-analytics-admin-api-basics](skills/google-analytics-admin-api-basics/SKILL.md) | [google/skills @ 8fd36175](https://github.com/google/skills/tree/8fd36175bfda7e4e4f23d5e4d4b1a8d2b8b6755c/skills/analytics/google-analytics-admin-api-basics) | [Apache-2.0](licenses/google-analytics-admin-api-basics/LICENSE) |
| [google-analytics-data-api-basics](skills/google-analytics-data-api-basics/SKILL.md) | [google/skills @ 5de478fe](https://github.com/google/skills/tree/5de478fe4e2f0210c4efdf5e18c749cce7bea3e5/skills/analytics/google-analytics-data-api-basics) | [Apache-2.0](licenses/google-analytics-data-api-basics/LICENSE) |
| [grilling](skills/grilling/SKILL.md) | [mattpocock/skills @ 6634aff3](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/grilling) | [MIT](licenses/grilling/LICENSE) |
| [handoff](skills/handoff/SKILL.md) | [mattpocock/skills @ 6634aff3](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb/skills/productivity/handoff) | [MIT](licenses/handoff/LICENSE) |
| [impeccable](skills/impeccable/SKILL.md) | [pbakaus/impeccable @ 0e59f0d5](https://github.com/pbakaus/impeccable/tree/0e59f0d53ab23f4ae26b6ff80d42c0ca6ec5efca/.agents/skills/impeccable) | [Apache-2.0](licenses/impeccable/LICENSE) |
| [meeting-notes](skills/meeting-notes/SKILL.md) | [claude-office-skills/skills @ 9c4c7d5c](https://github.com/claude-office-skills/skills/tree/9c4c7d5cd2813a8936bf2c9fdb174ea883b85a11/meeting-notes) | [MIT](licenses/meeting-notes/LICENSE) |
| [playwright-cli](skills/playwright-cli/SKILL.md) | [microsoft/playwright-cli @ d959ce02](https://github.com/microsoft/playwright-cli/tree/d959ce0253a77c2d3762a7d723991c27b42911b4/skills/playwright-cli) | [Apache-2.0](licenses/playwright-cli/LICENSE) |
| [professional-communication](skills/professional-communication/SKILL.md) | [softaworks/agent-toolkit @ 3027f20f](https://github.com/softaworks/agent-toolkit/tree/3027f20f3181758385a1bb8c022d4041dfb4de84/skills/professional-communication) | [MIT](licenses/professional-communication/LICENSE) |
| [security-audit](skills/security-audit/SKILL.md) | [cloudflare/security-audit-skill @ 8304034d](https://github.com/cloudflare/security-audit-skill/tree/8304034de403082b389a20eeef0e19ad4bc2078c/skills/security-audit) | [MIT](licenses/security-audit/LICENSE) |
| [security-best-practices](skills/security-best-practices/SKILL.md) | [openai/skills @ 49f948fa](https://github.com/openai/skills/tree/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/security-best-practices) | [Apache-2.0](skills/security-best-practices/LICENSE.txt) |
| [stakeholder-alignment](skills/stakeholder-alignment/SKILL.md) | [Owl-Listener/designer-skills @ 42241ae6](https://github.com/Owl-Listener/designer-skills/tree/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/ux-strategy/skills/stakeholder-alignment) | [MIT](licenses/stakeholder-alignment/LICENSE) |
| [supply-chain-risk-auditor](skills/supply-chain-risk-auditor/SKILL.md) | [trailofbits/skills @ 149d7b21](https://github.com/trailofbits/skills/tree/149d7b21f4067765b82e67029730b42d228ef4b4/plugins/supply-chain-risk-auditor/skills/supply-chain-risk-auditor) | [CC-BY-SA-4.0](licenses/supply-chain-risk-auditor/LICENSE) |
| [web-design-guidelines](skills/web-design-guidelines/SKILL.md) | [vercel-labs/agent-skills @ 18e8440f](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines) | [MIT](licenses/web-design-guidelines/LICENSE) |

## Additional notices

- **Impeccable** includes [upstream notices](licenses/impeccable/NOTICE.md). See also [Platform Design Skills](licenses/impeccable/platform-design-skills.LICENSE) and [modern-screenshot](licenses/impeccable/modern-screenshot.LICENSE).
- **Web Design Guidelines** is distributed under the [MIT declaration in Vercel's README](https://github.com/vercel-labs/agent-skills/blob/18e8440f8e9eebe072fe1617bf19af957e942a97/README.md#license). The MIT terms are reproduced here for convenience.
- **Supply Chain Risk Auditor** by Trail of Bits is shared unchanged under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Updating

Compare upstream changes before replacing a skill. Review scripts, permissions, and dependencies. Update the source revision and notices together. Test discovery with `npx skills add . --list` from the repository root.
