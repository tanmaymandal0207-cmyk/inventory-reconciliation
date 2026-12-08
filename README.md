<p align="center">
<img src="docs/images/banner.svg" alt="Inventory Reconciliation 2009–2019" width="100%">
</p>

Eleven years of hand-typed delivery challans and stock ledgers, rebuilt into a traceable, part-level reconciliation in Excel. Every challan line is flattened and validated, cancellations are evidenced, each year's challan-vs-stock reconciliation is tied out, and all years are consolidated into one master with an audit register and findings log.

| 11 years | 63,360 challan lines | 2,425 parts | 116 findings logged | Δ 0 on every year |
|:---:|:---:|:---:|:---:|:---:|

<p align="center">
<img alt="Excel" src="https://img.shields.io/badge/Excel-365-8FAE8B?labelColor=3E4F3B">
<img alt="Structured tables" src="https://img.shields.io/badge/Structured-tables-C9D8BE?labelColor=3E4F3B">
<img alt="Pivot tables" src="https://img.shields.io/badge/Pivot-tables-C9D8BE?labelColor=3E4F3B">
<img alt="Tie-out" src="https://img.shields.io/badge/Tie--out-%CE%94%200%20every%20year-E9D3A8?labelColor=3E4F3B">
<img alt="Git" src="https://img.shields.io/badge/Version%20control-Git-C9D8BE?labelColor=3E4F3B">
</p>

<p align="center">
<a href="#pipeline">Pipeline</a> ·
<a href="#from-raw-challan-to-master-a-2018-walkthrough">2018 walkthrough</a> ·
<a href="#results">Results</a> ·
<a href="#workbooks">Workbooks</a> ·
<a href="#data-privacy">Data privacy</a> ·
<a href="#repository-layout">Layout</a> ·
<a href="#related-projects">Related</a>
</p>

## Pipeline

```mermaid
flowchart LR
    A["Delivery challans<br/>hand-typed, one block per challan"] --> B["Pivot Data<br/>one row per challan line<br/>Source Row · Basis · Cancelled"]
    B --> C["Part Summary<br/>total / cancelled / net per part"]
    L["Stock ledgers<br/>Part 1 … Part 13"] --> D
    C --> D["Recon<br/>challan vs ledger per part<br/>Gap · Total Available"]
    D --> M["Master.xlsx<br/>2,425 parts × one block per year"]
    M --> R["Audit<br/>Year Register (Δ 0) · Findings Log"]
```

Each yearly workbook (`Recon-09.xlsx` … `Recon-19.xlsx`) runs the first four steps; `Master.xlsx` consolidates all eleven years and proves the tie-out.

## From raw challan to master: a 2018 walkthrough

All screenshots are taken from the published, anonymised workbooks.

### 1. Raw challan, as typed (`Recon-18.xlsx` › `Challan`)

GST-Challan 2018-001, dated 02.01.18. A header block (party, attention, address, GSTIN, all anonymised here) is followed by product bands (yellow) and item lines with cartons (`CTN`, column D) × pieces per carton (column E). The 2018 book is numbered 2018-001 to 2018-1167.

![Raw delivery challan](docs/images/01-raw-challan.png)

### 2. Flattened lines (`Pivot Data`)

Every item line becomes one row. `Source Row` points back to the challan row (row 15 is the BOLERO (SMALL) A/C SWITCH line above), `Basis` records the quantity rule applied (`D x E`, or the Qty column when cartons × pieces is not available), and `Cancelled` / `Cancel Evidence` carry the cancellation flag.

![Pivot Data: one row per challan line](docs/images/02-pivot-data.png)

### 3. Totals per part (`Part Summary`)

Pivot Data grouped by part name and part number: total, cancelled and net quantity.

![Part Summary](docs/images/03-part-summary.png)

### 4. Year reconciliation (`Recon`)

One block per stock ledger (Condenser = Part 1, Cooling Coil = Part 3, …). For each part, `Challan (sold)` from the challans is compared with `Sold` from the ledger; `Gap` is green at zero and red otherwise, and `Total Available` comes from the ledger. Ambiguous rows are never force-matched.

![Recon: challan vs stock ledger](docs/images/04-recon.png)

### 5. Master (`Master.xlsx` › `Master`)

One row per part, one block per year (Total Available · Challan · Stock · Difference). Shown: the 2017, 2018 and 2019 blocks. The 2009–2016 columns are hidden for the screenshot, and the Section / Group columns are hidden in the workbook. Matching is limited to the same product section because part codes were reused across families; unmatched rows are kept as year-only rows.

![Master table](docs/images/05-master.png)

### 6. Tie-out (`Audit` › Year Register)

Source workbook vs master for every year: rows, challan quantity, stock quantity and total available. Blue figures are typed from the source workbook; master figures are live `SUM`s over the master table. Every Δ is 0 and the `Status` formula reads *Ties* for all eleven years (columns P–X, the challan-line checks, are hidden for the screenshot).

![Year Register](docs/images/06-year-register.png)

### 7. Findings Log (`Audit`)

Every rule, exclusion and open question, with the rows affected, the treatment and a status. Items marked *Open* need an owner decision and were not silently adjusted.

![Findings Log](docs/images/07-findings-log.png)

## Results

All eleven years tie to the master with **Δ 0** on row count, challan quantity, stock quantity, total available and challan lines.

