# Prestige Index methodology

Model version **1.8.0**. The code is `src/scoring/prestigeIndex.ts`; `npm run score:snapshot` writes every metro's inputs, component scores and ranks to `src/data/generated/scoreSnapshot.json`. Data collection rules are in [data-sources.md](data-sources.md).

Scores are model outputs built from published evidence. They are not official statistics.

## Cohort and eligibility

The Index ranks all 51 metros in the published inventory. It includes the 50 largest of 9,031 JRC/OECD functional urban areas by projected 2025 population and Warsaw (FUA 3222, world rank 223). Warsaw is the only special addition and uses the same eligibility rules and scoring scales.

A metro is scored only when it is in the release cohort **and** has evidence for every one of the 22 scored components. Verified absence and verified zero count as evidence. Conflicting or incomplete evidence does not. Eligibility is decided before any score is calculated, and only eligible metros form the scoring cohort.

Each metro has 142 register fields. Of these, 119 measure research completeness. All 51 metros have evidence for every scored component. Forty have all 119 fields, nine have 118, and Comilla and Jieyang have 109. The remaining gaps concern descriptive fields only.

The release cohort follows the published functional metro inventory. Records added solely for research or testing outside that inventory have no rank. If a member loses required evidence, it is withheld individually.

## Categories

| Category | Weight |
| --- | ---: |
| Hospitality & luxury lifestyle | 27% |
| Economy & global business | 18% |
| Connectivity & infrastructure | 14% |
| Skyline & architecture | 13% |
| Governance & global influence | 10% |
| Heritage & global events | 8% |
| Knowledge & innovation | 7% |
| Air quality | 3% |

A category score is the weighted mean of its components on a 0–100 scale. The Prestige Index is the weighted sum of the eight category scores. Metro population is shown on every profile as context and is not scored.

## Components

Notation: `linear(cap)` scores `x / cap`, clamped to 0–1. `log(cap, unit)` scores `ln(1 + x/unit) / ln(1 + cap/unit)`, clamped to 0–1. `rank(top, floor)` scores `ln(floor/rank) / ln(floor/top)`, clamped to 0–1, so the top rank or better scores 100 and the floor rank or worse scores 0. Presence inputs score 100 when present and 0 when absent.

