# Metroportal public data

The machine-readable data behind [Metroportal](https://mp.vstxx.com): the Metropolitan Prestige Index and [Metroportal Community](https://mpc.vstxx.com). Every file is generated from the same source the sites use and checked against the live sites before it is published.

- **Index:** model 1.8.0, data as of 2026-12-16. Matches the live research site.
- **Community:** live data as of 2026-12-16T21:39:34.000Z, catalogue edition 2026-12-12.
- **Mirror version:** `1.8.0+2026-12-16.community-20261216T213934Z`. File sizes and SHA-256 digests are in [manifest.json](manifest.json).

## Contents

### Metropolitan Prestige Index (`index/`)

| Dataset | Files | Records | Licence |
| --- | --- | ---: | --- |
| Rankings | `index/rankings.json`, `index/rankings.csv` | 51 | CC BY 4.0 |
| Metropolitan areas | `index/metros.json`, `index/metros.csv` | 51 | CC BY 4.0 |
| Category scores | `index/category-scores.json`, `index/category-scores.csv` | 51 | CC BY 4.0 |
| Metro profiles | `index/profiles/` | 51 | CC BY 4.0 |
| Component scores | `index/component-scores.json`, `index/component-scores.csv` | 1,122 | CC BY 4.0 |
| Hotel inventory | `index/hotels.json`, `index/hotels.csv` | 638 | CC BY 4.0 |
| Hotel brands | `index/brands.json`, `index/brands.csv` | 57 | CC BY 4.0 |
| Skyline counts | `index/skyline.json`, `index/skyline.csv` | 51 | CC BY 4.0 |
| Source observations | `index/observations.json`, `index/observations.csv` | 7,422 | CC BY 4.0 |
| Evidence registers | `index/source-evidence.json`, `index/input-register.csv` | 7,328 | CC BY 4.0 |
| Methodology and scoring formulas | `index/methodology.json`, `index/methodology.md`, `index/data-sources.md`, `index/score-snapshot.json` | 8 | CC BY 4.0 |
| Index statistics | `index/stats.json` | 1 | CC BY 4.0 |

### Metroportal Community (`community/`)

| Dataset | Files | Records | Licence |
| --- | --- | ---: | --- |
| Community catalogue | `community/catalogue.json`, `community/catalogue.csv` | 5,521 | CC BY-SA 4.0 |
| Skyscraper database | `community/skyscrapers.json`, `community/skyscrapers.csv` | 5,158 | CC BY-SA 4.0 |
| Real estate catalogue | `community/real-estate.json`, `community/real-estate.csv` | 20 | CC BY-SA 4.0 |
| Hotel catalogue | `community/hotels.json`, `community/hotels.csv` | 343 | CC BY-SA 4.0 |
| Community additions | `community/additions.json`, `community/additions.csv` | 3 | CC BY-SA 4.0 |
| Cities | `community/cities.json`, `community/cities.csv` | 238 | CC BY-SA 4.0 |
| Rankings | `community/rankings.json`, `community/rankings.csv` | 4 | CC BY 4.0 |
| Aggregate votes | `community/votes/` | 75 | CC BY-SA 4.0 |
| Skyscraper of the Month winners | `community/monthly-winners.json`, `community/monthly-winners.csv` | 0 | CC BY 4.0 |
| Standings, statistics and rules | `community/standings.md`, `community/stats.json`, `community/methodology.json` | 4 | CC BY-SA 4.0 |

Aggregate vote totals only. Accounts, individual ballots, IP data and uploads are never published.

### Images (`images/`)

389 photos from Wikimedia Commons, each under the free licence listed in [images/credits.csv](images/credits.csv) and checked against Commons when the mirror was built. Photos without verified redistribution rights are left out (2,039; reasons in [LICENSE.md](LICENSE.md)).

### API documentation (`api/`)

OpenAPI 3.1 descriptions and reference pages for the live, read-only APIs: [research](api/research-api.md) (`https://mp.vstxx.com/api/v1/`) and [Community](api/community-api.md) (`https://mpc.vstxx.com/api/v1/`). Both support filtering, sorting, pagination with exact totals, CSV output and attribution on every response.

## Formats

JSON files carry `title`, `publisher`, version or date, `licence`, `records`, field descriptions where the API documents them, and `data`. CSV files have one header row, UTF-8 and CRLF line ends; nested values are JSON in the cell. Profiles and evidence files are compact JSON.

## Updates and versioning

The mirror is rebuilt automatically several times a day. A rebuild is published only when it passes its checks: record counts against the published statistics, vote totals and ranks against each ranking, field names against the API documentation, data dates and count times, and research files byte for byte against the live site. Each published change is a commit; each new index release is also tagged `index-v<model>-<date>`. `manifest.json` lists every file with its digest and the checks that passed.

## Citation

> Metroportal. Metropolitan Prestige Index, model 1.8.0, data as of 2026-12-16. https://mp.vstxx.com/

> Metroportal Community, “<ranking title>”, https://mpc.vstxx.com/ (retrieved <date>).

Every observation names its original publisher and URL. Cite that publisher for an underlying figure. [CITATION.cff](CITATION.cff) has the machine-readable form.

## Licence

Metroportal’s own data is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Files that include Community catalogue entries, which are adapted from Wikipedia lists, are under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Third-party figures keep their publishers’ terms, and some values are withheld. See [LICENSE.md](LICENSE.md) for the terms of each dataset, the third-party audit and the exclusions.

Contact: contact@vstxx.com