| Year | Recon rows | Challan qty | Stock qty | Challan lines loaded | Findings (open) | Tie-out |
|---|---:|---:|---:|---:|---:|---|
| [2009](docs/years/2009.md) | 246 | 109,320 | 71,814 | 1,911 | 13 (4) | ✅ Ties |
| [2010](docs/years/2010.md) | 353 | 133,929.35 | 134,228.18 | 2,670 | 14 (3) | ✅ Ties |
| [2011](docs/years/2011.md) | 444 | 342,970 | 340,798 | 2,499 | 15 (5) | ✅ Ties |
| [2012](docs/years/2012.md) | 496 | 193,317 | 197,723 | 4,031 | 10 (4) | ✅ Ties |
| [2013](docs/years/2013.md) | 1,012 | 163,107 | 165,664 | 4,531 | 10 (5) | ✅ Ties |
| [2014](docs/years/2014.md) | 1,132 | 206,744 | 181,798 | 5,416 | 11 (6) | ✅ Ties |
| [2015](docs/years/2015.md) | 916 | 167,028 | 164,589 | 7,325 | 10 (5) | ✅ Ties |
| [2016](docs/years/2016.md) | 1,307 | 117,951 | 121,899 | 6,138 | 12 (5) | ✅ Ties |
| [2017](docs/years/2017.md) | 1,355 | 199,242 | 192,742 | 11,830 | 11 (4) | ✅ Ties |
| [2018](docs/years/2018.md) | 1,656 | 178,241 | 194,336 | 11,300 | 5 (3) | ✅ Ties |
| [2019](docs/years/2019.md) | 1,260 | 84,334 | 65,853 | 5,709 | 5 (0) | ✅ Ties |
| **2009–2019** | **10,177** | **1,896,183.35** | **1,831,444.18** | **63,360** | **116 (44)** | ✅ **Ties** |

Recon rows are counted per year, so a part that moved in several years appears once in each; the master holds 2,425 unique parts.

Findings by status: **66 Info · 44 Open · 6 Closed**. All 116 findings: [audit findings](docs/audit-findings.md).

Challan volume by year (challans, lines, distinct parts, quantity, cancellations): [year pages index](docs/years/README.md).

## Workbooks

| Year | Workbook | Notes |
|---|---|---|
| 2009 | [`Recon-09.xlsx`](workbooks/Recon-09.xlsx) | [notes](docs/years/2009.md) |
| 2010 | [`Recon-10.xlsx`](workbooks/Recon-10.xlsx) | [notes](docs/years/2010.md) |
| 2011 | [`Recon-11.xlsx`](workbooks/Recon-11.xlsx) | [notes](docs/years/2011.md) |
| 2012 | [`Recon-12.xlsx`](workbooks/Recon-12.xlsx) | [notes](docs/years/2012.md) |
| 2013 | `Recon-13.xlsx` *(anonymised copy pending upload)* | [notes](docs/years/2013.md) |
| 2014 | [`Recon-14.xlsx`](workbooks/Recon-14.xlsx) | [notes](docs/years/2014.md) |
| 2015 | [`Recon-15.xlsx`](workbooks/Recon-15.xlsx) | [notes](docs/years/2015.md) |
| 2016 | [`Recon-16.xlsx`](workbooks/Recon-16.xlsx) | [notes](docs/years/2016.md) |
| 2017 | [`Recon-17.xlsx`](workbooks/Recon-17.xlsx) | [notes](docs/years/2017.md) |
| 2018 | [`Recon-18.xlsx`](workbooks/Recon-18.xlsx) | [notes](docs/years/2018.md) |
| 2019 | [`Recon-19.xlsx`](workbooks/Recon-19.xlsx) | [notes](docs/years/2019.md) |
| 2009–2019 | [`Master.xlsx`](workbooks/Master.xlsx) | [audit findings](docs/audit-findings.md) |

Details: [methodology](docs/methodology.md) · [data dictionary](docs/data-dictionary.md) · [glossary](docs/glossary.md)

## Data privacy

These are real operational records, anonymised before publication: party names, contacts, addresses, tax IDs, phone numbers and prices are masked; quantities, dates, challan numbers and all formulas are unchanged. Each file passed a leak scan, a structure diff and a full recalculation diff against the original. See [anonymisation](docs/anonymisation.md).

## Repository layout

```text
workbooks/     Recon-09.xlsx … Recon-19.xlsx (Recon-13 pending), Master.xlsx
docs/          methodology, data dictionary, glossary, anonymisation, per-year notes, audit findings
docs/images/   README screenshots
```

## Changelog

Release notes are in [CHANGELOG.md](CHANGELOG.md) (current release: v1.0, 11 Oct 2026).

## Related projects

- [Condenser Forecast Analysis](https://github.com/tanmaymandal0207-cmyk/Condenser_Forecast_Analysis): sales history, data foundation and demand forecasting for an automotive AC condenser range
- [Commercial Intelligence Dashboard](https://github.com/tanmaymandal0207-cmyk/Commercial-Intelligence-Dashboard): Power BI revenue, pricing and lifecycle analysis
- [Logistics Expense Tracker](https://github.com/tanmaymandal0207-cmyk/logistics-expense-tracker): SUMIFS reconciliation of hand-typed monthly freight totals

<p align="right"><a href="#top">↑ Back to top</a></p>

---

**Author:** Tanmay Mandal, Business Analysis · Operations · ERP · [GitHub](https://github.com/tanmaymandal0207-cmyk) · [LinkedIn](https://www.linkedin.com/in/tanmay-mandal-286623247)
© Tanmay Mandal. All rights reserved. Shared for portfolio viewing only.
