# Glossary

[← Back to README](../README.md)

Terms used in the workbooks and in this repository. Column-level detail is in the [data dictionary](data-dictionary.md); the rules are in the [methodology](methodology.md).

## Source documents

| Term | Meaning here |
|---|---|
| **Delivery challan** | The document that goes with goods when they are despatched. Each challan is a header block (party, address, tax ID, all masked) followed by item lines |
| **GST challan** | Challan numbered in the GST-era book (e.g. `2018-001`). From 2017 the `Book` column says whether a line came from the `CHALLAN` or the `GST` book |
| **Challan line** | One item line on a challan: part name, part number and quantity |
| **CTN × PCs** | Cartons (`D`) × pieces per carton (`E`): the usual way a quantity is written on a challan |
| **Stock ledger** | The per-family stock register (Part 1 = Condensers, Part 3 = Cooling Coil, …) that records what was available and sold |
| **Product family / Section** | Group of parts that share a ledger, e.g. `Part 1 – Condensers`. Matching never crosses sections, because part codes were reused across families |

## Reconciliation steps

| Term | Meaning here |
|---|---|
| **Pivot Data** | Challans flattened to one row per challan line |
| **Source Row** | Row of the line in the challan sheet: the drill-back key from any figure to the original document |
| **Basis** | The quantity rule applied to a line: `D x E`, or the quantity column when cartons × pieces is not available |
| **Cancelled / Cancel Evidence** | Flag for a line on a cancelled challan, and the source that confirmed the cancellation. Cancelled quantities are excluded from net, not deleted |
| **Part Summary** | Total, cancelled and net quantity per part |
| **Recon** | Year-level comparison per part: challan (sold per challans) vs stock (sold per ledger) |
| **Match Key** | What linked a ledger part to its challan quantity: code core, description or pattern |
| **Gap** | Challan − stock for one part in one year. Zero shows green, anything else red |
| **Total Available** | Opening stock + receipts, per the ledger |
| **Unmatched** | A ledger or challan row with no safe match. Kept blank (not zero) and carried as a year-only row, never force-matched |

## Master and audit

| Term | Meaning here |
|---|---|
| **Master** | `Master.xlsx`: 2,425 parts, one block of columns per year (Total Available · Challan · Stock · Difference) |
| **Year-only row** | A part that could not be matched to an existing master row, so it carries figures for that year only |
| **Year Register** | One row per year comparing the source workbook with the master on rows, quantities and challan lines |
| **Δ / Tie-out** | Master minus source. A year *ties* when every Δ is 0; all eleven years do |
| **Findings Log** | Every rule, exclusion, override and open question, with reference (e.g. `F13-03`), rows affected and treatment |
| **Info / Open / Closed** | Finding status: documented with no action needed · needs an owner decision · resolved |
| **Override** | A one-off matching decision outside the uniform rules. Always logged as a finding |
