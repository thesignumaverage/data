# Data for https://signumaverage.com/articles/ceo-scandals/

The datasets behind this article from Signum Average. Each CSV in this folder is described below: what it covers, every column, its sources and how to cite it. Please also cite the original sources.

## ceo-scandal-cases.csv

**CEO scandals at large US-listed companies, 2000-2026.** Every case included: company, ticker, chief executive, kind (conduct or fraud), what was alleged, the date of the first public report and the first trading day it could move the shares, with source links.

Coverage: 2000-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `case_id` | C = personal conduct, F = fraud. |
| `company, ticker, exchange, ceo` | As at the time. |
| `kind, what` | Kind of scandal and a short description. |
| `first_report_date, first_report_time, day0, day0_note` | First public report, before or after the 4pm New York close, and the first trading day (day 0). |
| `source_name, source_url, second_source_url` | Where the first report is documented. |
| `left_30d, left_date` | Whether the CEO left within 30 days, and when they left. |
| `founder` | Whether the CEO founded the company. |
| `confounded, confounded_note` | Other major company news within one trading day of day 0. |
| `market_value_note, notes` | How the $5bn rule was checked; doubts. |

Sources:

- Case list compiled by Signum Average from news reports, company filings, SEC and DOJ releases (one source link per case) (CC BY 4.0)

Notes:

- Rules for inclusion (sitting CEO, NYSE or Nasdaq listing, market value of $5bn or more, first report 2000-2026, personal conduct or fraud) were fixed before any case was compiled or any price looked at.

How to cite:

Signum Average (2026) - "CEO scandals at large US-listed companies, 2000-2026" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/cases.csv

```bibtex
@misc{signumaverage-ceo-scandal-cases,
    author = {{Signum Average}},
    title = {CEO scandals at large US-listed companies, 2000-2026},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/cases.csv}},
    note = {Dataset}
}
```

## ceo-scandal-excluded.csv

**CEO scandal candidates left out, and why.** Candidates considered and excluded, with the rule each failed.

Coverage: 2000-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `company, ceo, date` | The candidate. |
| `reason` | Why it was left out. |
| `list` | Which compilation (conduct or fraud) considered it. |

Sources:

- Case list compiled by Signum Average from news reports, company filings, SEC and DOJ releases (one source link per case) (CC BY 4.0)

How to cite:

Signum Average (2026) - "CEO scandal candidates left out, and why" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/excluded.csv

```bibtex
@misc{signumaverage-ceo-scandal-excluded,
    author = {{Signum Average}},
    title = {CEO scandal candidates left out, and why},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/excluded.csv}},
    note = {Dataset}
}
```

## ceo-scandal-results.csv

**Share price against the market after each CEO scandal.** For each priced case: the share price's move against the S&P 500 (SPY) in the first two trading days, the week before, and over 5, 20 and 250 trading days, and the days until it caught up with the market.

Coverage: 2004-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `shock` | Cumulative return against the market, days 0-1. |
| `leak` | The same, days -5 to -1. |
| `car_0_5, car_0_20, car_0_250` | Days 0-5, 0-20, 0-250. |
| `car_to_date` | Days 0-250 or to the last day available (Nvidia: to 13 November 2026). |
| `rel_recovery_days, rel_censored` | Trading days until the price relative to the market was back at its level the day before; censored = not within three years or the data's end. |
| `raw_recovery_days, raw_censored` | The same for the price alone. |
| `days_observed` | Trading days of data after day 0. |
| `left_30d, founder, confounded` | As in the case list. |

Sources:

- Share prices: Yahoo Finance (input only; prices not republished): https://finance.yahoo.com (Not republished)
- Signum Average calculations (CC BY 4.0)

Notes:

- Market-adjusted returns: the stock's daily return minus SPY's, summed. Returns are fractions (-0.05 = -5%).

How to cite:

Signum Average (2026) - "Share price against the market after each CEO scandal" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/case_results.csv

```bibtex
@misc{signumaverage-ceo-scandal-results,
    author = {{Signum Average}},
    title = {Share price against the market after each CEO scandal},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/case_results.csv}},
    note = {Dataset}
}
```

## ceo-scandal-paths.csv

**Median path of the share price after a CEO scandal.** Median cumulative return against the S&P 500 by trading day from the day before the scandal to day 120, for personal-conduct and fraud cases, with quartiles, and Nvidia's path to date.

Coverage: 2004-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `day` | Trading days from day 0 (-1 = the close before). |
| `kind` | conduct, fraud or nvidia. |
| `median_car` | Median cumulative return against the market (Nvidia: its own). |
| `q25, q75` | Quartiles. |
| `n` | Cases with data that day. |

Sources:

- Share prices: Yahoo Finance (input only; prices not republished): https://finance.yahoo.com (Not republished)
- Signum Average calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "Median path of the share price after a CEO scandal" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/median_paths.csv

```bibtex
@misc{signumaverage-ceo-scandal-paths,
    author = {{Signum Average}},
    title = {Median path of the share price after a CEO scandal},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/median_paths.csv}},
    note = {Dataset}
}
```

