# Licences

Checked 2026-12-15. This file says which terms apply to each dataset in this repository. It does not change the rights of any third party.

## Datasets

| Dataset | Files | Licence |
| --- | --- | --- |
| Rankings | `index/rankings.json`, `index/rankings.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Metropolitan areas | `index/metros.json`, `index/metros.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Category scores | `index/category-scores.json`, `index/category-scores.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Metro profiles | `index/profiles/` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Component scores | `index/component-scores.json`, `index/component-scores.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Hotel inventory | `index/hotels.json`, `index/hotels.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Hotel brands | `index/brands.json`, `index/brands.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Skyline counts | `index/skyline.json`, `index/skyline.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Source observations | `index/observations.json`, `index/observations.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Evidence registers | `index/source-evidence.json`, `index/input-register.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Methodology and scoring formulas | `index/methodology.json`, `index/methodology.md`, `index/data-sources.md`, `index/score-snapshot.json` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Index statistics | `index/stats.json` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Community catalogue | `community/catalogue.json`, `community/catalogue.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Skyscraper database | `community/skyscrapers.json`, `community/skyscrapers.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Real estate catalogue | `community/real-estate.json`, `community/real-estate.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Hotel catalogue | `community/hotels.json`, `community/hotels.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Community additions | `community/additions.json`, `community/additions.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Cities | `community/cities.json`, `community/cities.csv` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Rankings | `community/rankings.json`, `community/rankings.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Aggregate votes | `community/votes/` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Skyscraper of the Month winners | `community/monthly-winners.json`, `community/monthly-winners.csv` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Standings, statistics and rules | `community/standings.md`, `community/stats.json`, `community/methodology.json` | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Images | `images/credits.json`, `images/credits.csv` | Each image under its own licence, listed in images/credits.csv |
| API documentation | `api/research-openapi.json`, `api/research-api.md`, `api/community-openapi.json`, `api/community-api.md` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

**CC BY 4.0** covers Metroportal’s own work: scores, ranks, weights, rules, methodology, the structure and selection of the evidence registers, the hotel and brand compilation, skyline counts, Community vote totals and statistics. Credit “Metroportal” with a link to https://mp.vstxx.com/ or to this repository, and say if you changed the data.

**CC BY-SA 4.0** covers files that include Community catalogue entries (names, places, heights, years, short facts and sources). Most entries are adapted from Wikipedia building lists, which are licensed CC BY-SA 4.0, so adaptations must be shared under the same licence. The `source` column links each entry’s origin.

**Images** keep their own licences, listed per file in `images/credits.csv`.

## Third-party figures

The evidence registers, observations and profiles quote individual figures from 773 publishers. Each figure names its publisher, URL, period and geography. The rights in each figure stay with its publisher; the CC licences above cover Metroportal’s selection, arrangement and own values, not the quoted figures themselves. When you reuse a figure, cite its publisher.

Status of the main inputs, checked against each publisher’s own pages:

| Source | Used for | Terms found | Status |
| --- | --- | --- | --- |
| JRC / OECD GHS-FUA R2019A | Functional urban area boundaries | European Commission reuse notice (CC BY 4.0) covers Commission content; the dataset page could not be read | Not verified for the dataset |
| JRC GHS-WUP-POP R2025A | 2015 and 2025 populations | Commission legal notice: CC BY 4.0 unless otherwise indicated; the dataset page names no licence | Site-wide licence; not dataset-specific |
| OurAirports | Airports | “All data is released to the Public Domain” | Verified |
| UNESCO World Heritage List (DataHub) | Heritage sites | No licence shown on the dataset page | Not verified |
| Kummu, Kosonen & Masoumzadeh Sayyar, Zenodo 18429133 | GDP per capita | CC BY 4.0 | Verified |
| SatPM V6.GL.03 | PM₂.₅ | CC BY 4.0 | Verified |
| GaWC, Loughborough University | World city classification | No licence; asks that the project be acknowledged | Unclear; quoted with attribution |
| Lowy Institute Global Diplomacy Index | Diplomatic networks | CC BY-ND 4.0 | Verified; counts quoted as published |
| WHO Ambient Air Quality Database | PM₂.₅ reference values (not scored) | “Copyright © World Health Organization”; WHO publications use CC BY-NC-SA 3.0 IGO | Unclear for the database; reference only |
| CTBUH Skyscraper Center | Skyline counts and some catalogue entries | Terms page not available (HTTP 404) | Not verified; only counts and facts (name, city, height, year) are published, no CTBUH records |
| Wikipedia | Community catalogue entries | CC BY-SA 4.0 | Verified; catalogue files are CC BY-SA 4.0 |
| GeoNames | Community city names | CC BY 4.0 (as credited on the site) | Credited |
| Hotel operators’ websites | Hotel inventory and brand portfolios | Factual listings (name, place, status, operator page) | Facts with links |

## Withheld and excluded

- **Numbeo:** its terms of use forbid republishing its data in public data feeds without permission. The 3 Numbeo reference fields are kept in the registers with their citations, but each value is replaced with a note (915 values in profiles, observations and evidence files; 153 input-register rows). They are reference fields and do not affect any score.
- **Images** without a free licence verified on Wikimedia Commons: 2,006 hotel photo without a licence for redistribution; 4 Community member upload (permission covers the site only); 9 used with permission (covers the site only); 14 no free licence recorded. Also left out: 36 entry not in the live catalogue.
- **Private data:** no accounts, ballots, IP data, uploads, moderation records or infrastructure details are published. Community files contain only the fields documented in the public API.

To report a rights problem, write to contact@vstxx.com.
