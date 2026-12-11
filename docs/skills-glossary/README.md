# Skills glossary

A cheat sheet of the skills, plugins and agents Claude Code can use in this repo: what each one is for, where it lives and how to call it.

Location decided by Jupiter on Dec 9, 2026: `docs/skills-glossary/`. Inventory checked on Dec 9, 2026 by listing `.claude/`, `~/.claude/skills/`, `~/.claude/skills/synced/` and `~/.claude/plugins/`. Re-check after installing or removing anything.

## Words first

- **Skill**: a saved set of instructions Claude loads when a task matches. Think recipe card.
- **Plugin**: a bundle of skills (and sometimes tools) installed together. Think cookbook.
- **Agent (subagent)**: a helper Claude starts with a fresh, empty memory to do one job and report back.
- **MCP**: a live connection to an outside tool, like a browser or Figma.

## How to call a skill

1. **Type it**: `/skill-name`, for example `/jove-explainer` or `/impeccable audit`. Plugin skills use `/plugin:skill`, for example `/superpowers:brainstorming`.
2. **Ask for it in words**: "use the brainstorming skill", "run jlp-repo-hygiene".
3. **Just describe the task**: Claude picks the skill whose description matches. Least reliable of the three.

Agents are called in words: "run the design-review agent".

## Where skills live

| Home | Path | Travels with |
|---|---|---|
| Repo | `.claude/skills/`, `.claude/agents/` | Anyone who clones this repo |
| Mac | `~/.claude/skills/`, plugins in `~/.claude/settings.json` | This Mac only |
| Synced | claude.ai account (`~/.claude/skills/synced/`) | Your login, on any machine |

Rule: **one home per skill.** Repo if this repo needs it to work. Mac or synced if it's a personal habit, never both.

## Core for this repo

| Skill | Home | Use it to | Call |
|---|---|---|---|
| impeccable | Repo | Design direction, audits and critiques. Run `audit` before any PR, `critique` before a new section ships (CLAUDE.md) | `/impeccable audit` |
| design-review (agent) | Repo | Check the running site at 1440, 768 and 375px after any UI change. Read-only | "run the design-review agent" |
| absolutely-certain | Mac + synced (duplicate) | Check every claim against its real source before a plan, deletion or fact | `/absolutely-certain` |
| jlp-anti-duplication | Synced | Search `src/` for an existing component, hook or util before writing a new one | "use jlp-anti-duplication" |
| jlp-repo-hygiene | Synced | Audit the repo for junk files and .gitignore gaps. Report only until you approve | "audit this repo" |
| jove-explainer | Mac | Plain-English explanation of a term, command or what Claude just did | `/jove-explainer` |

## Process (superpowers plugin, turned on for this repo in `.claude/settings.json`)

| Skill | Use it to | Call |
|---|---|---|
| brainstorming | Explore options before building anything new | `/superpowers:brainstorming` |
| writing-plans | Turn an agreed spec into step-by-step tasks | `/superpowers:writing-plans` |
| executing-plans | Work through a written plan with checkpoints | `/superpowers:executing-plans` |
| systematic-debugging | Find a bug's cause before fixing it | `/superpowers:systematic-debugging` |
| test-driven-development | Write the test first, then the code | `/superpowers:test-driven-development` |
| verification-before-completion | Prove it works before saying "done" | `/superpowers:verification-before-completion` |
| requesting-code-review / receiving-code-review | Ask for a review, or work through one | `/superpowers:requesting-code-review` |
| finishing-a-development-branch | Wrap up a branch: tests, merge or PR | `/superpowers:finishing-a-development-branch` |
| using-git-worktrees | Work on two branches at once in separate folders | `/superpowers:using-git-worktrees` |
| writing-skills | Write or edit a skill | `/superpowers:writing-skills` |

Also in the plugin: dispatching-parallel-agents, subagent-driven-development, diagnosing-superpowers, using-superpowers.

## Design and front end (Mac)

| Skill | Use it to |
|---|---|
| ui-ux-pro-max | Styles, palettes, font pairings, UI review |
| ui-styling | shadcn/ui and Tailwind component styling |
| design, design-system, brand | Tokens, brand identity, logos, style guides |
| banner-design, slides | Banners and HTML presentations |
| seo | SEO audit for this portfolio (meta tags, sitemap, Open Graph) |

Note: CLAUDE.md says impeccable is the one design-direction skill here. Don't stack these on top of it for direction; use them for narrow jobs only.

## Plugins (Mac, `~/.claude/settings.json` lines 3 to 7)

| Plugin | What it adds |
|---|---|
| playwright | Drives a real browser for screenshots and checks (used by design-review) |
| figma | Read and write Figma files |
| vercel | Deploys, logs, domains for the hosting service |
| frontend-design | General visual design guidance |
| screenwriting | Screenwriting skills, not used in this repo |

## Personal helpers (synced)

senior-engineer-partner (opinionated pairing and review), jove-explainer-page (builds a published interactive teaching page, made mainly for Claude Desktop; was `explainer`, renamed Dec 9 [Jupiter]. Also on the Mac at `~/.claude/skills/jove-explainer-page/` since Dec 9. Not the same skill as jove-explainer, which is the explainer for this repo [Jupiter, Dec 11]), jira-frontend-breakdown (ticket to frontend plan), human-writing (natural-sounding copy; third-party from MCPmarket, keeps its name [Jupiter]), walkthrough-builder (setup guides and handoff prompts), skill-creator (build and test skills), deep-research (multi-source research reports).

Job search: tailor, resume-tailor, resume-ats-optimizer, tech-resume-optimizer, job-description-analyzer.

Files and apps: docx, pdf, pptx, xlsx, docs, google-workspace, chrome-browser, built-in-browser, computer-use.

Other: art-director-dp, canvas-design, theme-factory, web-artifacts-builder, morning, import-memory, jove-political-data-viz.

## Known problems (proposed fixes only, nothing removed)

- **Same skill installed twice**: absolutely-certain, jira-frontend-breakdown and jove-political-data-viz each exist on the Mac and in synced. Pick one home for each.
- **Same name, different skill (fixed Dec 9)**: the Mac `explainer` was renamed `jove-explainer`. The claude.ai `explainer` (builds an interactive HTML page) is now `jove-explainer-page` [Jupiter]. Until the new one is uploaded and the old one switched off on claude.ai, the synced copy still shows as `explainer`.

## Portability goal [Jupiter]

Jupiter's personal skills and domain context should live in a GitHub template, so a new machine (for example a company laptop at a new job) can install them in one step. Planned as part of Phase 4 of `docs/work/domain-harness/HANDOFF.md`. Before anything goes into that template, strip client names, teammate names and employer paths (rule in `~/.claude/CLAUDE.md`, "Client info").
