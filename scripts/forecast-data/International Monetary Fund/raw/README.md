# IMF WEO vintages after October 2024 (LEI E7EXN6FJGRUTJYNZ3Z71)

> **Note (merge of 2026-10-01):** `forecasts.csv` is now updated incrementally (see `prep.R`), and the raw XML files are no longer kept in the repository, `20250422_weo.xml` included. The April 2025 and October 2025 vintages in `forecasts.csv` come from the maintainer's own import, so `20251014_weo.csv` is not read (its publication date is already in `forecasts.csv`). Only `20260414_weo.csv` is added from the files described below. `20261013_weo.csv` (October 2026) was added on 2026-10-28, see the section on October 2026 at the end.

Retrieved 2026-09-27. No values were typed in, interpolated or imputed.

## Vintages found

| Vintage | Official publication date | Where it is now | Format obtained | File in `raw/` |
|---|---|---|---|---|
| April 2025 | 2025-04-22 | imf.org legacy page `weo-database/2025/april/download-entire-database` | SDMX 2.1 WEO_PUB XML, the same structure as 2021–2024 | `20250422_weo.xml` |
| October 2025 | 2025-10-14 | IMF Data Portal, dataset `IMF.RES:WEO_2025_OCT_VINTAGE` (1.0.0) | Excel "WEO October 2025 Entire Dataset" and SDMX 2.1 from the API. The WEO_PUB SDMX file no longer exists. | `20251014_weo.csv` (converted) |
| April 2026 | 2026-04-14 | IMF Data Portal, dataset `IMF.RES:WEO` (9.0.0, the current vintage) | Excel "April 2026 WEO Entire Dataset" and SDMX 2.1 from the API | `20260414_weo.csv` (converted) |
| October 2026 | 2026-10-13 | IMF Data Portal, dataset `IMF.RES:WEO` (still labelled 9.0.0; April 2026 is now archived as `IMF.RES:WEO_2026_APR_VINTAGE` 1.0.0) | Excel "October 2026 WEO Entire Dataset in Excel" (`WEOOct2026all.xlsx`) and SDMX 2.1 from the API | `20261013_weo.csv` (converted, retrieved 2026-10-28) |

- **No other vintages exist in between.** The WEO Updates of July 2025, January 2026 and July 2026 come without a database. The IMF's WEO Database Transition Guide (in `checks/`) says so explicitly.
- **October 2026** was not out yet on 2026-09-27. It was published on 2026-10-13 and added on 2026-10-28 (see the last section).
- **Publication dates:** April 2025 is 22 April 2025, the date in the URL of the report's issue page. Its SDMX header and the portal copy (WEO 6.0.0) also carry `PUBLICATION_DATE 2025-04-22`. The portal's "Reports" list shows "14 Apr" for it, which looks like a portal error. October 2025 has `PUBLICATION_DATE 2025-10-14`. April 2026 has `PUBLICATION_DATE 2026-04-14`.
- **The October 2025 portal dataset was updated after publication.** It carries `UPDATE_DATE 2025-11-19`, so the portal copy may include a correction made after publication. The Excel file and the API extract agree on every value (see Checks below).

## Files

