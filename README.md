# Carbon footprint of higher education institutions: a systematic review update (2022–2026)

Data and documentation for a systematic literature review of how studies quantify the greenhouse gas (GHG) emissions of higher education institutions (HEIs), focusing on teaching modality and distributed operation (multi-campus institutions, study centres and partners).

The review updates Paredes-Canencio et al. (2024) and is part of Kleber Lopes Petry's doctoral research in the Graduate Program in Clean Technologies (PPGTL) at Universidade Cesumar (Unicesumar), Brazil.

- **Protocol registration:** [osf.io/a7cj6](https://osf.io/a7cj6/overview), 18 November 2026, with Amendment 1 of 21 December 2026
- **Status on 26 December 2026:** search and title and abstract screening completed; full-text eligibility assessment in progress; data extraction and synthesis not yet started

> **Partial results.** The number of included studies has not been determined yet. The 585 full texts retrieved are candidates for assessment, not the final corpus.

Most files in this repository are in Portuguese.

## Research question

How do studies published between 2022 and 2026 quantify the GHG emissions of HEIs in terms of boundary, scopes and categories, data sources, emission factors, methods and indicators, and how do these choices vary by teaching modality and unit structure?

## Progress

- [x] Protocol registered on OSF
- [x] Database search (18–19 November 2026)
- [x] Deduplication (19 November 2026)
- [x] Title and abstract screening (20 November 2026)
- [x] Citation searching in Scopus and first round of full-text retrieval (21 December 2026)
- [ ] Citation searching in Web of Science: 58 new records screened, result to be reported
- [ ] Requests to authors for the 62 full texts not retrieved
- [ ] Full-text eligibility assessment (in progress)
- [ ] Data extraction and transparency assessment
- [ ] Synthesis and bibliometric analysis
- [ ] Manuscript

## Study selection (PRISMA 2020, partial)

Counts on 21 December 2026. Citation searching covers Scopus only.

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

**Search.** Terms for GHG emissions were combined with terms for higher education and distance education. Journal articles and full conference papers published from 2022 onwards in English, Portuguese or Spanish were accepted. The full search strings are in [`estrategias_de_busca.md`](02_buscas/estrategias_de_busca.md).

**Inclusion.** A study must take an HEI or part of one as its unit of analysis, report emissions quantified in CO2 or CO2e, and describe its method well enough to identify the emission sources considered. The full criteria (I01–I06 and E01–E08) are in [`criterios_de_elegibilidade.md`](01_protocolo/criterios_de_elegibilidade.md).

**Screening.** KLP decided on all 4,316 records in a spreadsheet that showed AI suggestions. EASP assessed a random sample of 864 (20%) without seeing the AI suggestions or KLP's decisions. Agreement was 94.3% (Cohen's kappa 0.73), and disagreements were resolved by consensus.

**Use of AI.** Claude (Anthropic) assisted with drafting the protocol and search strings, deduplication, pre-screening and PDF checks. Its screening suggestions do not count as an independent reviewer: all decisions are made by the human reviewers.

## Repository structure

```text
.
├── 01_protocolo/               OSF registration text and eligibility criteria
├── 02_buscas/                  search strings and Web of Science accession numbers
├── 03_deduplicacao/            unique records (no abstracts) and deduplication report
├── 04_triagem_titulo_resumo/   screening guide and aggregate results
└── 05_rastreio_citacoes/       records screened from forward citation searching
```

| To | Open |
| --- | --- |
| Reproduce the searches | [`estrategias_de_busca.md`](02_buscas/estrategias_de_busca.md) |
| Retrieve the 2,873 Web of Science records | [`WoS_consulta_por_numero_de_acesso.txt`](02_buscas/WoS_consulta_por_numero_de_acesso.txt) |
| Use the 4,316 deduplicated records | [`registros_unicos_sem_resumos.csv`](03_deduplicacao/registros_unicos_sem_resumos.csv) |
| Check the deduplication | [`relatorio_deduplicacao.md`](03_deduplicacao/relatorio_deduplicacao.md) |
| See screening results by reason | [`resultado_agregado.md`](04_triagem_titulo_resumo/resultado_agregado.md) |
| See the records from forward citation searching | [`registros_triados_rastreio_frente.csv`](05_rastreio_citacoes/registros_triados_rastreio_frente.csv) |

### Identifiers

- `R00001` to `R04316`: records from the databases.
- `RF###` and `RW###`: records from forward citation searching in Scopus and in Web of Science.
- `KLP` is Kleber Lopes Petry; `EASP` is Edneia Aparecida de Souza Paccola.

## What is not here

- **Record-level decisions and eligibility spreadsheets.** The second reviewer's assessment is blind and still in progress. Decision spreadsheets, the extraction sheet, the data dictionary and scripts are planned for release at the end of the review.
- **Database exports and abstracts**, because of the databases' licence terms.
- **Full-text articles**, because of copyright. Use each record's DOI.

Some documents mention files that are kept only by the authors.

## Data and rights

The record lists contain bibliographic metadata only. Metadata from Scopus and Web of Science remain subject to the databases' terms.

No licence has been set for this repository yet.

## Team

- **Kleber Lopes Petry**, author (PPGTL/Unicesumar)
- **Edneia Aparecida de Souza Paccola**, supervisor and second reviewer (PPGTL/Unicesumar)

## Funding and conflicts of interest

K. L. Petry receives a doctoral scholarship from Vitru Educação. The funder had no role in the study design, search or selection.

Both reviewers are affiliated with Unicesumar, part of the Vitru Educação group, which operates in distance education, a modality analysed in this review. To reduce the risk of bias, the protocol and criteria were registered before the final search.

## How to cite

> Petry, K. L., & Paccola, E. A. de S. (2026). *Carbon footprint of higher education institutions: a systematic review update (2022–2026) focusing on teaching modality and distributed operation* [Systematic review protocol]. OSF. https://osf.io/a7cj6/overview
