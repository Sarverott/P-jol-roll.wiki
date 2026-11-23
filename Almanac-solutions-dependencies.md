> A copy of [docs/almanac/solutions/dependencies.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/dependencies.md) at commit `1eb38f5`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# Dependencies

- Never `npm audit fix --force`: it moves packages backwards, even to other
  packages of the same name. Put the ranges right, `npm update`, then
  `npm audit fix`.
- An advisory is judged by whether data from outside reaches it, not by its
  count.
- npm 11 runs no install script until it is listed in `allowScripts`.
- A tool that wraps another must pass its exit code on, or hooks block
  nothing: try a bad commit after any change to the hooks.
- Dependabot keeps them current (`.github/dependabot.yml`), through
  `dev/dependabot`.

## Cases

- [The git hooks let every commit through](Almanac-cataclistics-hooks-never-blocked)
- [`npm audit fix --force` moved packages backwards](Almanac-cataclistics-forced-audit-downgrade)
- [A fresh install has no `task` binary](Almanac-cataclistics-npm-install-scripts)
- [Biome's formatter of HTML breaks a Vue attribute with a string inside](Almanac-cataclistics-biome-html-quotes)
