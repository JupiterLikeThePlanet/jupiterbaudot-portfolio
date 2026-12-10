# Handoff: jove- prefix for Jupiter's skills (sync for Claude Desktop)

Written Dec 9, 2026 from a Claude Code session in the jupiterbaudot-portfolio repo, for the Claude Desktop Project "Design Engineering". Claude Desktop can't read the repo, so Jupiter pastes this file in. Everything you need is here. Supersedes the earlier version of this handoff.

## Why

Two different skills were both named `explainer`: one on Jupiter's Mac (short plain-English answer in chat) and one in his claude.ai account (builds an interactive HTML teaching page). Nothing warns when two places reuse a name, so a session can load the wrong one.

## The rules [Jupiter]

1. Every skill Jupiter created **or modified** gets the prefix `jove-`. Example: `jove-explainer`.
2. Third-party skills he installed unchanged keep their original name, with their source and license recorded (his rule L8).
3. One home per skill: Mac (`~/.claude/skills/`) or claude.ai, never both.

## Decided so far

| Old name | New name | Where it lives | Status |
|---|---|---|---|
| explainer (Mac, chat answer) | `jove-explainer` | Mac | Done Dec 9 |
| human-writing (MCPmarket, third-party) | keeps `human-writing` | claude.ai | Decided [Jupiter]: third-party, keeps its name |
| (new) | `jove-human-writing` | Mac **and** claude.ai | Jupiter's own skill (`author: local`, version 1.3.0), uploaded Dec 10. Same text in both places, so it's a duplicate. To do: pick one home |
| jlp-anti-duplication | `jove-anti-duplication` | claude.ai only | Decided [Jupiter] Dec 9. To do: rename on claude.ai |
| jlp-repo-hygiene | `jove-repo-hygiene` | claude.ai only | Decided [Jupiter] Dec 9. To do: rename on claude.ai |
| explainer (claude.ai, builds a page) | `jove-explainer-page` | claude.ai | Decided [Jupiter] Dec 9. Zip built at `~/Desktop/coding projects/SKILLS/jove-explainer-page.zip`. To do: upload it, then switch off the old `explainer` |
| jove-political-data-viz | no change | Mac and claude.ai | Already prefixed. Duplicate in both places: pick one home |

**Licenses on the two jlp skills.** jlp-anti-duplication is MIT (original by marcusgoll, Spec-Flow). jlp-repo-hygiene is Apache-2.0 (original by rootnode). Both licenses allow renaming a modified copy, but keep the original author and license lines in the `SKILL.md` header. Apache-2.0 also asks that modified files say they were changed, and the header already says "modified by Jupiter Like the Planet LLC". Keep that line.

## Still open (ask one at a time)

1. **Rename the two jlp skills on claude.ai** to `jove-anti-duplication` and `jove-repo-hygiene`. Check the current claude.ai help docs for how renaming works today (for example, whether the `name:` line in `SKILL.md` must change and the skill be re-uploaded) and say the date you checked. Don't guess the steps.
2. **The claude.ai `explainer`.** Name decided: `jove-explainer-page`, zip built. Only the upload and switching off the old one are left.
3. **Old human-writing copies.** The third-party human-writing is installed three times (twice in the claude.ai sync, once inside the `mcpmarket-me` plugin), all identical. Now that `jove-human-writing` exists, ask: keep one copy of the third-party one, or remove all three? Remove nothing without his yes on each.
4. **Skills with no author line.** Ask, one at a time, whether he wrote it, modified it, or installed it unchanged: absolutely-certain, art-director-dp, jira-frontend-breakdown, job-description-analyzer, resume-ats-optimizer, resume-tailor, senior-engineer-partner, tailor, tech-resume-optimizer, walkthrough-builder. Prefix only the first two kinds.
5. **Write the final list down** (rule L12). End by giving Jupiter one block of "old name to new name" to paste back into Claude Code.

Anthropic's built-in skills (docx, pdf, pptx, xlsx, skill-creator and others) are not his. Leave them alone.

## Back in Claude Code afterwards

Once the claude.ai renames are live, a Claude Code session:
- updates `CLAUDE.md` line 233 in the repo (`jlp-anti-duplication` becomes `jove-anti-duplication`);
- updates `docs/skills-glossary/README.md` and `docs/work/domain-harness/HANDOFF.md`;
- resolves the Mac duplicates (absolutely-certain, jira-frontend-breakdown, jove-political-data-viz, jove-human-writing), with his yes on each.

These wait until the renames are live so the repo never points at a name that doesn't exist yet.

## Rules for this session

- One question at a time. Tag each decision `[Jupiter]`.
- Never delete or rename anything without his yes on each item.
- No em dashes in anything written in his name.
