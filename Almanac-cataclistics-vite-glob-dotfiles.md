> A copy of [docs/almanac/cataclistics/vite-glob-dotfiles.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/vite-glob-dotfiles.md) at commit `1eb38f5`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: vite-glob-dotfiles
labels: [bug]
status: solved
issue:
---

# The index of language packs is missing from the viewer

**Status:** solved · **Topic:** [translations](Almanac-solutions-translations) ·
**Chain:** `build:web → vite:glob → pack-index:missing`

## What happened

`import.meta.glob` found every pack but `.index.json`.

## Cause

Vite's glob skips dotfiles.

## Solution

`.index.json` is imported by name, the packs by the glob.

## Seen

- 2026-11-22: phase 16
