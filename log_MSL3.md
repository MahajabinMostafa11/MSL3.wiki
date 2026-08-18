---
type: index
up: "[[Home_MSL3]]"
---

# Log — MSL3

Chronological record of wiki activity.

## [2026-08-17] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-17] ingest | MSL3 / Basilicata-Akhtar syndrome literature corpus
- by: Mahajabin Mostafa via claude-code
- Grounded the wiki in MONDO:0026730 (Basilicata-Akhtar syndrome, confirmed live against OMIM:301032 via the Monarch API), plus OKF-conformant `created:`/`timestamp:` frontmatter on Home and SCHEMA
- Ingested `raw sources/publications_msl3.json` (8 publications) into 11 new pages: 3 concept/entity pages ([Basilicata-Akhtar-Syndrome](Basilicata-Akhtar-Syndrome), [MSL3-Gene](MSL3-Gene), [MSL-Complex](MSL-Complex)) and 8 source-summary pages (Volta-1999 through Capawana-2025)
- Synthesized the gene-to-syndrome discovery arc (1999 gene cloning -> 2018 disease mechanism -> 2021 phenotype/genotype spectrum -> 2024-2025 case-report expansion), and flagged Haghshenas-2024 (MSL2) as a molecularly distinct differential, not a Basilicata-Akhtar syndrome source
- Updated `index_MSL3.md` with the new category and `Home_MSL3.md`'s Categories section with 3 representative links
- All new pages verified >=2 inbound / >=2 outbound cross-references before commit

## [2026-08-18] lint | Reciprocity gaps from the literature ingest
- by: Mahajabin Mostafa via claude-code
- Ran `python3 scripts/wiki-reciprocity.py wiki/MSL3.wiki/`: found and fixed all 9 one-way links left by the prior ingest (concentrated on MSL3-Gene: Bahal-2024, Capawana-2025, Haghshenas-2024, Pisano-2025; plus Basilicata-Akhtar-Syndrome<-{Haghshenas-2024, Volta-1999}, Mittler-2018<-Haghshenas-2024, Pisano-2025<-Bahal-2024, MSL-Complex<-Volta-1999). Re-run confirms 0 violations.
- Fixes were genuine content additions (specific variants, the MSL2 mechanistic contrast, gene-discovery provenance), not `hub: true` exemptions
- Other checks clean: no orphans, no dead links, no missing frontmatter, no `type: untyped`, no index gaps, naming convention compliant, all 5 special files present
- Open gap (not fixed, no source in corpus): *MOF* (KAT8), the third MSL-complex NDD gene, is mentioned twice ([MSL-Complex](MSL-Complex), [Haghshenas-2024](Haghshenas-2024)) but has no page — needs a MOF publication in `raw sources` before one can be written honestly
