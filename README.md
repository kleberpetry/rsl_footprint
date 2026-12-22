# Carbon footprint of higher education institutions: a systematic review update (2022–2026)

Data and documentation for a systematic literature review of how studies quantify the greenhouse gas (GHG) emissions of higher education institutions (HEIs), focusing on teaching modality and distributed operation (multi-campus institutions, study centres and partners).

The review updates Paredes-Canencio et al. (2024) and is part of Kleber Lopes Petry's doctoral research in the Graduate Program in Clean Technologies (PPGTL) at Universidade Cesumar (Unicesumar), Brazil.

- **Protocol registration:** [osf.io/a7cj6](https://osf.io/a7cj6/overview), 18 November 2026, with Amendment 1 of 21 December 2026
- **Status on 21 December 2026:** search, screening and full-text retrieval completed; full-text eligibility assessment, data extraction and synthesis not yet started

> **Partial results.** The number of included studies has not been determined yet. The 585 full texts retrieved are candidates for assessment, not the final corpus.

Most files in this repository are in Portuguese.

## Research question

How do studies published between 2022 and 2026 quantify the GHG emissions of HEIs in terms of boundary, scopes and categories, data sources, emission factors, methods and indicators, and how do these choices vary by teaching modality and unit structure?

## Progress

- [x] Protocol registered on OSF
- [x] Database search (18–19 November 2026)
- [x] Deduplication (19 November 2026)
- [x] Title and abstract screening (20 November 2026)
- [x] Citation searching and full-text retrieval (21 December 2026)
- [ ] Full-text eligibility assessment
- [ ] Data extraction and transparency assessment
- [ ] Synthesis and bibliometric analysis
- [ ] Manuscript

## Study selection (PRISMA 2020, partial)

| Stage | Databases | Citation searching |
| --- | ---: | ---: |
| Records identified | 6,619 | 369 |
| Records removed before screening | 2,303 | 201 |
| Records screened | 4,316 | 168 |
| Records excluded on title and abstract | 3,678 | 159 |
| Full texts sought | 638 | 9 |
| Full texts not retrieved | 62 | 0 |
| **Full texts to be assessed for eligibility** | **576** | **9** |

Records by database: Scopus 3,621; Web of Science Core Collection 2,873; ERIC 105; SciELO Citation Index 20.

## Methods at a glance

**Search.** Terms for GHG emissions were combined with terms for higher education and distance education. Journal articles and full conference papers published from 2022 onwards in English, Portuguese or Spanish were accepted. The full search strings are in section 4 of the [review dossier](Controles%20de%20buscas/DOSSI%C3%8A_RSL_CLAUDE_SCIENCE_pegada-carbono-ies_2026-12-21.md).

**Inclusion.** A study must take an HEI or part of one as its unit of analysis, report emissions quantified in CO2 or CO2e, and describe its method well enough to identify the emission sources considered. The full criteria (I01–I06 and E01–E08) are in section 3.3 of the dossier.

**Screening.** KLP decided on all 4,316 records. EASP independently assessed a random sample of 864 (20%). Agreement was 94.3% (Cohen's kappa 0.73), and disagreements were resolved by consensus.

**Use of AI.** Claude (Anthropic) assisted with drafting the protocol and search strings, deduplication, pre-screening and PDF checks. Its screening suggestions do not count as an independent reviewer: all decisions are made by the human reviewers.

## Repository structure

```text
.
├── Buscas Bases/          original database exports
├── Controles de buscas/   review dossier, unique records and full-text tracking
├── Triagem/               calibration, screening spreadsheets and deduplication report
├── OSF form (EN).pdf      English text prepared for the OSF registration form
├── protocolo.pdf          working copy of the protocol, predating Amendment 1
└── rsl-estado.md          summary of project status and decisions
```

### Where to start

| To | Open |
| --- | --- |
| Understand the whole project | [Review dossier](Controles%20de%20buscas/DOSSI%C3%8A_RSL_CLAUDE_SCIENCE_pegada-carbono-ies_2026-12-21.md) |
| Use the 4,316 deduplicated records | [`registros_unicos.csv`](Controles%20de%20buscas/registros_unicos.csv) |
| See the final title and abstract decisions | [`triagem_v3_KLP_EASP_consenso.xlsx`](Triagem/triagem_v3_KLP_EASP_consenso.xlsx) |
| Browse the 585 full texts to be assessed | [`inventario_585_textos_completos.csv`](Controles%20de%20buscas/inventario_585_textos_completos.csv) |
| Check the deduplication | [`relatorio_deduplicacao.md`](Triagem/relatorio_deduplicacao.md) |

The other spreadsheets in `Triagem/` are earlier versions or individual reviewers' files.

### Database exports

| File in `Buscas Bases/` | Content | Records |
| --- | --- | ---: |
| `export_617cbb23….csv` and `export_5b9d0310….bib` | Scopus, final search | 3,621 |
| `savedrecs1.txt` to `savedrecs6.txt` | Web of Science, final search (see known limitations) | 2,873 in the original export |
| `savedrecs.txt` | SciELO Citation Index | 20 |
| `ERIC2026-11-19_07.47.46.bib` | ERIC, in NBIB format despite the extension | 105 |
| `export_45fb65a6….csv` | Scopus, list of reviews | 141 |
| `savedrecs8_integral_197_registros.txt` | Web of Science, list of reviews | 197 |
| `2. Q-BW (…)` | Scopus, backward citation searching | 41 (40 unique) |
| `1. Q-FW-SEED (…)` | Scopus, seed studies for forward citation searching | 17 |
| `Q-FW-SEED.csv` | Scopus, documents citing the seed studies | 329 |

The other files in this folder are not the source of the counts above.

### Identifiers and codes

- `R00001` to `R04316`: records from the databases. `RF###`: records from forward citation searching.
- `INCLUIR` (include) and `DUVIDA` (unsure) proceed to full-text assessment; `EXCLUIR` (exclude) ends the assessment.
- In the screening spreadsheets, `I01` and `I02` mark an inclusion criterion that was **not** met. `I02` in the spreadsheets corresponds to `E02` in the protocol.
- `KLP` is Kleber Lopes Petry; `EASP` is Edneia Aparecida de Souza Paccola.

## Known file limitations

- `savedrecs1.txt` to `savedrecs5.txt` and `savedrecs8.txt` are truncated at about 100 KB. All 2,873 Web of Science records are represented in `registros_unicos.csv`, but without their cited references. Co-citation analysis requires a new export.
- The final citation-searching spreadsheets and the list of the 62 full texts not retrieved, both mentioned in the dossier, are not in this repository. `pretriagem_rastreio_QFW_2026-12-16.xlsx` is an earlier version.

## Data and rights

Full-text articles are not distributed here; use each record's DOI to access them. Metadata and abstracts exported from Scopus and Web of Science are subject to the databases' terms, and abstracts belong to their respective rights holders.

No licence has been set for this repository yet.

## Team

- **Kleber Lopes Petry**, author (PPGTL/Unicesumar)
- **Edneia Aparecida de Souza Paccola**, supervisor and second reviewer (PPGTL/Unicesumar)

## Funding and conflicts of interest

K. L. Petry receives a doctoral scholarship from Vitru Educação. The funder had no role in the study design, search or selection.

Both reviewers are affiliated with Unicesumar, part of the Vitru Educação group, which operates in distance education, a modality analysed in this review. To reduce the risk of bias, the protocol and criteria were registered before the final search.

## How to cite

> Petry, K. L., & Paccola, E. A. de S. (2026). *Carbon footprint of higher education institutions: a systematic review update (2022–2026) focusing on teaching modality and distributed operation* [Systematic review protocol]. OSF. https://osf.io/a7cj6/overview
