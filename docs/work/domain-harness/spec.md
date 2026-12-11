
# Domain harness spec

Phase 1 of `docs/work/domain-harness/HANDOFF.md`. Brainstormed Dec 10 and 11, 2026. Status: **approved by Jupiter Dec 11, 2026.** Next step: the build plan (`plan.md` in this folder, via superpowers writing-plans). Nothing below gets built before the plan, except the items marked **Done**.

Tags: `[Jupiter]` means Jupiter decided it. `[PROPOSED]` means it still needs Jupiter's yes. Untagged lines are facts, each with its source.

## What a domain harness is

The domain harness is Jupiter's own layer on top of Claude Code: rules, skills, agents, hooks, context files, an interface and a feedback loop, built for design engineering work. This repo runs it first.

## Why

[Jupiter] Two goals:

1. **Design:** flashy, branded work with motion and animation, and getting better at design along the way. Build reusable components and design templates as we go, so every project after this one starts ahead.
2. **Claude:** Jupiter leads a team of agents instead of writing handoffs. Context carries across sessions (later across people) with shared guardrails. Agents check each other's work. No wasted tokens.

## Goals, non-goals, anti-goals

**Goals**

- A design library Jupiter can browse, starting with what the site already has.
- Mechanical checks that catch Claude's most common misses before Jupiter sees them.
- Every miss logged once and turned into a rule on the second time.
- A fresh session in this repo knows the harness, the decisions and the active jobs without being told.

**Non-goals (not now)**

- [Jupiter] Start small.
- The GitHub template for other machines (Phase 4, later).
- Syncing with Claude Desktop ([Jupiter] lower priority).
- Making the design library public (later, after a custom theme).
- Design checks beyond what exists today (they come after the fact checker; not designed in this spec).

**Anti-goals (a failure even if it works)**

