# Velvet Knowledge Hub — data

Read-only reference snapshot for Korea, China and New Zealand deer velvet
records, published for the Velvet Knowledge Hub dashboard. This is a **Beta**
snapshot under active validation: verify figures against the linked official
sources before external or commercial use. The site carries a `noindex`
directive; that is a search-engine hint, not access control.

Snapshot described here: generated 2026-12-31T08:13:28+09:00 (KST),
9,350 rows across 9 tables. Row counts and coverage below are
that snapshot's values — **`meta.json` is the authority** for the current
snapshot (row counts, coverage, freshness windows, metrics). If this README
and `meta.json` disagree, trust `meta.json` and flag the README as stale.

## Files

| Table | Files | Rows (this snapshot) | Coverage | Source |
|---|---|---:|---|---|
| Products | `products.json` / `products.csv` | 4,905 | 1998-09-08 to 2026-12-15 (MFDS register updates) | Ministry of Food and Drug Safety (MFDS) — product register |
| Korea QIA (quarantine) | `stats_qia_monthly.json` / `stats_qia_monthly.csv` | 671 | 2019-01 to 2026-11 (monthly inspections) | Korea Animal and Plant Quarantine Agency (QIA) |
| Korea KCS (customs) | `stats_kcs_monthly.json` / `stats_kcs_monthly.csv` | 408 | 2019-01 to 2026-11 (monthly customs) | Korea Customs Service (KCS) |
| NZ Stats (exports) | `stats_nz_monthly.json` / `stats_nz_monthly.csv` | 573 | 2018-01 to 2026-11 (monthly exports) | Stats NZ |
| China Customs | `stats_cn_monthly.json` / `stats_cn_monthly.csv` | 1,661 | 2015-01 to 2026-11 (monthly customs) | China Customs |
| News | `news_curation.json` / `news_curation.csv` | 731 | 2026-06-29 to 2026-12-23 (curated public news) | Curated public news index (Korean and international sources) |
| Yearbook Series | `yearbook_series.json` / `yearbook_series.csv` | 32 | 2013 to 2025 (annual series index) | Ministry of Food and Drug Safety (MFDS) Food and Drug Statistical Yearbook; Korean Medicine Yearbook; Animal and Plant Quarantine Agency (QIA) inspection statistics; Korea Institute of Oriental Medicine (KIOM) survey; Ministry of Agriculture, Food and Rural Affairs (MAFRA) livestock statistics |
| Yearbook Observations | `yearbook_observations.json` / `yearbook_observations.csv` | 343 | 2013 to 2025 (annual observations) | Ministry of Food and Drug Safety (MFDS) Food and Drug Statistical Yearbook; Korean Medicine Yearbook; Animal and Plant Quarantine Agency (QIA) inspection statistics; Korea Institute of Oriental Medicine (KIOM) survey; Ministry of Agriculture, Food and Rural Affairs (MAFRA) livestock statistics |
| Regulations | `regulations.json` / `regulations.csv` | 26 | Listed to 1 Oct 2026 | Korean regulators as listed in Issuer (mostly Ministry of Food and Drug Safety (MFDS)) |

Support files: `meta.json` (snapshot metadata and per-table metrics),
`notes.json` (Scope-note text rendered by the dashboard),
`news_display_config.json` (News rows hidden in the dashboard view only; the
CSV retains all source rows), `baseline.json` (internal reconciliation anchor;
not needed to read the tables).

Each table is published as JSON (dashboard) and CSV (download) with the same
rows. Dates: coverage/observation period and `pulled_on` (extraction date)
are different concepts. Blank means not populated in the source snapshot;
it does not mean zero unless the column definition says so.

## Tables and columns

### Products (`products`)

