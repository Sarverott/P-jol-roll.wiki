> A copy of [docs/almanac/cataclistics/sigma-edges.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/sigma-edges.md) at commit `1eb38f5`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: sigma-edges
labels: [bug]
status: solved
issue:
---

# The map of the law shows hidden edges in wrong colours

**Status:** solved · **Topic:** [viewer](Almanac-solutions-viewer) ·
**Chain:** `map:draw → sigma:hidden-ignored → map:wrong`

## What happened

Edges meant to be hidden were drawn; some colours came out wrong.

## Cause

Sigma 4 hides by `visibility: "hidden"`, not `hidden: true`; an 8-digit short hex colour renders wrong.

## Solution

`visibility`, 6-digit colours with alpha apart; a node's position on screen is `graphToViewport(graph.getNodeAttributes(node))`.

## Seen

- 2026-11-22: phase 14
