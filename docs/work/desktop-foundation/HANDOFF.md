# Handoff: desktop foundation

**Date:** 2026-12-09
**For:** the next Claude Code (or Cursor) session that starts building this job.

## Where things stand

- Spec approved: `spec.md` (this folder).
- Plan written: `plan.md` (this folder), Tasks 0–9. Nothing built yet.
- Branch `setup/agent-toolkit` holds the agent toolkit, cleanup, COPY.md resync, spec and plan. Jupiter pushes it.

## Start here

1. Read `CLAUDE.md`, then `spec.md`, then `plan.md`.
2. Task 0: create `feat/desktop-foundation` from `setup/agent-toolkit` (`git switch -c feat/desktop-foundation`). The docs commit in Task 0 Step 1 is already done.
3. Run the plan subagent-driven (`superpowers:subagent-driven-development`). Jupiter may switch to native (`superpowers:executing-plans`) at any time.

## Rules that are easy to miss

- Claude never pushes or merges. Commit only when Jupiter says so.
- `motion` is the only approved new npm package. Tests use `node --test`, no test packages.
- Stop for Jupiter at: Task 6 chrome screenshots, Task 7 Get Info wording, Task 8 icon picks and before installing `unar`.
- Lint baseline is 2 errors, both `HireMeOverlay.tsx:56` (pre-existing). Run lint with `--ignore-pattern '**/._*'` (macOS sidecar files).
- Licensing of Apple/Microsoft icon art is settled for this non-commercial site; don't raise it.