- Checks that are reminders Claude can skip. [Jupiter's history: the reminder hook exists and misses still happen.]
- Checks that burn model tokens on every reply.
- Claude logging anything as decided that Jupiter did not decide.
- Copies of the same skill in several homes that drift apart.

## Constraints

- No new npm packages without Jupiter's yes (`CLAUDE.md`, "Hallucination prevention").
- Writing outside this repo, including `~/.claude/`, needs Jupiter's yes for each change (handoff, "What you can't do").
- `CLAUDE.md` is the only agent instruction file (ADR-006).
- Handoffs are never committed (`CLAUDE.md` "Agent workflow", DRIFT-001).
- No em dashes in anything written in Jupiter's name.
- Versions and config formats are checked against npm or current docs, with the date (rule L5).

## Topic 1: Interface = the design library

[Jupiter] Dec 10: the interface is the design library (goal 1). The Claude-side wishes belong to topics 2 and 3.

**Approaches**

- **Storybook (picked, [Jupiter]):** the standard tool. A separate workbench, one story file per component state. Private by default, publishable later as its own small site, moves cleanly into the template, and knowing it is a hiring signal. Cost: new npm packages, and a custom theme before it goes public.
- **Hidden page in the site:** no new packages and on-brand from day one, but browsing, controls and routing are built by hand (no router in `package.json`), and it is harder to extract.
- **Dropped:** Ladle (less common, rule L11); a separate repo (no new repo until site #2).

**Decisions**

- [Jupiter] Audience: private at first, public later.
- [Jupiter] Starter set: the components in `src/components/` (desktop, interactions, modals) and the tokens in `src/styles/tokens.css` (colors, then fonts). The library grows as each new piece gets built.
- [Jupiter] Install in the build phase, after this spec is approved, with Jupiter's yes on the exact package list.
- Compatibility, checked Dec 10, 2026 against the npm registry: `@storybook/react-vite` 11.0.3 lists peer dependencies `vite ^8`, `react ^19`, `typescript ^6`, matching `package.json`.

## Topic 2: Feedback loop

### Costliest misses

[Jupiter] Dec 10, ranked by how often they happen across Jupiter's projects:

1. Versions, tool names and config formats written from memory instead of checked against npm or current docs. The most common.
2. Facts (science, data, legal) stated with no source.
3. Deciding for Jupiter: picking the stack, services or conventions and logging them as decided. The most expensive, because the work built on it gets redone.
4. Saying a file, name or path exists or doesn't without reading it.
5. A goal agreed in a planning chat that never reaches a file the working sessions read.

### Order of the checks

1. [Jupiter] **Git guard. Done Dec 10.** The `permissions.ask` list copied from `component-style-library/.claude/settings.json` into this repo's `.claude/settings.json`. Claude Code asks Jupiter before `git push`, `git commit`, `npm install`, `npm i` and `rm`. Moved up because DRIFT-001 (Dec 9) was a git miss.
2. [Jupiter] Fact checker.
3. [Jupiter] Design checks (showing UI without looking at it, the generic AI look). Not designed in this spec.

### Fact checker

[Jupiter] It flags, in this order:

1. Versions and tool names not checked against npm or current docs.
2. Facts with no source and no UNVERIFIED tag.
3. Decisions not tagged `[Jupiter]` or `[PROPOSED]`.
4. Claims about files or paths with no file read behind them.

[Jupiter] Reuse before writing new. Found Dec 10:

- `~/.claude/skills/absolutely-certain/SKILL.md`: read the source, cite it beside the claim. Covers flag 4 as a reminder.
- `component-style-library/.claude/hooks/check-em-dash.sh`: a hook script that scans text and pushes back on a match. The pattern to copy.

What hooks can do, checked Dec 10, 2026 at https://code.claude.com/docs/en/hooks: a `Stop` hook receives the reply text in `last_assistant_message`, can block with exit code 2 or `"decision": "block"` plus a reason, and receives `stop_hook_active` to avoid loops.

**Approaches**

- **A. Script `Stop` hook (picked, [Jupiter]):** built like `check-em-dash.sh`. Scans each reply for version numbers, untagged decisions and file paths, checks the session transcript for a matching `npm view`, docs fetch or file read in the same turn, and sends Claude back if one is missing. No model tokens. Strong on flags 1, 3 and 4; weak on flag 2.
- **B. `prompt` hook:** a model judges every reply. Better on flag 2, but runs every reply and cannot see file reads.
- **C. Fact-check reviewer agent** like `.claude/agents/design-review.md`: most thorough, runs only when called.
- **Dropped:** adding the flags to absolutely-certain only (a reminder; misses still happen); the `agent` hook type (experimental in the docs).
- [PROPOSED] Add C later if flag 2 misses keep slipping through.

[Jupiter] Dec 11, what clears a block:

- Flags 1 and 4 (versions, file claims): a real check in this session (`npm view`, a docs fetch, reading the file). A check from an earlier turn counts. An UNVERIFIED tag does not.
- Flag 2 (facts): a source or an UNVERIFIED tag (rule L6).
- Blocked a second time on the same reply (`stop_hook_active` true): the reply goes through with a visible warning line, and the miss is logged.

### Logs

[Jupiter] Three files, in Jupiter's existing format, one set per repo:

- `docs/hallucination-log.md`: wrong claims. **Exists** (one entry, DRIFT-001); referenced by `CLAUDE.md` "Agent workflow".
- `docs/fix-log.md`: what was fixed, the root cause, how it was verified. New.
- `CHANGELOG.md` at the repo root, Keep a Changelog format. New.

Sources checked Dec 10, 2026:

- https://keepachangelog.com/en/1.1.0/: "Call it `CHANGELOG.md`." Location not stated; repo root is common practice (UNVERIFIED).
- https://sre.google/sre-book/postmortem-culture/: the hallucination log is the AI version of a blameless postmortem, kept in "a team or organization repository of past incidents."
- https://code.claude.com/docs/en/best-practices: `CLAUDE.md` should hold "Anything you've had to correct twice already"; use a hook for rules that can't have exceptions.
- Companies usually keep fix details in pull requests, commits and the ticket tracker (UNVERIFIED). The fix log adds how each fix was verified.

[Jupiter] Dec 11, who writes what:

- Fix log: `log-miss` writes the entry once the fix is verified (miss, then fix, then proof).
- `CHANGELOG.md`: updated when a branch is finished, as one step of the wrap-up before a pull request.
- [Jupiter] No existing fix-log format was found (`pi-trading-dashboard` has none); use this starter, matching the hallucination log's style:

```
### [FIX-###] Short description
**Date:** YYYY-MM-DD
**Fixes:** DRIFT-### (or "none" if not from a logged miss)

**What was fixed:**
**Root cause:**
**How it was verified:** (command run, file read or screenshot, with its output)
**Files changed:**
```

### Logging a miss in one step

**Approaches**

- **B. Skill plus phrase-catching hook (picked, [Jupiter]).**
- A. Skill only: phrases depend on Claude judging a match, so they can be missed.
- Dropped: a plain shell script (cannot write "what happened" or "root cause", which come from the conversation).

**Decisions**

- [Jupiter] Mac-wide skill at `~/.claude/skills/log-miss/`, called with `/log-miss`. One copy for every repo on this Mac.
- [Jupiter] Trigger phrases: "log that", "log the hallucination", "log the guardrail", "use the log skill", and anything like them.
- [Jupiter] A script on a `UserPromptSubmit` hook in `~/.claude/settings.json` (Mac-wide, to match the skill; no hooks there today) spots the phrases and tells Claude to run the skill. No model tokens.
- [Jupiter] If a repo has no log files yet, the skill offers to create them from the starter format.
- [Jupiter] The second time the same miss happens, the skill proposes a new rule or hook and waits for Jupiter's yes.

### Skills glossary

- [Jupiter] **Done Dec 10.** `CLAUDE.md` "Agent workflow": when a skill, agent or plugin is added, renamed or removed, update `docs/skills-glossary/README.md` in the same change.
- `log-miss` goes in the glossary when built.

## Topic 3: Where the harness is written down

[Jupiter] Dec 10: two layers.

### Layer 1: this project's context, in this repo

- [Jupiter] Sessions in the Claude terminal and Cursor's terminal share this site's context through files in this repo. Handoffs stay.
- Handoffs are gitignored (DRIFT-001) but stay on disk, so every session on this Mac can read them.
- [Jupiter] **Done Dec 10.** `CLAUDE.md` startup checklist step 5: read any `docs/work/*/HANDOFF*.md` for active jobs.
- [Jupiter] **Done Dec 11.** `docs/project-context.md` is the decision log. `CLAUDE.md` startup checklist step 6 reads it; "Agent workflow" says small decisions that outlive one job go there (one line, dated, `[Jupiter]`), big ones get an ADR, job-only ones stay in the job's `spec.md`. Option B, retiring the file, was turned down.

### Layer 2: shared harness for every project on this Mac

- [Jupiter] Guardrails, logging, how Jupiter writes, how Claude should talk to Jupiter, and the best skills, shared by every repo on the drive.
- Already exists: `~/.claude/CLAUDE.md` and `~/.claude/skills/` load in every Claude Code session on this Mac.
- [Jupiter] Where a tool lives: Mac-wide (the toolbox) when every project should have it; in the repo only when it belongs to that project.

### Later: GitHub, for other machines

- [Jupiter] The Mac-wide layer goes on GitHub one day so it installs on a company laptop (portability goal in `docs/skills-glossary/README.md`; Phase 4 of the handoff). Strip client names, teammate names and employer paths first (`~/.claude/CLAUDE.md`, "Client info"). Not built now.

## Calls made after the builder check (Claude's calls, Dec 11, for Jupiter to check)

- **Fact checker lives Mac-wide** (`~/.claude/settings.json` plus a script in `~/.claude/hooks/`), following Jupiter's rule "Mac-wide when every project should have it": the misses were ranked across all projects, and the `[Jupiter]`/`[PROPOSED]` tags are a cross-project rule (L0).
- **Flag 3 (untagged decisions) is checked in files, not chat replies.** Miss #3 is "logging them as decided", which happens in files. So flag 3 runs as a `PostToolUse` hook on Write and Edit for decision files (a job's `spec.md`, `docs/project-context.md`, `docs/ADR/`), the same pattern as `check-em-dash.sh`. Flags 1, 2 and 4 stay on the `Stop` hook.
- **log-miss finds log files** by reading the repo's `CLAUDE.md` for log paths, then defaulting to `docs/hallucination-log.md`, `docs/fix-log.md` and `CHANGELOG.md`. It searches for an existing log before offering to create one, so no duplicates.
- **Storybook is local-only for now** (follows "private at first"). No deploy, no Vercel changes.
- **Approving this spec also approves** adding `.storybook/` and `src/**/*.stories.tsx` to the `CLAUDE.md` file structure.
- **The em-dash check is not part of this build.** Copying it in can be a later one-line decision.

## Left to the builder

- Exact patterns the fact checker and the phrase hook match, and tuning them against false alarms.
- Storybook config files and story layout, following the project's existing conventions.
- Starter content of `CHANGELOG.md`, following Keep a Changelog 1.1.0.
