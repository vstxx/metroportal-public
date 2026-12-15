# Metroportal Community API

> Read-only, live access to Metroportal Community: 5519 catalogue entries plus published Community additions, the cities they are in and every ranking with votes and support. Responses are cached for one minute.

- Base URL: https://mpc.vstxx.com/api/v1/ (index of endpoints as JSON)
- OpenAPI 3.1: [https://mpc.vstxx.com/api/v1/openapi.json](https://mpc.vstxx.com/api/v1/openapi.json)
- No key, cookie or sign-in. Read-only: GET, HEAD and OPTIONS. Any origin may read responses (CORS).

## Querying a collection

| Parameter | Meaning |
| --- | --- |
| `q` | Free-text search, case- and accent-insensitive. Every word must appear. |
| `<field>=a,b` | Exact match on a filterable field; commas match any of the values. |
| `<field>_min`, `<field>_max` | Inclusive range on a numeric field. |
| `sort` | Field name, `-field` for descending. Empty values sort last. |
| `limit`, `offset` | Page size (1–500, default 50) and start position. |
| `format` | `json` (default) or `csv`. |

Responses carry `data`, `meta` (exact `total` of matching items, `count`, `limit`, `offset`, `next` and `previous` page URLs), `attribution` (publisher, version, date, citation, terms and sources) and `links`. The `X-Total-Count` and `Link` headers repeat the total and page links. An unknown or invalid parameter returns 400 with the accepted list.

Examples:

- [/api/v1/rankings](https://mpc.vstxx.com/api/v1/rankings)
- [/api/v1/rankings/skyscrapers?limit=10](https://mpc.vstxx.com/api/v1/rankings/skyscrapers?limit=10)
- [/api/v1/buildings?kind=skyscrapers&sort=-height&limit=20](https://mpc.vstxx.com/api/v1/buildings?kind=skyscrapers&sort=-height&limit=20)
- [/api/v1/buildings?city=Warsaw](https://mpc.vstxx.com/api/v1/buildings?city=Warsaw)
- [/api/v1/cities?country=China&sort=-skyscrapers](https://mpc.vstxx.com/api/v1/cities?country=China&sort=-skyscrapers)
- [/api/v1/buildings?q=tower&height_min=300&format=csv](https://mpc.vstxx.com/api/v1/buildings?q=tower&height_min=300&format=csv)

## buildings

`GET /api/v1/buildings` and `GET /api/v1/buildings/{id}`: Every entry that can be voted for: skyscrapers, real estate projects and hotels. The catalogue plus published Community additions, with each entry’s live votes and rank in its ongoing ranking. Facts come from the CTBUH Skyscraper Center, Wikipedia building lists (adapted under CC BY-SA 4.0), the Metroportal research site and Community contributions; source gives the page for each entry. Default sort: `name`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `id` | string | exact, sort | Stable entry id. |
| `kind` | string | exact, sort | skyscrapers, investments or hotels. |
| `name` | string | exact, sort | Name. |
| `aliases` | string or null |  | Other names. |
| `city` | string | exact, sort | City. |
| `country` | string | exact, sort | Country. |
| `metro` | string or null | exact, sort | Metroportal research metro id, where the entry is in one. |
| `height` | number or null | exact, _min, _max, sort | Height in metres, where known. |
| `year` | integer or null | exact, _min, _max, sort | Completion year, where known. |
| `fact` | string or null |  | Short description. |
| `source` | string |  | Source page for the entry’s facts. |
| `reviewed` | string or null |  | When the facts were last checked. |
| `communityAddition` | boolean | exact, sort | Added by a Community member after the catalogue edition. |
| `monthlyEligible` | boolean | exact, sort | Can be elected Skyscraper of the Month: a completed skyscraper of 150 m or more with a known year. |
| `votes` | integer | exact, _min, _max, sort | Accepted votes in its ongoing ranking. |
| `rank` | integer or null | exact, _min, _max, sort | Rank in its ongoing ranking. Null without votes. |
| `support` | number or null | exact, _min, _max, sort | Share of accepted ballots that include the entry, in percent. |

## cities

`GET /api/v1/cities` and `GET /api/v1/cities/{id}`: Cities with entries, their counts, tallest building and votes. Entries grouped by city and country. Default sort: `-entries`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `id` | string | exact, sort | City id: country and city, lower case. |
| `city` | string | exact, sort | City. |
| `country` | string | exact, sort | Country. |
| `metro` | string or null | exact, sort | Metroportal research metro id, where the entry is in one. |
| `entries` | integer | exact, _min, _max, sort | Entries in the city. |
| `skyscrapers` | integer | exact, _min, _max, sort | Skyscraper entries. |
| `investments` | integer | exact, _min, _max, sort | Real estate entries. |
| `hotels` | integer | exact, _min, _max, sort | Hotel entries. |
| `tallest` | string or null |  | Tallest entry with a known height. |
| `tallestHeight` | number or null | exact, _min, _max, sort | Its height in metres. |
| `votes` | integer | exact, _min, _max, sort | Accepted votes for the city’s entries in the ongoing rankings. |

## rankings

`GET /api/v1/rankings` and `GET /api/v1/rankings/{scope}`: The rankings: three ongoing ones and Skyscraper of the Month rounds. Each ranking with its ballots, count time and leader. /api/v1/rankings/{scope} lists its entries. Default sort: `order`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `scope` | string | exact, sort | skyscrapers, investments, hotels, or YYYY-MM for a monthly round. |
| `title` | string |  | Ranking title. |
| `type` | string | exact, sort | ongoing or monthly. |
| `ballots` | integer | exact, _min, _max, sort | Accepted ballots counted. |
| `entries` | integer | exact, _min, _max, sort | Entries with at least one vote. |
| `countedAt` | string | sort | When the published count was taken, ISO 8601. |
| `leader` | string or null |  | Entry in first place. Ties list every name, separated by semicolons. |
| `winners` | string or null |  | Certified winners of a closed monthly round, separated by semicolons. |
| `order` | integer | sort | Display order: ongoing rankings first, then months from newest. |

## rankings/{scope}

`GET /api/v1/rankings/{scope}`: Entries of one ranking with rank, votes and support. Entries with at least one accepted vote. scope is skyscrapers, investments, hotels or YYYY-MM. Default sort: `rank`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `rank` | integer | exact, _min, _max, sort | Rank in the ranking. Tied entries share a place. |
| `id` | string | exact, sort | Entry id, as in /api/v1/buildings. |
| `name` | string | exact, sort | Entry name. |
| `city` | string | exact, sort | City. |
| `country` | string | exact, sort | Country. |
| `metro` | string or null | exact, sort | Metroportal research metro id, where the entry is in one. |
| `kind` | string | exact, sort | skyscrapers, investments or hotels. |
| `votes` | integer | exact, _min, _max, sort | Accepted votes. |
| `support` | number or null | exact, _min, _max, sort | Share of accepted ballots that include the entry, in percent. |
| `height` | number or null | exact, _min, _max, sort | Height in metres, where known. |
| `year` | integer or null | exact, _min, _max, sort | Completion year, where known. |
| `source` | string |  | Source page for the entry’s facts. |
| `communityAddition` | boolean | exact, sort | Added by a Community member after the catalogue edition. |

## Other endpoints

- `GET /api/v1/`: Index of endpoints, with the current attribution.
- `GET /api/v1/stats`: Counts of entries by kind, Community additions, cities, countries, rankings, ballots and votes.
- `GET /api/v1/methodology`: Voting limits, ranking rules and the rules of each ranking.
- `GET /api/v1/standings`: Every ranking with its voted entries in one response.
- `GET /api/v1/standings.md`: The same standings as Markdown tables.
- `GET /api/v1/results/all`: Raw vote counts keyed by entry id, as the site reads them.

## Use and citation

The sites’ text, design, code and the compiled index are © Metroportal. You may quote and cite them with a link to the source page. Data, photos, fonts and maps from third parties remain under their own licences. See [Credits and disclaimers](https://mp.vstxx.com/notices/). Every response names the original sources in `attribution`; cite those publishers for the underlying figures.
