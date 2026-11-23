> A copy of [docs/almanac/cataclistics/eli-changes-400.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/eli-changes-400.md) at commit `700a395`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: eli-changes-400
labels: [bug]
status: solved
issue:
---

# `gather:changes` fails: the API wants a time, not a day

**Status:** solved · **Topic:** [source-api](Almanac-solutions-source-api) ·
**Chain:** `gather:changes → eli:400 → crawlee:logged-only → run:exit-0`

## What happened

`/changes/acts?since=2026-11-01` answered 400, and the run ended with 0.

## Cause

Since about November 2026 the API wants `yyyy-MM-ddTHH:mm:ss`; Crawlee only logged the failed request.

## Solution

The day is sent with a time; a run whose requests failed ends with 1.

## Seen

- 2026-11-22: phase 9
