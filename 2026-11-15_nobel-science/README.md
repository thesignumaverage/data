# Data for https://signumaverage.com/articles/nobel-science/

The datasets behind this article from Signum Average. Each CSV in this folder is described below: what it covers, every column, its sources and how to cite it. Please also cite the original sources.

## nobel-laureates-coded.csv

**Science Nobel laureates: first degree, doctorate and place of the prize-winning work, 1901-2026.** One row per science prize (physics, chemistry, physiology or medicine, economic sciences): the laureate's first university degree, doctorate and the place where the prize-winning work was mainly done, each with institution, country (today's borders) and year, and a source link.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `laureate_id, name, year, category, portion` | Nobel Prize API identifiers; portion is the laureate's share of the prize. |
| `birth_country, award_country` | Country of birth and of the first affiliation at the award (Nobel API, today's borders). |
| `first_degree_inst, first_degree_country, first_degree_year, first_degree_type` | First university degree; 'none (attended)' where no degree preceded the doctorate (the first university attended is given). |
| `doctorate_inst, doctorate_country, doctorate_year` | First doctorate ('none' if none; an MD only where it was the research degree). |
| `work_inst, work_country, work_start, work_end, work_second_inst, work_second_country` | Where the prize-winning work was mainly done, its years, and a second place where it spans two. |
| `edu_source, work_source, confidence, note` | Sources, the coder's confidence and notes. |

Sources:

- Nobel Prize API 2.1 (laureates, prizes, shares, affiliations at the award): https://www.nobelprize.org/about/developer-zone-2/ (CC0)
- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

Notes:

- Checked against each laureate's English Wikipedia article; flagged rows rechecked with sources (see the checks file). A blind second coding of a random 10% agreed on 230 of 231 countries.

How to cite:

Signum Average (2026) - "Science Nobel laureates: first degree, doctorate and place of the prize-winning work, 1901-2026" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/laureates.csv

```bibtex
@misc{signumaverage-nobel-laureates-coded,
    author = {{Signum Average}},
    title = {Science Nobel laureates: first degree, doctorate and place of the prize-winning work, 1901-2026},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/laureates.csv}},
    note = {Dataset}
}
```

## nobel-region-shares.csv

**Science Nobel prizes by region at each career stage.** Share of science Nobel prizes (counted as shared) by region of birth, first degree, doctorate, prize-winning work and affiliation at the award, by 20-year period of the prize.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `period` | Period of the prize. |
| `region` | US, Europe, Asia, Canada, Oceania, Latin America, Africa. |
| `share` | Share of the period's prizes (0-1). |
| `stage` | birth, first_degree, doctorate, work or award. |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

How to cite:

Signum Average (2026) - "Science Nobel prizes by region at each career stage" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/region_shares.csv

```bibtex
@misc{signumaverage-nobel-region-shares,
    author = {{Signum Average}},
    title = {Science Nobel prizes by region at each career stage},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/region_shares.csv}},
    note = {Dataset}
}
```

## nobel-flows.csv

**Science Nobel prizes by country of first degree and country of the prize-winning work.** Prizes (counted as shared) by country of the laureate's first degree and the country where the prize-winning work was done.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `first_degree_country` | Country of first degree. |
| `work_country` | Country of the prize-winning work. |
| `prizes` | Prizes, counted as shared. |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

How to cite:

Signum Average (2026) - "Science Nobel prizes by country of first degree and country of the prize-winning work" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/flows_first_degree_to_work.csv

```bibtex
@misc{signumaverage-nobel-flows,
    author = {{Signum Average}},
    title = {Science Nobel prizes by country of first degree and country of the prize-winning work},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/flows_first_degree_to_work.csv}},
    note = {Dataset}
}
```

## nobel-kept.csv

**How many of the laureates each country educates do their prize-winning work at home.** For each country of first degree: prizes and laureates, and the share of the prize-winning work done at home and in America.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `country` | Country of first degree. |
| `prizes, people` | Prizes (shared) and laureates. |
| `share_work_at_home, share_work_in_usa` | Shares of the prize-winning work done in the same country and in America (0-1). |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

How to cite:

Signum Average (2026) - "How many of the laureates each country educates do their prize-winning work at home" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/kept_by_country.csv

```bibtex
@misc{signumaverage-nobel-kept,
    author = {{Signum Average}},
    title = {How many of the laureates each country educates do their prize-winning work at home},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/kept_by_country.csv}},
    note = {Dataset}
}
```

## nobel-institutions.csv

**Universities and institutes by laureates' first degrees, doctorates and prize-winning work.** Institutions ranked by prizes (counted as shared) and laureates, for first degrees, doctorates and the place of the prize-winning work.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `stage` | first_degree, doctorate or work. |
| `inst, country` | Institution and its country. |
| `prizes, people` | Prizes (shared) and laureates. |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

Notes:

- Harvard Medical School is counted with Harvard; research council and national laboratories (e.g. the MRC Laboratory of Molecular Biology, Bell Labs) are kept separate.

How to cite:

Signum Average (2026) - "Universities and institutes by laureates' first degrees, doctorates and prize-winning work" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/institutions.csv

```bibtex
@misc{signumaverage-nobel-institutions,
    author = {{Signum Average}},
    title = {Universities and institutes by laureates' first degrees, doctorates and prize-winning work},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/institutions.csv}},
    note = {Dataset}
}
```

## nobel-lag.csv

**Years from the prize-winning work to the Nobel prize.** For each science prize, the year the prize-winning work began and the years until the prize.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `laureate_id, name, year, category` | The prize. |
| `work_start` | Year the cited work began (approximate for many). |
| `lag` | Prize year minus work_start. |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

How to cite:

Signum Average (2026) - "Years from the prize-winning work to the Nobel prize" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/lag.csv

```bibtex
@misc{signumaverage-nobel-lag,
    author = {{Signum Average}},
    title = {Years from the prize-winning work to the Nobel prize},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/lag.csv}},
    note = {Dataset}
}
```

## nobel-top-cited.csv

**Most-cited 1% of papers in the prize fields, by country, 1990-2024.** Papers in the world's most-cited 1% (field- and year-normalised) in physics and astronomy, chemistry, biochemistry and molecular biology, medicine and economics with at least one author in each country, and the share of all such papers.

Coverage: 1990-2024. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `year` | Publication year. |
| `country_code, country` | Country (ISO code and name). |
| `papers` | Top-1% papers with an author in the country (whole counting). |
| `top1_papers_all_fields` | All top-1% papers in the five fields that year. |
| `share` | papers / top1_papers_all_fields; shares across countries sum to more than 1. |

Sources:

- OpenAlex (works in the top 1% by field- and year-normalised citations): https://openalex.org/ (CC0)

Notes:

- Affiliation coverage is thinner before about 2000.

How to cite:

Signum Average (2026) - "Most-cited 1% of papers in the prize fields, by country, 1990-2024" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/top_cited_papers_by_country.csv

```bibtex
@misc{signumaverage-nobel-top-cited,
    author = {{Signum Average}},
    title = {Most-cited 1% of papers in the prize fields, by country, 1990-2024},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/top_cited_papers_by_country.csv}},
    note = {Dataset}
}
```

## nobel-checks.csv

**Checks of the coding: sourced corrections.** Every coded institution not found, or found only in part, in the laureate's Wikipedia article, rechecked against a source: confirmed, corrected or unresolved.

Coverage: 1901-2026. Last updated: 2026-11-15.

| Column | Description |
|---|---|
| `laureate_id, year, category, name` | The prize. |
| `field, old_value, new_value, new_country` | What was checked and any change. |
| `verdict, source_url, note` | Outcome and source. |

Sources:

- Signum Average coding from the laureates' Nobel biographies and English Wikipedia articles (one source per row) (CC BY 4.0)

How to cite:

Signum Average (2026) - "Checks of the coding: sourced corrections" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/checks_corrections.csv

```bibtex
@misc{signumaverage-nobel-checks,
    author = {{Signum Average}},
    title = {Checks of the coding: sourced corrections},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-15_nobel-science/checks_corrections.csv}},
    note = {Dataset}
}
```

## Licence

Our compilations and calculations are published under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): you may copy, adapt and republish them for any purpose, as long as you credit Signum Average. Third-party data keeps its original licence.
