# AI Capex Ledger

Open dataset from [Footnote 13](https://footnote13.substack.com): operating cash flow vs all-in capital spending (incl. finance leases) for Microsoft, Alphabet, Amazon, Meta and Oracle, quarter by quarter, plus leases signed but not yet commenced, debt, credit spreads, backlog and guidance. Neoclouds and chip suppliers are recorded alongside but never added into the Big Five totals.

Live page: https://ledger.footnote13.com

## Files
- `data/ledger-master.csv`: one row per fact (company, metric, calendar and fiscal period, value, unit, basis, source, as-of date, notes). The page reads this file directly.
- `data/ai-capex-ledger.xlsx`: Excel export with formulas (Ledger, Quarterly, Combined, Hidden leases, Companies, Changelog).
- `index.html`: the page (what changed, company summaries, cash ledger, combined ratio, hidden leases, row browser, downloads).
- `tools/public_export.py`: builds the public CSV and the workbook's Ledger sheet from Footnote 13's internal master. Values are copied unchanged; internal workflow remarks are removed from notes.

## Groups
1. Big Five (Microsoft, Alphabet, Amazon, Meta, Oracle): the only rows that feed the cash charts.
2. Neoclouds (CoreWeave, Nebius, IREN): rows say "Layer 2" in notes.
3. Chip and hardware suppliers (Nvidia, AMD, Supermicro, Qualcomm, Arm, Marvell): rows say "Layer 3" in notes.

## Method
Cash gap = operating cash flow − all-in capex. All-in capex = cash capex + finance leases as each company reports them (Microsoft: CFO-stated capex incl. finance leases; Meta: principal payments on finance leases; Amazon: P&E acquired under finance leases; Alphabet, Oracle: cash capex only). Calendar quarters; Oracle's fiscal quarters end one month earlier. Leases not yet commenced are undiscounted future payments from the latest 10-Q/10-K. CDS: latest print from any provider, named per row. A figure for a new date is a new row and the older row is kept. A correction to an existing row is made in that row; the changelog and the row's notes give the old value.

## Licence
Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Footnote 13, AI Capex Ledger". Source figures come from public company filings and the reports named in each row.

## Changelog
- 2026-12-08: 11 rows (515 total). CoreWeave debt at 30 Sep 2026 (10-Q Q3 2026): total debt 47.505 (gross principal, excl. leases), current portion 10.572, principal due by year (Q4 2026 to 2030; after 2030 calculated), Q4 2026 interest expense guidance 1.05-1.15, cash ~6.5. Notes only: the approximate 47 and the 30 Jun 2026 maturities marked superseded.
- 2026-12-06: 116 rows (504 total). Guidance history (2026 capex guidance at each results date for the Big Five; first figures for 2024-25; Oracle FY25-27). Capex health (net PP&E, accumulated depreciation, depreciation; calculated capex ÷ depreciation, average asset age, remaining useful life; Oracle construction in progress; Meta and Amazon 2025 useful-life depreciation effects). Oracle FY27-FY31+ debt maturities (10-K). CDS: Oracle 356 (24 Nov, S&P GMI) and 384.87 (4 Dec, Markit), CoreWeave 1,534 (25 Nov, ICE). Nvidia S&P CreditWatch negative, CEO reinstated (8-K), reported SEC inquiry, NT 10-Q (4 Dec: material weaknesses; prior ICFR conclusions not to be relied on). Amazon $13bn 0.75% convertible notes due 2030 (8-K). Closes 4 Dec (NVDA, ORCL, CRWV). Amazon PP&E sale proceeds and incentives FY24-25. Notes only: Oracle Morgan Stanley calendar-year maturities marked superseded; "latest print" removed from older CDS rows. Calculated rows say "Footnote 13 calculation" in basis.
- 2026-11-23: 36 rows (388 total): Microsoft total RPO, Alphabet financial guarantees, Amazon data-centre sale and leaseback, CDS prints of 20 Nov (Oracle, Alphabet, CoreWeave), Oracle free-cash-flow targets, CoreWeave loan-rate guidance, Nebius Q3 2026 and FY26–27 guidance, Nvidia Q3 FY27. Correction: Amazon leases not yet commenced at 30 Sep 2026, 164.9 → 164.52 (10-Q figure; the earlier value came from secondary readings); five-company total 1,303.7 → 1,303.35. Checked against filings, values unchanged: Alphabet backstops 75.7, Meta euro bonds 10.4, Oracle financing cap. Export: internal document links removed from notes. Page: labels and units for the new metrics.
- 2026-11-12: 12 rows (352 total): CoreWeave Q3 2026 results, backlog, FY26 revenue and capex guidance, total debt (approx., verify vs 10-Q).
- 2026-11-07 (later): internal workflow remarks removed from notes (66 rows; no values changed); line endings normalised.
- 2026-11-07: 61 rows (340 total): bond spreads, ratings, maturities, latest CDS, Meta debt and JV exposure, Alphabet backstops; neoclouds and chip suppliers added. Page: what-changed panel, company summaries, row browser with filtered CSV download, PNG chart downloads, next-quarter due dates.
- 2026-11-05: 16 rows: bond and share sales, Amazon commitments and backlog, Alphabet purchase commitments, S&P on Meta.
- 2026-10-31: 18 rows: Q3 2026 for Microsoft, Alphabet, Amazon; leases at 30 Sep; guidance, backlog, financing.
- 2026-10-25: 8 rows: Meta guidance and debt, Meta and Oracle CDS, Oracle results date.
- 2026-10-24: launched.
