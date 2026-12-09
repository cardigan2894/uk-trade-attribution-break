# Archived captures — 2026-12-09

Every source the note rests on that can go stale is also held in the Internet Archive. The `id_` form
returns the original bytes.

| source | capture | id_ url |
| --- | --- | --- |
| HMRC bulk record technical specification (offsets for dispatch / origin / value) | 20261209205745 | `https://web.archive.org/web/20261209205745id_/https://www.uktradeinfo.com/trade-data/latest-bulk-data-sets/bulk-data-set-export-and-import-technical-specifications/` |
| HMRC "Help with using our data" (imports are on country of dispatch) | 20261129074311 (existing) | `https://web.archive.org/web/20261129074311id_/https://www.uktradeinfo.com/trade-data/help-with-using-our-data/` |
| HMRC "Reasons for trade in goods asymmetries" — report body | 20261209210012 | `https://web.archive.org/web/20261209210012id_/https://www.gov.uk/government/publications/uk-trade-in-goods-statistics-reasons-for-trade-in-goods-asymmetries/reasons-for-trade-in-goods-asymmetries` |
| HMRC "Reasons…" — publication landing page | 20261209210405 | `https://web.archive.org/web/20261209210405id_/https://www.gov.uk/government/publications/uk-trade-in-goods-statistics-reasons-for-trade-in-goods-asymmetries` |
| ONS "Trade in goods: all countries, seasonally adjusted" — dataset page | 20261209210045 | `https://web.archive.org/web/20261209210045id_/https://www.ons.gov.uk/economy/nationalaccounts/balanceofpayments/datasets/uktradeallcountriesseasonallyadjusted` |
| ONS all-countries workbook (`current/` path — volatile) | 20261207223746 (existing) | `https://web.archive.org/web/20261207223746id_/https://www.ons.gov.uk/file?uri=%2Feconomy%2Fnationalaccounts%2Fbalanceofpayments%2Fdatasets%2Fuktradeallcountriesseasonallyadjusted%2Fcurrent%2Fallcountriesseptember2026.xlsx` |
| HMRC bulk data sets page (the download index) | 20261209210151 | `https://web.archive.org/web/20261209210151id_/https://www.uktradeinfo.com/trade-data/latest-bulk-data-sets/` |
| **HMRC bulk imports archive, Jul–Dec 2022 (29.9 MB)** — the raw records | 20261209210341 | `https://web.archive.org/web/20261209210341id_/https://www.uktradeinfo.com/media/guaigoer/bdsimp_jul-dec22archive.zip` |
| US Census Bureau, Trade in Goods with the UK | 20261209210121 | `https://web.archive.org/web/20261209210121id_/https://www.census.gov/foreign-trade/balance/c4120.html` |
| Comtrade API — UK imports from NL, 2022 (the row the note quotes) | 20261209210220 | `https://web.archive.org/web/20261209210220id_/https://comtradeapi.un.org/public/v1/preview/C/A/HS?reporterCode=826&period=2022&partnerCode=528&flowCode=M&cmdCode=TOTAL` |
| HMRC OTS OData aggregate, NL September 2022 | 20261209210320 | `https://web.archive.org/web/20261209210320id_/https://api.uktradeinfo.com/OTS?%24filter=CountryId%20eq%203%20and%20MonthId%20eq%20202209%20and%20FlowTypeId%20eq%201&%24top=3` |

## Verified

- The bulk ZIP capture returns a real archive: first four bytes `50 4B 03 04` (`PK\x03\x04`).
- The Comtrade API capture resolves with status 200 at the timestamp above.

## Limits, measured the same way as the earlier reading

- **One capture per URL per day** for this resource type; a second capture of the same URL cannot be
  taken the same day.
- Where a capture already existed today (the ONS workbook, the HMRC "help" page), the existing snapshot
  is recorded rather than a new one claimed.
- The OData and Comtrade URLs carry query strings; the availability API does not always resolve them,
  but the direct `id_` fetch does. Each row above was fetched directly.
