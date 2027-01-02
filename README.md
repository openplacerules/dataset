# OpenPlaceRules registry

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24586418.svg)](https://doi.org/10.5281/zenodo.24586418)

Sourced, machine-readable place rules for camera glasses, recording, AI capture, robots and drones, from the [OpenPlaceRules](https://openplacerules.org) registry.

**This dataset is informational, not legal advice or permission.** Every entry is reported from a public source and is unverified by the owner of the place unless marked otherwise. An omitted activity is unspecified and is never “allowed”. Unknown does not mean allowed. Local law and the signs on site still apply. Check the linked source before relying on an entry.

The files in this repository are kept in step with the live registry. For a dated, citable archival copy, use the [2026-11-27 snapshot](https://doi.org/10.5281/zenodo.24586418) (393 entries in 38 jurisdictions).

## Current counts

Figures below are from the registry export in this repository (`stats.json`). They will move as the live registry is updated.

| Figure | Value |
| --- | --- |
| Entries | 1,284 |
| Jurisdictions | 49 |
| Official sources | 1,280 |
| Owner-verified | 0 |
| Data generated | 2027-01-02T15:16:24+0000 |

Of 201 entries that state a camera-glasses rule, 149 say they are not permitted and 52 say they are restricted. 430 entries report that drones are not permitted, 179 that they are restricted, and 1 that they are permitted.

Live figures, which may move on after this export: <https://openplacerules.org/data/stats.json>

## Files and formats

- `seed.json` — the full published registry (entries, sources, coordinates, simplified boundary polygons, and, where known, a chain’s listed sites)
- `places.csv` — one row per place, with the five activity columns, coordinates, status and source URL
- `stats.json` — the counts above, frozen at the data-generated time
- `ATTRIBUTION.md` — OpenStreetMap, official site-list and source-link credit
- `LICENSE` — Open Database License 1.0
- `CITATION.cff` and `.zenodo.json` — citation metadata for the dated 2026-11-27 archival snapshot. DOI: [10.5281/zenodo.24586418](https://doi.org/10.5281/zenodo.24586418)

Canonical live data: <https://openplacerules.org/data/seed.json> · CSV: <https://openplacerules.org/data/places.csv> · spec: <https://openplacerules.org/spec.html>

### API

A versioned, CORS-enabled static JSON API describes the same registry:

- Index: <https://openplacerules.org/api/v1/index.json>
- OpenAPI description: <https://openplacerules.org/api/v1/openapi.json>
- Developer notes (near tiles, chains and operators, status values): <https://openplacerules.org/developers/>

There is no query string, no authentication and no rate limit beyond the host’s.

## Quick start

Everything below runs against the files in this repository, or the live site. It needs `git`, `jq` and Python 3 (standard library only).

```bash
git clone --depth 1 https://github.com/openplacerules/dataset.git && cd dataset

# Every place where a source says drones are not permitted (name, country, source link)
jq -r '.entries[] | select(.rules.drones == "prohibited") | [.name, .country, .source.url] | @tsv' seed.json | head -5
```

```python
import json
entries = json.load(open("seed.json"))["entries"]
glasses = [e for e in entries if e["rules"].get("camera_glasses") == "prohibited" and e["status"] == "in_force"]
print(len(glasses), "in-force entries say camera glasses are not permitted")
for e in glasses[:3]:
    print(e["name"], "|", e["source"]["url"], "| source read", e["retrieved"])
```

Each entry carries `retrieved`, the day its public source was last read. An activity that is missing from `rules` is unspecified, never allowed, and entries with `status` other than `in_force` (for example `proposed`) should not be shown as binding.

To ask "what are the rules at this point?" without handling geometry yourself, use the [static API, MCP server and tested snippets](https://openplacerules.org/integrations/) or see [real examples](https://openplacerules.org/examples/). An answer of `unknown` never means allowed: since API 1.4.0 every unknown from those clients carries a machine-readable `reason` (`tile_not_listed`, `lookup_error` or `no_matching_rule`), see [When the answer is unknown](https://openplacerules.org/developers/#unknown).

## Licence

The registry database is licensed under [ODbL-1.0](https://opendatacommons.org/licenses/odbl/1-0/). You may copy, distribute and adapt it provided you:

1. Credit “OpenPlaceRules” and link to <https://openplacerules.org>.
2. Keep the source links on each entry.
3. Share any adapted database under ODbL-1.0 (or a compatible licence) as the ODbL requires.

Boundary polygons, geocoded points and some site outlines are derived from OpenStreetMap (© OpenStreetMap contributors, ODbL). Court and tribunal locations from GOV.UK Find a Court or Tribunal contain public sector information licensed under the Open Government Licence v3.0. See `ATTRIBUTION.md`. The OpenPlaceRules specification is separately licensed CC-BY-4.0; project code is MIT. Those licences are not part of this dataset.

## Columns in `places.csv`

`id`, `name`, `kind`, `country`, `region`, `lat`, `lng`, `camera_glasses`, `recording`, `ai_capture`, `robots`, `drones`, `status`, `expires`, `verification`, `source_type`, `source_url`, `retrieved`, `checked_at`, `valid_until`, `source_hash`, `needs_reread`

Activity values, when present, are `prohibited`, `restricted` or `allowed`. An empty activity cell means the activity is unspecified, not that it is permitted.

## How to cite

For the current export in this repository:

OpenPlaceRules contributors. OpenPlaceRules registry. <https://github.com/openplacerules/dataset>. Live site: <https://openplacerules.org>. Data available under ODbL-1.0. Informational, not legal advice.

For the dated archival snapshot (393 entries, packaged 2026-11-27):

OpenPlaceRules (2026). OpenPlaceRules registry snapshot (2026-11-27). Zenodo. https://doi.org/10.5281/zenodo.24586418. Data available under ODbL-1.0.

That archival copy is identical to the [v2026-11-27](https://github.com/openplacerules/dataset/releases/tag/v2026-11-27) snapshot and was published as [v2026-11-27.1](https://github.com/openplacerules/dataset/releases/tag/v2026-11-27.1) so Zenodo could mint the DOI. The concept DOI, which always resolves to the latest *archived* version, is https://doi.org/10.5281/zenodo.24586417. Also listed on the [press page](https://openplacerules.org/press/) and in [Awesome Public Datasets](https://github.com/awesomedata/awesome-public-datasets).

## Corrections

To correct an entry or claim a place, use the links on that place’s page at <https://openplacerules.org>, open an issue in the [site repository](https://github.com/openplacerules/openplacerules.github.io), or visit [Contribute](https://openplacerules.org/contribute/) and [Discussions](https://github.com/openplacerules/openplacerules.github.io/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).
