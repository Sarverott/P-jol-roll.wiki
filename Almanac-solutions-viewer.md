> A copy of [docs/almanac/solutions/viewer.md](https://github.com/Sarverott/P-jol-roll/blob/development/docs/almanac/solutions/viewer.md) at commit `1eb38f5`, made by `task docs:wiki`. It is written there; a change here is lost with the next copy.

# The viewer

The one viewer of every interface (`src/gui/index.vue`): Bulma, mermaid
for ties, Cytoscape.js for their minimap, sigma.js for the map of the law.

- Sigma 4: `visibility: "hidden"` hides, 6-digit colours only, positions
  through `graphToViewport(graph.getNodeAttributes(node))`.
- Mermaid is loaded lazily (about 6 MB), only when an act has ties.
- Vectors are parquet in snappy, which hyparquet reads alone.

## Cases

- [The map of the law shows hidden edges in wrong colours](Almanac-cataclistics-sigma-edges)
- [The viewer cannot read the vectors](Almanac-cataclistics-hyparquet-zstd)
- [Notices of changed files stop when two api servers run](Almanac-cataclistics-inotify-watches)
