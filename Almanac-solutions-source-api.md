> A copy of [docs/almanac/solutions/source-api.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/source-api.md) at commit `700a395`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# The source API

ELI API of Sejm (`https://api.sejm.gov.pl/eli`) is open and changes without
notice. The gatherer is polite: its own User-Agent, two requests at a time,
and gathering is started by the owner.

- A failed request must fail the run, not only a line of the log.
- When the API answers 400 to what worked before, one request with the
  project's User-Agent tells what it wants now.

## Cases

- [`gather:changes` fails: the API wants a time, not a day](Almanac-cataclistics-eli-changes-400)
- [A damaged PDF stops the whole text run](Almanac-cataclistics-damaged-pdf)
