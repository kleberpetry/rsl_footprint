# Estratégias de busca

Transcrição da seção de buscas do dossiê interno da revisão (21/12/2026). Os arquivos de exportação citados não são distribuídos neste repositório, por limites de licença das bases.

As strings literais das consultas executadas estão abaixo. Todas as buscas foram executadas pelo doutorando, com acesso via Portal CAPES (CAFe Unicesumar), e exportadas por ele.

## Q-SCO-S — Scopus (busca definitiva)

| Campo | Valor |
|---|---|
| ID da busca | Q-SCO-S |
| Base | Scopus |
| Plataforma exata | scopus.com, Advanced document search |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 18–19/11/2026 |
| String literal executada | ver bloco abaixo |
| Campos, filtros, recorte | TITLE-ABS-KEY; PUBYEAR 2022–2026; DOCTYPE ar ou cp; LANGUAGE inglês, português ou espanhol (filtros na própria string) |
| N registros exportados | 3.621 |
| Arquivo de exportação | `export_617cbb23-23ad-44b7-96c1-29c6748bbe28_2026-11-19T124407_77408941.csv` e `export_5b9d0310-f9eb-49ec-831a-2d55ee302db7_2026-11-19T124553.934774306.bib` |
| Observações | Versão sensível adotada; a versão precisa (Q-SCO-P) perdeu o sentinela S06 no piloto |

```
TITLE-ABS-KEY ( "carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero" ) AND TITLE-ABS-KEY ( universit* OR "higher educat*" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*" ) AND PUBYEAR > 2021 AND PUBYEAR < 2027 AND ( DOCTYPE ( ar ) OR DOCTYPE ( cp ) ) AND ( LANGUAGE ( english ) OR LANGUAGE ( portuguese ) OR LANGUAGE ( spanish ) )
```

## Q-WOS-S — Web of Science Core Collection (busca definitiva)

| Campo | Valor |
|---|---|
| ID da busca | Q-WOS-S |
| Base | Web of Science Core Collection (edições assinadas: `PENDENTE` de registro) |
| Plataforma exata | webofscience.com, Advanced search |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 18–19/11/2026 |
| Campos, filtros, recorte | TS; PY 2022–2026; DT Article ou Proceedings Paper; LA inglês, português ou espanhol |
| N registros exportados | 2.873 |
| Arquivo de exportação | `savedrecs1.txt` a `savedrecs6.txt` (registro completo com referências citadas, lotes de 500) |
| Observações | Versão sensível adotada para manter a mesma estratégia nas duas bases |

```
TS=("carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero") AND TS=(universit* OR "higher educat*" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*") AND PY=(2022-2026) AND DT=(Article OR Proceedings Paper) AND LA=(English OR Portuguese OR Spanish)
```

## Q-SCI — SciELO Citation Index (busca definitiva, complementar)

| Campo | Valor |
|---|---|
| ID da busca | Q-SCI |
| Base | SciELO Citation Index |
| Plataforma exata | Web of Science |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 18–19/11/2026 |
| Campos, filtros, recorte | TS; PY 2022–2026; tipo artigo filtrado na barra lateral |
| N registros exportados | 20 |
| Arquivo de exportação | `savedrecs.txt` |
| Observações | Versão trilíngue (inglês, português, espanhol) |

```
TS=("carbon footprint*" OR "greenhouse gas*" OR "carbon emission*" OR "emission* inventor*" OR "pegada de carbono" OR "gases de efeito estufa" OR "emissões de carbono" OR "inventário de emissões" OR "huella de carbono" OR "gases de efecto invernadero" OR "emisiones de carbono") AND TS=(universit* OR "higher educat*" OR campus* OR "distance education" OR "online learning" OR universidade* OR universidad* OR "ensino superior" OR "educação superior" OR "educación superior" OR "instituição de ensino" OR "educação a distância" OR "educación a distancia" OR "polo* de apoio") AND PY=(2022-2026)
```

## Q-ERIC — ERIC (busca definitiva, complementar)

| Campo | Valor |
|---|---|
| ID da busca | Q-ERIC |
| Base | ERIC |
| Plataforma exata | eric.ed.gov (acesso livre) |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 19/11/2026 |
| Campos, filtros, recorte | Ano 2022 em diante e tipo de documento filtrados na interface |
| N registros exportados | 105 |
| Arquivo de exportação | `ERIC2026-11-19_07.47.46.nbib` |
| Observações | No piloto, a mesma string retornou 170 registros com filtro 2022–2026; a diferença para 105 não está documentada (`PENDENTE`: confirmar os filtros com o doutorando) |

