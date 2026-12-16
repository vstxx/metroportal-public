# Metroportal research API

> Read-only JSON and CSV access to the Metropolitan Prestige Index 1.7.0 (data as of 2026-12-16): 51 metros, rankings with category scores, 638 tracked hotels, 57 brands, skyline counts and all 7406 cited source observations. Updated with each release.

- Base URL: https://mp.vstxx.com/api/v1/ (index of endpoints as JSON)
- OpenAPI 3.1: [https://mp.vstxx.com/api/v1/openapi.json](https://mp.vstxx.com/api/v1/openapi.json)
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

- [/api/v1/rankings?limit=5](https://mp.vstxx.com/api/v1/rankings?limit=5)
- [/api/v1/metros?country=China&sort=-population2025](https://mp.vstxx.com/api/v1/metros?country=China&sort=-population2025)
- [/api/v1/hotels?metroId=warsaw&tier=ultraLuxury](https://mp.vstxx.com/api/v1/hotels?metroId=warsaw&tier=ultraLuxury)
- [/api/v1/brands?metros=tokyo&sort=-metrosPresent](https://mp.vstxx.com/api/v1/brands?metros=tokyo&sort=-metrosPresent)
- [/api/v1/sources?metroId=warsaw&sourceType=official](https://mp.vstxx.com/api/v1/sources?metroId=warsaw&sourceType=official)
- [/api/v1/skyline?completed300m_min=1&format=csv](https://mp.vstxx.com/api/v1/skyline?completed300m_min=1&format=csv)

## metros

`GET /api/v1/metros` and `GET /api/v1/metros/{id}`: Metros (functional urban areas) with population, area, score and rank. The research register covers the 50 most populous JRC/OECD functional urban areas plus special additions. Population is the JRC GHS-WUP-POP grid summed over the 2015 functional boundary. links.evidence is the full evidence file with every citation. Default sort: `prestigeRank`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `id` | string | exact, sort | Metro id, used in every other collection and in page URLs. |
| `name` | string | exact, sort | Metro name. |
| `country` | string | exact, sort | Country. |
| `countryCode` | string | exact, sort | ISO 3166-1 alpha-2 country code. |
| `fuaId` | integer | exact | JRC/OECD functional urban area id. |
| `boundaryName` | string |  | Name of the functional urban area in the JRC dataset. |
| `selection` | string | exact, sort | population: among the 50 most populous areas. special: editorial addition outside that selection. |
| `worldPopulationRank` | integer | exact, _min, _max, sort | Rank by 2025 population among all functional urban areas. |
| `population2025` | integer | exact, _min, _max, sort | Projected 2025 population inside the functional boundary. |
| `population2015` | integer | exact, _min, _max, sort | Estimated 2015 population inside the functional boundary. |
| `areaKm2` | number | exact, _min, _max, sort | Area of the functional boundary in km². |
| `density` | integer | exact, _min, _max, sort | 2025 population per km². |
| `latitude` | number |  | Representative latitude. |
| `longitude` | number |  | Representative longitude. |
| `prestigeRank` | integer or null | exact, _min, _max, sort | Rank on the Metropolitan Prestige Index. Tied scores share a rank. |
| `prestigeScore` | number or null | exact, _min, _max, sort | Published Prestige Index score, 0–100, one decimal. |
| `completenessRecorded` | integer | exact, _min, _max, sort | Required research fields with evidence. |
| `completenessRequired` | integer |  | Required research fields. |
| `cityProperPopulation` | integer or null | exact, _min, _max, sort | Population of the core city as an administrative unit, where an official figure exists. |
| `cityProperPopulationSource` | string or null |  | Publisher of the city-proper figure. |

## rankings

`GET /api/v1/rankings` and `GET /api/v1/rankings/{metroId}`: Prestige Index rankings with category scores and points. One row per scored metro. Each category has a 0–100 score and its points toward the index (score × weight). Ranks use the published one-decimal score. Default sort: `rank`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `rank` | integer | exact, _min, _max, sort | Rank. Tied scores share a rank. |
| `metroId` | string | exact, sort | Metro id, as in /api/v1/metros. |
| `metro` | string | exact, sort | Metro name. |
| `country` | string | exact, sort | Country of the metro. |
| `selection` | string | exact, sort | population or special. |
| `score` | number | exact, _min, _max, sort | Published score, 0–100, one decimal. |
| `scoreTwoDecimals` | number | sort | Score to two decimals. |
| `hospitalityLuxuryScore` | number or null | exact, _min, _max, sort | hospitalityLuxury category score, 0–100. |
| `hospitalityLuxuryPoints` | number or null | sort | hospitalityLuxury points toward the index (score × weight). |
| `economicCommandScore` | number or null | exact, _min, _max, sort | economicCommand category score, 0–100. |
| `economicCommandPoints` | number or null | sort | economicCommand points toward the index (score × weight). |
| `connectivityScore` | number or null | exact, _min, _max, sort | connectivity category score, 0–100. |
| `connectivityPoints` | number or null | sort | connectivity points toward the index (score × weight). |
| `skylineArchitectureScore` | number or null | exact, _min, _max, sort | skylineArchitecture category score, 0–100. |
| `skylineArchitecturePoints` | number or null | sort | skylineArchitecture points toward the index (score × weight). |
| `governanceInstitutionsScore` | number or null | exact, _min, _max, sort | governanceInstitutions category score, 0–100. |
| `governanceInstitutionsPoints` | number or null | sort | governanceInstitutions points toward the index (score × weight). |
| `cultureTourismScore` | number or null | exact, _min, _max, sort | cultureTourism category score, 0–100. |
| `cultureTourismPoints` | number or null | sort | cultureTourism points toward the index (score × weight). |
| `knowledgeInnovationScore` | number or null | exact, _min, _max, sort | knowledgeInnovation category score, 0–100. |
| `knowledgeInnovationPoints` | number or null | sort | knowledgeInnovation points toward the index (score × weight). |
| `urbanQualityPublicRealmScore` | number or null | exact, _min, _max, sort | urbanQualityPublicRealm category score, 0–100. |
| `urbanQualityPublicRealmPoints` | number or null | sort | urbanQualityPublicRealm points toward the index (score × weight). |

## hotels

`GET /api/v1/hotels`: Tracked luxury hotels. Operating and announced properties of the tracked luxury brands inside each functional boundary, with the operator page used as the source. Default sort: `name`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `name` | string | exact, sort | Hotel name. |
| `brand` | string | exact, sort | Brand key, as in /api/v1/brands. |
| `brandName` | string | exact, sort | Brand name. |
| `tier` | string or null | exact, sort | ultraLuxury or premium. |
| `operator` | string | exact, sort | Operating group. |
| `status` | string | exact, sort | open, or another status the operator reports. |
| `metroId` | string | exact, sort | Metro id, as in /api/v1/metros. |
| `metro` | string | exact, sort | Metro name. |
| `country` | string | exact, sort | Country of the metro. |
| `locality` | string | exact, sort | Locality the operator gives. |
| `latitude` | number or null |  | Latitude. |
| `longitude` | number or null |  | Longitude. |
| `url` | string |  | Operator property page (the source). |
| `reviewedOn` | string | exact, sort | Date the listing was checked, YYYY-MM-DD. |

## brands

`GET /api/v1/brands` and `GET /api/v1/brands/{key}`: Tracked hospitality brands and the metros where each operates. The ultra-luxury and premium brands scored by the index. metrosPresent comes from the scored brand evidence (each operator’s full portfolio checked against every boundary); trackedHotels counts the listed properties in /api/v1/hotels. Default sort: `name`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `key` | string | exact, sort | Brand key. |
| `name` | string | exact, sort | Brand name. |
| `tier` | string | exact, sort | ultraLuxury or premium. |
| `operators` | string or null |  | Operating groups seen in the tracked hotels, separated by semicolons. |
| `metrosPresent` | integer | exact, _min, _max, sort | Metros where the brand operates a hotel, per the scored evidence. |
| `metros` | string list | exact | Ids of those metros. Filter with ?metros=tokyo to list brands present in a metro. |
| `trackedHotels` | integer | exact, _min, _max, sort | Listed properties in /api/v1/hotels. |

## skyline

`GET /api/v1/skyline` and `GET /api/v1/skyline/{metroId}`: Completed tall buildings per metro. Completed buildings of 150 m, 200 m and 300 m or more per functional boundary, counted from the CTBUH Skyscraper Center. The completed counts are the scored figures. Default sort: `-completed150m`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `metroId` | string | exact, sort | Metro id, as in /api/v1/metros. |
| `metro` | string | exact, sort | Metro name. |
| `country` | string | exact, sort | Country of the metro. |
| `completed150m` | integer | exact, _min, _max, sort | Completed buildings of 150 m or more counted for the metro (the scored figure). |
| `completed200m` | integer | exact, _min, _max, sort | Of 200 m or more. |
| `completed300m` | integer | exact, _min, _max, sort | Of 300 m or more (supertall). |
| `published150m` | integer or null | sort | Completed 150 m+ buildings in the CTBUH city entries used, inside or outside the boundary. Null where no entry lies wholly inside the metro (see note). |
| `locatedWithCoordinates150m` | integer | sort | Of the scored 150 m+ count, buildings whose coordinates fall inside the boundary. |
| `unlocated150m` | integer | sort | Of the scored 150 m+ count, catalogued buildings without coordinates, assigned through a city entry that lies wholly inside the metro. |
| `cityEntries` | string or null |  | CTBUH city entries used, separated by semicolons. |
| `note` | string or null |  | How the metro was counted where it differs from the city entries. |

## sources

`GET /api/v1/sources` and `GET /api/v1/sources/{id}`: Every cited observation behind the index. One row per source observation: the measure, its value, the publisher and URL, period, geography, locator, the collection procedure and the date it was checked. Use it to attribute any figure to its original publisher. Default sort: `id`.

| Field | Type | Filter | Description |
| --- | --- | --- | --- |
| `id` | string | sort | Stable id: metro, field and position. |
| `metroId` | string | exact, sort | Metro id, as in /api/v1/metros. |
| `metro` | string | exact, sort | Metro name. |
| `country` | string | exact, sort | Country of the metro. |
| `field` | string | exact, sort | Register field the observation supports. |
| `fieldLabel` | string | exact, sort | Readable field name. |
| `measure` | string |  | What was measured. |
| `value` | string |  | Value as published, or a number. |
| `unit` | string or null |  | Unit, where one applies. |
| `publisher` | string | exact, sort | Original publisher. |
| `url` | string |  | Source URL. |
| `sourceType` | string or null | exact, sort | Source type, one of the keys of sourceTypes in /api/v1/methodology. |
| `period` | string or null |  | Period the figure covers. |
| `geography` | string or null |  | Geography the figure covers. |
| `locator` | string or null |  | Where in the source the figure appears. |
| `procedure` | string or null |  | Collection steps. |
| `checkedOn` | string or null | exact, sort | Date checked, YYYY-MM-DD. |

## Other endpoints

- `GET /api/v1/`: Index of endpoints, with the current attribution.
- `GET /api/v1/stats`: Counts: metros, scored metros, observations, publishers, source types, brands, hotels and buildings.
- `GET /api/v1/methodology`: Model version, cohort and eligibility rules, categories and components with weights and scoring rules, source types.
- `GET /api/v1/cities`: Alias of /api/v1/metros, with the same parameters.

## Use and citation

The sites’ text, design, code and the compiled index are © Metroportal. You may quote and cite them with a link to the source page. Data, photos, fonts and maps from third parties remain under their own licences. See [Credits and disclaimers](https://mp.vstxx.com/notices/). Every response names the original sources in `attribution`; cite those publishers for the underlying figures.
