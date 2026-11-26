# Data for https://signumaverage.com/articles/muslim-secularism/

The datasets behind this article from Signum Average. Each CSV in this folder is described below: what it covers, every column, its sources and how to cite it. Please also cite the original sources.

## muslim-countries.csv

**Muslim-majority countries and territories, share Muslim in 2010 and 2020.** The 53 countries and territories where Muslims were 50% or more of the population in 2020, as estimated by Pew Research Center.

Coverage: 2010, 2020. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `country, iso3` | Country and ISO code. |
| `muslim_pct_2010, muslim_pct_2020` | Muslim share of the population, %. |
| `source_url, notes` | Source page and flags for territories and disputed status. |

Sources:

- Pew Research Center, Religious composition by country, 2010-2020 (2025): https://www.pewresearch.org/religion/ (Quoted figures with citation)

How to cite:

Signum Average (2026) - "Muslim-majority countries and territories, share Muslim in 2010 and 2020" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/countries.csv

```bibtex
@misc{signumaverage-muslim-countries,
    author = {{Signum Average}},
    title = {Muslim-majority countries and territories, share Muslim in 2010 and 2020},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/countries.csv}},
    note = {Dataset}
}
```

## islamist-vote-by-party.csv

**Islamist parties' votes and seats in national parliamentary elections, by party.** Every party counted as Islamist (or contested) in national legislative elections in 21 Muslim-majority countries, with its vote share, seats and the page each number was read from.

Coverage: 1970-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `country, iso3, election_date, election_type` | The election. |
| `competitive, competitive_note` | Whether the election was competitive (yes, limited, no). |
| `party, party_family, islamist_status` | Party, its family (Muslim Brotherhood, Milli Gorus, Jamaat, clerical, Shia Islamist and so on) and whether it counts as Islamist or contested. |
| `vote_share_pct, seats, total_seats` | National vote share, %, and seats. |
| `source_url, party_on_page, notes` | Where the figure was read. |

Sources:

- English Wikipedia election and party pages (one page per row, in source_url): https://en.wikipedia.org/ (CC BY-SA 4.0)
- Signum Average compilation and calculations (CC BY 4.0)

Notes:

