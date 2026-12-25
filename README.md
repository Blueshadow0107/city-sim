# city-sim

Cities through time (2357 BCE → 2025), built from real data. Main entry point: **`dist/city_pillars.html`** (single-file WebGL2 globe with city pillars, political/religion layers, model routes, and Roman roads; see `AGENTS.md` for the full build chain and deep-link flags).

## Data (not in git)
`data/` is a symlink to the HDD (`Backup Plus1/projects/city-sim-data`).
Sources: Stadestér 1.0 (Zenodo 17180328, MIT) — non-metro-adjusted cities + 5' population rasters; Natural Earth; Cliopatria polities; Wikidata religion; Itiner-e Roman roads.
Fetch with `scripts/fetch_zenodo.sh 17180328 <file> <dest>` (resumable).

## Build
```
uv run python src/build_political.py # polity rasters, colours, religion -> data/processed/political.json
uv run python src/build_roads.py     # Roman roads -> data/processed/roads.json
uv run python src/build_pillars.py   # cities, land mask, pop grid -> data/processed/pillars.json
uv run python src/build_views.py     # crops rasters + city series -> data/processed/city_views.json
uv run python src/build_world.py     # quarter-res world rasters + 4.5k cities -> data/processed/world.json
uv run python src/build_atlas.py     # inlines data -> dist/city_pillars.html (main) + city_globe / city_world / city_atlas
uv run python src/crop_xian.py       # static era figure -> figures/xian_eras.png
```
Open the html files in any browser (they work offline apart from Google Fonts).
Deep links for checking a state: `dist/city_atlas.html#<view 0-3>_<year>` (e.g. `#3_1520`),
`dist/city_world.html#<w or jump 0-3>_<year>` (e.g. `#w_750`).

## Notes
- Rasters are 4320x2160 RGBA PNGs: the 4 bytes (big-endian) are one uint32 population per 5' cell.
- Use the non-metro-adjusted JSON; the metro-adjusted one subtracts suburbs from the core city.
