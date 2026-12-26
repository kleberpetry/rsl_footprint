# Relatório de deduplicação — busca definitiva

RSL "Pegada de carbono de instituições de ensino superior (2022–2026)". Protocolo OSF: https://osf.io/a7cj6/

Data da deduplicação: 19/11/2026. Responsável pela execução: assistente de IA (Claude), com script reproduzível; conferência humana pendente.

## Registros identificados por fonte

| Fonte | String | Arquivo(s) | Registros exportados |
| --- | --- | --- | ---: |
| Scopus | Q-SCO-S | export_617cbb23…csv e export_5b9d0310…bib (19/11/2026) | 3.621 |
| Web of Science Core Collection | Q-WOS-S | savedrecs1 a savedrecs6 (lotes de 500; 18–19/11/2026) | 2.873 |
| SciELO Citation Index | Q-SCI | savedrecs.txt | 20 |
| ERIC | Q-ERIC (2022–2026) | ERIC2026-11-19_07.47.46.nbib | 105 |
| **Total** | | | **6.619** |

As listas de revisões (Q-SCO-R e Q-WOS-R), usadas só no rastreio de citações, ainda não foram exportadas.

## Método

1. Os quatro arquivos foram lidos e convertidos para um formato comum (título, autores, ano, fonte, DOI, tipo, idioma, resumo, palavras-chave).
2. Duas cópias foram tratadas como o mesmo registro quando tinham o mesmo DOI ou o mesmo título normalizado (sem acentos, pontuação e caixa; mínimo de 30 caracteres) com anos que diferem em no máximo um. No SciELO, o título alternativo em inglês também foi comparado.
3. De cada grupo foi mantida a cópia de maior prioridade (Scopus, depois Web of Science, SciELO e ERIC); DOI, resumo e palavras-chave ausentes foram completados com as outras cópias. Todos os identificadores de origem ficam na coluna `all_ids`.

## Resultado

| Etapa | Registros |
| --- | ---: |
| Registros identificados | 6.619 |
| Duplicatas removidas | 2.303 |
| **Registros únicos para triagem** | **4.316** |

Sobreposição entre fontes (registros únicos):

| Encontrado em | Registros |
| --- | ---: |
| Scopus e Web of Science | 2.129 |
| Só Scopus | 1.394 |
| Só Web of Science | 669 |
| Scopus, Web of Science e ERIC | 60 |
| Só ERIC | 33 |
| Scopus e ERIC | 8 |
| Scopus e SciELO | 8 |
| Só SciELO | 6 |
| Scopus, Web of Science e SciELO | 4 |
| Web of Science e ERIC | 3 |
| Web of Science e SciELO | 2 |

Registros únicos por ano de publicação: 2022: 633; 2023: 832; 2024: 935; 2025: 1.013; 2026: 891; 2027: 12.

Idioma: inglês 4.277; espanhol 29; português 5; não informado 5.

## Estudos sentinela

Os 13 sentinelas estão entre os registros únicos, inclusive Prasara-A et al. (2024), que a versão precisa da string perdia.

## Pontos para a triagem

- **12 registros com ano 2027** (fascículos futuros já publicados online): a decidir na triagem pelo critério I03 (data de publicação até a data da busca).
- **7 registros marcados como retratados** na Web of Science: excluir na triagem e listar.
- **14 grupos fundiram cópias com DOIs diferentes**: na maioria, versão de congresso e versão de periódico do mesmo trabalho, ou erro de digitação do DOI na base. Conferir na triagem se algum for relevante.
- **7 pares com títulos quase iguais não fundidos**: possíveis duplicatas a conferir manualmente (R00459/R00460, R00831/R00832, R01676/R01677, R02164/R02165, R02918/R02919, R03041/R03042, R04303/R04304).
- **Ruído esperado**: só 317 títulos trazem ao mesmo tempo um termo de instituição e um termo de emissões. A versão sensível recupera muitos estudos que citam "universidade" ou "campus" apenas no resumo.

## Arquivos

- `registros_unicos.csv`: os 4.316 registros únicos, com ID estável (R00001 a R04316), para a triagem.
- `registros_brutos.csv`: os 6.619 registros de origem, antes da deduplicação.
- Exportações originais: preservadas sem alteração.
