> A copy of [docs/almanac/cataclistics/argos-mangles-names.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/argos-mangles-names.md) at commit `700a395`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: argos-mangles-names
labels: [bug]
status: partly solved: the packs wait for a person to review them
issue:
---

# Machine translation changes names and identifiers

**Status:** partly solved: the packs wait for a person to review them · **Topic:** [translations](Almanac-solutions-translations) ·
**Chain:** `i18n:translate → argos:transliterates → pack:wrong-names`

## What happened

Ukrainian turned Latin names into Cyrillic; `huggingface`, `Taskfile`, paths and `SHA-256` came out changed; "Bucket" became "Bukiet".

## Cause

argos transliterates letters but never numbers.

## Solution

Names in `keep`, identifiers and `{named}` places stand in as numbers from 701 while the model works; a text that is one identifier gets no hook; a person fixes an entry and lists it in `reviewed`, which is never overwritten.

## Seen

- 2026-11-22: phase 16
