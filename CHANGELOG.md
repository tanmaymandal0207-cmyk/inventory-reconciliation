# Changelog

## Unreleased

### Docs

- README: author/copyright footer and a link to this changelog (17 Oct 2026).
- README: 2009–2019 totals row and findings-by-status summary (66 Info · 44 Open · 6 Closed) in Results (18 Oct 2026).
- README: section navigation bar below the badges, and the Related projects link updated to Condenser Forecast Analysis after that repository's rename (20 Nov 2026).
- README: LinkedIn link in the author footer (21 Nov 2026).
- README: Related projects added to the section navigation (22 Nov 2026).
- README: back-to-top link above the author footer (23 Nov 2026).
- docs: back-to-README link at the top of the anonymisation, audit-findings and data-dictionary pages (24 Nov 2026) and of every yearly page in `docs/years/` (30 Nov 2026).
- docs: [glossary](docs/glossary.md) of challan, reconciliation and audit terms, linked from the README (6 Dec 2026).
- docs: [year pages index](docs/years/README.md) comparing challan volume across 2009–2019 (taken from each year page), linked from the README's Results (8 Dec 2026).

## v1.0 — 11 Oct 2026

First complete release: 2009–2019.

### Added

- `Recon-09.xlsx` … `Recon-19.xlsx`: one reconciliation workbook per year (challans flattened to `Pivot Data`, cancellations evidenced, `Part Summary`, challan-vs-stock `Recon`).
- `Master.xlsx`: 2,425 parts × year blocks, with the `Audit` sheet (Year Register tie-outs, 116-item Findings Log) and the `Data Sources` provenance log.
- Docs: methodology, data dictionary, anonymisation, per-year notes, audit findings.

### Changed

- Recon-12, Recon-13, Recon-14: removed empty text boxes and blank placeholder images left over from copy-pasting challan blocks (4,100+ objects). No data or formulas changed.

### Fixed

- Recon-11 notes and the 2009 notes: the word "unique" had been masked as a dealer pseudonym (one dealer is named "Unique"). The ordinary word is now kept; the dealer is still masked.

### Known open items

- Findings marked **Open** in the Findings Log need an owner decision; they are reported, not adjusted.
- 2019: the master block was reloaded from the final Recon-19 (findings F19-01 to F19-05; F19-05 records the owner's decision to merge 13 clutch-plate / bearing rows into their Part 7 – Coils rows).

## Repository maintenance

- 15 Nov 2026: README links related portfolio projects.
- 16 Nov 2026: README no longer links `Recon-13.xlsx`, which has not been uploaded yet; the 2013 row is marked as pending until the anonymised copy is published.
- 17 Nov 2026: Markdown formatting pass (markdownlint): code fences tagged with a language, blank lines around headings and lists. No content changes.
