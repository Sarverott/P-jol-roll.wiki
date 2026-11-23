> A copy of [docs/almanac/cataclistics/action-required.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/action-required.md) at commit `43e297b`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: action-required
labels: [github_actions]
status: as designed
issue:
---

# Checks of a pull request opened by a workflow wait for a person

**Status:** as designed · **Topic:** [github-workflows](Almanac-solutions-github-workflows) ·
**Chain:** `phase-close:pull-request → checks:action-required`

## What happened

The checks of #23 (and of each phase-close pull request since) showed "action required".

## Cause

Runs started by a pull request that GitHub Actions itself opened wait for a person to approve them.

## Solution

Left as GitHub made it: the owner approves them. Agents do not.

## Seen

- 2026-11-22: #23, #28, #29
