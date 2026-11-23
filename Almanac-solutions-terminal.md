> A copy of [docs/almanac/solutions/terminal.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/terminal.md) at commit `1eb38f5`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# The terminal

The launcher (bare `task`) and its REPL run tasks inside `script`, so their
output lands in its log.

- A REPL keeps the terminal raw; a task needs it cooked, or Ctrl+C is a
  byte.

## Cases

- [Ctrl+C in a task of the launcher does not stop it](Almanac-cataclistics-launcher-ctrl-c)
- [The web interface of the workflows lists none](Almanac-cataclistics-workflow-web-manifest)
