# Year pages

[← Back to README](../../README.md)

One page per yearly reconciliation workbook: what the workbook contains, its challan volume, how it ties out to the master, and the findings raised for that year. Tie-out results for all years are in the README's *Results* table; this page compares challan **volume** across years, taken from each year's `Pivot Data`.

| Year | Workbook | Challan dates | Challans | Lines in `Pivot Data` | Distinct parts | Quantity | Cancelled lines | Cancelled qty (pcs) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| [2009](2009.md) | `Recon-09.xlsx` | 03 Apr 2009 – 25 Mar 2010 | 316 | 1,911 | 224 | 160,422 | 19 | 994 |
| [2010](2010.md) | `Recon-10.xlsx` | 06 Apr 2010 – 01 Mar 2011 | 276 | 2,670 | 348 | 291,069.25 | not tracked | — |
| [2011](2011.md) | `Recon-11.xlsx` | 23 Feb 2011 – 28 Mar 2012 | 469 | 2,233 | 465 | 156,623 | 73 | 4,905 |
| [2012](2012.md) | `Recon-12.xlsx` | 01 Apr 2012 – 31 Mar 2013 | 759 | 3,693 | 489 | 130,439 | 211 | 11,232 |
| [2013](2013.md) | `Recon-13.xlsx` | 02 Apr 2013 – 31 Mar 2014 | 837 | 4,526 | 582 | 229,251 | 114 | 10,868 |
| [2014](2014.md) | `Recon-14.xlsx` | 26 Jan 2014 – 05 May 2015 | 862 | 5,416 | 678 | 169,560 | 152 | 21,139 |
| [2015](2015.md) | `Recon-15.xlsx` | 10 Mar 2015 – 30 Mar 2016 | 851 | 7,325 | 776 | 240,966 | 343 | 8,791 |
| [2016](2016.md) | `Recon-16.xlsx` | 01 Apr 2016 – 27 Dec 2016 | 552 | 5,179 | 598 | 138,910.50 | 526 | 26,766 |
| [2017](2017.md) | `Recon-17.xlsx` | 02 Jan 2017 – 30 Dec 2017 | 698 | 11,830 | 952 | 289,878.48 | 2,431 | 45,514 |
| [2018](2018.md) | `Recon-18.xlsx` | 02 Jan 2018 – 18 May 2019 | 1,137 | 11,300 | 797 | 232,214.98 | 1,219 | 15,317 |
| [2019](2019.md) | `Recon-19.xlsx` | 13 Feb 2018 – 13 May 2019 | 472 | 5,709 | 675 | 149,780.70 | 1,089 | 35,637 |

**Notes**

- Challan dates are the range covering 99.5% of each year's dated lines. Ranges can overlap where workbooks carried challans across year-end (2018 and 2019).
- *Lines in `Pivot Data`* counts the flattened challan lines in the yearly workbook. It can differ from *Challan lines loaded* in the README, which counts the lines carried into the master.
- 2010's `Pivot Data` does not track cancellations, so its quantity includes cancelled challans; the rebuilt Part Summary for 2010 separates them (finding F10-14).
- Quantities are as recorded. Some rows are in units other than pieces (bottles, drums, kg, rolls) or were typed with decimals, which is why some totals are fractional; see each year's findings (e.g. F10-10).