## ceo-scandal-recovery.csv

**How long hard-hit companies took to catch up with the market.** Kaplan-Meier estimate of the share of the 12 cases that fell 5% or more against the market in two days that had not yet caught up with it, by trading day (exploratory).

Coverage: 2004-2025. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `day` | Trading days after day 0. |
| `share_not_recovered` | Share still behind the market. |

Sources:

- Share prices: Yahoo Finance (input only; prices not republished): https://finance.yahoo.com (Not republished)
- Signum Average calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "How long hard-hit companies took to catch up with the market" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/recovery_punished.csv

```bibtex
@misc{signumaverage-ceo-scandal-recovery,
    author = {{Signum Average}},
    title = {How long hard-hit companies took to catch up with the market},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/recovery_punished.csv}},
    note = {Dataset}
}
```

## ceo-scandal-shares.csv

**Shares outstanding before each CEO scandal, from filings.** For each of the 36 priced cases, the number of shares outstanding from the company's last filing before the news broke, with the filing's date and link, and for foreign companies the number of ordinary shares per American depositary share.

Coverage: 2004-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `case_id, company, day0` | The case and its first trading day. |
| `shares_outstanding, share_unit` | Shares outstanding and what they are (ordinary shares, or class A equivalents where there are several classes). |
| `ads_ratio` | Ordinary shares represented by one American depositary share (1 for companies listed directly). |
| `as_of_date, source_name, source_url, note` | The date the count refers to, the filing it comes from, and any caveat (two counts are months old because the company filed nothing in between). |

Sources:

- SEC EDGAR: XBRL company facts (dei:EntityCommonStockSharesOutstanding) for 21 cases; the 10-Q, 10-K, 20-F or 6-K itself for 15 (one link per row): https://www.sec.gov/edgar (Public domain (US government))

Notes:

- Marvell's count (May 2006) and AIG's (September 2004) are the last filed before the news; neither company filed a periodic report in the months between.
- Carvana is counted in class A equivalents: class A shares plus class B shares times 1.25 LLC units each.

How to cite:

Signum Average (2026) - "Shares outstanding before each CEO scandal, from filings" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/shares_outstanding.csv

```bibtex
@misc{signumaverage-ceo-scandal-shares,
    author = {{Signum Average}},
    title = {Shares outstanding before each CEO scandal, from filings},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/shares_outstanding.csv}},
    note = {Dataset}
}
```

## ceo-scandal-size.csv

**Market value before each CEO scandal and the fall in dollars.** Each priced case's market value on the day before the news (shares outstanding times the closing price, unadjusted) and the two-day and one-month moves against the S&P 500 expressed in dollars. Exploratory addition (version 1.1 e).

Coverage: 2004-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `case_id, company, kind, founder, day0, day_minus1` | The case, its kind, whether the CEO founded the company, the first trading day and the day before. |
| `market_value_bn` | Market value on day -1, $bn: shares outstanding (ADS equivalents) times the close. |
| `shock, shock_value_bn` | Two-day move against the S&P 500 (fraction) and the same in $bn of market value. |
| `car_0_20, car_0_20_value_bn` | Move against the S&P 500 over 21 trading days (fraction) and in $bn. |
| `as_of_date, source_name, source_url` | The share count's date and filing. |

Sources:

- Shares outstanding: SEC EDGAR filings (see the shares_outstanding file). Prices: Yahoo Finance, used as input only; only the computed values are published: https://www.sec.gov/edgar (Public domain (filings); own calculations CC BY 4.0)

Notes:

- Closing prices are unadjusted for later splits (Yahoo's split-adjusted close multiplied back by every later split), so they match the share count of the time.

How to cite:

Signum Average (2026) - "Market value before each CEO scandal and the fall in dollars" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/market_value.csv

```bibtex
@misc{signumaverage-ceo-scandal-size,
    author = {{Signum Average}},
    title = {Market value before each CEO scandal and the fall in dollars},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/market_value.csv}},
    note = {Dataset}
}
```

## ceo-scandal-unpriced.csv

**What became of the companies that could not be priced.** The 11 cases with no available price series, and what happened to each company.

Coverage: 2000-2026. Last updated: 2026-11-14.

| Column | Description |
|---|---|
| `case_id, company` | The case. |
| `fate, what, years_after` | Sold or merged, failed, or delisted; what happened; years after the scandal. |
| `source_url` | Source. |

Sources:

- Case list compiled by Signum Average from news reports, company filings, SEC and DOJ releases (one source link per case) (CC BY 4.0)

How to cite:

Signum Average (2026) - "What became of the companies that could not be priced" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/unpriced_fates.csv

```bibtex
@misc{signumaverage-ceo-scandal-unpriced,
    author = {{Signum Average}},
    title = {What became of the companies that could not be priced},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-14_ceo-scandals/unpriced_fates.csv}},
    note = {Dataset}
}
```

## Licence

Our compilations and calculations are published under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): you may copy, adapt and republish them for any purpose, as long as you credit Signum Average. Third-party data keeps its original licence.
