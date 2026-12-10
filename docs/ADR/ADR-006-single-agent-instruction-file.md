# ADR-006: CLAUDE.md is the only agent instruction file

**Status:** Accepted  
**Date:** 2026-12-09

## Context

The repo had two agent instruction files: `CLAUDE.md` (read by Claude Code) and `AGENTS.md` (read by Codex, Copilot and others). `AGENTS.md` was a 237-line copy of `CLAUDE.md`. Only three lines differed: its title, `# Select: Codex` in the impeccable install step, and `1. Read AGENTS.md (this file)` in the startup checklist.

Two copies of the same rules drift: an edit to one file is easy to miss in the other, and agents then follow different rules depending on which file they read.

The tools in use are Claude Code and Cursor. Cursor reads a root-level `CLAUDE.md` the same way it reads `AGENTS.md` (cursor.com/docs/rules). Codex and Copilot are not used.

## Decision

Keep `CLAUDE.md` as the single agent instruction file. Delete `AGENTS.md`. Do not recreate it.

## Alternatives considered

- **Keep both files in sync by hand** — the drift problem this ADR exists to stop.
- **`AGENTS.md` as the main file, `CLAUDE.md` importing it (`@AGENTS.md`)** — works, but adds an indirection only needed for tools this project doesn't use.
- **Symlink `AGENTS.md` → `CLAUDE.md`** — one source, but unnecessary: both tools in use already read `CLAUDE.md`.

## Consequences

- All agent rules, the file map and the startup checklist live in `CLAUDE.md` only.
- Codex, Copilot and other `AGENTS.md`-only tools get no project instructions. If one of them is adopted later, write a new ADR and add an `AGENTS.md` that imports or points to `CLAUDE.md`. Do not copy it.
- `.repo-hygiene/profile.json` lists only `CLAUDE.md` under `agent_instruction_files`.
