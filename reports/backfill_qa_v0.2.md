# Full backfill QA report (v0.2) — 2026-12-27 14:43 UTC

- Universe size: **2994**
- Completed tickers: **2987**
- Failed tickers: **7**
- Run incomplete (budget hit): **False**

## EDGAR shares coverage

- Tickers with 0 EDGAR share points: 30 ['ANT', 'DGICA', 'ELE', 'FRBA', 'GEF', 'GEF-B', 'GFL', 'GTXI', 'HIFS', 'HOLX', 'IMKTA', 'JBS', 'MC', 'NBN', 'NU', 'NVGS', 'ODD', 'OZK', 'PAX', 'PDLI']
- META: **126** share points (v0.1 was META=0, XOM=7)
- XOM: **22** share points (v0.1 was META=0, XOM=7)

## Failures

- ADRO: `AVError: TIME_SERIES_DAILY_ADJUSTED/ADRO: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- AKE: `AVError: TIME_SERIES_DAILY_ADJUSTED/AKE: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- INH: `AVError: TIME_SERIES_DAILY_ADJUSTED/INH: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- LVWR: `AVError: TIME_SERIES_DAILY_ADJUSTED/LVWR: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- P5N994: `AVError: TIME_SERIES_DAILY_ADJUSTED/P5N994: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- TCBI: `AVError: TIME_SERIES_DAILY_ADJUSTED/TCBI: Invalid API call. Please retry or visit the documentation (https://www.alphavantage.co/documentation/) for TIME_SERIES_DAILY_ADJUSTED.`
- ZBH: `HTTPError: 503 Server Error: Service Unavailable for url: https://www.alphavantage.co/query?function=TIME_SERIES_DAILY_ADJUSTED&symbol=ZBH&apikey=SCYALSFK08VS1VNB&outputsize=full`

Full per-ticker census: `reports/coverage_census_v0.2.csv`

## Aggregate coverage

- Median AV quarters: 81
- Tickers with >=40 quarters (10y): 2225/2987
- Median price days: 4650
- Median EDGAR share points: 234

## CSCO validation vs Yahoo reference

| item | expected | got | diff | pass |
|---|---|---|---|---|
| totalRevenue | 1.584e+10 | 1.584e+10 | 0.01% | PASS |
| grossProfit | 1.008e+10 | 1.008e+10 | 0.00% | PASS |
| operatingIncome | 3.96e+09 | 3.96e+09 | 0.00% | PASS |
| netIncome | 3.37e+09 | 3.373e+09 | 0.09% | PASS |
| ebitda | 5.05e+09 | 5.044e+09 | 0.12% | PASS |

**Validation failures: 0**