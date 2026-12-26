# Carbon footprint of higher education institutions: a systematic review update (2022–2026)

[Português](#resumo-em-português) | English

Data and documentation for a systematic review of how studies quantify the greenhouse gas (GHG) emissions of higher education institutions (HEIs), with a focus on teaching modality and distributed operation (multi-campus institutions, study centres and partners).

The review updates Paredes-Canencio et al. (2024) ([doi:10.1007/s10668-024-04596-4](https://doi.org/10.1007/s10668-024-04596-4)). It is part of Kleber Lopes Petry's doctoral research in the Graduate Program in Clean Technologies (PPGTL) at Universidade Cesumar (Unicesumar), Brazil.

| | |
| --- | --- |
| **Protocol** | [osf.io/a7cj6](https://osf.io/a7cj6/overview), registered 18 November 2026; Amendment 1 of 21 December 2026 |
| **Status (26 December 2026)** | Title and abstract screening completed; full-text eligibility at the pilot stage |
| **Language of the files** | Mostly Portuguese |

> **Partial results.** The number of included studies is not known yet. The 585 full texts retrieved are candidates for assessment, not the final corpus.

## Research questions

**Main question.** How do studies published between 2022 and 2026 quantify the GHG emissions of HEIs in terms of boundary, scopes and categories, data sources, emission factors, methods and indicators, and how do these choices vary with teaching modality and unit structure?

**Secondary questions**

- Which teaching modalities and unit structures appear in the studies?
- Which Scope 3 categories are included and which are excluded?
- Which normalisation indicators are used (per student, per m², others)?
- Which limitations and future work do the authors report?

## Where to start

| To | Open |
| --- | --- |
| Reproduce the searches | [`estrategias_de_busca.md`](02_buscas/estrategias_de_busca.md) |
| Check the eligibility criteria | [`criterios_de_elegibilidade.md`](01_protocolo/criterios_de_elegibilidade.md) |
| Use the 4,316 deduplicated records | [`registros_unicos_sem_resumos.csv`](03_deduplicacao/registros_unicos_sem_resumos.csv) |
| Check the deduplication | [`relatorio_deduplicacao.md`](03_deduplicacao/relatorio_deduplicacao.md) |
| See screening results by reason | [`resultado_agregado.md`](04_triagem_titulo_resumo/resultado_agregado.md) |
| See the records screened from forward citation searching | [`registros_triados_rastreio_frente.csv`](05_rastreio_citacoes/registros_triados_rastreio_frente.csv) |
| Retrieve the 2,873 Web of Science records (subscription required) | [`WoS_consulta_por_numero_de_acesso.txt`](02_buscas/WoS_consulta_por_numero_de_acesso.txt) |

## Progress

- [x] Protocol registered on OSF (18 November 2026)
- [x] Database search (18–19 November 2026)
- [x] Deduplication (19 November 2026)
- [x] Title and abstract screening (20 November 2026)
- [x] Citation searching in Scopus (16 December 2026)
- [x] First round of full-text retrieval (21 December 2026)
- [ ] Citation searching in Web of Science: 58 new records screened, result to be reported
- [ ] Requests to authors for the 62 full texts not retrieved
- [ ] Full-text eligibility assessment
- [ ] Data extraction and transparency assessment
- [ ] Synthesis and bibliometric analysis
- [ ] Manuscript

## Study selection (PRISMA 2020, partial)

Counts on 21 December 2026. Citation searching covers Scopus only: 40 records from backward and 329 from forward searching.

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

**Search.** Terms for GHG emissions were combined with terms for higher education and distance education. The review covers journal articles and full conference papers published from 2022 to 2026 in English, Portuguese or Spanish.

**Inclusion.** A study must take an HEI or part of one as its unit of analysis, report emissions quantified in CO2 or CO2e, and describe its method well enough to identify the emission sources considered.

**Screening.** KLP screened all 4,316 records in a spreadsheet pre-filled with AI proposals, which he checked. EASP assessed a random sample of 864 (20%) without seeing the AI proposals or KLP's decisions. Agreement was 94.3% (Cohen's kappa 0.73). It therefore compares EASP's decisions with AI-supported decisions by KLP. Disagreements were resolved by consensus.

**Use of AI.** Claude (Anthropic) assisted with drafting the protocol and search strings, deduplication, pre-screening, PDF checks and the preparation of this repository. It does not count as an independent reviewer.

## Repository structure

```text
.
├── 01_protocolo/               text prepared for the OSF form, eligibility criteria
├── 02_buscas/                  search strings, Web of Science accession numbers
├── 03_deduplicacao/            unique records without abstracts, deduplication report
├── 04_triagem_titulo_resumo/   screening guide, aggregate results
└── 05_rastreio_citacoes/       records screened from forward citation searching
```

**Identifiers and initials**

- `R00001` to `R04316`: records from the databases.
- `RF###` and `RW###`: records from forward citation searching in Scopus and in Web of Science.
- `KLP`: Kleber Lopes Petry. `EASP`: Edneia Aparecida de Souza Paccola.

The version registered on OSF prevails over the protocol texts in this repository.

## What is not here

- **Decisions by record and eligibility spreadsheets.** The second reviewer's full-text assessment is blind and has not finished. Decision and extraction spreadsheets, the data dictionary and scripts are planned for release at the end of the review.
- **Database exports and abstracts**, because of the databases' licence terms.
- **Full-text articles**, because of copyright. Use each record's DOI.

Some documents mention files that only the authors keep.

## Data and rights

The record lists contain bibliographic metadata only. Metadata from Scopus and Web of Science remain subject to the databases' terms. No licence has been set for this repository yet.

## Team

- **Kleber Lopes Petry**, author (PPGTL/Unicesumar)
- **Edneia Aparecida de Souza Paccola**, supervisor and second reviewer (PPGTL/Unicesumar)

Questions and corrections: [open an issue](https://github.com/kleberpetry/rsl_footprint/issues).

## Funding and conflicts of interest

K. L. Petry receives a doctoral scholarship from Vitru Educação. The funder had no role in the study design, search or selection.

Both reviewers are affiliated with Unicesumar, part of the Vitru Educação group, which operates in distance education, a modality analysed in this review. To reduce the risk of bias, the protocol and criteria were registered before the final search.

## How to cite

> Petry, K. L., & Paccola, E. A. de S. (2026). *Carbon footprint of higher education institutions: a systematic review update (2022–2026) focusing on teaching modality and distributed operation* [Systematic review protocol]. OSF. https://osf.io/a7cj6/overview

## Resumo em português

Dados e documentação de uma revisão sistemática sobre como os estudos quantificam as emissões de gases de efeito estufa de instituições de ensino superior, com foco em modalidade de ensino e operação distribuída (vários campi, polos e parceiros). A revisão atualiza Paredes-Canencio et al. (2024) e integra o doutorado de Kleber Lopes Petry no Programa de Pós-Graduação em Tecnologias Limpas (PPGTL) da Unicesumar, sob orientação de Edneia Aparecida de Souza Paccola.

O protocolo está registrado no OSF ([osf.io/a7cj6](https://osf.io/a7cj6/overview)). Até 21/12/2026, a busca reuniu 6.619 registros nas bases, dos quais 4.316 únicos foram triados por título e resumo. Somando o rastreio de citações na Scopus, há 585 textos completos a avaliar. Os resultados são parciais: o número de estudos incluídos ainda não está definido.

O repositório traz as estratégias de busca, os critérios de elegibilidade, a lista de registros únicos sem resumos e os resultados agregados da triagem. As planilhas de decisão devem ser publicadas ao final da revisão. Resumos, exportações das bases e textos completos não são distribuídos, por limites de licença e direitos autorais.
