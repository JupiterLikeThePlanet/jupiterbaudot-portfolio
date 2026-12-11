# AI Drift & Hallucination Log
## jupiterbaudot.dev

**Purpose:** Track every time Claude (in Claude Code, Claude.ai or any AI session) produces output that contradicts the spec, invents facts, ignores constraints or drifts from Jupiter's rules.

This file is the feedback loop. Every entry names the guardrail that now prevents it, added in the same change. Format copied from `pi-trading-dashboard/skills/hallucination-log.md`. Name and place of this file confirmed by Jupiter on 2026-12-10 (`docs/work/domain-harness/spec.md`).

---

## Log Format

```
### [DRIFT-###] Short description
**Date:** YYYY-MM-DD
**Session type:** Claude Code / Claude.ai / Other
**Phase active:** Phase X
**Category:** [Hallucination | Wrong tool | Ignored constraint | Wrong pattern | Invented API]
**Severity:** [Low | Medium | High]

**What happened:**
**What it should have done:**
**Root cause (best guess):**
**Fix applied:**
**File updated:**
```

---

## Entries

### [DRIFT-001] Committed and pushed handoff files, then offered to commit another
**Date:** 2026-12-09
**Session type:** Claude Code
**Phase active:** Domain harness, Phase 0 to Phase 1
**Category:** Ignored constraint
**Severity:** High

**What happened:**
Claude committed `docs/work/domain-harness/HANDOFF-desktop-skill-prefix.md` and edits to `docs/work/domain-harness/HANDOFF.md` (commits 7b57a37 and 52f9707), pushed them to GitHub, then offered to commit and push a HANDOFF.md status update. It also told Jupiter the handoff was the right place for state "because it's in git and travels to any machine".

**What it should have done:**
Never commit, push or offer to commit a handoff. Handoffs are working notes between sessions. Ask before treating any file as repo content when the rule isn't written down.

**Root cause (best guess):**
Treated precedent as a rule: two earlier handoffs were already tracked (83b26f5, 1a24be6), so Claude assumed handoffs belong in git and never asked. Same proxy-for-source mistake the absolutely-certain skill exists to stop. The rule was not written anywhere a session reads.

**Fix applied:**
1. `HANDOFF*.md` added to `.gitignore`, so git refuses to stage a handoff without `--force`. This is a mechanical block, not a reminder.
2. The three tracked handoffs untracked with `git rm --cached` (files kept on disk; past commits not rewritten).
3. Rule added to CLAUDE.md "Agent workflow": never commit handoffs, stage files by name.
4. Saved to Claude's project memory (`feedback_never_commit_handoffs.md`).

**File updated:**
`.gitignore`, `CLAUDE.md`, `docs/hallucination-log.md`