- `raw/20250422_weo.xml`: this is `xmlfile_APR2025.xml` from `original/weoapr2025-sdmxdata.zip`, unchanged. prep.R reads it without any change (tested with prep.R's `read_imf_pred()` verbatim: 3,177 rows, 193 economies).
- `raw/20251014_weo.csv` and `raw/20260414_weo.csv`: the converted rows, with columns `year, variable, ctry, value, pubdate` written with `write.csv` exactly as in `forecasts.csv`. prep.R appends a converted file when its publication date is not yet in `forecasts.csv` (see the note at the top).
- `original/`: the files as downloaded:
  - `weoapr2025-sdmxdata.zip`, `weopub-dsd-apr2025.xlsx` and `weoapr2025all.xls`. The last is the April 2025 tab-delimited file in UTF-16, used only for the country code mapping.
  - `WEOOct2025all.xlsx` and `WEOApr2026all.xlsx`: the official entire-dataset Excel files from data.imf.org.
  - `WEO_2025_OCT_VINTAGE_1.0.0_…_sdmx21.xml` and `WEO_9.0.0_Apr2026_…_sdmx21.xml`: API extracts for the three indicators, used only for cross-checking. They came from `https://api.imf.org/external/sdmx/2.1/data/IMF.RES,<flow>,<version>/.NGDP_RPCH+PCPIPCH+LUR.A`.
- `convert_new_format.R`: produces the CSVs from the Excel files. The working folder is set with the environment variable `WEO_ROOT` (downloads in `<WEO_ROOT>/original/`, output in `<WEO_ROOT>/raw/`); vintages whose Excel file is missing are skipped.
- `checks/`: the WEO Statistical Appendix Tables A and B for each vintage, the April 2026 Database Appendix, and the Transition Guide.

## How the new format was mapped onto prep.R's columns

The source for both vintages is the official Excel sheet `Countries`. The only row taken from the sheet `Country Groups` is `G163`, the euro area. prep.R's filters, applied to the new columns:

| prep.R (WEO_PUB XML) | New format (Excel / portal) | Mapping |
|---|---|---|
| `FREQ == "A"` | `FREQUENCY == "Annual"` | Every row is annual. |
| `CONCEPT` | `INDICATOR.ID` | The codes are identical: NGDP_RPCH, PCPIPCH, LUR. |
| `REF_AREA` (IMF numeric code) | `COUNTRY.ID` (ISO3) | ISO3 is mapped to the WEO country code using the April 2025 tab-delimited file, which has both `WEO Country Code` and `ISO`. The mapping is one to one. It was checked on the April 2025 vintage: the portal copy (ISO codes) and the WEO_PUB file (numeric codes) agree on all 3,170 common rows, with no value differences. There are two additions, `KOS → 967` and `G163 → 163`, explained below. |
| `TIME_PERIOD` | year columns `1980` … `2031` | Pivoted to long format. |
| `LASTACTUALDATE` | `LATEST_ACTUAL_ANNUAL_DATA` | The Transition Guide maps "Estimates Start After" to this field. For fiscal-year economies the new field says e.g. `FY2023/24`. It is mapped to the year in which the fiscal year ends (2024), for the reason given below. |
| `TIME_PERIOD > LASTACTUALDATE` | `year > last actual` | Series with no last-actual year are dropped. prep.R drops these too, because the comparison is NA. |
| `OBS_VALUE`, "n/a" → NA, remove "," | the value | Rows with empty cells are dropped. The Excel files contain no "n/a" or "--" strings. |
| `pubdate` from the file name | the official publication date | 2025-10-14 and 2026-04-14 |

**Fiscal years.** In the old WEO_PUB files, the NOTES of fiscal-year series state "Latest actual data: FYxxxx/yy" next to a numeric LASTACTUALDATE. In every such series, LASTACTUALDATE was the year in which the fiscal year ends: 386 series in `20241022_weo.xml` and 367 in `20250422_weo.xml`, with no exception. This holds even for series whose notes say "FY(t/t+1) = CY(t)", such as Iran and India. So `FY2023/24` becomes 2024. Without this rule, 12 economies would have lost all projections, among them India, Pakistan, Iran and Bangladesh, because `"2025" > "FY2024/25"` is FALSE in R.

**Kosovo.** The portal code is `KOS`. The April 2025 file lists Kosovo as `UVK` with WEO code 967, which also appears in `forecasts.csv`.

**Euro area (163).** prep.R keeps REF_AREA 163 because the euro area is the only aggregate with a LASTACTUALDATE. Historically it kept LUR only, because only the LUR series of 163 carried a LASTACTUALDATE. In the new files, `G163` has a last-actual year for all three variables. The CSVs therefore contain NGDP_RPCH and PCPIPCH for 163 as well: 6 extra rows each per vintage. Drop them if the series should match the older vintages.

**Liechtenstein (LIE)** is left out. It has projections from October 2025 onwards, but no WEO numeric code appears in any WEO_PUB file or in the IMF codelist, and I did not invent one.

**Sri Lanka (524)** has no rows in April 2026. Its cells for 2025 onwards are empty in the IMF's own file.

**Precision.** Country values in the Excel files are rounded to 3 decimals, like the WEO_PUB files. The API gives unrounded values; e.g. Austria's GDP growth for 2026 is 0.681765 in the API and 0.682 in Excel. I used the Excel values.

**Missing-value rows.** For `"--"` cells, prep.R produces rows with value NA. In the April 2025 file there is one: ctry 642 (Equatorial Guinea), NGDP_RPCH, 2026. The new files have no such cells, so the CSVs have no NA rows.

Row counts: April 2025 (prep.R) 3,177 rows / 193 economies. October 2025 3,023 / 193. April 2026 3,142 / 192. Earlier vintages in `forecasts.csv` have 3,011–3,277 rows.

## Checks

**1. Excel versus API (whole vintage).** Both CSVs were rebuilt from the portal SDMX API extracts with the same rules:
- October 2025: 3,023 of 3,023 rows match, with no differences at 3 decimals.
- April 2026: 3,142 of 3,142 rows match. 6 values differ in the third decimal, all of them half-way rounding cases. Examples: San Marino (135) LUR 4.4425 in the API against 4.443 in Excel, and Tajikistan (923) GDP 2024 8.4165 against 8.417.

**2. April 2025, WEO_PUB XML versus portal (WEO 6.0.0).** 3,170 common rows, with no differences. The only rows not in common are euro-area LUR and the `"--"` row.

**3. Published WEO tables.** The files are the WEO Statistical Appendix, `checks/weo_<vintage>_tablea.pdf` and `tableb.pdf`: Table A2 for real GDP, A6 for consumer prices and B1 for the unemployment rate. The tables show 1 decimal. Values in the files are given as file → table.

| Vintage | Country | Variable | Year t | Year t+1 |
|---|---|---|---|---|
| **Apr 2025** (t = 2025) | Austria 122 | GDP | −0.261 → −0.3 ✓ | 0.775 → 0.8 ✓ |
| | | CPI | 3.183 → 3.2 ✓ | 1.694 → 1.7 ✓ |
| | | LUR | 5.586 → 5.6 ✓ | 5.533 → 5.5 ✓ |
| | Germany 134 | GDP | −0.050 → 0.0 ✓\* | 0.922 → 0.9 ✓ |
| | | CPI | 2.086 → 2.1 ✓ | 1.946 → 1.9 ✓ |
| | | LUR | 3.468 → 3.5 ✓ | 3.215 → 3.2 ✓ |
| | United States 111 | GDP | 1.826 → 1.8 ✓ | 1.744 → 1.7 ✓ |
| | | CPI | 2.988 → 3.0 ✓ | 2.466 → 2.5 ✓ |
| | | LUR | 4.159 → 4.2 ✓ | 4.151 → 4.2 ✓ |
| **Oct 2025** (t = 2025) | Austria 122 | GDP | 0.270 → 0.3 ✓ | 0.764 → 0.8 ✓ |
| | | CPI | 3.562 → 3.6 ✓ | 2.328 → 2.3 ✓ |
| | | LUR | 5.681 → 5.7 ✓ | 5.554 → 5.6 ✓ |
| | Germany 134 | GDP | 0.191 → 0.2 ✓ | 0.944 → 0.9 ✓ |
| | | CPI | 2.114 → 2.1 ✓ | 1.756 → 1.8 ✓ |
| | | LUR | 3.669 → 3.7 ✓ | 3.368 → 3.4 ✓ |
| | United States 111 | GDP | 2.017 → 2.0 ✓ | 2.102 → 2.1 ✓ |
| | | CPI | 2.715 → 2.7 ✓ | 2.435 → 2.4 ✓ |
| | | LUR | 4.184 → 4.2 ✓ | 4.119 → 4.1 ✓ |
| **Apr 2026** (t = 2026) | Austria 122 | GDP | 0.682 → 0.7 ✓ | 1.004 → 1.0 ✓ |
| | | CPI | 2.451 → 2.5 ✓ | 2.561 → 2.6 ✓ |
| | | LUR | 5.719 → 5.7 ✓ | 5.577 → 5.6 ✓ |
| | Germany 134 | GDP | 0.791 → 0.8 ✓ | 1.183 → 1.2 ✓ |
| | | CPI | 2.651 → 2.7 ✓ | 2.295 → 2.3 ✓ |
| | | LUR | 3.860 → 3.9 ✓ | 3.458 → 3.5 ✓ |
| | United States 111 | GDP | 2.324 → 2.3 ✓ | 2.100 → 2.1 ✓ |
| | | CPI | 3.228 → 3.2 ✓ | 2.141 → 2.1 ✓ |
| | | LUR | 4.376 → 4.4 ✓ | 4.249 → 4.2 ✓ |

\* Germany's GDP for 2025 in April 2025 is −0.050 at 3 decimals. The table prints 0.0, which is consistent with an unrounded value just above −0.05.

For April 2026, the IMF DataMapper (`imf.org/external/datamapper/api/v1`, which now serves April 2026) gives the same values at 1 decimal for all nine Austria, Germany and US series for 2026–27.

In April 2026, 2025 is already an actual year for Austria, Germany and the US, so their rows start in 2026. That is consistent with Tables A2 and B1, which show 2025 outside the projection columns.

## Doubts

- **The new CSVs cannot be read by prep.R unchanged.** They do not come from a WEO_PUB file, and prep.R lists only `.xml` files.
- **The fiscal-year rule is inferred, not documented.** The rule `FYxxxx/yy` → end year is inferred from the old files. It reproduces them exactly, but the IMF does not document it for the new field.
- **Some Excel metadata looks stale.** `COUNTRY_UPDATE_DATE` for Austria is 2025-09-18 even in April 2026, although the April 2026 values differ from October 2025. The values themselves match the published tables.
- **The October 2025 portal copy may not be the original release.** It was updated on 2025-11-19, and I could not obtain a copy frozen at 2025-10-14 to compare. The legacy imf.org download page for October 2025 is a 404.
- **Euro-area GDP and CPI and Liechtenstein** are left to your decision, as described above.

## October 2026 (added 2026-10-28)

Retrieved 2026-10-28 by an AI assistant (Claude), like the vintages above. No values were typed in, interpolated or imputed.

**Source and version.**
- Excel: "October 2026 WEO Entire Dataset in Excel", `WEOOct2026all.xlsx` (5,480,592 bytes, SHA-256 `2aa4f70a05931197b41ed7e0202dc56eee8d816858ac14521e4f8f5dbc38696c`), linked from https://data.imf.org/en/datasets/IMF.RES:WEO. The cover sheet says "October 2026". In the sheet `Countries`, every row has `DATASET = IMF.RES:WEO(9.0.0)`, `PUBLICATION_DATE = UPDATE_DATE = 2026-10-13T02:00:00Z`.
- API: `https://api.imf.org/external/sdmx/2.1/data/IMF.RES,WEO,9.0.0/.NGDP_RPCH+PCPIPCH+LUR.A` (542 series, including G163). The dataset header has `PUBLICATION_DATE="2026-10-13T02:00:00Z"`.
- The dataflow is still version 9.0.0, the same version number as the April 2026 release. The IMF replaced the data under the same version and moved April 2026 to `IMF.RES:WEO_2026_APR_VINTAGE` (1.0.0, `PUBLICATION_DATE 2026-04-14`). So "9.0.0" alone does not identify a vintage; use the publication date. Example: Austria's GDP growth for 2026 is 0.681765 in the April vintage and 0.641174 in the current `WEO` 9.0.0.
- The portal's document list shows "12 OCT" next to the files; the data and the Statistical Appendix (PDF title "World Economic Outlook, October 2026; Statistical Appendix; October 13, 2026") carry 13 October 2026. The publication date used is 2026-10-13.
- The ISO3 to WEO code map comes from `weoapr2025all.xls` (April 2025, re-downloaded from the imf.org legacy page `weo-database/2025/april/download-entire-database`), exactly as before.

**Conversion.** `convert_new_format.R` unchanged in logic (fiscal years `FYxxxx/yy` → end year, `G163` from `Country Groups`, `KOS` → 967, Liechtenstein left out). Result: 2,998 rows, 192 economies (191 countries + euro area 163): LUR 654, NGDP_RPCH 1,199, PCPIPCH 1,145. No NA values, no duplicate keys. The euro area again has all three variables (6 rows each, 2026–2031). The fiscal-year last-actual values in this vintage are FY2020/21, FY2021/22, FY2023/24 (2 series), FY2024/25 (21) and FY2025/26 (14).

**Comparison with April 2026 (3,142 rows / 192 economies): 144 rows fewer.**
- The main reason: for many series 2025 is now an actual year (last actual 2024 → 2025, or FY2024/25 → FY2025/26) while the horizon still ends in 2031, so they lose one row. Of 484 country-variable series in both vintages, 354 start in the same year as in April, 120 one year later and 10 two or more years later.
- Senegal (722) has no projections: its GDP and CPI cells from 2026 on are empty. The Statistical Appendix says Senegal's projections for 2026–31 "are excluded from publication because of ongoing program discussions" (−14 rows).
- Jordan (439) LUR and Egypt (469) LUR have no projections any more (−7, −6). Venezuela (299) GDP has only 2026–27 (−7). Lebanon (446) GDP has only 2025 (estimates and projections for 2026–31 are omitted, per the Appendix; −3). Central African Republic (626, GDP rebased, last actual now 2022) and Niger (692) GDP −3 each.
- Sri Lanka (524) is back with 6 rows per variable (+18); in April 2026 its cells were empty. Bolivia (218) now has 6 rows per variable instead of 1 (+15).
- India: GDP and CPI now have last actual FY2025/26, so under the end-year rule the WEO column 2026 (which the WEO tables label 2026 = FY2026/27) is cut off and the rows start in 2027. This follows the rule used for all earlier vintages, but it means India's GDP projection labelled 2026 (7.012 in the API) is not in the data.

**Checks.**
1. *Excel versus API, whole vintage.* The API extract, cut off with the Excel `LATEST_ACTUAL_ANNUAL_DATA` and mapped with the same code map, gives exactly the same 2,998 keys. All values agree at 3 decimals except 7 half-way rounding cases (difference 0.001), e.g. San Marino (135) LUR 2026 4.4425 in the API against 4.443 in Excel, Canada (156) LUR 2029 and Vanuatu (846) CPI 2028. Excel values are rounded to 3 decimals.
2. *Statistical Appendix* (`statsappendix.pdf`, Tables A1, A2, A4, A6, A7, B1, all dated 13 October 2026). File → table, 2026 / 2027:

| Economy | GDP | CPI | LUR |
|---|---|---|---|
| United States 111 | 2.328 → 2.3 ✓ / 2.293 → 2.3 ✓ | 3.648 → 3.6 ✓ / 2.835 → 2.8 ✓ | 4.164 → 4.2 ✓ / 3.994 → 4.0 ✓ |
| Euro area 163 | 1.119 → 1.1 ✓ / 1.208 → 1.2 ✓ | 3.055 → 3.1 ✓ / 2.821 → 2.8 ✓ | 6.327 → 6.3 ✓ / 6.256 → 6.3 ✓ |
| Austria 122 | 0.641 → 0.6 ✓ / 0.855 → 0.9 ✓ | 3.104 → 3.1 ✓ / 3.265 → 3.3 ✓ | 5.726 → 5.7 ✓ / 5.610 → 5.6 ✓ |
| Germany 134 | 1.320 → 1.3 ✓ / 1.088 → 1.1 ✓ | 2.715 → 2.7 ✓ / 3.116 → 3.1 ✓ | 3.966 → 4.0 ✓ / 3.668 → 3.7 ✓ |
| China 924 | 4.468 → 4.5 ✓ / 4.008 → 4.0 ✓ | 1.028 → 1.0 ✓ / 1.356 → 1.4 ✓ | |
| Japan 158 | 0.750 → 0.7 ✓\* / 0.670 → 0.7 ✓ | | |
| India 534 | (cut off) / 7.015 → 7.0 ✓ | (cut off) / 4.413 → 4.4 ✓ | |

\* 0.74956 in the API. World growth (G001, not kept in the data) is 3.061 / 3.428 in the API and 3.1 / 3.4 in Table A1.

3. *prep.R.* Run on 2026-10-28: `forecasts.csv` went from 34,466 to 37,464 rows. The 2,998 added rows are exactly `20261013_weo.csv` (pubdate 2026-10-13); the 34,466 earlier rows are unchanged, byte for byte.
