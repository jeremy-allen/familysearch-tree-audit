# familysearch-tree-audit

![familysearch-tree-audit — Audit, verify, and clean up ancestral lines using primary records](./social-preview.png)

An unofficial, community-built [Agent Skill](https://agentskills.io/) for auditing, verifying, and cleaning up ancestral lines on [FamilySearch Family Tree](https://www.familysearch.org/) using primary records.

> **Disclaimer:** This project is independent and unofficial. It is not affiliated with, endorsed by, or supported by FamilySearch International. FamilySearch is a trademark of Intellectual Reserve, Inc. Users are responsible for following FamilySearch's Terms of Use and reviewing all edits made to the shared FamilySearch Family Tree.

## What this skill does

This skill enforces a disciplined, evidence-first genealogy workflow for AI coding and browser agents:

1. **Read-only tree audit** — Inspects Vitals, Life Sketch, Other Information, Family Members, Research Help, Sources, and existing Collaborate notes before making a single edit.
2. **Primary-record verification** — Checks original record images, inspects the FamilySearch Change Log, distinguishes real duplicate citations from distinct records (such as two NUMIDENT entries), and cross-checks census household counts and probate records.
3. **Batched, documented edits** — Standardizes dates and places, enters cited Reason Statements on every change, and posts plain-text, first-person Collaborate notes in a consistent two-part format (`Summary:` for family members + `Technical details:` with PIDs, ARKs, and Change Log history for researchers).
4. **Non-destructive handling of uncertainty** — Leaves conflicting or unproven claims unchanged and flags them clearly in Collaborate notes instead of guessing.
5. **Site-specific gotchas reference** — Includes [`references/site-gotchas.md`](./references/site-gotchas.md) covering FamilySearch API/search quirks, Collaborate field limits, Find a Grave pitfalls, FamilyTreeDNA URL patterns, and archive tips.

## Repository contents

- [`SKILL.md`](./SKILL.md) — Core workflow and non-negotiable standards
- [`references/site-gotchas.md`](./references/site-gotchas.md) — Verified site quirks, workarounds, and common indexing pitfalls
- [`LICENSE`](./LICENSE) — MIT License

## Installation

Install with the `skills` CLI:

```bash
npx skills add jeremy-allen/familysearch-tree-audit
```

Or clone directly into your agent's skills directory:

```bash
# Antigravity / generic .agents directory
git clone https://github.com/jeremy-allen/familysearch-tree-audit ~/.agents/skills/familysearch-tree-audit

# Claude Code
git clone https://github.com/jeremy-allen/familysearch-tree-audit ~/.claude/skills/familysearch-tree-audit
```

## Requirements

- An AI agent with browser automation capabilities (such as Antigravity, Claude Code with Chrome/browser tools, or Codex with a browser MCP).
- A free [FamilySearch](https://www.familysearch.org/) account signed in within the browser session (signed-out FamilySearch ignores place filters and blocks tree editing).

## Usage

Once installed, ask your agent to audit a FamilySearch profile or ancestral line—for example:

> Audit my great-grandfather's FamilySearch profile (PID `XXXX-XXX`) and his immediate family. Check for record hints, possible duplicates, bad sources, and timeline errors, and report what you find before making any edits.

## License

MIT
