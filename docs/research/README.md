# Research Assets

This directory stores project-specific reference material for the legal iconography workflow layered on top of the core ICONCLASS repository.

## Files

- `lpai-system.json` contains the Legal-Political Allegory Index (LPAI) payload from AI Studio, including taxonomy metadata, code groups, contextual modifiers, and a starter `database_log` with Brazilian and satirical legal allegory examples.
- `iconocracy-database-comparison.xlsx` contains the working database-comparison workbook for chapter drafting across JSTOR, CAPES, Scopus, and HeinOnline.
- `iconocracia-memorando-pesquisa.md` contains the project research memo in Markdown, with the core problem statement, iconocracy concept, research questions, theoretical architecture, comparative scope, and methodology.
- `relatorio-corpus-iconocracia.docx` contains the analytical corpus-mapping report in Word format, covering the bibliographic survey, jurisdiction-by-jurisdiction literature map, and the Justice/Iustitia section.

## LPAI Notes

- The taxonomy is structured as a companion vocabulary for legal-historical allegory analysis rather than a replacement for ICONCLASS.
- The payload includes domain-specific entities such as `Justitia`, `Lex`, `Libertas`, `Respublica`, and `Justitia Socialis`.
- The notation model is compatible with the existing corpus-builder concept of custom vocabulary terms and can be mapped into `vocab_term.scheme = 'custom'` when the project is ready for ingestion.

## Workbook Highlights

- JSTOR is the strongest discovery layer for broad coverage, art-history context, and image-heavy corpus building.
- HeinOnline is the strongest legal layer for historical legal scholarship, feminist legal theory, and primary legal sources.
- CAPES provides the best Portuguese-language and Brazilian coverage.
- Scopus is the best fit for citation validation and bibliometric follow-up, not broad discovery.

## Sheet Guide

| Sheet | Purpose | Key takeaway |
| --- | --- | --- |
| `Comparison Overview` | Cross-database result counts for eight core search strings | S4, S6, and S8 are high-volume but noisy and benefit from refined queries |
| `Data Quality Profile` | Completeness, consistency, and correlation checks | HeinOnline totals still need authenticated verification |
| `Database Assessment` | Qualitative strengths by database | Recommended workflow is JSTOR + HeinOnline + CAPES + Scopus |
| `Authenticated Search Log` | Per-query logging sheet for authenticated sessions | HeinOnline rows are still blank and ready to fill |
| `Search Strings` | Platform-specific query syntax | Includes refined variants `S4r`, `S6r`, and `S8r` for high-noise searches |

## Operational Notes

- The workbook was generated on 13 March 2026 and is already complete for all non-authenticated sections.
- The authenticated search log is still sparse and should be completed during institutional-login sessions.
- If this workbook becomes an active project input, a future step would be exporting each sheet to CSV/JSON for diff-friendly tracking.
- The corpus report DOCX was indexed from extracted text and copied into the repo without layout edits.

## Document Set

- The memo frames the thesis architecture: iconocracy as a regime of visibility, the visual sexual contract, three iconocratic regimes, and a four-part methodology.
- The corpus report operationalizes the bibliography: Rechtsikonographie, national allegories by jurisdiction, Iustitia as a cross-jurisdictional axis, and corpus-building references.
- Together with the LPAI taxonomy and database workbook, these files now form a compact research packet inside the repository.
