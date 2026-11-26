# Data for https://signumaverage.com/articles/thanksgiving-storm/

The datasets behind this article from Signum Average. Each CSV in this folder is described below: what it covers, every column, its sources and how to cite it. Please also cite the original sources.

## parade-morning-wind.csv

**Wind on parade morning: Central Park and LaGuardia, every Thanksgiving Day.** Strongest sustained wind and gust between 9am and noon on Thanksgiving Day at Central Park and LaGuardia, and whether each broke the balloon rule (sustained above 23 mph, gusts above 34 mph).

Coverage: 1948-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, station` | Thanksgiving Day and station. |
| `max_sustained_mph, max_gust_mph` | Strongest hourly sustained wind and reported gust in the window, mph. |
| `gust_reported, rule_sustained, rule_gust, sustained_over_20kt` | Whether gusts were reported, and whether each limit was broken. |
| `n_obs, source` | Readings in the window and dataset. |

Sources:

- NOAA NCEI Global Hourly (Integrated Surface Database) and GHCNh; National Weather Service observations API (2026, provisional): https://www.ncei.noaa.gov/ (Public domain)
- Signum Average calculations (CC BY 4.0)

Notes:

- Central Park has no hourly wind before 1965 or in 1981-94; gusts are recorded only from 1975 (LaGuardia) and 2000 (Central Park). 2026 is provisional.

How to cite:

Signum Average (2026) - "Wind on parade morning: Central Park and LaGuardia, every Thanksgiving Day" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/parade_morning_wind.csv

```bibtex
@misc{signumaverage-parade-morning-wind,
    author = {{Signum Average}},
    title = {Wind on parade morning: Central Park and LaGuardia, every Thanksgiving Day},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/parade_morning_wind.csv}},
    note = {Dataset}
}
```

## parade-history.csv

**Weather and the Macy's parade: groundings, accidents and postponements.** Years the parade was cancelled, postponed or had its balloons grounded or flown low, and the wind accidents, with sources.

Coverage: 1942-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, event` | Year and what happened. |
| `detail` | Description. |
| `source_url` | Source. |

Sources:

- Wikipedia, news archives and the City of New York (one per row) (Quoted with citation)

How to cite:

Signum Average (2026) - "Weather and the Macy's parade: groundings, accidents and postponements" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/parade_history.csv

```bibtex
@misc{signumaverage-parade-history,
    author = {{Signum Average}},
    title = {Weather and the Macy's parade: groundings, accidents and postponements},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/parade_history.csv}},
    note = {Dataset}
}
```

## tsa-thanksgiving.csv

**TSA checkpoint travelers around Thanksgiving.** People screened at TSA checkpoints each day from a week before Thanksgiving to the Monday after.

Coverage: 2019, 2022-2026. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, day_rel, date, weekday` | Day, counted from Thanksgiving (0). |
| `travelers` | People screened. |

Sources:

- Transportation Security Administration, checkpoint travel numbers: https://www.tsa.gov/travel/passenger-volumes (Public domain)

How to cite:

Signum Average (2026) - "TSA checkpoint travelers around Thanksgiving" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/tsa_thanksgiving.csv

```bibtex
@misc{signumaverage-tsa-thanksgiving,
    author = {{Signum Average}},
    title = {TSA checkpoint travelers around Thanksgiving},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/tsa_thanksgiving.csv}},
    note = {Dataset}
}
```

## thanksgiving-week-flights.csv

**US airline flights in Thanksgiving week: cancellations and delays.** Every Thanksgiving week (Tuesday before to Sunday after): scheduled and cancelled flights, share arriving 15+ minutes late, cancellation causes from 2003, and the stormiest fifth of years.

Coverage: 1987-2025. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, thanksgiving_date` | Year. |
| `scheduled, cancelled, cancel_rate` | Flights and share cancelled. |
| `late15_rate, dep15_rate` | Share arriving / departing 15+ minutes late. |
| `canc_A..canc_D, *_cancel_share` | Cancellations by cause: carrier, weather, air traffic system, security (from June 2003). |
| `n_carriers, n_origins, rank_cancel, stormy` | Coverage, rank and the stormy-year flag. |

Sources:

- Bureau of Transportation Statistics, Reporting Carrier On-Time Performance (1987-present): https://www.transtats.bts.gov/ (Public domain)
- Signum Average calculations (CC BY 4.0)

Notes:

- The set of reporting carriers changes over time (10-20).

How to cite:

Signum Average (2026) - "US airline flights in Thanksgiving week: cancellations and delays" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_week_flights.csv

```bibtex
@misc{signumaverage-thanksgiving-week-flights,
    author = {{Signum Average}},
    title = {US airline flights in Thanksgiving week: cancellations and delays},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_week_flights.csv}},
    note = {Dataset}
}
```

## thanksgiving-days-flights.csv

**US airline flights by day of Thanksgiving week.** The same measures for each day from the Tuesday before Thanksgiving to the Sunday after.

Coverage: 1987-2025. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, date, day_rel, day` | Day. |
| `scheduled, cancelled, cancel_rate, late15_rate, dep15_rate` | Flights, cancellations and delays. |
| `canc_A..canc_D, weather_cancel_share` | Causes. |

Sources:

- Bureau of Transportation Statistics, Reporting Carrier On-Time Performance (1987-present): https://www.transtats.bts.gov/ (Public domain)
- Signum Average calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "US airline flights by day of Thanksgiving week" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_days_flights.csv

```bibtex
@misc{signumaverage-thanksgiving-days-flights,
    author = {{Signum Average}},
    title = {US airline flights by day of Thanksgiving week},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_days_flights.csv}},
    note = {Dataset}
}
```

## thanksgiving-airports-flights.csv

**Thanksgiving-week cancellations and delays by airport.** Per origin airport: the 30 busiest airports in every year, and every airport in the stormy years.

Coverage: 1987-2025. Last updated: 2026-11-26.

| Column | Description |
|---|---|
| `year, origin` | Year and airport. |
| `scheduled, cancelled, cancel_rate, late15_rate, dep15_rate` | Departures, cancellations and delays. |
| `canc_B, weather_cancel_share` | Weather cancellations. |
| `top30_2025, stormy_year` | Flags. |

Sources:

- Bureau of Transportation Statistics, Reporting Carrier On-Time Performance (1987-present): https://www.transtats.bts.gov/ (Public domain)
- Signum Average calculations (CC BY 4.0)

How to cite:

Signum Average (2026) - "Thanksgiving-week cancellations and delays by airport" [Dataset] Published online at signumaverage.com. Retrieved from: https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_airports_flights.csv

```bibtex
@misc{signumaverage-thanksgiving-airports-flights,
    author = {{Signum Average}},
    title = {Thanksgiving-week cancellations and delays by airport},
    year = {2026},
    howpublished = {\url{https://github.com/thesignumaverage/data/blob/main/2026-11-26_thanksgiving-storm/thanksgiving_airports_flights.csv}},
    note = {Dataset}
}
```

## Licence

Our compilations and calculations are published under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): you may copy, adapt and republish them for any purpose, as long as you credit Signum Average. Third-party data keeps its original licence.