| Category | Component | Weight in category | Scoring |
| --- | --- | ---: | --- |
| Hospitality | Ultra-luxury hotel brands | 35% | Tracked ultra-luxury brands with an operating hotel in the metro. `linear(29)`, a fixed cap. Every portfolio must be resolved. |
| Hospitality | Premium hotel brands | 15% | Tracked premium brands with an operating hotel. `linear(28)`, a fixed cap. |
| Hospitality | Tracked luxury hotels | 30% | Operating properties across all 57 tracked brands, counted once. `log(50, 1)`. |
| Hospitality | Tracked ultra-luxury hotels | 20% | Operating properties across the 29 ultra-luxury brands. `log(15, 1)`. |
| Economy | GaWC classification | 40% | 2026 class from Sufficiency (1/12) to Alpha++ (12/12). A confirmed non-listing scores zero. |
| Economy | Metropolitan economic output | 25% | Mean of total PPP GDP, `log(Int$2T, Int$100B)`, and GDP per capita, linear to Int$100,000. Both from the same 2024 estimate. |
| Economy | Global 500 headquarters | 25% | Number of 2026 Fortune Global 500 headquarters in the metro. `log(30, 1)`. Zero requires a completed absence check. |
| Economy | Financial centre rank (GFCI) | 10% | GFCI 40 rank of the matched centre. `rank(10, 118)`: rank 10 or better scores 100, and a metro with no centre among the 117 ranked scores 0. |
| Connectivity | International air destinations | 45% | Unique foreign destination cities with nonstop scheduled service, December 2026. Linear to 200. A verified minimum of at least 200 earns the full score. |
| Connectivity | Airport passenger volume | 25% | Annual passengers at all in-boundary scheduled airports in the latest full year. `log(100M, 10M)`. The mega, major, medium and small tiers are labels only. |
| Connectivity | Operating high-speed rail | 30% | Presence. |
| Skyline | Completed buildings 150 m+ | 50% | CTBUH-catalogued completed buildings of at least 150 m inside the functional boundary. `log(250, 1)`. |
| Skyline | Completed buildings 200 m+ | 30% | The same count at 200 m. `log(100, 1)`. |
| Skyline | Completed supertall buildings (300 m+) | 20% | The same count at 300 m. `log(10, 1)`. |
| Governance | Foreign diplomatic networks | 100% | Lowy Global Diplomacy Index networks with at least one resident post in the metro: embassy, high commission, consulate, multilateral mission or office. A network counts once. `linear(66)`. Capital status adds nothing. |
| Heritage & events | Cultural World Heritage properties | 50% | Distinct cultural World Heritage properties with a listed location in the metro. Serial components count once. `log(5, 1)`. |
| Heritage & events | Olympic host | 25% | Host city of a Summer or Winter Games held or awarded in the IOC record for 1896–2034 scores 100. An unsuccessful or withdrawn candidature is register evidence and scores 0. |
| Heritage & events | FIFA World Cup host | 25% | Match venue at a completed senior men's or women's World Cup. |
| Knowledge | Highest-ranked university | 55% | Best QS 2027 world rank in the metro. `rank(10, 1000)`. A banded rank uses the middle of the band (721–730 is 725.5). A metro with no listed institution scores zero. |
| Knowledge | Research and innovation cluster | 30% | WIPO 2026 cluster rank. `rank(1, 100)`. No top-100 cluster scores 0. |
| Knowledge | Startup ecosystem | 15% | StartupBlink 2026 city rank. `rank(10, 1000)`. Verified absence from the top 1,000 scores zero. |
| Air quality | Annual PM₂.₅ | 100% | Population-weighted 2024 concentration. 100 at 5 µg/m³, 0 at 80 µg/m³, linear between. |

The site shows every component score for each metro on the profile's Prestige Index table and on Compare.

## Hotel brand tiers

Ultra-luxury brands are a group's top luxury tier and carry only luxury hotels, for example Aman, The Oberoi, Signiel and Hoshinoya. Premium brands are luxury or upper-upscale brands that span a wider range or sit below a group's top tier, for example Taj, Sofitel, Pan Pacific and Janu. The lists are in `src/data/brandDefinitions.ts`. A brand enters the list only when its complete operating portfolio can be checked for every metro in the cohort. Brand breadth is scored against fixed caps of 29 ultra-luxury and 28 premium brands, the sizes of the 1.4.0 lists. Adding a brand to a list does not move the cap, so it raises the score of a metro where the brand operates and changes no other metro's score.

## Missing and incomparable evidence

Every scored metro has evidence for every component, because a metro missing one is not eligible. A metro that lacks an input is withheld on its own; the other metros keep their scores. Where an input has a reference year, all scored metros must share it. Otherwise that component is set aside for the whole cohort, its category is renormalised over the remaining components, and the index is marked provisional. If no metro is eligible, no score or rank is published. Missing values are never treated as zero. Filtering or comparing metros does not change the scoring cohort.

## Ranks

Ranks use the published one-decimal score. Metros with the same displayed score share a rank.

## Source types

Every cited figure carries a source type. The type records who published it, not whether it is right. Rules are in `src/data/sourceKinds.ts`, and validation fails when a publisher has no type.

| Type | Meaning |
| --- | --- |
| Official record | Government, statistical office, regulator, court, intergovernmental body, or the governing body that keeps the record (for example FIFA for World Cup hosts). |
| Research dataset | Academic or institutional dataset with a published method. |
| Independent ranking | Ranking, rating, guide, award or market report from a publisher outside the record. |
| Third-party database | Compiled by an organisation that does not own the records, from submissions, crowdsourcing or other sources. |
| Self-published | Published by the operator, owner, organiser or another party with a direct interest in the record. |
| Press or reproduction | News report, or a copy of another publisher's record hosted by a third party. |