```
("carbon footprint" OR "carbon footprints" OR "greenhouse gas" OR "greenhouse gases" OR "carbon emission" OR "carbon emissions" OR "CO2 emissions" OR "carbon accounting" OR "carbon neutral" OR "carbon neutrality" OR "net zero" OR "scope 3") AND (university OR universities OR "higher education" OR "higher educational" OR college OR colleges OR campus OR "distance education" OR "distance learning" OR "online learning" OR "online education" OR "online courses" OR "e-learning" OR "blended learning" OR "open university")
```

## Q-SCO-R e Q-WOS-R — listas de revisões (para rastreio)

Versões sensíveis com `DOCTYPE ( re )` na Scopus e `DT=(Review)` na Web of Science. Na busca definitiva, a lista de revisões teve 141 registros na Scopus e 197 na Web of Science. As revisões não entram no corpus (E05); servem ao rastreio de citações.

## Q-BW — rastreio retrospectivo (para trás)

| Campo | Valor |
|---|---|
| ID da busca | Q-BW |
| Base | Scopus |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 16/12/2026 |
| Entrada | 43 DOIs de referências de 2022–2026 extraídas das listas de referências das revisões, ausentes dos 4.316 registros (lista em `rastreio_consultas.txt`, arquivo do doutorando) |
| N registros exportados | 41 linhas; 40 registros únicos (um erratum da Lancet indexado duas vezes) |
| DOIs não encontrados na Scopus | 10.1007/978-981-19-0549-0; 10.22617/tcs220232-2; 10.3389/fenvs.2023.1186328 |
| Arquivo | `2._Q-BW_rastreio_para_trás__43_DOIs.csv` |

```
( DOI ( "10.1001/jama.2023.2307" ) OR DOI ( "10.1001/jamadermatol.2023.4902" ) OR DOI ( "10.1007/978-981-19-0549-0" ) OR DOI ( "10.1007/s10341-024-01237-y" ) OR DOI ( "10.1007/s11205-025-03796-3" ) OR DOI ( "10.1007/s11244-023-01819-2" ) OR DOI ( "10.1007/s11270-024-07431-8" ) OR DOI ( "10.1007/s11356-021-15993-x" ) OR DOI ( "10.1007/s44246-025-00197-6" ) OR DOI ( "10.1016/b978-0-12-824328-2.00011-x" ) OR DOI ( "10.1016/j.apcatb.2022.122197" ) OR DOI ( "10.1016/j.cej.2024.148765" ) OR DOI ( "10.1016/j.crsust.2023.100208" ) OR DOI ( "10.1016/j.csite.2023.102903" ) OR DOI ( "10.1016/j.econmod.2023.106279" ) OR DOI ( "10.1016/j.enconman.2023.117723" ) OR DOI ( "10.1016/j.ijhydene.2022.07.258" ) OR DOI ( "10.1016/j.jclepro.2023.137498" ) OR DOI ( "10.1016/j.jma.2023.08.005" ) OR DOI ( "10.1016/j.jobe.2023.107183" ) OR DOI ( "10.1016/j.pnucene.2023.104846" ) OR DOI ( "10.1016/j.scitotenv.2024.176818" ) OR DOI ( "10.1016/j.seta.2024.104096" ) OR DOI ( "10.1016/s0140-6736(24)01458-2" ) OR DOI ( "10.1073/pnas.2319519121" ) OR DOI ( "10.1080/02680939.2024.2334945" ) OR DOI ( "10.1080/23311975.2024.2375404" ) OR DOI ( "10.1108/ijoes-04-2024-0112" ) OR DOI ( "10.1111/ina.13004" ) OR DOI ( "10.1111/nph.17866" ) OR DOI ( "10.1177/0739456x19862854" ) OR DOI ( "10.1177/08404704231183601" ) OR DOI ( "10.1177/0958305x221116176" ) OR DOI ( "10.1177/0958305x221145926" ) OR DOI ( "10.1186/s12889-024-19461-2" ) OR DOI ( "10.1186/s40550-025-00120-2" ) OR DOI ( "10.22617/tcs220232-2" ) OR DOI ( "10.3389/fenvs.2023.1186328" ) OR DOI ( "10.3390/en16010437" ) OR DOI ( "10.3390/ma16062400" ) OR DOI ( "10.3390/math11061443" ) OR DOI ( "10.53761/801ryw41" ) OR DOI ( "10.5547/2160-5890.12.1.fahj" ) )
```

## Q-FW-SEED — rastreio prospectivo (para frente)