- Source: Ministry of Food and Drug Safety (MFDS) — product register
- Unit: registrations (count)
- Coverage basis: PRMS_DT / CHNG_DT; freshness window in `meta.json`: 35 days
- Columns (21 shown in dashboard): `Registry_ID` (Registry ID), `Category` (Category), `PRDLST_REPORT_NO` (Report number), `Product_Name_EN` (Product name (English)), `PRDLST_NM` (Product name (Korean)), `Company_Name_EN` (Company name (English)), `BSSH_NM` (Company name (Korean)), `Product_Class` (Product class), `PRMS_DT` (Registration date), `PRMS_YEAR` (Registration year), `CHNG_DT` (Last changed), `Production_Ended` (Production ended), `Domestic_Dual_Use` (Domestic dual use), `Velvet_Form` (Velvet form), `Velvet_Content_Pct` (Velvet content (%)), `Content_Basis` (Content basis), `RawMaterial_Count` (Raw materials (count)), `Brand_Group` (Brand group), `Brand_Word` (Brand word), `Brand_Owner` (Brand owner), `Status` (Status)

Note: `Brand_Group` is export-only in the dashboard definition and is blank across the current snapshot; see the dashboard Scope note.
### Korea QIA (quarantine) (`stats_qia_monthly`)

- Source: Korea Animal and Plant Quarantine Agency (QIA)
- Unit: import events (count); weight (kg)
- Coverage basis: year_month; freshness window in `meta.json`: 45 days
- Columns (10 shown in dashboard): `year` (Year), `year_month` (Month), `country_as_exporting` (Exporting country), `country_ko` (Country (Korean)), `product_ko` (Product (Korean)), `product_en` (Product (English)), `events` (Import events (count)), `kg` (Imports (kg)), `pulled_on` (Pulled on), `ym_index` (Year-month index)
### Korea KCS (customs) (`stats_kcs_monthly`)

- Source: Korea Customs Service (KCS)
- Unit: weight (kg); value (US$ thousand)
- Coverage basis: year_month; freshness window in `meta.json`: 45 days
- Columns (10 shown in dashboard): `year` (Year), `year_month` (Month), `country_origin` (Country of origin), `country_ko` (Country (Korean)), `hs10` (HS10 code), `hs_label_official` (HS10 label (official)), `import_kg` (Imports (kg)), `import_usd_thousand` (Imports (US$ thousand)), `pulled_on` (Pulled on), `ym_index` (Year-month index)
### NZ Stats (exports) (`stats_nz_monthly`)

- Source: Stats NZ
- Unit: quantity (kg); FOB value (NZ$)
- Coverage basis: year_month; freshness window in `meta.json`: 45 days
- Columns (8 shown in dashboard): `year` (Year), `year_month` (Month), `destination` (Destination), `product_line` (Product line), `qty_kg` (Exports (kg)), `fob_nzd` (FOB (NZ$)), `pulled_on` (Pulled on), `ym_index` (Year-month index)
### China Customs (`stats_cn_monthly`)

- Source: China Customs
- Unit: weight (kg); value (US$)
- Coverage basis: year_month; freshness window in `meta.json`: 45 days
- Columns (13 shown in dashboard): `year` (Year), `year_month` (Month), `direction` (Direction), `partner_cn` (Partner (Chinese)), `partner_en` (Partner (English)), `hs8` (HS8 code), `goods_label_cn` (Goods label (Chinese)), `goods_label_en` (Goods label (English)), `qty_kg` (Quantity (kg)), `qty_unit` (Quantity unit), `usd` (Value (US$)), `pulled_on` (Pulled on), `ym_index` (Year-month index)

Note: `goods_label_en` is derived in the dashboard from `hs8`; the exported table has 12 columns, the dashboard shows 13.
### News (`news_curation`)

- Source: Curated public news index (Korean and international sources)
- Unit: news items (curated clusters)
- Coverage basis: Pub_Date; freshness window in `meta.json`: 14 days
- Columns (9 shown in dashboard): `cluster_id` (Cluster ID), `rep_title` (Title), `rep_url` (Link), `article_count` (Articles in cluster), `Pillar_Axis` (Pillar / axis), `Summary_EN` (Summary (English)), `Outlet` (Outlet), `Pub_Date` (Published date), `Source_Tier` (Source tier)
### Yearbook Series (`yearbook_series`)

