> A copy of [docs/almanac/cataclistics/hyparquet-zstd.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/hyparquet-zstd.md) at commit `700a395`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: hyparquet-zstd
labels: [bug]
status: solved
issue:
---

# The viewer cannot read the vectors

**Status:** solved · **Topic:** [viewer](Almanac-solutions-viewer) ·
**Chain:** `embed:parquet-zstd → hyparquet:unsupported`

## What happened

Parquet written with zstd could not be read by hyparquet alone.

## Cause

hyparquet reads snappy without an extra package.

## Solution

`scripts/embeddings/embed.py` writes snappy.

## Seen

- 2026-11-22: phase 17