| Campo | Valor |
|---|---|
| ID da busca | Q-FW-SEED + "View cited by" |
| Base | Scopus |
| Tipo de acesso | EXPORTACAO_DO_USUARIO |
| Data | 16/12/2026 |
| Sementes | 19 (17 DOIs + 2 títulos): Paredes-Canencio et al. (2024), Valls-Val e Bovea (2021) e os estudos de Zawacki-Richter e Cefa (2026). Encontradas na Scopus: 17 |
| Sementes não encontradas | 10.4102/td.v18i1.1104 (S04, já no corpus como R01502); título "Distance learning is good for the environment" |
| N registros exportados | 329 documentos que citam as sementes, **exportados sem filtros**; os filtros do protocolo (2022–2026; Article ou Conference paper; inglês, português ou espanhol) foram aplicados por script: 260 ficaram, 69 saíram |
| Arquivo | `Q-FW-SEED.csv` (cited by, 329 linhas); `1._Q-FW-SEED_rastreio_para_frente.csv` (as 17 sementes) |

```
( DOI ( "10.1007/s10668-024-04596-4" ) OR DOI ( "10.1007/s10098-021-02180-2" ) OR DOI ( "10.1108/IJSHE-06-2013-0065" ) OR DOI ( "10.1016/j.scitotenv.2020.143964" ) OR DOI ( "10.1016/S0195-9255(02)00026-4" ) OR DOI ( "10.3390/su11205580" ) OR DOI ( "10.18848/1835-9795/cgp/v02i02/40456" ) OR DOI ( "10.1108/14676370810856279" ) OR DOI ( "10.1088/1755-1315/933/1/012022" ) OR DOI ( "10.1016/j.cosust.2017.09.004" ) OR DOI ( "10.1016/j.apenergy.2022.118875" ) OR DOI ( "10.1088/2634-4505/acaa52" ) OR DOI ( "10.12688/f1000research.55156.5" ) OR DOI ( "10.4102/td.v18i1.1104" ) OR DOI ( "10.16984/saufenbilder.1113024" ) OR DOI ( "10.3303/cet24111112" ) OR DOI ( "10.1016/j.cstp.2024.101318" ) ) OR ( TITLE ( "Distance learning is good for the environment" ) ) OR ( TITLE ( "Delivery mode and learner emissions" ) )
```

## Fontes não consultadas

- `BASE NÃO ACESSADA`: PubMed/MEDLINE, OpenAlex, Dimensions, Lens, IEEE Xplore, ACM DL. Não previstas no protocolo (a pergunta não é biomédica; Scopus e WoS cobrem a área). Declarar como limitação.
- BDTD e Catálogo de Teses da CAPES: testados no piloto e retirados por decisão do autor (teses fora do corpus).
- Literatura cinzenta e inventários do Registro Público: fora do corpus da revisão; corpus separado da tese.

## Busca-piloto (16/11/2026, não vale como busca definitiva)

| ID | Base | String | Registros | Sentinelas indexados | Recuperados |
|---|---|---|---:|---:|---:|
| P01 | Scopus | Q-SCO-S | 3.594 | 12 | 12 |
| P02 | Scopus | Q-SCO-P | 1.266 | 12 | 11 |
| P03 | Scopus | Q-SCO-R | 155 | n/a | n/a |
| P04 | WoS | Q-WOS-S | 2.852 | 10 | 10 |
| P05 | WoS | Q-WOS-P | 912 | 10 | 10 |
| P06 | WoS | Q-WOS-R | 201 | n/a | n/a |
| P07 | SciELO CI | Q-SCI | 20 | n/a | n/a |
| P08 | ERIC | Q-ERIC | 170 | não testado | não testado |

**Validação por sentinelas.** Os 13 estudos sentinela estão entre os 4.316 registros únicos.

**Repetição da busca:** prevista perto da qualificação e da defesa, com as mesmas strings.


## Q-FW-WOS — rastreio prospectivo na Web of Science

Feito em 23/12/2026 com as mesmas 19 sementes: 11 encontradas, com 359 documentos citantes ("Citing Articles"). Saíram 80 fora dos filtros do protocolo; 122 já estavam nos 4.316 registros e 99 já tinham sido triados no rastreio da Scopus. Restaram 58 registros novos (`RW###`, em `05_rastreio_citacoes/`).

```
DO=("10.1007/s10668-024-04596-4" OR "10.1007/s10098-021-02180-2" OR "10.1108/IJSHE-06-2013-0065" OR "10.1016/j.scitotenv.2020.143964" OR "10.1016/S0195-9255(02)00026-4" OR "10.3390/su11205580" OR "10.18848/1835-9795/cgp/v02i02/40456" OR "10.1108/14676370810856279" OR "10.1088/1755-1315/933/1/012022" OR "10.1016/j.cosust.2017.09.004" OR "10.1016/j.apenergy.2022.118875" OR "10.1088/2634-4505/acaa52" OR "10.12688/f1000research.55156.5" OR "10.4102/td.v18i1.1104" OR "10.16984/saufenbilder.1113024" OR "10.3303/cet24111112" OR "10.1016/j.cstp.2024.101318") OR TI=("Distance learning is good for the environment" OR "Delivery mode and learner emissions")
```