Source types are shown on each observation in the evidence register, in the bibliography and in the input register CSV (`sourceType` in each observation).

## Known limitations

- **Skyline counts depend on CTBUH coverage.** The catalogue is most complete for buildings of 150 m and over, and lighter for fast-growing cities. About 4% of the in-boundary 150 m+ count (80 of 1,965) comes from catalogued buildings without coordinates, assigned through city entries that lie wholly inside a metro (`scripts/countFunctionalSkyline.py` lists them). Cairo scores zero: every completed building of 150 m+ in the CTBUH Cairo entry is in the New Administrative Capital, outside the 2015 functional boundary.
- **Diplomatic networks cover 66 senders.** The Lowy Index tracks the G20, the OECD, Asia and the EU, not every country, so the count measures presence of those networks, not the total number of missions. Each foreign sender counts once across all types of post. A host country’s own multilateral mission is excluded. Data is from the 2024 edition (collected to November 2023).
- **No international organisation headquarters component.** Seats of intergovernmental organisations would be a better second governance input, but no comparable register was available: Wikidata's headquarters data misses the United Nations University (Tokyo), the International Solar Alliance (Gurugram) and the Green Climate Fund (Incheon). The supranational and embassy-cluster presence fields remain in the register.
- **Airport reporting years differ.** Each metro uses the latest full year verified across its scheduled airports. Johannesburg covers July 2023 to June 2024 and Tehran uses Iranian year 1403. Tokyo, New York, Los Angeles and Chicago have verified passenger minimums above 100 million. London and Paris have verified destination minimums above 200. Their precise totals cannot change their component scores.
- **The boundary can exclude a major airport.** Guangzhou’s 2015 polygon includes Foshan Shadi and excludes Baiyun. Beijing Daxing and Mexico City’s Felipe Ángeles are also outside their respective polygons. This affects both passenger volumes and international destinations.
- **Special additions are an editorial choice.** Warsaw was selected editorially rather than by population. Other metros of similar size are not assessed, so its rank compares it only with the population top 20.
- **The breadth caps are not calibrated on a wider cohort.** They hold the 1.4.0 list sizes fixed so that scores stay stable. Benchmark metros outside the cohort would be needed to test them.
- **The hotel brand lists are an editorial selection.** Model 1.4.0 added regional groups (Taj, The Oberoi, The Leela, Signiel, The Shilla, Mulia, Hoshinoya, Upper House, Pan Pacific and others). Trident and J Hotel are not tracked because their complete portfolios could not be checked.
- **Weights affect the middle of the ranking.** With equal weights across the eight categories, Moscow moves from 12th to 7th and Bangkok from 7th to 10th. The top three stay in the same order.

## Changes from 1.7.0

- Added 30 metros to the published ranking. The original 21 scores remain unchanged. Their ranks reflect the expanded field.
- Verified non-listings in the relevant GaWC, QS and StartupBlink editions earn zero for those individual components. A missing review still leaves the component unresolved.
- The register marks lower bounds for the London and Paris destination counts. Both exceed the existing cap. The 22 components, weights and scales are unchanged.

## Changes from 1.6.0

- Added Warsaw (FUA 3222) as the first special addition, outside the population top 20. It has evidence for all 22 scored components and 119 of 119 completeness fields. It scores 44.58 and ranks 14th of 21, between Delhi and Manila.
- Scoring caps and scales are fixed, so the 20 existing scores are unchanged. Manila through Lahore each move down one rank.
- Profiles, rankings, charts, Compare and the map mark special additions with an icon and state their world population rank.

## Changes from 1.5.0

