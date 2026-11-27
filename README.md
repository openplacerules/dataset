# OpenPlaceRules registry snapshot (2026-11-27)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24586418.svg)](https://doi.org/10.5281/zenodo.24586418)

Dated, citable copy of the [OpenPlaceRules](https://openplacerules.org) registry: sourced, machine-readable place rules for camera glasses, recording, AI capture, robots and drones.

**This dataset is information only, not legal advice.**

Every entry is reported from a public source and is unverified by the owner of the place unless marked otherwise. An omitted activity is unspecified and is never “allowed”. Check the linked source before relying on an entry.

## Snapshot contents

| Figure | Value |
| --- | --- |
| Entries | 393 |
| Jurisdictions | 38 |
| Official sources | 365 |
| Owner-verified | 0 |
| Data generated | 2026-11-25T17:47:45+0000 |
| Snapshot packaged | 2026-11-27 |

Of 95 entries that state a camera-glasses rule, 77 say they are not permitted, 16 say they are restricted, and 2 say they are permitted. 142 entries report that drones are not permitted.

Live figures, which may move on after this snapshot: <https://openplacerules.org/data/stats.json>

### Files

- `seed.json` — the full published registry (entries, sources, coordinates and simplified boundary polygons)
- `places.csv` — one row per place, with the five activity columns, coordinates, status and source URL
- `stats.json` — the counts above, frozen at the data-generated time
- `ATTRIBUTION.md` — OpenStreetMap and source-link credit
- `LICENSE` — Open Database License 1.0
- `CITATION.cff` and `.zenodo.json` — citation and Zenodo metadata. DOI: [10.5281/zenodo.24586418](https://doi.org/10.5281/zenodo.24586418)

Canonical live data: <https://openplacerules.org/data/seed.json> · CSV: <https://openplacerules.org/data/places.csv> · spec: <https://openplacerules.org/spec.html>

## Licence

The registry database is licensed under [ODbL-1.0](https://opendatacommons.org/licenses/odbl/1-0/). You may copy, distribute and adapt it provided you:

1. Credit “OpenPlaceRules” and link to <https://openplacerules.org>.
2. Keep the source links on each entry.
3. Share any adapted database under ODbL-1.0 (or a compatible licence) as the ODbL requires.

Boundary polygons and geocoded points are derived from OpenStreetMap (© OpenStreetMap contributors, ODbL). See `ATTRIBUTION.md`. The OpenPlaceRules specification is separately licensed CC-BY-4.0; project code is MIT. Those licences are not part of this snapshot.

## Columns in `places.csv`

`id`, `name`, `kind`, `country`, `region`, `lat`, `lng`, `camera_glasses`, `recording`, `ai_capture`, `robots`, `drones`, `status`, `expires`, `verification`, `source_type`, `source_url`, `retrieved`

Activity values, when present, are `prohibited`, `restricted` or `allowed`. An empty activity cell means the activity is unspecified, not that it is permitted.

## How to cite

OpenPlaceRules (2026). OpenPlaceRules registry snapshot (2026-11-27). Zenodo. https://doi.org/10.5281/zenodo.24586418. Data available under ODbL-1.0.

This archival copy is identical to the [v2026-11-27](https://github.com/openplacerules/dataset/releases/tag/v2026-11-27) snapshot and was published as [v2026-11-27.1](https://github.com/openplacerules/dataset/releases/tag/v2026-11-27.1) so Zenodo could mint the DOI. The concept DOI, which always resolves to the latest version, is https://doi.org/10.5281/zenodo.24586417. Also listed on the [press page](https://openplacerules.org/press/).

## Corrections

To correct an entry or claim a place, use the links on that place’s page at <https://openplacerules.org>, open an issue in the [site repository](https://github.com/openplacerules/openplacerules.github.io), or visit [Contribute](https://openplacerules.org/contribute/) and [Discussions](https://github.com/openplacerules/openplacerules.github.io/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).
