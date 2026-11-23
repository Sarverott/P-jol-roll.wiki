> A copy of [docs/almanac/cataclistics/i18n-test-dom.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/cataclistics/i18n-test-dom.md) at commit `43e297b`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

---
id: i18n-test-dom
labels: [bug]
status: solved
issue:
---

# Translations of what Vue renders later cannot be tested in linkedom

**Status:** solved · **Topic:** [translations](Almanac-solutions-translations) ·
**Chain:** `test:i18n → linkedom:no-characterdata → observer:silent`

## What happened

The observer never saw Vue writing a text node again.

## Cause

linkedom reports no `characterData` mutations; node has no global MutationObserver.

## Solution

`follow()` takes the Observer as a parameter; that test runs in jsdom, as browsers do.

## Seen

- 2026-11-22: phase 16
