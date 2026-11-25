> A copy of [docs/almanac/README.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/README.md) at commit `c126400`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# Almanac

The place for what the project learnt the hard way: problems met while
working with the law's data and the tools around it, how each was solved,
the topics they belong to, and the rules that came out of them. It is the
almanac of BOS (the Blacksmith Organization System, its `docs/almanac/`)
tried out in one project: the same kinds of knowledge, kept as data that
code reads and as pages people read.

| Part | What it holds | Read by |
| --- | --- | --- |
| [cataclistics/](#cases) | one page per case: what happened, its cause, the solution, where it was seen. Each page is an issue ready for GitHub | people, `task almanac:issues` |
| [solutions/](#topics) | one article per topic: what to know before touching it, and its cases | people |
| [patterning/p-jol-roll.json](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/patterning/p-jol-roll.json) | each case as a chain of events up to the one where it broke (its cataclysm), with its solution | `task almanac:recall`, `task almanac:predict` |
| [rulesets/p-jol-roll.json](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/rulesets/p-jol-roll.json) | the rules of AGENTS.md as data: the first rule that applies decides | `task almanac:judge` |
| [FAQ](Almanac-faq) | short answers to what is asked again and again | people |

## How it is used

```sh
task almanac:recall -- hub:push hub:           # which cases began like this, and what solved them
task almanac:predict -- hub:push               # what followed this before
task almanac:judge -- push dataset --actor agent   # violation: Hugging Face is the owner's
task almanac:cases                             # every case with its issue, when opened
task almanac:issues:open -- hub-binary-text   # the case opened on GitHub (asks; the owner's move)
```

An event is written `<where>:<what>` (`hub:push`, `tsc:module-not-found`);
`recall` takes a start of one too (`hub:`). Chains seen more often weigh
more in `predict`, as in BOS (`src/almanac/patterning.ts` follows BOS's
`src/core/patterning.ts`).

## A new case

When something breaks and is solved:

1. a chain in `patterning/p-jol-roll.json`: `id`, `title`, `events`,
   `cataclysm`, `solution`, `seen` (runs, logs, versions), `topic`, `page`;
2. its page `cataclistics/<id>.md`, with front matter `id`, `labels`
   (labels that exist on GitHub), `status`, and `issue` left empty;
3. a line in the article of its topic, `solutions/<topic>.md`.

`tests/almanac.test.ts` checks that chains, pages and articles point at
each other. Opening the issue is the owner's move: `task almanac:issues:open --
<id>` makes it with `gh`, closes a solved one at once as completed
(so it can be found, and it says how it was solved), and writes its number
into the page.

## Cases

| Topic | Cases |
| --- | --- |
| [Hugging Face](Almanac-solutions-hugging-face) | [129th commit of an hour](Almanac-cataclistics-hub-commit-limit) · [a text taken for binary](Almanac-cataclistics-hub-binary-text) · [the space keeps old files](Almanac-cataclistics-hub-push-never-deletes) · [the space writes into the bucket](Almanac-cataclistics-space-cache-in-bucket) |
| [Texts of PDFs](Almanac-solutions-pdf-texts) | [a damaged PDF](Almanac-cataclistics-damaged-pdf) · [a producer in UTF-16](Almanac-cataclistics-utf16-producer) |
| [Security](Almanac-solutions-security) | [the first CodeQL scan](Almanac-cataclistics-codeql-first-scan) |
| [Containers](Almanac-solutions-containers) | [language packs left out of the image](Almanac-cataclistics-container-missing-locales) · [a `?raw` import outside `src/`](Almanac-cataclistics-container-bundler-imports) · [port 5353](Almanac-cataclistics-mdns-port) |
| [Dependencies](Almanac-solutions-dependencies) | [hooks that blocked nothing](Almanac-cataclistics-hooks-never-blocked) · [a forced audit fix](Almanac-cataclistics-forced-audit-downgrade) · [install scripts of npm 11](Almanac-cataclistics-npm-install-scripts) · [Biome breaks quoted Vue attributes](Almanac-cataclistics-biome-html-quotes) |
| [GitHub workflows](Almanac-solutions-github-workflows) | [Dependabot](Almanac-cataclistics-dependabot-flow) · ["action required"](Almanac-cataclistics-action-required) · [a bump left behind](Almanac-cataclistics-bump-left-behind) · [Copilot's pull requests into master](Almanac-cataclistics-copilot-prs-to-master) |
| [Translations](Almanac-solutions-translations) | [Vite skips dotfiles](Almanac-cataclistics-vite-glob-dotfiles) · [linkedom and the observer](Almanac-cataclistics-i18n-test-dom) · [names changed by the model](Almanac-cataclistics-argos-mangles-names) |
| [The viewer](Almanac-solutions-viewer) | [sigma's edges](Almanac-cataclistics-sigma-edges) · [parquet in zstd](Almanac-cataclistics-hyparquet-zstd) · [two servers, no notices](Almanac-cataclistics-inotify-watches) |
| [The source API](Almanac-solutions-source-api) | [`/changes` wants a time](Almanac-cataclistics-eli-changes-400) |
| [The terminal](Almanac-solutions-terminal) | [Ctrl+C in the launcher](Almanac-cataclistics-launcher-ctrl-c) · [no workflows in the web interface](Almanac-cataclistics-workflow-web-manifest) |
| [Language models](Almanac-solutions-models) | (phase 30, lines only) |
| [The repository](Almanac-solutions-repository) | [the media submodule](Almanac-cataclistics-gist-submodule) · [checked before the last change](Almanac-cataclistics-checked-before-last-change) |

## Topics

Every article of `solutions/` is listed above. What BOS's almanac also
has - roles, scenarios, simulations, knowledge - is not used here yet.