- A party counts as Islamist if its programme calls for laws or the state based on Islam or sharia, if it belongs to the Muslim Brotherhood, Jamaat-e-Islami or Milli Gorus families, or if it is a party of clerics. Contested cases (such as Turkey's AKP) are flagged.

How to cite:

Signum Average (2026) - "Islamist parties' votes and seats in national parliamentary elections, by party" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/islamist_vote_by_party.csv

```bibtex
@misc{signumaverage-islamist-vote-by-party,
    author = {{Signum Average}},
    title = {Islamist parties' votes and seats in national parliamentary elections, by party},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/islamist_vote_by_party.csv}},
    note = {Dataset}
}
```

## islamist-vote-totals.csv

**Islamist parties' total share of the vote, by election.** Sum of the Islamist parties' national vote share in each competitive or partly competitive election, with and without contested parties.

Coverage: 1970-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `country, year, competitive` | The election. |
| `islamist_pct_excl_contested` | Islamist parties' vote share, %. |
| `islamist_pct_incl_contested` | Including contested parties, %. |

Sources:

- English Wikipedia election and party pages (one page per row, in source_url): https://en.wikipedia.org/ (CC BY-SA 4.0)
- Signum Average compilation and calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "Islamist parties' total share of the vote, by election" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/islamist_vote_totals.csv

```bibtex
@misc{signumaverage-islamist-vote-totals,
    author = {{Signum Average}},
    title = {Islamist parties' total share of the vote, by election},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/islamist_vote_totals.csv}},
    note = {Dataset}
}
```

## wvs-muslim-countries.csv

**Religion questions in the World Values Survey: country averages, Muslim-majority countries.** Average answers by country and survey year: importance of religion (1-4), importance of God (1-10), belief in God (share), political questions on religion (1-5, 2000-2009 only) and confidence in religious institutions (1-4).

Coverage: 1990-2022. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `ccodealp, cname, year` | Country and survey year. |
| `wvs_imprel` | Religion important in life, 1 not at all to 4 very. |
| `wvs_godimp` | Importance of God, 1 to 10. |
| `wvs_godbel` | Believe in God, share. |
| `wvs_godpol, wvs_reloff, wvs_relgov, wvs_relvote` | Agreement, 1-5: unbelieving politicians unfit; more religious people in office; religious leaders should not influence government; or votes. |
| `wvs_confch, wvs_marrel` | Confidence in religious institutions (1-4); religious beliefs important for marriage. |

Sources:

- Quality of Government Institute, QoG Standard Dataset (time series, January 2026), World Values Survey and European Values Study country averages: https://www.gu.se/en/quality-government/qog-data (Free to use with citation (QoG terms))

How to cite:

Signum Average (2026) - "Religion questions in the World Values Survey: country averages, Muslim-majority countries" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/wvs_country_averages.csv

```bibtex
@misc{signumaverage-wvs-muslim-countries,
    author = {{Signum Average}},
    title = {Religion questions in the World Values Survey: country averages, Muslim-majority countries},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/wvs_country_averages.csv}},
    note = {Dataset}
}
```

## arab-barometer-religion.csv

**Religion and religion in politics in Arab Barometer's published figures.** Every published country figure we found from Arab Barometer waves I-VIII on calling oneself not religious, religious leaders' influence on government, sharia, trust in Islamist parties and daily practice, each with its report and page.

Coverage: 2006-2025. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `country, wave, fieldwork, n` | Survey. |
| `measure, pct` | What was measured and the share of adults, %. |
| `wording` | Question wording as published. |
| `source_title, source_url, page, notes` | Where the figure was read. |

Sources:

- Arab Barometer published reports and articles (one per row, in source_url): https://www.arabbarometer.org/ (Quoted figures with citation)

Notes:

- Wave I used a different answer scale. The sharia and religious-leaders questions changed wording across waves; see notes.

How to cite:

Signum Average (2026) - "Religion and religion in politics in Arab Barometer's published figures" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/arab_barometer_published_figures.csv

```bibtex
@misc{signumaverage-arab-barometer-religion,
    author = {{Signum Average}},
    title = {Religion and religion in politics in Arab Barometer's published figures},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/arab_barometer_published_figures.csv}},
    note = {Dataset}
}
```

## iran-religion-surveys.csv

**Surveys of religion and religion in politics in Iran.** Published figures from the World Values Survey, Iran's Ministry of Culture surveys of values and attitudes (2003, 2015; the 2023 wave as reported in the press), GAMAAN online surveys and others, with method and independence of each.

Coverage: 2000-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `source_org, survey_name, fieldwork, method, sample_n, population` | Survey and how it was done. |
| `measure, wording, pct, subgroup` | Question, wording and share, %. |
| `source_title, source_url, page, independence, notes` | Source and whether the survey is independent or state-run. |

Sources:

- World Values Survey (IHSN catalogue); Ministry of Culture and Islamic Guidance via Iran Data Portal; BBC Persian; GAMAAN; others (one per row) (Quoted figures with citation)

How to cite:

Signum Average (2026) - "Surveys of religion and religion in politics in Iran" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/iran_surveys.csv

```bibtex
@misc{signumaverage-iran-religion-surveys,
    author = {{Signum Average}},
    title = {Surveys of religion and religion in politics in Iran},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/iran_surveys.csv}},
    note = {Dataset}
}
```

## turkey-religion-surveys.csv

**Surveys of religion and religion in politics in Turkey.** Published figures from KONDA, the World Values Survey, TESEV, Diyanet and others on religiosity, practice and religion in politics.

Coverage: 1990-2025. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `source_org, survey_name, fieldwork, method, sample_n, population` | Survey and how it was done. |
| `measure, wording, pct, subgroup` | Question, wording and share, %. |
| `source_title, source_url, page, independence, notes` | Source. |

Sources:

- KONDA; World Values Survey; TESEV; Diyanet; others (one per row) (Quoted figures with citation)

How to cite:

Signum Average (2026) - "Surveys of religion and religion in politics in Turkey" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/turkey_surveys.csv

```bibtex
@misc{signumaverage-turkey-religion-surveys,
    author = {{Signum Average}},
    title = {Surveys of religion and religion in politics in Turkey},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/turkey_surveys.csv}},
    note = {Dataset}
}
```

## religion-survey-changes.csv

**Change in each survey measure, with the test of whether it exceeds survey error.** For each country and measure, the first and latest reading, the change and whether it is larger than twice the combined survey error (design effect 2): up, down or no clear change.

Coverage: 1990-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `country, source, measure` | What was compared. |
| `year0, value0, year1, value1` | First and latest reading (Arab Barometer: wave numbers). |
| `change, threshold, verdict` | Change, the error threshold and the verdict. |

Sources:

- Signum Average compilation and calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "Change in each survey measure, with the test of whether it exceeds survey error" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/survey_changes.csv

```bibtex
@misc{signumaverage-religion-survey-changes,
    author = {{Signum Average}},
    title = {Change in each survey measure, with the test of whether it exceeds survey error},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_muslim-secularism/survey_changes.csv}},
    note = {Dataset}
}
```

## Licence

Our compilations and calculations are published under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): you may copy, adapt and republish them for any purpose, as long as you credit Signum Average. Third-party data keeps its original licence.
