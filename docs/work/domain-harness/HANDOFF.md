# Handoff: build the domain harness

Written Dec 9, 2026 from the Claude Desktop Project "Design Engineering" (Jupiter's planning space on claude.ai). Claude Code sessions can't read that project, so everything you need is in this file.

## What a domain harness is

A harness is everything wrapped around the model that shapes its output. Claude Code is the base harness. The **domain harness** is Jupiter's own layer on top of it: his rules, skills, agents, hooks, context files, an interface and a feedback loop, built for his design engineering work.

**Why it matters:** it is a core goal of this whole effort, not a side task. The personal site is the first repo to run it. When site #2 starts, the harness gets extracted into a reusable template so every new portfolio site and client site starts with the same setup. `[PROPOSED, needs Jupiter's yes]`: extraction happens when site #2 starts, not before.

It was planned on Dec 7 and 8 and never written into this repo. That's why this file exists.

## The eight parts, and what this repo has today

Verified by reading the repo on Dec 9, 2026 (commit 89e17d3, branch main):

| Part | What it is | Exists today | Gap |
|---|---|---|---|
| Rules | Standing instructions | `CLAUDE.md` (single instruction file, ADR-006), "Agent workflow" section | No section names the harness or lists its parts |
| Skills | Reusable instructions loaded when a task matches | `.claude/skills/impeccable`, the superpowers plugin (enabled in `.claude/settings.json`), jlp-anti-duplication and jlp-repo-hygiene (Jupiter's modified skills, renaming to `jove-`). Full list with homes: `docs/skills-glossary/README.md` | Most skills live outside the repo (Mac `~/.claude/skills/` or claude.ai sync), so a clone or new machine doesn't get them. Duplicates across homes (Dec 9 check) |
| MCP | Live connections to tools | Playwright plugin, enabled user-level in `~/.claude/settings.json`; permissions in `.claude/settings.local.json` (gitignored) | Not in the repo, so a clone doesn't get it. Listed in the glossary |
| Hooks | Scripts that run on events | `UserPromptSubmit` hook in `.claude/settings.json` that reminds every prompt to use absolutely-certain | Reminder only. No check that blocks a reply without evidence |
| Subagents | Helpers with fresh context | `.claude/agents/design-review.md` (read-only reviewer) | None |
| Context | Files sessions read | `docs/PROJECT_PLAN.md`, `docs/VISUAL_DIRECTION.md`, `docs/COPY.md`, `docs/ADR/`, `docs/work/<slug>/` job folders | `~/.claude/CLAUDE.md` exists (corrected Dec 9) with personal working-style rules, but not yet the L0 to L12 cross-project rules |
| Interface | How Jupiter sees and steers the work | Not defined | `[PROPOSED]` Storybook plus slash commands. Jupiter decides |
| Feedback loop | Every miss becomes a permanent rule | Not built | No hallucination log, fix log or changelog in this repo. No command to log a miss |

## How to work with Jupiter

- Ask first for anything that is his call: framework, hosting, services, architecture, repo structure, conventions. Tag every decision `[Jupiter]` or `[PROPOSED]`.
- Read the real file before any claim about it. Cite the file and line beside the claim.
- Never delete, move or rename files without his yes on each item.
- One question at a time. One action per step. End with one clear next task.
- Default to the most common convention. Any departure needs a cited source and his yes.
- No em dashes in anything written in his name.

## Phase 0: confirm the picture
1. Read this file, `CLAUDE.md`, `.claude/settings.json` and `docs/ADR/`.
2. Check the table above against the repo. Report anything that changed.
Check: Jupiter confirms the table is right.

## Phase 1: decide the shape (brainstorm, don't build)
1. Use the superpowers brainstorming skill on "the domain harness for this repo and future sites".
2. Lay out options for: where the harness is documented (for example an ADR plus a "Domain harness" section in CLAUDE.md), the interface, and the feedback loop. Wait for Jupiter's pick on each.
3. Save the spec to `docs/work/domain-harness/spec.md`.
Check: every decision in the spec is tagged `[Jupiter]`.

## Phase 2: write it where sessions read it
1. Add what Jupiter approved to `CLAUDE.md` (and an ADR if he picked one).
2. Draft `~/.claude/CLAUDE.md`, the user-level file every Claude Code session on this Mac loads in every repo. Start from the cross-project rules below. Show Jupiter the draft before writing it.
Check: a fresh Claude Code session, asked "what is our domain harness?", answers correctly without this file open.

## Phase 3: the feedback loop
1. With Jupiter's yes on names and places, add a hallucination log, a fix log and a changelog. He keeps these in his other repos; check one of them for the format before inventing one.
2. `[PROPOSED]` Add a way to log a miss in one step (a skill or command), which appends to the log and, on the second time the same miss happens, proposes a new rule.
Check: log one real miss end to end.

## Phase 4: plan the template (plan only)
1. List each harness file as generic (goes in the template) or site-specific (stays here).
2. Do not create a new repo. Jupiter decides when.
3. **Portability goal [Jupiter], Dec 9:** the template also carries Jupiter's personal skills and domain context (everything now on his Mac or in his claude.ai account), so a new machine, for example a company laptop, can install it in one step. Strip client names, teammate names and employer paths first (`~/.claude/CLAUDE.md`, "Client info"). The skill inventory to start from is `docs/skills-glossary/README.md`.
Check: Jupiter approves the list.

## Cross-project rules for ~/.claude/CLAUDE.md

From Jupiter's lessons log (maintained in the Claude Desktop Project). Keep the rule text; drop the history.

- **L0** Ask first on framework, hosting, paid services, architecture, repo structure and conventions. Tag decisions `[Jupiter]` or `[PROPOSED]`.
- **L1** Read the real file before claiming it exists or doesn't.
- **L2** Never point back to "the list" or "the four agents". Restate the name, path, what it is and what changes.
- **L3** Render and look before presenting UI or 3D.
- **L4** No design build without reference images, real assets and one human decision.
- **L5** Check versions, tool names and config formats against current docs, with the date.
- **L6** Every science, data or legal fact gets a source or an UNVERIFIED tag.
- **L7** Check source data against a second source. Log every data correction.
- **L8** Read every line of a third-party skill before using it. Record its source and license.
- **L9** CLAUDE.md is the only instruction file unless a tool that needs AGENTS.md joins.
- **L10** List the real local path before writing scripts or handoffs.
- **L11** Default to the most common convention; departures need a source and Jupiter's yes.
- **L12** When a goal or decision is agreed, write it in the same session where the sessions that act on it will read it, and say where. A decision that lives only in chat counts as not made.

## What you can't do
You can't type slash commands for Jupiter, approve permission prompts, write outside this repo without asking (including `~/.claude/`), or push to GitHub. Hand him each of those as one clear instruction.