- Source: Ministry of Food and Drug Safety (MFDS) Food and Drug Statistical Yearbook; Korean Medicine Yearbook; Animal and Plant Quarantine Agency (QIA) inspection statistics; Korea Institute of Oriental Medicine (KIOM) survey; Ministry of Agriculture, Food and Rural Affairs (MAFRA) livestock statistics
- Unit: per series (display unit)
- Coverage basis: First_Year / Last_Year; freshness window in `meta.json`: 400 days
- Columns (15 shown in dashboard): `Series_ID` (Series ID), `Metric_No` (Metric no.), `Panel_Ref` (Panel reference), `Series_Name_EN` (Series name), `Series_Name_KO` (Series name (Korean)), `Panel_Label` (Panel), `Unit_Native` (Unit (native)), `Unit_Display` (Unit), `Basis` (Basis), `Source_ID` (Source ID), `First_Year` (First year), `Last_Year` (Last year), `Status` (Status), `Series_Type` (Series type), `Can_Aggregate` (Can aggregate)
### Yearbook Observations (`yearbook_observations`)

- Source: Ministry of Food and Drug Safety (MFDS) Food and Drug Statistical Yearbook; Korean Medicine Yearbook; Animal and Plant Quarantine Agency (QIA) inspection statistics; Korea Institute of Oriental Medicine (KIOM) survey; Ministry of Agriculture, Food and Rural Affairs (MAFRA) livestock statistics
- Unit: native unit; KRW; NZ$ (fixed FX 800)
- Coverage basis: Year; freshness window in `meta.json`: 400 days
- Columns (12 shown in dashboard): `Obs_ID` (Observation ID), `Series_ID` (Series ID), `Metric_No` (Metric no.), `Year` (Year), `Value_Native` (Value (native unit)), `Unit_Native` (Unit), `Value_KRW` (Value (KRW)), `Value_NZD` (Value (NZ$)), `FX_Rate` (FX rate (KRW = NZ$1)), `Basis` (Basis), `Source_ID` (Source ID), `Source_Publication` (Source publication)
### Regulations (`regulations`)

- Source: Korean regulators as listed in Issuer (mostly Ministry of Food and Drug Safety (MFDS))
- Unit: documents (count)
- Coverage basis: Effective / last amended; freshness window in `meta.json`: 90 days
- Columns (10 shown in dashboard): `ID` (ID), `Document (English title)` (Document), `Official Korean title` (Korean title), `Issuer` (Issuer), `Document number` (Document number), `Issued` (Issued), `Effective / last amended` (Effective / last amended), `Official source URL` (Official source), `Velvet-related provision` (Velvet-related provision), `English summary (what the document regulates)` (English summary)

## Reading cautions

- Products counts registrations, not verified origin; private-label (OEM)
  products are included and product origin is not verified in the register.
- NZ Stats covers 5 whitelisted destinations only — a partial sum, not total
  New Zealand exports.
- China Customs HS8 `05079090` includes non-velvet animal parts; exclude it
  for velvet-only totals. Direction is China's trade direction.
- News is a curated list, not a census. English summaries cover only the most
  recent items; older items keep their original title and source link.
- Yearbook values cite their issuing publication per row (`Source_ID` /
  `Source_Publication`); units and coverage differ by series. Monetary
  conversions use the fixed FX rate recorded in `FX_Rate` / `meta.json`.
- Regulations: `Issued` and `Effective / last amended` are different fields; a
  future effective date is an upcoming provision, not a publication date.

## Provenance and reuse

Compiled from official public sources listed per table above; summaries are
provided for convenience and copyright remains with each original publisher.
To report an error, use the feedback form linked from the dashboard About
page.
