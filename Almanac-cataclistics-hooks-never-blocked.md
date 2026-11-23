> A copy of [docs/almanac/cataclistics/hooks-never-blocked.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/hooks-never-blocked.md) at commit `43e297b`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: hooks-never-blocked
labels: [bug, dependencies]
status: solved
issue:
---

# The git hooks printed errors and let every commit through

**Status:** solved · **Topic:** [dependencies](Almanac-solutions-dependencies) ·
**Chain:** `commit → hook:biome-failed → go-task:exit-0 → commit:accepted`

## What happened

A failed Biome check in pre-commit printed its errors and the commit went on - since the hooks were made.

## Cause

`@go-task/cli` 3.45.4 runs the task binary and throws its exit code away; `npm audit fix` had moved it back to that version.

## Solution

`@go-task/cli` `^3.54.0`, which ends with the task's code. A bad message or a badly formatted file stops the commit now (exit 201).

## Seen

- 2026-11-13: notes of agents
