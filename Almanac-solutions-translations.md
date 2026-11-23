> A copy of [docs/almanac/solutions/translations.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/translations.md) at commit `43e297b`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# Translations

How the packs are made and used is in [the guide](https://github.com/Sarverott/P-jol-roll/blob/development/docs/guides/translations.md);
here is what went wrong on the way.

- Vite's glob skips dotfiles: `.index.json` is imported by name.
- linkedom reports no `characterData` mutations: tests of the observer run
  in jsdom.
- Machine translation changes names: names, identifiers and named places
  stand in as numbers while the model works; a person reviews the rest.
- The packs are a submodule since phase 28, their gist the source: a checkout
  or an image without `git submodule update --init resources/locales` has no
  packs - the break of [the image without packs](Almanac-cataclistics-container-missing-locales)
  again - so every workflow that builds takes it, and `task init` names it.

## Cases

- [The index of language packs is missing from the viewer](Almanac-cataclistics-vite-glob-dotfiles)
- [Translations of what Vue renders later cannot be tested in linkedom](Almanac-cataclistics-i18n-test-dom)
- [Machine translation changes names and identifiers](Almanac-cataclistics-argos-mangles-names)
- [The release image does not build: language packs left out](Almanac-cataclistics-container-missing-locales)