- Expanded the release cohort to population ranks 1–20 using the same projected population grid and functional boundaries. The 22 components, weights and scoring scales are unchanged.
- Excluded domestic missions from the foreign diplomatic network count. Jakarta’s count falls from 56 to 55 and its score from 54.8 to 54.7. The other nine original scores are unchanged.
- Counted a hotel listed by two tracked brands once in property totals and once per affiliation in brand coverage.

## Changes from 1.4.0

- Eligibility depends only on the scoring inputs. The 95% completeness rule and its 118-field count are replaced by a release cohort and a check that every scored component has evidence. A metro missing an input is withheld on its own instead of removing that component for every metro.
- Olympic history scores hosts only. Delhi (1992 applicant, withdrawn) and Cairo (2008 applicant) keep their candidatures as register evidence and lose 2.0 points each.
- Airport passenger volume is scored from annual passenger totals on a log scale instead of four tiers. The Indian totals now use the full April 2025 to March 2026 figures from AAI Annexure III C: Delhi 79,833,098 (with Hindon), Mumbai 55,928,489 (with Navi Mumbai) and Kolkata 21,102,741.
- Hotel brand breadth uses fixed caps of 29 and 28 brands instead of the length of each list.
- The financial centre's GFCI 40 rank replaces securities exchange presence. Cairo, Kolkata and Dhaka have no centre among the 117 ranked or the 22 associate centres and score zero. Exchange presence remains a register field.
- Banded QS ranks use the middle of the band.
- Metro population leaves the index. Its 6 points were spread in proportion to the other weights and rounded to whole points: hospitality 27, economy 18, connectivity 14, skyline 13, governance 10, heritage and events 8, knowledge 7, air quality 3.
- Rank changes: Seoul 3rd to 2nd and Shanghai 2nd to 3rd, mainly from Seoul's 97 million airport passengers now scoring near the cap. Kolkata 10th to 9th and Dhaka 9th to 10th, mainly from Dhaka's zero for the GFCI rank. The other six keep their ranks. Every score falls, chiefly because the population category gave each metro 5 to 6 points; scores are not comparable across model versions. The spread between first and tenth widened from 56.1 to 59.4 points.

## Changes from 1.3.0

- Added 15 hotel brands: The Oberoi, The Leela, Signiel, The Shilla, Mulia, Hoshinoya, Upper House, LXR, Ritz-Carlton Reserve and Orient Express as ultra-luxury; Taj, Anantara, Sofitel, Pan Pacific and Janu as premium. Every portfolio was checked for all ten metros and every hotel was tested against the functional boundary.
- Skyline scores counts of completed buildings of 150 m, 200 m and 300 m or more located inside each functional boundary, replacing the supertall presence test.
- Governance scores the number of foreign diplomatic networks with a resident post in the metro, replacing the embassy-cluster and supranational presence tests. Consular cities such as Shanghai, Mumbai and Kolkata now score on the same scale as capitals.
- The register grew from 123 to 142 fields and the eligibility requirement from 99 to 118 required fields.
- Rank changes: Shanghai 3rd to 2nd, Seoul 2nd to 3rd, Delhi 8th to 6th, Manila stays 7th, Cairo 6th to 8th. Tokyo, Jakarta, Mumbai, Dhaka and Kolkata keep their ranks. The spread between first and tenth narrowed from 63.4 to 56.1 points.

## Changes from 1.2.0

Model 1.2.0 scored seven presence inputs that every metro passed: historic grand hotels, luxury retail districts, architectural landmarks, architecturally recognised hotels, international organisation offices, fashion and design events, and global event history. They added the same points to every metro and are now descriptive register fields only. Tiers were replaced with the underlying figures: Fortune headquarters counts instead of four bands, QS, WIPO and StartupBlink ranks instead of rank bands, and distinct World Heritage properties instead of presence. Tracked hotel counts were added to hospitality. Category weights did not change. Rank order did not change, and the spread between first and tenth widened from 50.1 to 63.4 points.
