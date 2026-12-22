# DOSSIÊ RSL → CLAUDE SCIENCE

**Pegada de carbono de instituições de ensino superior: atualização sistemática (2022–2026) com foco em modalidade de ensino e operação distribuída**

| Campo | Valor |
|---|---|
| Arquivo | `DOSSIÊ_RSL_CLAUDE_SCIENCE_pegada-carbono-ies_2026-12-21.md` |
| Versão | 1.0, gerada em 21/12/2026 pelo Claude normal (skill pesquisador-rsl-doutorado) |
| Doutorando | Kleber Lopes Petry (KLP), PPGTL, Universidade Cesumar (Unicesumar), Maringá, PR; bolsista Vitru Educação |
| Orientadora e segunda revisora | Edneia Aparecida de Souza Paccola (EASP), PPGTL/Unicesumar |
| Registro | OSF, 18/11/2026: https://osf.io/a7cj6/overview (Generalized Systematic Review Registration), com emenda 1 em 21/12/2026 |
| Estado do trabalho | Busca, deduplicação, triagem de título e resumo, rastreio de citações e obtenção de textos completos **concluídos**. Elegibilidade por texto completo, extração, avaliação de transparência, síntese, bibliometria e redação **não iniciadas** |
| Status para transferir | **PRONTO COM RESSALVAS** (ver seção 14) |

---

## 0. MANIFESTO E ORDEM DE EXECUÇÃO PARA CLAUDE SCIENCE

**INÍCIO DO PROMPT PARA CLAUDE SCIENCE — MANTER NO DOSSIÊ FINAL**

Você é um pesquisador acadêmico sênior especializado em metodologia científica, revisão sistemática da literatura, bibliometria, ciência aberta, estatística e redação acadêmica de doutorado. O arquivo que recebeu é o dossiê criado pelo **Claude normal** após entrevistar o doutorando e executar a prospecção. **Não repita a entrevista já respondida**; use os parâmetros consolidados e só pergunte o que for impeditivo ou contraditório. Sua missão é executar a RSL, analisar os estudos verificados e redigir um artigo científico final de **até cerca de 30 páginas diagramadas conforme normas ABNT aplicáveis**. Não fabrique resultados ou dados; nenhuma ausência deve ser preenchida por plausibilidade.

**SEQUÊNCIA OBRIGATÓRIA DE CIÊNCIA**

1. Leia o dossiê integral, os anexos de Informação 1 e 2 e o inventário de fontes.
2. Faça auditoria: confirme acessibilidade de cada DOI/PDF, integridade e correspondência de título/ano/autores, e identifique se todos os arquivos digitais citados foram realmente transferidos.
3. Leia efetivamente os PDFs disponíveis. Se faltar arquivo ou houver paywall, solicite-o ao usuário ou marque o estudo como pendente/excluído segundo o protocolo; jamais simule leitura de texto completo.
4. Recupere eventuais arquivos bibliográficos exportados (BibTeX/CSV/RIS/etc.) e preserve originais. Documente normalização e deduplicação. Se exportações Scopus/WoS não foram fornecidas, não alegue tê-las analisado.
5. Execute elegibilidade e extração conforme protocolo validado. Se a triagem anterior era preliminar, finalize e registre razões. Prefira avaliadores humanos independentes; declarar limitação se apenas uma IA/revisor.
6. Avalie riscos de viés por desenho com ferramentas adequadas; registre julgamentos sustentados por trechos e páginas dos estudos. Não interprete pontuação bibliométrica como risco de viés.
7. Processe bibliometria com Bibliometrix/Biblioshiny/R **somente quando houver corpus bibliográfico e metadados suficientes**. Use um script reproduzível e exporte dados, parâmetros, números, gráficos e legenda com fonte. Se ferramenta não estiver disponível, gerar script executável e indicar gráficos como `PENDENTE DE EXECUÇÃO`, não inventar imagens com dados.
8. Realize síntese narrativa/temática e, se justificada e possível, metanálise. Não incluir forest plot se não houver efeitos combináveis; explicar métodos, heterogeneidade, sensibilidade e viés de publicação conforme aplicabilidade.
9. Avalie certeza de evidências por desfecho com GRADE ou abordagem apropriada. GRADE não é universal a qualquer disciplina.
10. Construa tabela dos estudos, matriz de extração, risco de viés, sínteses, fluxograma PRISMA com **contagens reais e reconciliadas** e bibliometria complementar.
11. Redija texto acadêmico original em português do Brasil, título/resumo/palavras-chave e referências verificadas (ABNT). Produza versão em inglês do título/resumo se o periódico ou usuário solicitar.
12. Gere manuscrito, tabelas, figuras e apêndices; confira o resultado na diagramação, incluindo legibilidade e limite aproximado de 30 páginas. Se o software não permitir conferir paginação, informe a estimativa de palavras e ressalva.
13. Audite cada afirmação factual com fonte, cada número contra dados brutos, cada citação contra documento real. Não inclua artigos apenas porque são muito citados ou porque uma IA sugeriu.
14. Entregue checklist PRISMA 2020 preenchida (27 itens e subitens) e PRISMA-S (16 itens) com localização no texto; lista clara de desvios e limitações; arquivos de código/figuras se disponíveis.
15. Se faltarem dados indispensáveis, entregue **resultado parcial auditável** com marcações `PENDENTE`, não anuncie artigo como definitivo/PRISMA conforme.

**CRITÉRIOS DE ACEITE DO CLAUDE SCIENCE**
- Não existem referências ou DOIs não verificados.
- O conjunto de estudos, datas, strings de busca, filtros, bases e deduplicação é rastreável.
- O fluxo PRISMA usa apenas contagens medidas.
- Todo resultado textual tem referência e, quando possível, localização no documento.
- Gráficos bibliométricos derivam dos arquivos de entrada documentados, não de palpites.
- A conclusão tem força proporcional às evidências e às limitações.
- A redação atende ao formato ABNT aplicável e ao limite de páginas após diagramação, ou declara impossibilidade de validar esse limite.

**FIM DAS INSTRUÇÕES FIXAS AO CLAUDE SCIENCE**

### 0.1 Adaptações deste projeto às instruções fixas (leia antes de começar)

O protocolo registrado prevalece sobre as instruções genéricas acima nos pontos a seguir.

1. **Desenho da revisão.** É uma revisão sistemática com foco metodológico, do tipo atualização de Paredes-Canencio et al. (2024). Ela mapeia **como** os estudos quantificam emissões; não estima efeitos. Por isso, conforme o protocolo (Anexo C, seção 6), **não há metanálise, forest plot, viés de publicação nem GRADE**. Os itens PRISMA correspondentes são marcados como "não aplicável", com justificativa. No lugar de ferramentas de risco de viés, aplica-se a **lista de transparência T1–T10** (Anexo C, seção 6).
2. **Quem decide.** Elegibilidade, extração e avaliação de transparência são decisões de **dois revisores humanos (KLP e EASP)**. Você prepara as planilhas, lê os PDFs, sugere decisões com trecho e página, e consolida. As decisões finais são dos revisores. Suas sugestões não contam como revisor independente (Anexo C, seção 4).
3. **Sem terceiro revisor (emenda 1, OSF, 21/12/2026).** Divergências são resolvidas por consenso entre KLP e EASP. Casos sem consenso são relatados como não resolvidos e a falta de terceiro revisor é limitação declarada.
4. **Dupla avaliação mínima.** Pelo protocolo, pelo menos 20% dos textos completos são avaliados de forma independente por EASP, com kappa de Cohen e concordância bruta relatados (limiar proposto: kappa ≥ 0,70; abaixo disso, revisar instruções e avaliar nova amostra de 10%). Use semente fixa e registre-a ao sortear a amostra.
5. **Meta de ~50 estudos.** Não é teto de elegibilidade. Todos os elegíveis entram no nível 1 de extração. O nível 2 (análise aprofundada) segue a ordem de prioridade do protocolo (Anexo C, seção 4, "Sampling and sample size"). Citações nunca são critério.
6. **Idioma de redação.** Artigo em português do Brasil, normas ABNT; título, resumo e palavras-chave também em inglês.
7. **Declarar IA.** O uso de IA (Claude) na redação do protocolo, nas strings, na pré-triagem, na verificação de PDFs e na extração deve constar no método, com a conferência humana de todas as decisões.
8. **Conflito de interesses.** A Vitru Educação, financiadora da bolsa de KLP, controla a Unicesumar e atua em educação a distância, tema central da revisão. As declarações de financiamento e de conflitos estão na seção 3.6 e devem constar no artigo.

---

## 1. IDENTIFICAÇÃO DO PROJETO E PROVENIÊNCIA

- Título provisório da tese: ainda em definição. O doutorado trata da gestão de emissões de GEE em IES, com a EAD e seus polos como domínio de interesse.
- Título da RSL: **Pegada de carbono de instituições de ensino superior: atualização sistemática (2022–2026) com foco em modalidade de ensino e operação distribuída**.
- Área/programa: Programa de Pós-Graduação em Tecnologias Limpas (PPGTL), Universidade Cesumar (Unicesumar), Maringá, PR.
- Autor: Kleber Lopes Petry. Segunda revisora: Edneia Aparecida de Souza Paccola.
- Entrevista e protocolo: 14–16/11/2026.
- Busca definitiva: 18–19/11/2026 (Scopus, Web of Science Core Collection, SciELO Citation Index, ERIC).
- Rastreio de citações: exportações Scopus de 16/12/2026; triagem concluída em 21/12/2026.
- Local do protocolo: OSF https://osf.io/a7cj6/overview (registrado em 18/11/2026; emenda 1 em 21/12/2026). Cópia de trabalho do protocolo no Anexo C.
- Versão do dossiê: `1.0`.
- Status: `PARCIAL_COM_PENDENCIAS` (busca e seleção concluídas; elegibilidade, extração, síntese e redação pendentes).
- Idiomas elegíveis: inglês, português e espanhol.
- Janela: 01/01/2022 a 31/12/2026, limitada à data da busca (critério I03). 2022 é ano de sobreposição com a revisão de 2024.
- Meta aproximada de artigos para análise profunda: **cerca de 50** (comparável aos 50 relatórios de Paredes-Canencio et al., 2024); **não é teto de elegibilidade**.

## 2. ENTREVISTA — REGISTRO ESTRUTURADO, SEM INFERÊNCIAS

| Campo | Resposta validada pelo doutorando | Evidência/observação |
|---|---|---|
| Tema e breve explicação | Gestão de emissões de GEE em IES, com a EAD e seus polos como domínio de interesse. A revisão atualiza Paredes-Canencio et al. (2024) e servirá de mapa para definir o recorte da tese. Em paralelo, há um corpus de cerca de 80 inventários do setor de educação no Registro Público de Emissões do Programa Brasileiro GHG Protocol, a ser confrontado com a literatura | Ficha da tese enviada pelo doutorando (14/11/2026) |
| Problema científico | Não se sabe como a literatura recente trata a quantificação de emissões em IES que não se resumem a um campus presencial (instituições a distância, multicampus ou com polos e parceiros), nem onde estão as lacunas metodológicas do campo | Ficha da tese |
| Pergunta norteadora | QP1: como os estudos publicados entre 2022 e 2026 quantificam as emissões de GEE de IES quanto a fronteira, escopos e categorias, fontes de dados, fatores de emissão, métodos e indicadores, e como essas escolhas variam conforme a modalidade de ensino e a estrutura de unidades? | Protocolo, seção 2 |
| Subperguntas | QP2: modalidades e estruturas de unidades presentes; QP3: categorias de Escopo 3 incluídas e excluídas; QP4: indicadores de normalização; QP5: limitações e trabalhos futuros apontados pelos autores | Protocolo, seção 2 |
| Hipóteses/proposições | Pesquisa exploratória, sem hipóteses formais. Pressupostos: PR1, a literatura concentra-se em campus presencial; PR2, EAD e operação distribuída aparecem pouco e sem método padronizado; PR3, fronteira e Escopo 3 variam a ponto de limitar a comparação | Critérios de conclusão no Anexo C, seção 6 |
| Objetivo geral | Mapear, por revisão sistemática, como a literatura de 2022 a 2026 quantifica a pegada de carbono de IES e identificar as lacunas que orientarão o recorte da tese | Ficha da tese |
| Objetivos específicos | (1) atualizar a revisão de Paredes-Canencio et al. (2024), mantendo suas categorias de extração e usando bases reproduzíveis; (2) caracterizar a produção por bibliometria; (3) analisar fronteira, escopos e categorias, fontes, fatores, métodos e indicadores; (4) classificar os estudos por modalidade e estrutura de unidades; (5) sintetizar as lacunas declaradas e identificadas; (6) confrontar o mapeamento com os inventários do Registro Público (etapa posterior da tese, fora deste artigo) | Ficha da tese |
| O que está em desenvolvimento na tese | Ainda em definição. Caminhos candidatos: fronteira e atribuição de emissões em operação distribuída (polos próprios e parceiros); método de pegada de carbono para a EAD; comparabilidade e suficiência dos inventários publicados; cálculo de emissões dos polos por consumo de energia e água | Ficha da tese |
| Originalidade/contribuição pretendida | Atualização reproduzível da revisão de 2024, publicável como artigo; mapa de lacunas por modalidade e estrutura de unidades; formulário de extração reaproveitável na análise dos inventários. A contribuição original da tese sairá do cruzamento entre esse mapa e os inventários brasileiros | Ficha da tese |
| População, contexto, tecnologia | IES (ou seu campus, unidade, polo, curso ou modalidade de ensino) de qualquer país | Critério I01 |
| Variáveis/desfechos | Dependentes: características da quantificação (fronteira, escopos e categorias, fontes de dados, fatores, método ou norma, indicadores). Independentes: modalidade (presencial, híbrida, a distância, não informada) e estrutura de unidades (um campus, vários campi, polos ou parceiros, não informada). Adicionais: país, ano avaliado, ano de publicação, idioma, tipo de documento, origem dos dados | Protocolo, seção 2 |
| Acesso institucional e limitações | Portal de Periódicos CAPES via CAFe Unicesumar. O doutorando executou as buscas e as exportações. Acesso aberto não é critério. 62 textos completos não foram recuperados, sobretudo por falta de assinatura | Seções 5 e 13 |
| Preferências metodológicas | PRISMA 2020 e PRISMA-S; registro no OSF antes da busca (PROSPERO não se aplica); Scopus e Web of Science como bases principais; SciELO e ERIC complementares; artigos e trabalhos completos de congresso; teses fora; dupla avaliação de pelo menos 20%; buscas preliminares tratadas como piloto | Entrevista e protocolo |

**Decisões confirmadas pelo doutorando**
- Rodar as strings e enviar as exportações ele mesmo (Scopus em CSV e BibTeX com todos os campos; WoS com registro completo e referências citadas).
- Idiomas inglês, português e espanhol; acesso aberto não é critério.
- Artigos de periódico e trabalhos completos de congresso; teses e dissertações fora; BDTD e Catálogo da CAPES retirados do protocolo (16/11/2026).
- Strings sensíveis (Q-SCO-S e Q-WOS-S) adotadas por recuperarem todos os sentinelas indexados (16/11/2026).
- Triagem de título e resumo feita por humanos; ferramenta de IA (Perplexity) usada apenas para tabular; pré-triagem de IA conferida pelos revisores.
- Hospital universitário não é parte da IES; refeitório é operação da IES; Esclarecimentos 1 e 2 (Anexo C, seção 1).
- Manter os 33 DÚVIDA sem texto completo como não recuperados (10/12/2026).
- Sem terceiro revisor, por emenda no OSF (21/12/2026). Um nome avaliado (colaborador da Vitru) não foi indicado por conflito.
- Planilhas de triagem não publicadas: "disponíveis mediante solicitação".

**Propostas ainda não confirmadas**
- Rótulo final da revisão (sistemática com foco metodológico ou de escopo, PRISMA-ScR): o protocolo registrado usa "sistemática com foco metodológico".
- Lista de transparência T1–T10 como proposta do protocolo, a validar pela orientadora.
- Periódico-alvo do artigo: não definido.

## 3. PROBLEMA, PERGUNTA E PROTOCOLO

### 3.1 Pergunta e esquema

Esquema PCC adaptado (população, conceito, contexto), adequado a uma revisão metodológica:
- **População:** IES ou partes delas (campus, unidade, polo, curso, modalidade de ensino).
- **Conceito:** quantificação de emissões de GEE (CO2 ou CO2e) da instituição ou de parte de sua operação: fronteira, escopos e categorias, dados de atividade, fatores, método e indicadores.
- **Contexto:** estudos publicados de 2022 a 2026; eixos de análise de modalidade de ensino e estrutura de unidades.

### 3.2 Matriz objetivos × entregas

| Objetivo específico | Pergunta | Entrega no artigo |
|---|---|---|
| 1. Atualizar Paredes-Canencio et al. (2024) | QP1 | Comparação das frequências das categorias do núcleo com as da revisão de 2024 |
| 2. Caracterizar a produção por bibliometria | — | FIG02 a FIG06 (Corpus B) |
| 3. Analisar fronteira, escopos, fontes, fatores, métodos e indicadores | QP1, QP3, QP4 | Tabelas de quantificação; matriz estudo × categoria de Escopo 3; lista de indicadores e denominadores |
| 4. Classificar por modalidade e estrutura | QP2 | Tabela de frequências; cruzamentos com QP1 |
| 5. Sintetizar lacunas | QP5 | Mapa de lacunas por modalidade e estrutura (FIG07) |
| 6. Confrontar com o Registro Público | — | Fora deste artigo (etapa posterior da tese); citar apenas como trabalho futuro |

### 3.3 Critérios de elegibilidade

| Código | Regra | Modo de verificar |
|---|---|---|
| I01 | A unidade de análise é uma IES, ou seu campus, unidade, polo, curso ou modalidade de ensino | Título, resumo e método |
| I02 | O estudo relata quantificação de emissões de GEE (CO2 ou CO2e) da instituição ou de parte de sua operação | Resultados com valor de emissão |
| I03 | Publicação entre 01/01/2022 e a data da busca, até 31/12/2026 | Ano de publicação na base |
| I04 | Idioma inglês, português ou espanhol | Campo de idioma |
| I05 | Artigo de periódico ou trabalho completo de congresso | Tipo de documento |
| I06 | O método é descrito a ponto de permitir identificar as fontes de emissão consideradas | Texto completo |
| E01 | Nível de ensino diferente do superior | Título e resumo |
| E02 | Sem quantificação de emissões: percepção, ensino de sustentabilidade, política, sensibilização | Resumo e texto completo |
| E03 | Objeto que não é a operação da instituição: projeto ou material de um edifício, produto, projeto de pesquisa, evento, comportamento individual não atribuído à instituição | Texto completo |
| E04 | Outras pegadas sem GEE (hídrica, ecológica) | Resumo |
| E05 | Revisão, editorial, carta, nota, resumo de congresso (revisões listadas para rastreio) | Tipo de documento |
| E06 | Tese ou dissertação (não buscada) | Tipo de documento |
| E07 | Texto integral indisponível após tentativa institucional (contado no PRISMA) | Registro das tentativas |
| E08 | Relato duplicado do mesmo estudo; relatos consolidados em um estudo | Autores, instituição e ano avaliado |

**Correspondência de códigos na triagem de título e resumo.** As planilhas de triagem usaram "I01" e "I02" como códigos de exclusão para "não cumpre I01" e "não cumpre I02". O código I02 das planilhas equivale ao E02 do protocolo. Na elegibilidade, use os códigos do protocolo e registre um motivo principal por documento.

**Esclarecimentos registrados (sem mudança de critério).**
- **Esclarecimento 1 (19/11/2026), energia do campus:** INCLUIR quando há emissões reais da instituição (consumo medido ou faturado × fator) ou sistema já instalado com dados de operação; EXCLUIR (E03) quando só simulam ou dimensionam sistema hipotético com CO2 evitado estimado.
- **Esclarecimento 2 (20/11/2026), intervenções:** intervenções comportamentais, educacionais, informativas, de treinamento, sinalização ou de gestão, reais e implementadas ou testadas na operação de uma IES, entram quando o estudo quantifica emissões, reduções ou pegada de GEE da intervenção real. Simulações de sistemas técnicos hipotéticos seguem E03.
- **Hospital universitário (20/11/2026):** não é parte da IES (não cumpre I01), salvo estudos sobre o ensino a estudantes.
- **Refeitório:** é operação da IES.

Estudos parciais (uma fonte, como transporte ou eletricidade) e comparações entre modalidades são incluídos e classificados como tais, como em Paredes-Canencio et al. (2024).

### 3.4 Recorte, idioma e acesso

- **Cinco anos e acesso aberto.** O recorte 2022–2026 é escolha do protocolo e cumpre a regra de cinco anos. O acesso aberto **não** é critério. O status de acesso é registrado por estudo.
- **Idioma.** Inglês, português e espanhol. Dos 585 textos completos, 577 são em inglês, 7 em espanhol e 1 em português. A análise de sensibilidade com e sem português e espanhol está prevista.
- **Literatura de fundamentação fora do corpus:** Paredes-Canencio et al. (2024), Zawacki-Richter e Cefa (2026), Valls-Val e Bovea (2021) e Silva et al. (2021) servem à fundamentação e ao rastreio, não ao corpus de síntese (os dois primeiros são revisões, E05; os dois últimos estão fora da janela).

### 3.5 Registro, emendas e revisores

| Data | Evento | Tipo |
|---|---|---|
| 18/11/2026 | Registro no OSF (https://osf.io/a7cj6/overview) antes da busca definitiva | Registro |
| 19/11/2026 | Esclarecimento 1 (energia do campus) | Esclarecimento |
| 19/11/2026 | Triagem de título e resumo começa sem terceiro revisor; registros sem consenso seguem para o texto completo | Desvio de prazo |
| 20/11/2026 | Calibração com 50 registros: concordância 78%, kappa 0,55; Esclarecimento 2; hospital universitário fora | Esclarecimentos |
| 10/12/2026 | Os 33 DÚVIDA não recuperados permanecem no protocolo e entram no PRISMA como não recuperados | Decisão |
| 21/12/2026 | **Emenda 1:** sem terceiro revisor; elegibilidade, extração e transparência por KLP e EASP, consenso, casos sem consenso relatados; eventual terceiro revisor sem vínculo com o grupo Vitru entraria por nova emenda, só para decisões posteriores | Emenda no OSF |
| 21/12/2026 | Declaração de financiamento e conflitos de interesse registrada no OSF | Declaração |

**Revisores:** KLP (todos os registros) e EASP (amostra independente e consenso). **Ferramentas:** planilhas Excel de triagem com sugestão de IA pré-preenchida e colunas de decisão humana; R/bibliometrix para bibliometria (versão a registrar na execução).

### 3.6 Financiamento e conflitos de interesse (texto para o artigo)

> **Financiamento:** K. L. Petry recebe bolsa de doutorado da Vitru Educação. A financiadora não participou do desenho do estudo, da busca, da seleção, da extração, da análise ou da interpretação dos dados, da redação do manuscrito nem da decisão de publicá-lo.
>
> **Conflito de interesses:** os dois revisores (K. L. Petry e E. A. de S. Paccola) têm vínculo com a Universidade Cesumar (Unicesumar), instituição do grupo Vitru Educação, que atua na educação a distância, modalidade analisada nesta revisão. Para reduzir o risco de viés, o protocolo foi registrado antes da busca (OSF, 18/11/2026), os critérios de elegibilidade foram fixados previamente, as decisões são tomadas em dupla com resolução por consenso, e todas as decisões e motivos de exclusão estão documentados em planilhas disponíveis mediante solicitação.

Contexto verificado em 21/12/2026: a Vitru Educação anunciou a compra da Unicesumar em agosto de 2021, e a operação foi aprovada pelo Cade sem restrições.

## 4. MANIFESTO DE BUSCA — RASTREABILIDADE REPRODUZÍVEL

As strings literais completas estão no Anexo C, seção 3 ("Query strings"), e são reproduzidas abaixo para as consultas executadas. Todas as buscas foram executadas pelo doutorando, com acesso via Portal CAPES (CAFe Unicesumar), e exportadas por ele.

### Q-SCO-S — Scopus (busca definitiva)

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

### Q-WOS-S — Web of Science Core Collection (busca definitiva)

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

### Q-SCI — SciELO Citation Index (busca definitiva, complementar)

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

### Q-ERIC — ERIC (busca definitiva, complementar)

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

### Q-SCO-R e Q-WOS-R — listas de revisões (para rastreio)

Versões sensíveis com `DOCTYPE ( re )` na Scopus e `DT=(Review)` na Web of Science. Na busca definitiva, a lista de revisões teve 141 registros na Scopus e 197 na Web of Science. As revisões não entram no corpus (E05); servem ao rastreio de citações.

### Q-BW — rastreio retrospectivo (para trás)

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

### Q-FW-SEED — rastreio prospectivo (para frente)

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

### Fontes não consultadas

- `BASE NÃO ACESSADA`: PubMed/MEDLINE, OpenAlex, Dimensions, Lens, IEEE Xplore, ACM DL. Não previstas no protocolo (a pergunta não é biomédica; Scopus e WoS cobrem a área). Declarar como limitação.
- BDTD e Catálogo de Teses da CAPES: testados no piloto e retirados por decisão do autor (teses fora do corpus).
- Literatura cinzenta e inventários do Registro Público: fora do corpus da revisão; corpus separado da tese.

### Busca-piloto (16/11/2026, não vale como busca definitiva)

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

**Validação por sentinelas.** Os 13 estudos sentinela (Anexo C, seção 7) estão entre os 4.316 registros únicos, foram aprovados na triagem de título e resumo (11 INCLUIR, 2 DÚVIDA) e têm PDF verificado: S01 R03867; S02 R02210; S03 R02213; S04 R01502; S05 R03818; S06 R00776; S07 R02801; S08 R00500; S09 R02598; S10 R03779; S11 R00756; S12 R00770; S13 R00754. Nota: S04 (Louw, 2022) não tem cálculo próprio de emissões segundo o protocolo; serve à validação da busca, não necessariamente à inclusão.

**Repetição da busca:** prevista perto da qualificação e da defesa, com as mesmas strings.

## 5. HISTÓRICO DE DEDUPLICAÇÃO, TRIAGEM E PRISMA

### 5.1 Deduplicação (19/11/2026)

Executada por script do assistente de IA. Duas cópias = mesmo DOI ou mesmo título normalizado (sem acentos, pontuação e caixa; mínimo de 30 caracteres) com anos que diferem em até um. Prioridade de manutenção: Scopus > WoS > SciELO > ERIC; campos ausentes completados com as outras cópias. Resultado: 6.619 registros → 2.303 duplicatas → **4.316 únicos** (IDs estáveis R00001–R04316).

Pontos registrados no relatório: 12 registros com ano 2027 (publicação online antecipada); 7 retratados na WoS; 14 grupos que fundiram cópias com DOIs diferentes; 7 pares de títulos quase iguais não fundidos (R00459/R00460, R00831/R00832, R01676/R01677, R02164/R02165, R02918/R02919, R03041/R03042, R04303/R04304), nenhum deles entre os 585 textos completos.

### 5.2 Triagem de título e resumo (concluída em 20/11/2026)

- Pré-triagem de IA segundo `regras_pretriagem.md` (v1, 19/11/2026), com sugestão, código, justificativa e marcador EAD; todas as decisões conferidas por humanos.
- Calibração: 50 registros, concordância 78%, kappa 0,55; 11 divergências resolvidas por consenso; instruções revistas (Esclarecimento 2).
- Dupla avaliação independente: amostra aleatória de 864 registros (20%, semente 20261119), concordância 94,3%, kappa 0,73 antes do consenso; 49 divergências resolvidas por consenso (42 EXCLUIR, 6 DÚVIDA, 1 INCLUIR).
- Resultado final: INCLUIR 346; DÚVIDA 292; EXCLUIR 3.678 (I01 2.288; I02 652; E03 574; E05 119; E01 32; RET 7; E04 6). Registros sem consenso ou DÚVIDA seguem para o texto completo.

### 5.3 Contagens PRISMA 2020 (verificadas até a obtenção dos textos completos)

**Identificação por bases de dados**

| Etapa | n |
|---|---:|
| Registros identificados: Scopus 3.621; WoS 2.873; SciELO CI 20; ERIC 105 | 6.619 |
| Removidos antes da triagem: duplicatas | 2.303 |
| Registros triados (título e resumo) | 4.316 |
| Excluídos na triagem (I01 2.288; E02/I02 652; E03 574; E05 119; E01 32; RET 7; E04 6) | 3.678 |
| Relatórios procurados para recuperação | 638 |
| Relatórios não recuperados (motivos na seção 13.3) | 62 |
| Relatórios avaliados para elegibilidade | 576 |
| Relatórios excluídos, por motivo | `PENDENTE` |
| Estudos incluídos / relatórios incluídos | `PENDENTE` |

**Identificação por outros métodos (rastreio de citações)**

| Etapa | n |
|---|---:|
| Registros identificados: rastreio retrospectivo 40 (43 DOIs; 3 não encontrados na Scopus); prospectivo 329 | 369 |
| Removidos antes da triagem: fora dos filtros do protocolo 69; duplicatas dos 4.316 registros 132 | 201 |
| Registros triados | 168 |
| Excluídos na triagem: retrospectivo 40 (I01 27; E05 9; I02 4); prospectivo 119 (I01 61; I02 37; E03 9; E05 8; E01 3; E04 1) | 159 |
| Relatórios procurados | 9 |
| Relatórios não recuperados | 0 |
| Relatórios avaliados para elegibilidade | 9 |
| Excluídos / incluídos | `PENDENTE` |

**Total para elegibilidade por texto completo: 576 + 9 = 585.** Dos 132 registros do rastreio prospectivo que já estavam nos 4.316, 97 tinham sido aprovados na triagem (80 INCLUIR, 17 DÚVIDA), o que indica boa sensibilidade da busca principal.

- Contagens verificadas? **SIM** até "avaliados para elegibilidade"; o restante depende da elegibilidade.
- Situação da revisão: `TRIAGEM_COMPLETA`; textos completos obtidos e verificados.
- Registro de decisões: planilhas do doutorando (`triagem_v3_KLP_EASP_consenso.xlsx`; `pretriagem_rastreio_QBW_final_2026-12-21.xlsx`; `pretriagem_rastreio_QFW_final_2026-12-21.xlsx`; `marcacoes_faltantes.csv`; `nao_recuperados_62_2026-12-21.csv`).
- Fluxograma oficial: https://www.prisma-statement.org/prisma-2020-flow-diagram (modelo com "outros métodos").
- Nota PRISMA: os 33 DÚVIDA não recuperados foram mantidos (decisão de 10/12/2026); não podem ser descontados do denominador.

### 5.4 Verificação dos PDFs (08, 10 e 21/12/2026)

Os 585 PDFs foram conferidos pelo Claude normal: cabeçalho `%PDF`, nome do arquivo igual ao ID e cobertura de ≥ 80% das palavras do título nas três primeiras páginas. Casos verificados à mão: R01498 e R02194 (título bilíngue), R02781 (capa de revista; artigo na p. 2). Nos 9 PDFs do rastreio, título com cobertura de 100% e DOI no texto (RF086, do ASEE, não imprime DOI; conferido pelo título e pelo Paper ID #48697). A verificação confirma a identidade do arquivo, **não** a elegibilidade.

## 6. INVENTÁRIO DOS ARTIGOS

**Estado de todos os 585:** `PDF_VERIFICADO` com texto integral **não lido**, exceto RF066, RF086 e RF096 (`TEXTO_INTEGRAL_LIDO` pelo Claude normal em 21/12/2026, para decidir a triagem; elegibilidade formal pendente). Por isso não há mini-resumos de texto integral; não escreva achados dos demais como observados. Os resumos originais de cada registro estão no arquivo `inventario_585_textos_completos.csv` (coluna `resumo`), que acompanha este dossiê.

Legenda: **Orig.** B = bases (busca definitiva); R = rastreio prospectivo. **T/A** = decisão na triagem de título e resumo. **EAD** = marcador da pré-triagem (S quando o registro menciona ensino a distância, online, remoto, híbrido, polos ou vários campi em relação às emissões; é indicação, não classificação). **Arquivo** = nome do PDF na pasta `pdfs`.

Contagens: INCLUIR 326; DÚVIDA 259; marcador EAD = S em 54. Por ano: 2022: 80; 2023: 99; 2024: 121; 2025: 143; 2026: 138; 2027: 4 (publicação online antecipada; decidir pelo I03 com a data de publicação online). Tipo: Article 463; Conference paper 116; Proceedings Paper 5; Article/Data Paper 1.

### 6.1 Notas de texto integral já lido (21/12/2026)

- **RF066** — Giusti et al. (2025), *International Journal of Sustainability in Higher Education*, DOI 10.1108/IJSHE-08-2023-0389. ACV de aulas na UFSCar, campus Sorocaba; unidade funcional de 2 h de aula para 60 estudantes. Aula presencial: 27,4 kg CO2e ("climate change, long term"), com eletricidade (35%), emissões diretas (26%) e etanol (22%) como maiores fontes. Cenários: remoto (GEE −67%, pela queda de 88% no combustível de deslocamento), híbrido 50/50 (intermediário) e presencial com 30% menos eletricidade. Híbrido e eficiência são cenários modelados; presencial e remoto vêm de dados reais. Modalidade: comparação presencial × remota × híbrida.
- **RF096** — Giusti et al. (2023), *The International Journal of Life Cycle Assessment*, 28:1735–1755, DOI 10.1007/s11367-023-02225-2. Mesma unidade funcional e mesmo curso (Engenharia de Produção, UFSCar Sorocaba). Mudança climática: presencial 34,2 e remoto 16,4 kg CO2e (−52%). Mobilidade domina no presencial (gasolina) e alimentação no remoto (carne bovina). Inclui ACV social e análise multicritério.
- **Relatórios ligados:** RF066 e RF096 reutilizam os dados de Silva et al. (2021), *Sustainable Production and Consumption*, 27:1975–1988 (fora da janela). Tratar como relatórios do mesmo estudo (E08 no nível do estudo): contam como estudos não independentes na síntese; no PRISMA, informar estudos e relatórios separadamente. Os valores de clima diferem entre eles (27,4 × 34,2 kg CO2e na aula presencial), por inventário e método.
- **RF086** — Garforth et al. (2025), ASEE Annual Conference, DOI 10.18260/1-2--56051. Sheridan College (Canadá, 3 campi): GEE −60% até 2022, após US$ 24 milhões em eficiência, medição e aquecimento distrital. Henry Ford College (EUA, 2 campi): GEE −50% até 2024. Hofstra apenas com currículo. Só reduções percentuais, sem inventário absoluto, método ou escopos; Henry Ford adiou o transporte de alunos e servidores. Relato de experiência de baixa transparência (T1–T10 fracos), relevante para operação multicampus. Verificar I06 na elegibilidade.

### 6.2 Tabela dos 585 textos completos

| ID | Orig. | T/A | EAD | Ano | 1º autor | Título | Fonte | DOI | Arquivo |
|---|---|---|---|---|---|---|---|---|---|
| R00028 | B | INCLUIR | N | 2026 | Sharma S. et al. | A case study of integrated life cycle assessment & socio-economic impact of university-supported waste paper recycling initiative | Discover Sustainability | 10.1007/s43621-026-02734-8 | R00028.pdf |
| R00050 | B | INCLUIR | N | 2025 | Moffit M.A.M. et al. | A Comparison of the Carbon Footprint of a Pilot Scale (Wet) Anaerobic Digestion and Sanitary Landfills for Food Waste Management | Environmental Quality Management | 10.1002/tqem.70241 | R00050.pdf |
| R00052 | B | INCLUIR | N | 2024 | Prasad Y. et al. | A Comprehensive Carbon Footprint Assessment Using Integration of GHG Protocol and LCA: A Case Study of an Engineering Institute in India | Evergreen | sem DOI | R00052.pdf |
| R00053 | B | INCLUIR | N | 2023 | Azevedo B.F. et al. | A comprehensive data analysis of e-bike mobility and greenhouse gas emissions in a higher education community: IPBike study of case | SN Applied Sciences | 10.1007/s42452-023-05504-7 | R00053.pdf |
| R00057 | B | INCLUIR | N | 2024 | Delmo J.A.B. et al. | A Comprehensive Study and Networking Plan on ICT Infrastructure for Universities Development and Global Sustainability | 2024 IEEE International Conference on Automatic Control and Intelligent Systems, I2CACIS 2024 - Proceedings | 10.1109/i2cacis61270.2024.10649863 | R00057.pdf |
| R00061 | B | INCLUIR | N | 2024 | Kumbhojkar N. et al. | A Critical and Empirical Analysis of the Relation between Awareness, Commitment, and Pro-Sustainability Practices amongst Higher Education Institutions | TQCEBT 2024 - 2nd IEEE International Conference on Trends in Quantum Computing and Emerging Business Technologies 2024 | 10.1109/tqcebt59414.2024.10545066 | R00061.pdf |
| R00079 | B | INCLUIR | N | 2022 | Wang J. et al. | A framework for integrating the terrestrial carbon stock of estates in institutional carbon management plans | Soil Use and Management | 10.1111/sum.12776 | R00079.pdf |
| R00082 | B | INCLUIR | N | 2025 | Lira W.G. et al. | A framework to promote sustainable air travel in higher education | International Journal of Sustainability in Higher Education | 10.1108/ijshe-02-2025-0125 | R00082.pdf |
| R00090 | B | INCLUIR | N | 2023 | Gulcimen S. et al. | A holistic sustainability assessment of a university campus using life cycle approach | International Journal of Environmental Science and Technology | 10.1007/s13762-022-04214-8 | R00090.pdf |
| R00092 | B | INCLUIR | N | 2023 | Stridsland T. et al. | A hybrid approach to a more complete emissions inventory: a case study of Aarhus University | Carbon Management | 10.1080/17583004.2023.2275579 | R00092.pdf |
| R00104 | B | INCLUIR | N | 2025 | Wang X. et al. | A Life-Cycle Carbon Reduction Optimization Framework for Production Activity Systems: A Case Study on a University Campus | Systems | 10.3390/systems13050395 | R00104.pdf |
| R00114 | B | INCLUIR | N | 2023 | Quinlivan L. et al. | A Mixed-Methods Approach to Climate Action Planning | International Journal of Qualitative Methods | 10.1177/16094069221150107 | R00114.pdf |
| R00130 | B | INCLUIR | N | 2023 | Monzani C. et al. | A new approach for the hourly calculation of CO2 emission factors of the thermal energy production in District Heating Systems | 36th International Conference on Efficiency, Cost, Optimization, Simulation and Environmental Impact of Energy Systems, ECOS 2023 | 10.52202/069564-0266 | R00130.pdf |
| R00153 | B | INCLUIR | N | 2026 | Chaudhary B. et al. | A performative evaluation of 1.002 MWP grid-interactive rooftop PV power plant | Energy Conversion and Management | 10.1016/j.enconman.2026.121480 | R00153.pdf |
| R00160 | B | INCLUIR | N | 2025 | Rey-Hernández A. et al. | A Predictive Approach for Energy Efficiency and Emission Reduction in University Campuses | Applied Sciences (Switzerland) | 10.3390/app15179419 | R00160.pdf |
| R00191 | B | INCLUIR | N | 2024 | Aquino J. et al. | A Study on the Carbon Footprint of a Philippine Higher Education Institution using Streamlined Life Cycle Assessment | Chemical Engineering Transactions | 10.3303/cet24113008 | R00191.pdf |
| R00224 | B | INCLUIR | N | 2026 | Romão E.L. et al. | A university campus in Brazil and its carbon footprint aligned with sustainability actions | International Journal of Sustainability in Higher Education | 10.1108/ijshe-10-2024-0699 | R00224.pdf |
| R00235 | B | INCLUIR | N | 2026 | Liu J. et al. | Accounting carbon emission and proposals for their reduction at a university campus in China | Scientific Reports | 10.1038/s41598-025-23719-z | R00235.pdf |
| R00236 | B | INCLUIR | N | 2023 | Atolagbe U.K. et al. | Accounting of Carbon Footprint and Energy Consumption of Nile University in Nigeria: A detailed and Systematic Approach | 2023 2nd International Conference on Multidisciplinary Engineering and Applied Science, ICMEAS 2023 | 10.1109/icmeas58693.2023.10379409 | R00236.pdf |
| R00273 | B | INCLUIR | N | 2025 | Deda D. et al. | Advancing carbon footprint in higher education: an integrated assessment model | International Journal of Life Cycle Assessment | 10.1007/s11367-025-02514-y | R00273.pdf |
| R00280 | B | INCLUIR | N | 2026 | García Cabrera G. et al. | Aerobic and Energy-Recovery Treatment Processes of Sanitary Waste to Reduce End-of-Life Carbon Emissions | Recycling | 10.3390/recycling11030061 | R00280.pdf |
| R00291 | B | INCLUIR | N | 2025 | Rani M. et al. | AI Driven Modeling of Scope 3 Carbon Emissions for Sustainable University Transportation | ICoICC 2025 - 3rd International Conference on Intelligent and Cloud Computing | 10.1109/icoicc64033.2025.11052158 | R00291.pdf |
| R00304 | B | INCLUIR | N | 2025 | Chen Y. et al. | Air quality impacts of electricity purchase and air travel by organizations | Environmental Research Letters | 10.1088/1748-9326/ae21f9 | R00304.pdf |
| R00309 | B | INCLUIR | N | 2025 | Muntwiler S. et al. | All-scope emission reporting as an integral part of the expedition to net zero. Current state and challenges at ETH Zurich | GAIA - Ecological Perspectives for Science and Society | 10.14512/gaia.34.3.103 | R00309.pdf |
| R00333 | B | INCLUIR | N | 2024 | Lin X. et al. | An Empirical Analysis of Carbon Emissions in Higher Education Institutions: A Case Study of Zhejiang Ocean University Using Emission Factor Methodology | Sustainability (Switzerland) | 10.3390/su16219412 | R00333.pdf |
| R00351 | B | INCLUIR | N | 2024 | Cherukuri N.R. et al. | An insight into seasonal variations in food waste characteristics and associated carbon footprint management | Kuwait Journal of Science | 10.1016/j.kjs.2023.07.001 | R00351.pdf |
| R00353 | B | INCLUIR | N | 2024 | Goldfischer O. et al. | An integrated consumption and production framework for analysing institutional greenhouse gas mitigation potential | Renewable and Sustainable Energy Reviews | 10.1016/j.rser.2024.114792 | R00353.pdf |
| R00358 | B | INCLUIR | N | 2026 | Sah A.K. et al. | An Integrated LEAP–InVEST Framework for MRV-Aligned Carbon Neutrality Planning: A Case Study of National Dong Hwa University, Taiwan | Sustainability (Switzerland) | 10.3390/su18094522 | R00358.pdf |
| R00363 | B | INCLUIR | N | 2025 | Zhang P. et al. | An Interpretable Machine Learning-Based Framework for CO2 Emission Prediction and Optimization: A Case Study of a University Campus | Sustainability (Switzerland) | 10.3390/su172310432 | R00363.pdf |
| R00393 | B | INCLUIR | N | 2026 | Setiani V. et al. | Analysis of Carbon Emission Mitigation Potential from Solid Waste Management at Campus Environment | Jurnal Presipitasi | 10.14710/presipitasi.v23i2.459-472 | R00393.pdf |
| R00394 | B | INCLUIR | N | 2023 | Harusi N.M.R. et al. | Analysis of Carbon Footprint in Faculty of Mathematics and Natural Sciences (MIPA), University of Hasanuddin | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1272/1/012038 | R00394.pdf |
| R00402 | B | INCLUIR | S | 2022 | Zou J. et al. | Analysis of Main Factors on Evaluation and Selection of Wet Waste Disposal Modes: A Case Study of Universities in Shanghai, China | Sustainability (Switzerland) | 10.3390/su14095373 | R00402.pdf |
| R00418 | B | INCLUIR | N | 2022 | de Araújo J.S. | ANALYSIS OF THE PHOTOVOLTAIC ENERGY SYSTEM OF THE FEDERAL INSTITUTE OF CEARÁ – CAMPUS MARACANAÚ AND ITS COLLABORATION IN THE REDUCTION OF CO2 EMISSIONS; [ANÁLISE DO SISTEMA DE ENERGIA FOTOVOLTAICA DO INSTITUTO FEDERAL DO CEARÁ – CAMPUS MARACANAÚ E SUA COLABORAÇÃO NA REDUÇÃO DA EMISSÃO DE CO2] | Conexoes - Ciencia e Tecnologia | 10.21439/conexoes.v16i0.2168 | R00418.pdf |
| R00424 | B | INCLUIR | N | 2024 | Sharma K.V. et al. | Analytical Review of Carbon Footprinting at R V College of Engineering | 8th IEEE International Conference on Computational System and Information Technology for Sustainable Solutions, CSITSS 2024 | 10.1109/csitss64042.2024.10817025 | R00424.pdf |
| R00434 | B | INCLUIR | N | 2024 | Wang Y. et al. | Annual carbon emission calculation and green technology exploration of the green campus based on comprehensive energy | Journal of Physics: Conference Series | 10.1088/1742-6596/2826/1/012006 | R00434.pdf |
| R00435 | B | INCLUIR | N | 2022 | Amakom C.M. et al. | Annual Carbon Footprint From Local Electricity Generation in Federal University of Technology, Owerri, Imo State, Nigeria | Environmental Health Insights | 10.1177/11786302221136732 | R00435.pdf |
| R00444 | B | INCLUIR | N | 2026 | Abad S. et al. | Application of life cycle assessment for solid waste management at a higher education institution | Journal of Environmental Management | 10.1016/j.jenvman.2026.130338 | R00444.pdf |
| R00449 | B | INCLUIR | N | 2023 | Oblitas-Romero A.M. et al. | Application of the Greenhouse Gas Protocol (GHG Protocol) and the ISO 14064-1: 2006 standard for the estimation of the carbon footprint at the National University of Jaen in 2021; [Aplicación del Protocolo de Gases de Efecto Invernadero (GHG Protocol) y la Norma ISO 14064-1: 2006 para la estimación de la Huella de Carbono (HC) en la Universidad Nacional de Jaén en 2021] | DYNA (Colombia) | 10.15446/dyna.v90n226.106038 | R00449.pdf |
| R00451 | B | INCLUIR | N | 2026 | Guo Z. et al. | Application study on energy-saving operation control platform and strategies for district cooling systems | International Journal of Low-Carbon Technologies | 10.1093/ijlct/ctag003 | R00451.pdf |
| R00481 | B | INCLUIR | N | 2025 | Suksatit P. et al. | Assessing Carbon Footprint for Organization (CFO): Case Study of the Faculty of Environment, KU | EnvironmentAsia | 10.14456/ea.2025.30 | R00481.pdf |
| R00491 | B | INCLUIR | N | 2025 | Rani M. et al. | Assessing per capita carbon footprint in university campus: methodology and strategy implications for emissions reduction | Sadhana - Academy Proceedings in Engineering Sciences | 10.1007/s12046-025-02885-w | R00491.pdf |
| R00500 | B | INCLUIR | S | 2023 | Cano N. et al. | Assessing the carbon footprint of a Colombian University Campus using the UNE-ISO 14064–1 and WRI/WBCSD GHG Protocol Corporate Standard | Environmental Science and Pollution Research | 10.1007/s11356-022-22119-4 | R00500.pdf |
| R00502 | B | INCLUIR | N | 2025 | Ulusam Seçkiner S. et al. | Assessing the carbon footprint of Gaziantep University’s sporium building: A step towards environmental awareness and climate action in Türkiye | Environmental Research and Technology | 10.35208/ert.1472975 | R00502.pdf |
| R00510 | B | INCLUIR | N | 2022 | Kerem A. | Assessing the electricity energy efficiency of university campus exterior lighting system and proposing energy-saving strategies for carbon emission reduction | Microsystem Technologies | 10.1007/s00542-022-05268-x | R00510.pdf |
| R00513 | B | INCLUIR | N | 2025 | Dogruparmak, SÇ et al. | Assessing the environmental performance of a university campus using a life cycle assessment approach | ENVIRONMENT DEVELOPMENT AND SUSTAINABILITY | 10.1007/s10668-024-05730-y | R00513.pdf |
| R00530 | B | INCLUIR | S | 2025 | Elsayed W. et al. | Assessment and analysis of carbon footprint trends at AASTMT main campus (2018–2021): an approach toward a net-zero future | Euro-Mediterranean Journal for Environmental Integration | 10.1007/s41207-025-00852-9 | R00530.pdf |
| R00531 | B | INCLUIR | N | 2026 | Parnsai A. et al. | Assessment and development of greenhouse gas emissions management for non-technical academic faculties in Thai higher educational institutions using Monte Carlo-based uncertainty analysis | Carbon Management | 10.1080/17583004.2026.2657058 | R00531.pdf |
| R00539 | B | INCLUIR | N | 2023 | Sajjad A. et al. | Assessment of Carbon Footprint and Possible Interventions to Reduce its Impact at University of Balochistan, Quetta, Pakistan: The First Attempt | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1194/1/012019 | R00539.pdf |
| R00550 | B | INCLUIR | N | 2025 | Rasheduzzaman M. et al. | Assessment of Greenhouse Gas Emissions and Mitigation Strategies for a University in Bangladesh | IEEE Access | 10.1109/access.2025.3605517 | R00550.pdf |
| R00560 | B | INCLUIR | N | 2024 | Schiavon M. et al. | ASSESSMENT OF THE ENVIRONMENTAL PERFORMANCE OF HIGHER EDUCATION INSTITUTES: THE CASE OF ITALIAN UNIVERSITIES | WIT Transactions on Ecology and the Environment | 10.2495/sdp240781 | R00560.pdf |
| R00562 | B | INCLUIR | N | 2025 | González-Santana, RA et al. | Assessment of the Nutritional Composition and Environmental Impact of Menus Served in a University Cafeteria During an Academic Year | DIETETICS | 10.3390/dietetics4010002 | R00562.pdf |
| R00564 | B | INCLUIR | N | 2023 | Austin M.C. et al. | Assessment of the University Campus Metabolism due to Mobility and Outdoor Conditions: Survey and GIS-based Approach | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1194/1/012005 | R00564.pdf |
| R00585 | B | INCLUIR | N | 2026 | Çapaş M. et al. | Balancing Environmental Footprints and Nutritional Efficiency in University Canteen Menus: A Scenario-Based Life Cycle Assessment of Menu Architecture | Foods | 10.3390/foods15173079 | R00585.pdf |
| R00600 | B | INCLUIR | N | 2026 | Deda D. et al. | Beyond carbon: multi-criteria evaluation of environmental impact reduction alternatives in higher education institutions | International Journal of Life Cycle Assessment | 10.1007/s11367-026-02689-y | R00600.pdf |
| R00603 | B | INCLUIR | N | 2024 | Malik J.A. et al. | Beyond the Bin: An Extensive Analysis of the Waste Stream at UCSI University, Malaysia and Its Impact on Greenhouse Gas Emissions | 1st International Conference on Innovative Engineering Sciences and Technological Research, ICIESTR 2024 - Proceedings | 10.1109/iciestr60916.2024.10798136 | R00603.pdf |
| R00604 | B | INCLUIR | N | 2026 | Espinoza Pérez A.T. et al. | Beyond the menu: assessing the environmental and social impact of institutional meals | International Journal of Sustainability in Higher Education | 10.1108/ijshe-05-2025-0413 | R00604.pdf |
| R00667 | B | INCLUIR | N | 2026 | Likaj R. et al. | Building Green Campuses: A Framework for Sustainable Higher Education | Lecture Notes in Civil Engineering | 10.1007/978-3-032-34930-9_89 | R00667.pdf |
| R00674 | B | INCLUIR | N | 2025 | Jirakitpuwapat W. et al. | Business Intelligence System for Management of Academic Organization’s Carbon Dioxide Emission | E3S Web of Conferences | 10.1051/e3sconf/202567901019 | R00674.pdf |
| R00681 | B | INCLUIR | S | 2025 | Zhu L. et al. | Campus building carbon emission estimation and scenario analysis: A case study of Nankai university | Journal of Cleaner Production | 10.1016/j.jclepro.2025.145931 | R00681.pdf |
| R00699 | B | INCLUIR | N | 2025 | Pattanawiwattanaporn W. et al. | CARBON BALANCE ATTRIBUTION AND STORAGE IN KHON KAEN UNIVERSITY, THAILAND | International Journal of GEOMATE | 10.21660/2025.134.g13322 | R00699.pdf |
| R00708 | B | INCLUIR | N | 2025 | Sánchez-Balseca J. et al. | Carbon dioxide emissions analysis from mandatory transportation of members of the university | Latin American Transport Studies | 10.1016/j.latran.2025.100038 | R00708.pdf |
| R00711 | B | INCLUIR | N | 2025 | Li L. et al. | Carbon emission accounting and carbon neutrality strategies at universities: A case study from Guangzhou, China | Building and Environment | 10.1016/j.buildenv.2025.113210 | R00711.pdf |
| R00713 | B | INCLUIR | N | 2026 | Lin K. et al. | Carbon Emission Assessment and Reduction Pathways of Teaching and Research Equipment in Application-Oriented University in China Based on Life-Cycle Analysis | Sustainability (Switzerland) | 10.3390/su18031446 | R00713.pdf |
| R00714 | B | INCLUIR | N | 2025 | Rani M. et al. | Carbon Emission Benchmarking in University Campus: Strategic Development Toward Net Zero Transition | SSRG International Journal of Civil Engineering | 10.14445/23488352/ijce-v12i6p115 | R00714.pdf |
| R00718 | B | INCLUIR | N | 2024 | Zekefli K. et al. | Carbon Emission from Transportation in Higher Learning Institutions: A Case Study at Universiti Tun Hussein Onn Malaysia | Pertanika Journal of Science and Technology | 10.47836/pjst.32.6.20 | R00718.pdf |
| R00719 | B | INCLUIR | N | 2025 | Zhou Z. et al. | Carbon Emission Measurement and Low-Carbon Path in the Operation Phase of Higher Education Teaching Buildings | Advances in Transdisciplinary Engineering | 10.3233/atde251327 | R00719.pdf |
| R00727 | B | INCLUIR | N | 2025 | Narváez-Romo B. et al. | Carbon emission reductions in the University of São Paulo's transportation sector using hydrogen-powered vehicles | International Journal of Hydrogen Energy | 10.1016/j.ijhydene.2024.08.387 | R00727.pdf |
| R00731 | B | INCLUIR | N | 2025 | Yang C. et al. | Carbon emissions accounting and uncertainty analysis in campus settings: A case study of a university in Sichuan, China | PLOS One | 10.1371/journal.pone.0321216 | R00731.pdf |
| R00733 | B | INCLUIR | N | 2025 | Liu Y. et al. | Carbon emissions characteristics and carbon reduction potential analysis of university building in the hot and humid regions: A case study of a university in Guilin city | Journal of Building Engineering | 10.1016/j.jobe.2025.112949 | R00733.pdf |
| R00741 | B | INCLUIR | N | 2026 | Maçin K.E. et al. | Carbon footprint and decarbonization of university buildings: Operational and embodied emissions at Istanbul technical university | Building and Environment | 10.1016/j.buildenv.2025.114047 | R00741.pdf |
| R00744 | B | INCLUIR | N | 2024 | Estevez-Torres A. et al. | Carbon footprint and mitigation strategies of three chemistry laboratories | Green Chemistry | 10.1039/d3gc03668e | R00744.pdf |
| R00746 | B | INCLUIR | S | 2023 | Adeyeye D. et al. | Carbon footprint assessment and mitigation scenarios: a benchmark model for GHG indicator in a Nigerian University | Environment, Development and Sustainability | 10.1007/s10668-021-02098-1 | R00746.pdf |
| R00748 | B | INCLUIR | S | 2026 | Türle İ. et al. | Carbon footprint assessment and reduction strategies of a university campus in Turkey | Carbon Management | 10.1080/17583004.2025.2605344 | R00748.pdf |
| R00749 | B | INCLUIR | N | 2024 | Kamel M.M. et al. | Carbon Footprint Assessment for Higher Educational Institutions: A Case Study | 2024 International Telecommunications Conference, ITC-Egypt 2024 | 10.1109/itc-egypt61547.2024.10620548 | R00749.pdf |
| R00750 | B | INCLUIR | S | 2026 | Morales O. et al. | Carbon footprint assessment for university campuses using corporate accounting and reporting standard protocol | Global Journal of Environmental Science and Management | 10.22034/gjesm.2026.02.08 | R00750.pdf |
| R00752 | B | INCLUIR | N | 2025 | Alelweet O. | Carbon Footprint Assessment Initiative and Trees Role in Reducing Emissions | Advances in Environmental and Engineering Research | 10.21926/aeer.2501009 | R00752.pdf |
| R00753 | B | INCLUIR | N | 2026 | Manish K.L. et al. | Carbon Footprint Assessment of GKVK Campus: A Comprehensive GHG Inventory based on IPCC and GHG Protocol Guidelines | Plant Science Today | 10.14719/pst.10841 | R00753.pdf |
| R00756 | B | INCLUIR | N | 2022 | Samara F. et al. | Carbon Footprint at a United Arab Emirates University: GHG Protocol | Sustainability (Switzerland) | 10.3390/su14052522 | R00756.pdf |
| R00757 | B | INCLUIR | N | 2023 | Kiehle J. et al. | Carbon footprint at institutions of higher education: The case of the University of Oulu | Journal of Environmental Management | 10.1016/j.jenvman.2022.117056 | R00757.pdf |
| R00758 | B | INCLUIR | N | 2025 | Vega M. et al. | Carbon Footprint at the National University of Rosario, Argentina: Comparison of 2019 and 2022 Data | Inzynieria Mineralna | 10.29227/im-2025-02-02-104 | R00758.pdf |
| R00763 | B | INCLUIR | N | 2024 | Vega, M et al. | Carbon Footprint Estimation at the National University of Rosario, Argentina: Evaluation and Perspective | WORLD SUMMIT: CIVIL ENGINEERING-ARCHITECTURE-URBAN PLANNING CONGRESS, CAUSUMMIT 2024 | 10.3897/ap.7.e0357 | R00763.pdf |
| R00765 | B | INCLUIR | N | 2023 | Rocha T.D.A. et al. | Carbon footprint in an educational institution and compensation potential in urban forests | Environmental Development | 10.1016/j.envdev.2023.100860 | R00765.pdf |
| R00769 | B | INCLUIR | N | 2026 | Ghazali M.S.M. et al. | Carbon Footprint of Food Waste for Campus Sustainability: Insights from UniKL MICET | Jurnal Kejuruteraan | 10.17576/jkukm-2026-38(5)-01 | R00769.pdf |
| R00770 | B | INCLUIR | N | 2022 | Vrachni A. et al. | Carbon Footprint of the University of Patras in Greece: Evaluating Environmental Culture and Campus’ Energy Management towards 2030 | Pollutants | 10.3390/pollutants2030024 | R00770.pdf |
| R00772 | B | INCLUIR | N | 2023 | Hajjarianti P. et al. | Carbon Footprint of Universitas Airlangga Before and During the Covid-19 Pandemic | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20835 | R00772.pdf |
| R00774 | B | INCLUIR | N | 2026 | Woszczek A. et al. | Carbon footprint of university commuters: Commuting patterns and emission reduction strategies at LUT University, Finland | Sustainable Futures | 10.1016/j.sftr.2026.101799 | R00774.pdf |
| R00776 | B | INCLUIR | S | 2024 | Prasara-A J. et al. | Carbon Footprint Reduction Measures for a Higher Educational Institution: Lessons Learned from COVID-19 Pandemic | Chemical Engineering Transactions | 10.3303/cet24111112 | R00776.pdf |
| R00777 | B | INCLUIR | N | 2022 | Helmers E. et al. | Carbon Footprinting of Universities Worldwide Part II: First Quantification of Complete Embodied Impacts of Two Campuses in Germany and Singapore | Sustainability (Switzerland) | 10.3390/su14073865 | R00777.pdf |
| R00779 | B | INCLUIR | N | 2024 | Bschaden A. et al. | Carbon footprints on the menu: Exploring consumer choices and perceptions across real-world gastronomic settings. | Journal of Cleaner Production | 10.1016/j.jclepro.2024.142773 | R00779.pdf |
| R00786 | B | INCLUIR | N | 2024 | Petchchedchoo P. et al. | Carbon Neutral University: A Case Study from Thailand | Proceedings of the 2024 International Conference on Sustainable Energy: Energy Transition and Net-Zero Climate Future, ICUE 2024 | 10.1109/icue63019.2024.10795565 | R00786.pdf |
| R00788 | B | INCLUIR | N | 2026 | Zhu B. et al. | Carbon peak scenario prediction in universities: Policy intensity and key strategies in China | Renewable Energy | 10.1016/j.renene.2025.124380 | R00788.pdf |
| R00827 | B | INCLUIR | N | 2023 | Ambariyanto et al. | Challenge and Innovation in Building the Green and Sustainable Transportation System at Universitas Diponegoro | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1194/1/012012 | R00827.pdf |
| R00843 | B | INCLUIR | N | 2023 | Roy Barman D. et al. | Characterization of Food Waste in An Educational Institute and Energy Recovery Possibilities | Journal of The Institution of Engineers (India): Series B | 10.1007/s40031-023-00941-9 | R00843.pdf |
| R00875 | B | INCLUIR | N | 2022 | Ardalı Y. et al. | Climate Change Adaptation and Integrated Waste Management in the time of Pandemic in Ondokuz Mayıs University | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15521 | R00875.pdf |
| R00949 | B | INCLUIR | N | 2026 | Darapanit W. et al. | Comparative carbon mitigation assessment of rooftop PV, HVAC efficiency, and fleet electrification in a university campus | Environment and Water Engineering | 10.22034/ewe.2026.588070.2131 | R00949.pdf |
| R00959 | B | INCLUIR | S | 2024 | Jiao Y. et al. | Comparative study of development scenarios to decipher carbon emissions of new/old campuses in China with urban building energy model: A case study of Southeast University | Building Simulation | 10.1007/s12273-024-1171-0 | R00959.pdf |
| R00963 | B | INCLUIR | N | 2026 | Abad S. et al. | Comparing methods for estimating scope 3 waste emissions: a university case study | Environmental Research Communications | 10.1088/2515-7620/ae807c | R00963.pdf |
| R00966 | B | INCLUIR | N | 2024 | Lewis-Brown E. et al. | Comparison of carbon management and emissions of universities that did and did not adopt voluntary carbon offsets | Climate Policy | 10.1080/14693062.2023.2268070 | R00966.pdf |
| R00967 | B | INCLUIR | N | 2024 | Farooq A.S. et al. | Comparison of current and proposed travel modes for students considering travelling and sustainable indicators | Discover Sustainability | 10.1007/s43621-024-00605-8 | R00967.pdf |
| R00973 | B | INCLUIR | N | 2026 | Gungor A. et al. | Comparison of theoretical and actual energy consumption of university campus buildings: a case study at Muş Alparslan University | Journal of Thermal Analysis and Calorimetry | 10.1007/s10973-026-16243-3 | R00973.pdf |
| R01003 | B | INCLUIR | N | 2024 | Massin T. et al. | Connecting modernist university campuses and their cities. From current mobility patterns to sustainable mobility scenarios for the university of Buenos Aires campus, Argentina | Journal of Urbanism | 10.1080/17549175.2024.2408492 | R01003.pdf |
| R01027 | B | INCLUIR | N | 2023 | Kumdokrub T. et al. | Cornell Campus Metabolism and Circular Economy: Energy, Food Waste, and Construction Materials | Chemical Engineering Transactions | 10.3303/cet23103015 | R01027.pdf |
| R01028 | B | INCLUIR | N | 2023 | Kumdokrub T. et al. | Cornell university campus metabolism and circular economy using a living laboratory approach to study major resource and material flows | Journal of Cleaner Production | 10.1016/j.jclepro.2023.138469 | R01028.pdf |
| R01045 | B | INCLUIR | N | 2022 | Sun L. et al. | COVID-19 impact on an academic Institution's greenhouse gas inventory: The case of Cornell University | Journal of Cleaner Production | 10.1016/j.jclepro.2022.132440 | R01045.pdf |
| R01096 | B | INCLUIR | N | 2026 | Abdul Qadir S. et al. | Decarbonising campus transportation through electric bus fleet electrification: resource and environmental implications | Energy Conversion and Management: X | 10.1016/j.ecmx.2026.101981 | R01096.pdf |
| R01100 | B | INCLUIR | N | 2022 | Chaplin G. et al. | Decarbonising Universities: Case Study of the University of Exeter’s Green Strategy Plans Based on Analysing Its Energy Demand in 2012–2020 | Sustainability (Switzerland) | 10.3390/su14074085 | R01100.pdf |
| R01112 | B | INCLUIR | N | 2024 | Maçin K.E. et al. | Decarbonizing university campuses: A business model for food waste management at Istanbul Technical University (İTÜ) Ayazağa Campus, Turkey | Environmental Progress and Sustainable Energy | 10.1002/ep.14316 | R01112.pdf |
| R01153 | B | INCLUIR | N | 2024 | Sitepu R. et al. | Design and implementation of 232.2 KWp rooftop on grid solar power plant | E3S Web of Conferences | 10.1051/e3sconf/202447503005 | R01153.pdf |
| R01189 | B | INCLUIR | N | 2022 | Dimri A. et al. | Design Optimisation of Wind- PV-Microhydro-Multi-Energy Storage System for a Net-zero: Campus Case of University of Aberdeen Old Aberdeen Campus | 2022 7th International Conference on Environment Friendly Energies and Applications: Renewable and Sustainable Energy Systems, Hybrid Transportation Systems, Energy Transition, and Energy Security, EFEA 2022 - Proceedings | 10.1109/efea56675.2022.10063807 | R01189.pdf |
| R01193 | B | INCLUIR | N | 2023 | Azab I.A. et al. | Design, Installation, and Performance Monitoring of a 105 kWp Rooftop Solar PV System | Journal of Advanced Research in Fluid Mechanics and Thermal Sciences | 10.37934/arfmts.111.2.1642 | R01193.pdf |
| R01197 | B | INCLUIR | N | 2022 | Charles M. et al. | Designing Climate Action and Regulations for sustainaBility (DCARB): Framework and campus application | Journal of Cleaner Production | 10.1016/j.jclepro.2022.131690 | R01197.pdf |
| R01212 | B | INCLUIR | N | 2023 | Tirink S. et al. | Determination of Carbon Footprint at Institutions of Higher Education: The Case of the Iğdır University; [Yükseköğretim Kurumlarında Karbon Ayak İzinin Belirlenmesi: Iğdır Üniversitesi Örneği] | Journal of the Institute of Science and Technology | 10.21597/jist.1387681 | R01212.pdf |
| R01223 | B | INCLUIR | N | 2026 | Child M. et al. | Developing appropriate climate actions related to business travel at a Finnish university | International Journal of Sustainability in Higher Education | 10.1108/ijshe-06-2025-0544 | R01223.pdf |
| R01229 | B | INCLUIR | N | 2025 | Irankhah K. et al. | Developing optimal sustainable menus: a guide based on university menus in Tehran Province | BMC Public Health | 10.1186/s12889-025-24664-2 | R01229.pdf |
| R01254 | B | INCLUIR | N | 2023 | Infante J.A.R. et al. | Development of Energy Efficiency Activities at El Bosque University to Contribute to Climate Change | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20484 | R01254.pdf |
| R01276 | B | INCLUIR | N | 2026 | Surjandari I. et al. | Digital carbon footprint assessment of Universitas Indonesia data center based on the GHG protocol | Discover Sustainability | 10.1007/s43621-026-03522-0 | R01276.pdf |
| R01304 | B | INCLUIR | N | 2025 | Flynn A.N. et al. | Dish swap across a weekly menu can deliver health and sustainability gains | Nature Food | 10.1038/s43016-025-01218-8 | R01304.pdf |
| R01311 | B | INCLUIR | N | 2022 | Lohmann P.M. et al. | Do carbon footprint labels promote climatarian diets? Evidence from a large-scale field experiment | Journal of Environmental Economics and Management | 10.1016/j.jeem.2022.102693 | R01311.pdf |
| R01340 | B | INCLUIR | N | 2024 | Helmers E. | Do’s and Don’ts in Climate Impact Assessment of University Campuses: Towards Responsible, Transparent and Comprehensive Reporting ‡ | Sustainability (Switzerland) | 10.3390/su16219320 | R01340.pdf |
| R01347 | B | INCLUIR | N | 2025 | Voghouei H. et al. | Driving sustainability in universities through carbon footprint analysis | Environmental Science and Pollution Research | 10.1007/s11356-025-36907-1 | R01347.pdf |
| R01378 | B | INCLUIR | N | 2024 | Patil G.N. et al. | Eco-Friendly Energy Efficient Classrooms and Sustainable Campus Strategies: A Case Study on Energy Management and Carbon Footprint Reduction | International Journal of Energy Economics and Policy | 10.32479/ijeep.15712 | R01378.pdf |
| R01403 | B | INCLUIR | N | 2025 | Akbulut A. et al. | Economic Efficiency of Renewable Energy Investments in Photovoltaic Projects: A Regression Analysis | Energies | 10.3390/en18143869 | R01403.pdf |
| R01419 | B | INCLUIR | N | 2026 | Kamthe M.A. et al. | ECOTRACK: An AI-Based Carbon Emission Tracking and Prediction System | Proceedings - IEEE Madhya Pradesh Section Conference, MPCON 2026 | 10.1109/mpcon69668.2026.11508568 | R01419.pdf |
| R01459 | B | INCLUIR | N | 2024 | Sun X. et al. | Effects of environmental and nutritional labels on the dietary choices of consumers: Evidence from China | Environmental Impact Assessment Review | 10.1016/j.eiar.2023.107407 | R01459.pdf |
| R01479 | B | INCLUIR | N | 2026 | Aydin, H et al. | Electricity Consumption Carbon Footprint Analysis at Necmettin Erbakan University: Impacts of Photovoltaic Systems, Energy Storage, and Life Cycle Assessment | JOURNAL OF POLYTECHNIC-POLITEKNIK DERGISI | 10.2339/politeknik.1749759 | R01479.pdf |
| R01498 | B | INCLUIR | N | 2025 | Kuzia M. et al. | EMPLOYEE MOBILITY AND CORPORATE CARBON FOOTPRINT: A CASE STUDY AT GDYNIA MARITIME UNIVERSITY; [MOBILNOŚĆ PRACOWNIKÓW A ŚLAD WĘGLOWY PRZEDSIĘBIORSTWA: STUDIUM PRZYPADKU NA UNIWERSYTECIE MORSKIM W GDYNI] | Economics and Environment | 10.34659/eis.2025.95.4.1159 | R01498.pdf |
| R01513 | B | INCLUIR | N | 2025 | Yesildemir O. | Energy and Nutritional Content of Lunch Menus in Turkish Universities: The Impact on Ecological Footprint | Food Science and Nutrition | 10.1002/fsn3.70149 | R01513.pdf |
| R01516 | B | INCLUIR | N | 2022 | Boharb A. et al. | Energy audit method applied to tertiary buildings: Case study of a University campus | AIMS Energy | 10.3934/energy.2022025 | R01516.pdf |
| R01530 | B | INCLUIR | N | 2023 | Eskander S.M.S.U. et al. | Energy efficiency and CO2 emissions: evidence from the UK universities | Applied Economics | 10.1080/00036846.2022.2130872 | R01530.pdf |
| R01531 | B | INCLUIR | S | 2025 | Mannheim V. et al. | Energy Efficiency and Decarbonization Resulting from the Transition to Virtual Space | Energies | 10.3390/en18051206 | R01531.pdf |
| R01538 | B | INCLUIR | N | 2025 | Benger F.A. et al. | ENERGY IMPACT OF LIGHTING SYSTEM REPLACEMENT IN A PUBLIC EDUCATION INSTITUTION | Journal of Engineering and Technology for Industrial Applications | 10.5935/jetia.v11i53.1577 | R01538.pdf |
| R01539 | B | DUVIDA | N | 2024 | da Silva Pinto G.V. et al. | ENERGY INNOVATION AND SUSTAINABILITY ON CAMPUS: IMPLEMENTATION OF A BIOGAS SYSTEM AT IFBA SALVADOR; [INOVAÇÃO ENERGÉTICA E SUSTENTABILIDADE: IMPLEMENTAÇÃO DE UM SISTEMA DE BIOGÁS NO INSTITUTO FEDERAL DA BAHIA(IFBA), CAMPUS SALVADOR] | Revista de Gestao Social e Ambiental | 10.24857/rgsa.v18n4-085 | R01539.pdf |
| R01546 | B | INCLUIR | N | 2026 | Szeląg-Sikora A. et al. | Energy Performance Contracting for Solar PV in the Public Sector: Performance and Carbon Mitigation | Energies | 10.3390/en19112529 | R01546.pdf |
| R01553 | B | DUVIDA | S | 2023 | Ouhammou B. et al. | Energy saving potential diagnosis for Moroccan university campuses | AIMS Energy | 10.3934/energy.2023030 | R01553.pdf |
| R01558 | B | INCLUIR | N | 2025 | Hölbling S. et al. | Energy use and carbon emissions in high-performance computing: A case study for universities and reduction strategies | Cleaner Environmental Systems | 10.1016/j.cesys.2025.100332 | R01558.pdf |
| R01564 | B | INCLUIR | N | 2023 | Li H. et al. | Energy-Carbon-Behavior Nexus: A Campus Case | Proceedings - 2023 Panda Forum on Power and Energy, PandaFPE 2023 | 10.1109/pandafpe57779.2023.10141191 | R01564.pdf |
| R01607 | B | INCLUIR | N | 2026 | Thanajiranthorn C. et al. | Enhancing sustainable development with an intelligent vehicle detection system for a green university | MethodsX | 10.1016/j.mex.2026.104024 | R01607.pdf |
| R01620 | B | INCLUIR | N | 2025 | Tan Y.H. et al. | Environmental and economic impact assessment of single-use laboratory plastic waste: A case study | Cleaner Waste Systems | 10.1016/j.clwas.2025.100389 | R01620.pdf |
| R01634 | B | INCLUIR | N | 2023 | Jin L. et al. | Environmental constrained medium-term energy planning: The case study of an Italian university campus as a multi-carrier local energy community | Energy Conversion and Management | 10.1016/j.enconman.2023.116701 | R01634.pdf |
| R01648 | B | INCLUIR | N | 2022 | Jaglan A.K. et al. | Environmental Impact Evaluation of University Integrated Waste Management System in India Using Life Cycle Analysis | Sustainability (Switzerland) | 10.3390/su14148361 | R01648.pdf |
| R01662 | B | INCLUIR | N | 2025 | Riani Salyati A. et al. | Environmental Life Cycle Assessment (E-LCA) of Black Soldier Fly Larvae ( Hermetia illucens) Based Food Waste Processing on Campus | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1489/1/012058 | R01662.pdf |
| R01663 | B | INCLUIR | N | 2024 | Asadollahfardi, G et al. | Environmental Life Cycle Assessment of University Campus in Operation Phase, a Case Study of Kharazmi University in Iran | PROCESS INTEGRATION AND OPTIMIZATION FOR SUSTAINABILITY | 10.1007/s41660-024-00411-9 | R01663.pdf |
| R01689 | B | INCLUIR | N | 2025 | Admas M.M. et al. | Estimating the carbon footprint of Ethiopian higher education institutions: A case study of Debre Markos University | Results in Engineering | 10.1016/j.rineng.2025.104911 | R01689.pdf |
| R01693 | B | INCLUIR | N | 2025 | Prados, L et al. | Estimation of Carbon Footprint in facilities of the Faculty of Forestry Sciences, National University of Santiago del Estero | ESTUDIOS DEL HABITAT | 10.24215/24226483e155 | R01693.pdf |
| R01695 | B | INCLUIR | N | 2023 | Rajendran Ezhilkumar M. et al. | Estimation of Carbon Footprint Pattern at Nile University of Nigeria: A Technical Campus in Nigeria | E3S Web of Conferences | 10.1051/e3sconf/202345503014 | R01695.pdf |
| R01700 | B | INCLUIR | N | 2025 | Fani W.M.N. et al. | ESTIMATION OF THE CARBON FOOTPRINT OF CAMPUS ACTIVITIES AT THE FACULTY OF SCIENCE AND TECHNOLOGY, UNIVERSITAS JAMBI, AFTER THE COVID19 PANDEMIC | Jurnal Kesehatan Lingkungan | 10.20473/jkl.v17i2.2025.146-158 | R01700.pdf |
| R01717 | B | INCLUIR | N | 2024 | Bertoldo J. et al. | Evaluating Food Procurement against the EAT-Lancet Planetary Health Diet in a Sample of U.S. Universities | International Journal of Environmental Research and Public Health | 10.3390/ijerph21070945 | R01717.pdf |
| R01720 | B | INCLUIR | N | 2026 | Cicco I.A. et al. | Evaluating progress on the University of Pittsburgh’s climate action plan through robust GHG inventory data on building emissions | International Journal of Sustainability in Higher Education | 10.1108/ijshe-03-2025-0239 | R01720.pdf |
| R01745 | B | INCLUIR | N | 2024 | Thanatrakolsri P. et al. | Evaluation of Greenhouse Gas Emissions and Mitigation Measures at Thammasat University’s Lampang Campus in Thailand | Environmental Health Insights | 10.1177/11786302241253589 | R01745.pdf |
| R01747 | B | INCLUIR | N | 2026 | An T.H. et al. | Evaluation of material and environmental price through material recycling of waste collected at the University of Seoul | Energy and Environment | 10.1177/0958305x251315404 | R01747.pdf |
| R01757 | B | INCLUIR | N | 2022 | Gyarmati L. | Evaluation of the carbon footprint of the Study and Information Centre of the University of Szeged | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15511 | R01757.pdf |
| R01777 | B | INCLUIR | N | 2024 | Bal H. et al. | Exergy-Based analysis of CO2e reduction by campus solar energy installation for sustainability improvement | E3S Web of Conferences | 10.1051/e3sconf/202454502004 | R01777.pdf |
| R01783 | B | INCLUIR | N | 2024 | Abd Elsadek E.M. et al. | Experimental and Techno-Economic Analysis of Solar PV System for Sustainable Building and Greenhouse Gas Emission Mitigation in Harsh Climate: A Case Study of Aswan Educational Building | Sustainability (Switzerland) | 10.3390/su16135315 | R01783.pdf |
| R01812 | B | INCLUIR | N | 2025 | Wang Y. et al. | Exploratory Research on Carbon Emission Accounting and Reduction Strategies for University Campuses in Severe Cold Zones of China | Buildings | 10.3390/buildings15060856 | R01812.pdf |
| R01820 | B | INCLUIR | N | 2026 | Syah N. et al. | Exploring Energy Efficiency and User Attitudes toward Green Energy Implementation in University Buildings | International Journal of Environment, Engineering and Education | 10.55151/ijeedu.v8i1.362 | R01820.pdf |
| R01876 | B | INCLUIR | N | 2024 | Gjoka K. et al. | Fifth-generation district heating and cooling: Opportunities and implementation challenges in a mild climate | Energy | 10.1016/j.energy.2023.129525 | R01876.pdf |
| R01895 | B | INCLUIR | N | 2022 | Qian L. et al. | Food waste and associated carbon footprint: evidence from Chinese universities | Ecosystem Health and Sustainability | 10.1080/20964129.2022.2130094 | R01895.pdf |
| R01902 | B | INCLUIR | N | 2023 | Dukes E. et al. | Footprints in Action: How UVA Is Managing Its Sustainability Stewardship | Sustainability and climate change | 10.1089/scc.2022.0067 | R01902.pdf |
| R01905 | B | INCLUIR | S | 2026 | Mafimisebi B.I. et al. | Forecasting energy use and calculating carbon emissions of higher education buildings with COVID-19 lockdown effect | Energy Efficiency | 10.1007/s12053-026-10433-6 | R01905.pdf |
| R01925 | B | INCLUIR | N | 2025 | Moldovan R.-P. et al. | From assessment to action: A strategic approach to carbon management for climate neutrality in higher education | Sustainable Futures | 10.1016/j.sftr.2025.101354 | R01925.pdf |
| R01965 | B | INCLUIR | S | 2025 | Şener Fidan F. | Fuzzy Logic–Enhanced PMC Index for Assessing Policies for Decarbonization in Higher Education: Evidence from a Public University | Sustainability (Switzerland) | 10.3390/su17198966 | R01965.pdf |
| R01980 | B | INCLUIR | N | 2022 | Guerrero-Lucendo A. et al. | General Mapping of the Environmental Performance in Climate Change Mitigation of Spanish Universities through a Standardized Carbon Footprint Calculation Tool | International Journal of Environmental Research and Public Health | 10.3390/ijerph191710964 | R01980.pdf |
| R01992 | B | INCLUIR | N | 2023 | Cedillo, LC et al. | GHG Emission Accounting and Reduction Strategies in the Academic Sector: A Case Study in Mexico | SUSTAINABILITY | 10.3390/su15129745 | R01992.pdf |
| R01993 | B | INCLUIR | N | 2023 | Milagre J.C. et al. | GHG emissions and removals of a federal institute campus from Brazil; [Emissões e remoções de GEE no campus de um instituto federal no Brasil] | Scientia Forestalis/Forest Sciences | 10.18671/scifor.v51.09 | R01993.pdf |
| R02001 | B | INCLUIR | N | 2026 | Lee S. | Governing Campus Waste: Institutional and Behavioral Pathways to Sustainability in Korean Universities | Sustainable Development | 10.1002/sd.70802 | R02001.pdf |
| R02026 | B | INCLUIR | N | 2023 | Beloev H.I. et al. | Green Energy Potential in University Building’s Roofs, Assessed Through the Possibility for Installation of Commercial Photovoltaic Systems | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1128/1/012005 | R02026.pdf |
| R02049 | B | INCLUIR | N | 2026 | Briciu V.-A. et al. | Greener Websites: A Digital Carbon Footprint Audit of Higher Education Homepages Across the UNITA Alliance | Sustainability (Switzerland) | 10.3390/su18178941 | R02049.pdf |
| R02050 | B | INCLUIR | N | 2025 | Saguansub V. et al. | Greenhouse Gas (GHG) Assessment and Its Mitigation Measurements by Stakeholders' Perception towards Low Carbon University | Future Cities and Environment | 10.70917/fce-2025-012 | R02050.pdf |
| R02051 | B | INCLUIR | N | 2025 | McNamara B. et al. | Greenhouse gas accounting for investment portfolios: quantifying financed emissions at a public research university | Carbon Management | 10.1080/17583004.2025.2473916 | R02051.pdf |
| R02056 | B | INCLUIR | N | 2025 | Tsai S.-Y. et al. | Greenhouse Gas Emissions and Mitigation Strategies in Universities Under ISO 14064-1: Lessons for Global Higher Education Sustainability | Sustainability (Switzerland) | 10.3390/su17219462 | R02056.pdf |
| R02060 | B | INCLUIR | N | 2022 | Bautista J. et al. | Greenhouse Gas Emissions in Higher Education Institutions; [Emisiones de Gases de Efecto Invernadero en las Instituciones de Educacion Superior1] | Produccion y Limpia | 10.22507/pml.v17n1a10 | R02060.pdf |
| R02062 | B | INCLUIR | N | 2025 | Gálvez-Campos B. et al. | Greenhouse gas emissions of a university campus in Guatemala: Foundations for a carbon-neutral footprint by 2040; [EMISIONES DE GASES DE EFECTO INVERNADERO EN UN CAMPUS UNIVERSITARIO DE GUATEMALA: BASES PARA UNA HUELLA DE CARBONO NEUTRAL A 2040] | Revista Internacional de Contaminacion Ambiental | 10.20937/rica.55235 | R02062.pdf |
| R02089 | B | INCLUIR | N | 2022 | Meisterling K. et al. | Healthy beverage intiatives: A case study of scenarios for optimizing their environmental benefits on a university campus | Cleaner and Responsible Consumption | 10.1016/j.clrc.2022.100049 | R02089.pdf |
| R02096 | B | INCLUIR | S | 2024 | Bagutti R. et al. | High altitude dilemmas: assessing academic air travel reduction measures by comparing reduction potential and willingness | Environmental Research Communications | 10.1088/2515-7620/ad8414 | R02096.pdf |
| R02104 | B | INCLUIR | N | 2026 | Neto B. et al. | Higher education settings menus have low compliance with the Mediterranean Diet and high carbon and water footprint: a case study from Portugal, Croatia and Turkey | International Journal of Gastronomy and Food Science | 10.1016/j.ijgfs.2025.101380 | R02104.pdf |
| R02141 | B | INCLUIR | S | 2023 | Battistini R. et al. | How to Assess the Carbon Footprint of a Large University? The Case Study of University of Bologna’s Multicampus Organization | Energies | 10.3390/en16010166 | R02141.pdf |
| R02146 | B | INCLUIR | S | 2026 | Roată I. et al. | Hybrid Education Management and Ecological Sustainability in Postgraduate Psychopedagogical Training: Perceptions Regarding the Quality of the Teaching Act and the Reduction in the Carbon Footprint | Education Sciences | 10.3390/educsci16081342 | R02146.pdf |
| R02149 | B | INCLUIR | N | 2026 | Kelemen M. et al. | Hybrid Model for Assessing the Carbon Footprint in Pilot Training | Applied Sciences (Switzerland) | 10.3390/app16084041 | R02149.pdf |
| R02183 | B | INCLUIR | N | 2023 | Danish F. et al. | Impact Assesment of Microgrid Towards Achieving Carbon Neutrality: A Case Study | 2023 International Conference on Power, Instrumentation, Energy and Control, PIECON 2023 | 10.1109/piecon56912.2023.10085800 | R02183.pdf |
| R02193 | B | INCLUIR | N | 2024 | Handayani D. et al. | IMPACT OF GREEN CAMPUS TRANSPORTATION PROGRAMS ON EMISSION REDUCTION TARGET 2030 | ASEAN Engineering Journal | 10.11113/aej.v14.20551 | R02193.pdf |
| R02194 | B | INCLUIR | N | 2026 | Narro-Altamirano U. et al. | IMPACT OF GREEN TECHNOLOGY IMPLEMENTATION IN UNIVERSITY INFRASTRUCTURE LIGHTING SYSTEMS; [IMPACTUL IMPLEMENTĂRII TEHNOLOGIILOR VERZI ÎN SISTEMELE DE ILUMINARE ALE INFRASTRUCTURII UNIVERSITARE] | Energy Environment Efficiency Resources Globalization | 10.37410/emerg.2026.2.07 | R02194.pdf |
| R02210 | B | INCLUIR | S | 2022 | Cortes A. et al. | Impact of the COVID-19 pandemic on the carbon footprint of a Philippine university | Environmental Research: Infrastructure and Sustainability | 10.1088/2634-4505/acaa52 | R02210.pdf |
| R02213 | B | INCLUIR | S | 2022 | Heller R.F. et al. | Impact on carbon emissions of online study for a cohort of overseas students: A retrospective cohort study | F1000Research | 10.12688/f1000research.55156.5 | R02213.pdf |
| R02214 | B | INCLUIR | S | 2022 | Maués L.M.F. et al. | Impact on Education and Ecological Footprint as a Consequence of SARS-CoV-2 in the Perception of the Quality of Teaching Engineering Students in the Brazilian Amazon | Sustainability (Switzerland) | 10.3390/su14169891 | R02214.pdf |
| R02324 | B | INCLUIR | N | 2025 | Paredes-Guerrero K. et al. | Institutional Carbon Footprint Assessment to Foster Socio-Environmental Action: A Case Study at a University in Lima Norte, Peru | ICACIT 2025 - Proceedings: 11th International Symposium on Accreditation of Engineering and Computing Education | 10.1109/icacit66767.2025.11369537 | R02324.pdf |
| R02329 | B | INCLUIR | N | 2025 | Leeabai N. et al. | Integrated Assessment of Rooftop Photovoltaic Systems and Carbon Footprint for Organization: A Case Study of an Educational Facility in Thailand | Energies | 10.3390/en18102485 | R02329.pdf |
| R02337 | B | INCLUIR | N | 2026 | Alresheedi M. et al. | Integrated Water, Energy, and Carbon Footprint Analysis of Higher Education Campuses in Arid Environments: Sustainability Insights | Sustainability (Switzerland) | 10.3390/su18104850 | R02337.pdf |
| R02347 | B | INCLUIR | N | 2025 | Alanis, C et al. | Integrating Environmental and Social Life Cycle Assessment for Sustainable University Mobility Strategies | SUSTAINABILITY | 10.3390/su17167456 | R02347.pdf |
| R02348 | B | INCLUIR | N | 2023 | Tripathi H. et al. | Integrating environmental sustainability concerns in agricultural higher education, research and innovations | Current Science | 10.18520/cs/v125/i5/478-482 | R02348.pdf |
| R02351 | B | INCLUIR | N | 2025 | Phal R. et al. | Integrating Nature-Based Solutions into Circular Economy Practices: A Case Study on Achieving Net-Zero Emissions at the Asian Institute of Technology | Environments - MDPI | 10.3390/environments12030090 | R02351.pdf |
| R02359 | B | INCLUIR | N | 2026 | Kanwal M. et al. | Integrating use-phase emissions and resident satisfaction for comparative sustainability assessment: A case study of UC Davis student housing | Results in Engineering | 10.1016/j.rineng.2026.109737 | R02359.pdf |
| R02377 | B | INCLUIR | N | 2024 | Amin N. et al. | Internet of Things Solution in the Execution of Real-time Building Energy Monitoring System at Universiti Malaya Campus Building | IEEE Symposium on Wireless Technology and Applications, ISWTA | 10.1109/iswta62130.2024.10651810 | R02377.pdf |
| R02388 | B | INCLUIR | N | 2024 | Yang Q. et al. | Investigating carbon peak prediction scenarios and implementation strategies in higher education institutions: A case study of Shandong Jianzhu university | Energy and Buildings | 10.1016/j.enbuild.2024.114957 | R02388.pdf |
| R02410 | B | INCLUIR | N | 2023 | Puad F.A. et al. | Investigation On Carbon Emission from Energy Usage at Universiti Tun Hussein Onn Malaysia | International Journal of Integrated Engineering | 10.30880/ijie.2023.15.02.007 | R02410.pdf |
| R02416 | B | INCLUIR | N | 2025 | Kalidhasan V. et al. | IoT-Based Smart Hostel Food Management with Integrated Carbon Footprint Trackers | Proceedings of 10th International Conference on Communication and Electronics Systems, ICCES 2025 | 10.1109/icces67310.2025.11336980 | R02416.pdf |
| R02419 | B | INCLUIR | N | 2025 | Shinde S. et al. | IoT-Enabled Smart Campus Sustainability: A KPI-Based Approach to Monitoring Water, Electricity, and Mobility | 2025 2nd IEEE International Conference for Women in Computing, InCoWoCo 2025 | 10.1109/incowoco68239.2025.11407232 | R02419.pdf |
| R02461 | B | INCLUIR | N | 2026 | Khandelwal N. et al. | LCA and EEIOA-based approach for carbon footprint assessment of a higher educational institution in Southern India | Environment, Development and Sustainability | 10.1007/s10668-025-07272-3 | R02461.pdf |
| R02485 | B | INCLUIR | N | 2025 | Fan F. et al. | Life cycle assessment of carbon emissions and reduction potential exploration of new building complexes in Universities: A case study in China | International Journal of Life Cycle Assessment | 10.1007/s11367-025-02429-8 | R02485.pdf |
| R02488 | B | INCLUIR | N | 2024 | Campobasso V. et al. | Life cycle assessment of food catering menus in a university canteen located in Southern Italy | Science of the Total Environment | 10.1016/j.scitotenv.2024.177482 | R02488.pdf |
| R02489 | B | INCLUIR | N | 2023 | Juergens, M et al. | Life cycle assessment of higher education institutions - method and case study | JOURNAL OF CLEANER PRODUCTION | 10.1016/j.jclepro.2023.139649 | R02489.pdf |
| R02492 | B | INCLUIR | N | 2026 | Fathima S.N. et al. | Life Cycle Assessment of Institutional E-Waste: A Multi-Year Carbon Emission Analysis and Environmental Impact Evaluation at an Engineering Institution in Karnataka, India | Natural Resources for Human Health | sem DOI | R02492.pdf |
| R02513 | B | INCLUIR | N | 2023 | Lambrecht N.J. et al. | Limiting red meat availability in a university food service setting reduces food-related greenhouse gas emissions by one-third | Climatic Change | 10.1007/s10584-023-03543-y | R02513.pdf |
| R02532 | B | INCLUIR | N | 2023 | Navothna B. et al. | Long-term performance of grid-integrated solar photovoltaic system on institutional buildings in tropical wet and dry climates of India — a practical study | Environmental Science and Pollution Research | 10.1007/s11356-023-28444-6 | R02532.pdf |
| R02546 | B | INCLUIR | N | 2023 | Wang L. et al. | Low-carbon emitting university campus achieved via anaerobic digestion of canteen food wastes | Journal of Environmental Management | 10.1016/j.jenvman.2023.117533 | R02546.pdf |
| R02551 | B | INCLUIR | N | 2022 | Williams J. et al. | Low-Carbon Research and Teaching in Geography: Pathways and Perspectives | Professional Geographer | 10.1080/00330124.2021.1977156 | R02551.pdf |
| R02598 | B | INCLUIR | N | 2022 | García-Alaminos Á. et al. | Measuring a university's environmental performance: A standardized proposal for carbon footprint assessment | Journal of Cleaner Production | 10.1016/j.jclepro.2022.131783 | R02598.pdf |
| R02654 | B | INCLUIR | N | 2024 | Zargarzadeh S. et al. | ML-Enabled Solar PV Electricity Generation Projection for a Large Academic Campus to Reduce Onsite CO2 Emissions | Energies | 10.3390/en17236188 | R02654.pdf |
| R02661 | B | INCLUIR | N | 2023 | Maulidevi N.U. et al. | Modeling Integrated Sustainability Monitoring System for Carbon Footprint in Higher Education Buildings | IEEE Access | 10.1109/access.2023.3333890 | R02661.pdf |
| R02755 | B | INCLUIR | N | 2024 | Melville-Rea K. et al. | Net-Zero Heroes? Climate Change Mitigation Efforts and Strategies across Australian Group-of-Eight Universities | Sustainability (Switzerland) | 10.3390/su16072937 | R02755.pdf |
| R02770 | B | INCLUIR | N | 2024 | Merk, C et al. | No need for meat as most customers do not leave canteens on Veggie Days | NPJ CLIMATE ACTION | 10.1038/s44168-024-00162-w | R02770.pdf |
| R02775 | B | INCLUIR | N | 2022 | Sanguinetti A. et al. | Nudging Consumers Toward Greener Air Travel by Adding Carbon to the Equation in Online Flight Search | Transportation Research Record | 10.1177/03611981211046924 | R02775.pdf |
| R02781 | B | INCLUIR | N | 2023 | Strasburg V.J. et al. | Nutritional quality and environmental impact by the inputs of a university canteen in Uruguay; [Calidad nutricional e impacto en medio ambiente por los insumos de un comedor universitario en Uruguay] | Archivos Latinoamericanos de Nutricion | 10.37527/2023.73.2.001 | R02781.pdf |
| R02794 | B | INCLUIR | N | 2022 | Li Y. et al. | On the Feasibility to Achieve Carbon Neutrality in University Campus: A Case Study | IFAC-PapersOnLine | 10.1016/j.ifacol.2022.07.643 | R02794.pdf |
| R02801 | B | INCLUIR | S | 2025 | Patella S.M. et al. | Online exams in higher education: A possible solution to avoid unnecessary car trips | Case Studies on Transport Policy | 10.1016/j.cstp.2024.101318 | R02801.pdf |
| R02808 | B | INCLUIR | N | 2026 | Oliveira M.F.D. et al. | Operational Greenhouse Gas Emissions Inventory of a University Campus in Brazil | Environmental Quality Management | 10.1002/tqem.70418 | R02808.pdf |
| R02817 | B | INCLUIR | N | 2026 | Maity A. et al. | Optimal design and operation of grid-connected hybrid microgrid system using pelican optimization algorithm | Scientific reports | 10.1038/s41598-026-45678-9 | R02817.pdf |
| R02873 | B | INCLUIR | N | 2025 | Benites-Gutierrez, M et al. | Optimization of Energy Management for Cost Reduction and Environmental Impact Mitigation in an Engineering School | 2025 8TH INTERNATIONAL CONFERENCE ON POWER AND ENERGY APPLICATIONS, ICPEA | 10.1109/icpea67476.2025.11349244 | R02873.pdf |
| R02912 | B | INCLUIR | N | 2024 | Jijai S. et al. | ORGANISATION CARBON FOOTPRINT ASSESSMENT AND GREENHOUSE GAS REDUCTION EMISSION OF YALA RAJABHAT UNIVERSITY, THAILAND | Journal of Sustainability Science and Management | 10.46754/jssm.2024.06.010 | R02912.pdf |
| R02914 | B | INCLUIR | N | 2025 | Suchattrakun W. et al. | Organizational Carbon Footprint: A Case Study of the University of Phayao | Journal of Food Health and Bioenvironmental Science | sem DOI | R02914.pdf |
| R02933 | B | INCLUIR | N | 2026 | Imran M.S. et al. | PATHWAY TOWARDS CARBON NEUTRALITY FOR THE PUBLIC UNIVERSITY IN SARAWAK, BORNEO | Journal of Engineering Science and Technology | sem DOI | R02933.pdf |
| R02953 | B | INCLUIR | N | 2026 | Ortiz-Peña A. et al. | Performance analysis of a natural gas combined heat and power plant on a Spanish university campus: A case study | Energy Conversion and Management: X | 10.1016/j.ecmx.2026.102178 | R02953.pdf |
| R02962 | B | INCLUIR | N | 2024 | Govindarajan L. et al. | Performance assessment of large-scale rooftop solar PV system: a case study in a Malaysian Public University | Discover Applied Sciences | 10.1007/s42452-024-06007-9 | R02962.pdf |
| R02963 | B | INCLUIR | N | 2023 | Jiang Q. et al. | Performance based core sustainability metrics for university campuses developing towards climate neutrality: A robust PICSOU framework | Sustainable Cities and Society | 10.1016/j.scs.2023.104723 | R02963.pdf |
| R03021 | B | INCLUIR | N | 2026 | Irawan A. et al. | Potential reduction of greenhouse gas emissions from campus waste: an integrated 4R framework (reduce, reuse, recycle, replace) | BIO Web of Conferences | 10.1051/bioconf/202621004002 | R03021.pdf |
| R03025 | B | INCLUIR | N | 2025 | Subramanian A. et al. | Power Generation and Carbon Credit Earning by Solar Energy Systems | Environmental Quality Management | 10.1002/tqem.70094 | R03025.pdf |
| R03032 | B | INCLUIR | N | 2023 | Kbah A.A.R. et al. | Practices Towards an Effective Response to Climate and Energy Challenges in The Al-Muthanna University Campus | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20844 | R03032.pdf |
| R03038 | B | INCLUIR | N | 2026 | Wang J. et al. | Prediction of Building Carbon Emissions in Campus Areas Based on Building a Carbon Emission Correlation Factor | Smart Cities | 10.3390/smartcities9030047 | R03038.pdf |
| R03043 | B | INCLUIR | S | 2024 | Hidayat A. et al. | Predictions and Policies on Carbon Footprint Release Data at the College of Vocational Studies, IPB University (SV IPB) Based on the Contribution of Campus Operational Activities | Environment and Ecology Research | 10.13189/eer.2024.120105 | R03043.pdf |
| R03046 | B | INCLUIR | N | 2023 | Hans M. et al. | Predictive Analytics Model for Optimizing Carbon Footprint From Students' Learning Activities in Computer Science-Related Majors | IEEE Access | 10.1109/access.2023.3324725 | R03046.pdf |
| R03049 | B | INCLUIR | N | 2025 | Kovačić N. et al. | Predictors of Sustainable Student Mobility in a Suburban Setting | Sustainability (Switzerland) | 10.3390/su17156726 | R03049.pdf |
| R03052 | B | INCLUIR | N | 2023 | Araújo I. et al. | Preliminary Approach for the Development of Sustainable University Campuses: A Case Study Based on the Mitigation of Greenhouse Gas Emissions | Sustainability (Switzerland) | 10.3390/su15065518 | R03052.pdf |
| R03077 | B | INCLUIR | N | 2025 | Xiao Z. et al. | Promoting Carbon Reduction in Universities Through Carbon Footprint Assessments: A Framework and Case Study of a University in Northeast China | Energies | 10.3390/en18143788 | R03077.pdf |
| R03087 | B | INCLUIR | N | 2022 | Chandra S. et al. | Propitious Step for CO2Mitigation in University Campus boosting Clean Development Mechanism | Proceedings - 2022 IEEE 4th Global Power, Energy and Communication Conference, GPECOM 2022 | 10.1109/gpecom55404.2022.9815778 | R03087.pdf |
| R03090 | B | INCLUIR | N | 2024 | Liu R. et al. | Prospective Analysis of University Carbon Reduction Based on Photovoltaic Utilization - Taking Jinnan Campus of Nankai University as an Example | E3S Web of Conferences | 10.1051/e3sconf/202449001008 | R03090.pdf |
| R03093 | B | INCLUIR | N | 2026 | Çapaş M. et al. | Protein- and nutrient-normalized environmental footprints of university canteen meals | Frontiers in Nutrition | 10.3389/fnut.2026.1810180 | R03093.pdf |
| R03098 | B | INCLUIR | N | 2025 | Ngabekti S. et al. | Proximity-based spatial assessment of campus carbon balance in the tropics: Developing and testing tree-building distance scenarios | Ecological Engineering and Environmental Technology | 10.12912/27197050/211402 | R03098.pdf |
| R03109 | B | INCLUIR | N | 2024 | De Paepe M. et al. | Purchases dominate the carbon footprint of research laboratories | PLOS Sustainability and Transformation | 10.1371/journal.pstr.0000116 | R03109.pdf |
| R03110 | B | INCLUIR | S | 2025 | Ochoa-Correa D. et al. | PV Solar-Powered Electric Vehicles for Inter-Campus Student Transport and Low CO2 Emissions: A One-Year Case Study from the University of Cuenca, Ecuador | Sustainability (Switzerland) | 10.3390/su17177595 | R03110.pdf |
| R03120 | B | INCLUIR | N | 2026 | Mora-Garcia C. et al. | Quantifying partial greenhouse gas emissions from campus-based agricultural operations at Caraga State University, Butuan City, Philippines | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1616/1/012006 | R03120.pdf |
| R03126 | B | INCLUIR | N | 2026 | Galik C.S. et al. | Quantifying the greenhouse gas impact of university air travel: an applied analysis | International Journal of Sustainability in Higher Education | 10.1108/ijshe-09-2025-1162 | R03126.pdf |
| R03127 | B | INCLUIR | N | 2024 | Xue L. et al. | Quantifying the Impact of Carbon Reduction Interventions and Incentive Mechanisms in Campus Buildings: A Case Study from a Chinese University | Buildings | 10.3390/buildings14051262 | R03127.pdf |
| R03131 | B | INCLUIR | N | 2022 | Herth A. et al. | Quantifying universities’ direct and indirect carbon emissions – the case of Delft University of Technology | International Journal of Sustainability in Higher Education | 10.1108/ijshe-04-2022-0121 | R03131.pdf |
| R03133 | B | INCLUIR | S | 2024 | Pugsley J.H. et al. | Quantifying Virtual Field Trip Efficiency | PFG - Journal of Photogrammetry, Remote Sensing and Geoinformation Science | 10.1007/s41064-024-00321-y | R03133.pdf |
| R03156 | B | INCLUIR | N | 2023 | Montagud-Montalvá C. et al. | Recovery of waste heat from data centres for decarbonisation of university campuses in a Mediterranean climate | Energy Conversion and Management | 10.1016/j.enconman.2023.117212 | R03156.pdf |
| R03169 | B | INCLUIR | N | 2024 | Walasai G.D. et al. | Reducing Carbon Emissions and Costs of Electricity with Solar PV Systems in QUEST Nawabshah, Pakistan Administration Building | Journal of Computing and Biomedical Informatics | sem DOI | R03169.pdf |
| R03188 | B | INCLUIR | N | 2022 | Sherry, J et al. | Reducing the environmental impact of food service in universities using life cycle assessment | INTERNATIONAL JOURNAL OF SUSTAINABILITY IN HIGHER EDUCATION | 10.1108/ijshe-06-2021-0224 | R03188.pdf |
| R03204 | B | INCLUIR | S | 2023 | Matsunobu L.M. et al. | Reimagining the academic calendar for a changing climate: Modeled impact of shifting the fall term at the University of California | Cleaner Environmental Systems | 10.1016/j.cesys.2023.100113 | R03204.pdf |
| R03244 | B | INCLUIR | N | 2024 | Yin B. et al. | Research on energy consumption analysis and zero-carbonization transformation of existing universities---- Take the Balitai Campus of Nankai University as an example | Energy Proceedings | 10.46855/energy-proceedings-10931 | R03244.pdf |
| R03250 | B | INCLUIR | N | 2026 | Peng L. et al. | Research on Intelligent Monitoring and Dynamic Prediction Technology for Carbon Emissions in University Based on Internet of Things and LSTM Neural Network | 2026 3rd International Conference on Smart Grid and Artificial Intelligence, SGAI 2026 | 10.1109/sgai69026.2026.11565997 | R03250.pdf |
| R03252 | B | INCLUIR | N | 2026 | Li Z. et al. | Research on path design of low carbon student community: a case study of university in northern China | Environment, Development and Sustainability | 10.1007/s10668-026-08172-w | R03252.pdf |
| R03355 | B | INCLUIR | N | 2026 | Reiner V. et al. | Scope-3 emissions and Nature impact throughout the value chain: An approach to mandatory environmental due diligence | Global Environmental Change | 10.1016/j.gloenvcha.2026.103171 | R03355.pdf |
| R03407 | B | DUVIDA | N | 2022 | Kim D. et al. | Site demonstration and performance evaluation of MPC for a large chiller plant with TES for renewable energy integration and grid decarbonization | Applied Energy | 10.1016/j.apenergy.2022.119343 | R03407.pdf |
| R03414 | B | INCLUIR | N | 2026 | Thanakodi S. et al. | Smart Campus Initiatives: A Case Study on Higher Education Institution | International Journal on Informatics Visualization | 10.62527/joiv.10.1.3409 | R03414.pdf |
| R03431 | B | INCLUIR | N | 2026 | Ünlü D.Y. | Smart-Controlled LED Retrofit for University Campus Outdoor Lighting: Energy, Carbon, and Economic Impacts | IEEE Access | 10.1109/access.2026.3702074 | R03431.pdf |
| R03433 | B | INCLUIR | N | 2026 | Anderson-Ross A. et al. | Social Robots as Nudging Agents: A Naturalistic Study Promoting Sustainable Eating | IEEE International Workshop on Robot and Human Communication, RO-MAN | 10.1109/ro-man72286.2026.11715008 | R03433.pdf |
| R03459 | B | INCLUIR | N | 2025 | Akbulut L. et al. | Solar-Powered Biomass Revalorization for Pet Food and Compost: A Campus-Scale Eco-Circular System Based on Energy Performance Contracting | Processes | 10.3390/pr13092719 | R03459.pdf |
| R03463 | B | INCLUIR | N | 2023 | Bungau C.C. et al. | Solutions for an Ecological and Healthy Retrofitting of Buildings on the Campus of the University of Oradea, Romania, Built Starting from 1911 to 1913 | Sustainability (Switzerland) | 10.3390/su15086541 | R03463.pdf |
| R03490 | B | INCLUIR | N | 2023 | Di Somma M. et al. | Stochastic energy management for the Italian UNIVPM campus as a multi-carrier energy hub participating in the day-ahead market | EUROCON 2023 - 20th International Conference on Smart Technologies, Proceedings | 10.1109/eurocon56442.2023.10199000 | R03490.pdf |
| R03491 | B | INCLUIR | N | 2026 | Garcia E.M. et al. | Stochastic Multi-Energy Optimization of a Smart University Campus with Integrated Demand Response and Renewable Energy | Sustainability (Switzerland) | 10.3390/su18179144 | R03491.pdf |
| R03494 | B | INCLUIR | N | 2022 | Hernández-Gerónimo G. et al. | Stoichiometric calculations of emission factors to estimate fugitive greenhouse gases emissions of a solid waste management center; [CÁLCULOS ESTEQUIOMÉTRICOS DE FACTORES DE EMISIÓN PARA ESTIMAR EMISIONES FUGITIVAS DE GASES DE EFECTO INVERNADERO EN UN CENTRO DE ACOPIO DE RESIDUOS SÓLIDOS] | Revista Internacional de Contaminacion Ambiental | 10.20937/rica.54024 | R03494.pdf |
| R03500 | B | INCLUIR | N | 2026 | Pattanawiwattanaporn W. et al. | Strategic Framework for Driving Thai Universities toward Net-Zero Emission: A Case Study of Khon Kaen University | Environment and Natural Resources Journal | 10.32526/ennrj/24/20250275 | R03500.pdf |
| R03512 | B | INCLUIR | S | 2025 | Ortiz-Reynoso M. et al. | Strategies for the Neutralization of the Carbon Footprint at the University of the State of Mexico | Journal of Sustainability Perspectives | 10.14710/jsp.0.29879 | R03512.pdf |
| R03525 | B | INCLUIR | N | 2022 | Ribeiro P.J.G. et al. | Students’ home-university commuting patterns: A shift towards more sustainable modes of transport | Case Studies on Transport Policy | 10.1016/j.cstp.2022.03.009 | R03525.pdf |
| R03527 | B | INCLUIR | N | 2022 | Mehta A. et al. | Study for achieving carbon-neutral campus in India | ISC2 2022 - 8th IEEE International Smart Cities Conference | 10.1109/isc255366.2022.9922226 | R03527.pdf |
| R03532 | B | INCLUIR | S | 2025 | Xu A. et al. | Study on Carbon Emissions of Typical Campus Buildings during the Use Stage | Journal of Environmental Engineering (United States) | 10.1061/joeedu.eeeng-7867 | R03532.pdf |
| R03542 | B | INCLUIR | N | 2024 | Junting Z. et al. | Study on the effects of low-carbon education on the carbon emissions of college students: a case study in Guangdong Province | International Journal of Low-Carbon Technologies | 10.1093/ijlct/ctae097 | R03542.pdf |
| R03555 | B | INCLUIR | N | 2024 | Mesarec B. et al. | Suggestions and Solutions for Enhancing Active Commuting to the University of Maribor and Advancing CO2 Emission Reduction | Sustainability (Switzerland) | 10.3390/su16020520 | R03555.pdf |
| R03564 | B | INCLUIR | N | 2025 | Asefi B. et al. | Sustainability analysis and impact assessment of food waste reduction campaign in Chinese higher institution: Towards cleaner environment and energy efficiency | Cleaner Engineering and Technology | 10.1016/j.clet.2025.100998 | R03564.pdf |
| R03566 | B | INCLUIR | S | 2026 | Sánchez P.E. et al. | Sustainability analysis of Universitat Politècnica de Catalunya using geographic information systems | International Journal of Sustainability in Higher Education | 10.1108/ijshe-12-2023-0628 | R03566.pdf |
| R03567 | B | INCLUIR | N | 2025 | Garnevičius M. et al. | SUSTAINABILITY AND CARBON FOOTPRINT EVALUATION AT UNIVERSITY: CASE STUDY OF VILNIUS TECH | Technological and Economic Development of Economy | 10.3846/tede.2025.25367 | R03567.pdf |
| R03577 | B | INCLUIR | N | 2024 | Baker T. et al. | Sustainability in Action: Carbon Footprint Assessment of the University of Technology, Jamaica | Proceedings of the LACCEI international Multi-conference for Engineering, Education and Technology | 10.18687/laccei2024.1.1.1882 | R03577.pdf |
| R03584 | B | DUVIDA | N | 2025 | Erlwein A. et al. | Sustainability of a synergistic bioenergy campus concept | Biomass and Bioenergy | 10.1016/j.biombioe.2025.108007 | R03584.pdf |
| R03590 | B | INCLUIR | N | 2025 | Hebala A. et al. | Sustainability-driven energy management strategies for reducing carbon footprints in higher education | Energy for Sustainable Development | 10.1016/j.esd.2025.101783 | R03590.pdf |
| R03594 | B | INCLUIR | N | 2025 | Gonzalez A. | Sustainable and inclusive; transforming residential undergraduate fieldtrips in an age of the climate crisis | Journal of Geography in Higher Education | 10.1080/03098265.2024.2403083 | R03594.pdf |
| R03603 | B | INCLUIR | N | 2023 | Sunardiyo S. et al. | Sustainable Campus Policy Strategy in Estimating CO2 Emissions at the Universitas Negeri Semarang, Indonesia | Nature Environment and Pollution Technology | 10.46488/nept.2023.v22i01.044 | R03603.pdf |
| R03615 | B | INCLUIR | N | 2024 | Cuy Castellanos D. et al. | Sustainable Eating Practices on a University Campus: A Behavioral and Environmental Intervention | Journal of Hunger and Environmental Nutrition | 10.1080/19320248.2022.2097036 | R03615.pdf |
| R03626 | B | INCLUIR | N | 2024 | Farkas T. et al. | Sustainable Future in a University Campus: A Comprehensive CO2Emissions Analysis and Action Plan | 2024 International Conference on Smart Energy Systems and Technologies: Driving the Advances for Future Electrification, SEST 2024 - Proceedings | 10.1109/sest61601.2024.10694227 | R03626.pdf |
| R03634 | B | INCLUIR | N | 2024 | Magaña, JAC et al. | Sustainable Lighting Systems Implementation Methodology Aligned with SDGs and International Standards: A Case Study in a Mexican Technological Institute | SUSTAINABILITY | 10.3390/su162410831 | R03634.pdf |
| R03666 | B | INCLUIR | S | 2023 | Gabarró J. et al. | Take the challenge: compute the CO2e emissions of your programming course | International Conference on Higher Education Advances | 10.4995/head23.2023.16357 | R03666.pdf |
| R03779 | B | INCLUIR | N | 2022 | Haseeb M. et al. | The carbon footprint of a public sector University before and during the COVID-19 lockdown | Global Nest Journal | 10.30955/gnj.004222 | R03779.pdf |
| R03780 | B | INCLUIR | N | 2023 | Cooper J. et al. | The Carbon Footprint of a UK Chemical Engineering Department - The Case of Imperial College London | Procedia CIRP | 10.1016/j.procir.2023.02.075 | R03780.pdf |
| R03781 | B | INCLUIR | S | 2023 | Guvenc S.Y. et al. | The carbon footprint of a university campus. | Visions for Sustainability | 10.13135/2384-8677/7317 | R03781.pdf |
| R03787 | B | INCLUIR | S | 2026 | Gröller G. et al. | The Carbon Footprint of Online vs. In-Person Learning in Higher Education | Acta Polytechnica Hungarica | sem DOI | R03787.pdf |
| R03788 | B | INCLUIR | N | 2024 | Sanchez-Cuadrado S. et al. | The Carbon Footprint of Spanish University Websites | Sustainability (Switzerland) | 10.3390/su16135670 | R03788.pdf |
| R03793 | B | INCLUIR | N | 2024 | Berger V. et al. | The climate wins! – How a gamification approach can foster sustainable consumption on university campuses and beyond | International Journal of Sustainability in Higher Education | 10.1108/ijshe-08-2022-0269 | R03793.pdf |
| R03807 | B | INCLUIR | N | 2024 | Huamaní Peralta A. et al. | The Ecological Footprint of the National University of the Altiplano, Peru: A Tool for Sustainable Management | Sustainability (Switzerland) | 10.3390/su16156672 | R03807.pdf |
| R03818 | B | INCLUIR | S | 2023 | Gümrükçüoğlu Yiğit M. et al. | The Effects of the Covid-19 Period on Carbon Footprint in Sakarya University Esentepe Campus | Sakarya University Journal of Science | 10.16984/saufenbilder.1113024 | R03818.pdf |
| R03867 | B | INCLUIR | S | 2022 | Yin Z. et al. | The impact of online education on carbon emissions in the context of the COVID-19 pandemic – Taking Chinese universities as examples | Applied Energy | 10.1016/j.apenergy.2022.118875 | R03867.pdf |
| R03878 | B | INCLUIR | N | 2024 | Battista D.D. et al. | The Importance of Energy Management in Public University Campuses | Journal of Sustainability Perspectives | 10.14710/jsp.2024.24806 | R03878.pdf |
| R03892 | B | INCLUIR | N | 2024 | Ramísio P.J. et al. | The need for scientific-area-related indicators for effective energy planning in higher education institutions | Heliyon | 10.1016/j.heliyon.2024.e31688 | R03892.pdf |
| R03915 | B | INCLUIR | N | 2025 | Deda D. et al. | The Road to 2030: Combining Life Cycle Assessment and Multi-Criteria Decision Analysis to Evaluate Commuting Alternatives in a University Context | Sustainability (Switzerland) | 10.3390/su17135839 | R03915.pdf |
| R03934 | B | DUVIDA | N | 2024 | Najm N. et al. | The Role of Waste Reduction Technology in Sustainable Recycling of Waste Paper at Thi-Qar University | International Journal of Sustainable Development and Planning | 10.18280/ijsdp.190828 | R03934.pdf |
| R03949 | B | INCLUIR | N | 2023 | Wang C. et al. | The status and improvement opportunities towards carbon neutrality of a university campus in China: A case study on energy transition and innovation perspectives | Journal of Cleaner Production | 10.1016/j.jclepro.2023.137521 | R03949.pdf |
| R04008 | B | INCLUIR | N | 2026 | Dada K. et al. | Toward Carbon Neutrality: PV and Green Hydrogen Integration at Al Akhawayn University | Materials Research Proceedings | 10.21741/9781644904091-151 | R04008.pdf |
| R04021 | B | INCLUIR | N | 2022 | Mustafa A. et al. | Towards a Carbon Neutral and Sustainable Campus: Case Study of NED University of Engineering and Technology | Sustainability (Switzerland) | 10.3390/su14020794 | R04021.pdf |
| R04023 | B | INCLUIR | N | 2025 | Rus T. et al. | Towards a Climate-Neutral Campus: Carbon Footprint Assessment in Higher Education Institutions | Applied Sciences (Switzerland) | 10.3390/app15073695 | R04023.pdf |
| R04030 | B | INCLUIR | N | 2025 | Sharma N. et al. | Towards a Sustainable Future: Assessing Carbon Emission Footprint, Water Consumption, Waste Generation and Green Campus Initiatives at IIT Roorkee | Asian Journal of Management Cases | 10.1177/09728201251401425 | R04030.pdf |
| R04034 | B | INCLUIR | N | 2022 | Kabit M.R. et al. | TOWARDS CAMPUS SUSTAINABILITY: ESTIMATING ON-CAMPUS VEHICLE CO2 EMISSIONS IN UNIMAS | Journal of Sustainability Science and Management | 10.46754/jssm.2022.06.015 | R04034.pdf |
| R04035 | B | INCLUIR | S | 2022 | Osorio A.M. et al. | Towards Carbon Neutrality in Higher Education Institutions: Case of Two Private Universities in Colombia | Sustainability (Switzerland) | 10.3390/su14031774 | R04035.pdf |
| R04042 | B | INCLUIR | N | 2024 | Boiocchi R. et al. | Towards context-independent indicators for an unbiased assessment of environmental sustainability in higher education: An application to Italian universities | Journal of Environmental Management | 10.1016/j.jenvman.2024.121658 | R04042.pdf |
| R04057 | B | INCLUIR | N | 2025 | Qiu Y. et al. | Towards stakeholder-integrated carbon management in higher education institutions: Insights from Macau | Journal of Cleaner Production | 10.1016/j.jclepro.2025.146619 | R04057.pdf |
| R04069 | B | INCLUIR | N | 2024 | Maya J.R. et al. | Towards the Neutralization of the Carbon Footprint at the Autonomous University of the State of Mexico | Journal of Sustainability Perspectives | 10.14710/jsp.2024.24795 | R04069.pdf |
| R04070 | B | INCLUIR | N | 2023 | García-Leal J. et al. | Towards the sustainable massive food services: An optimization approach | Socio-Economic Planning Sciences | 10.1016/j.seps.2023.101554 | R04070.pdf |
| R04097 | B | INCLUIR | N | 2022 | Hiltunen P. et al. | Transition towards university campus carbon neutrality by connecting to city district heating network | Energy Reports | 10.1016/j.egyr.2022.07.055 | R04097.pdf |
| R04099 | B | INCLUIR | N | 2025 | Ardissone-Krauss G. et al. | Transitioning Hochschule Geisenheim University: A Shift from NET Source to NET Sink Regarding Its CO2 Emissions | Sustainability (Switzerland) | 10.3390/su17052316 | R04099.pdf |
| R04100 | B | INCLUIR | S | 2022 | DeWeese J. et al. | Travel behaviour and greenhouse gas emissions during the COVID-19 pandemic: A case study in a university setting | Transportation Research Interdisciplinary Perspectives | 10.1016/j.trip.2021.100531 | R04100.pdf |
| R04107 | B | INCLUIR | N | 2024 | Setyowati D.L. et al. | Trees Spatial Distribution and Energy Awareness to Reduce Net CO2 Emission at Universitas Negeri Semarang Campus, Indonesia | Journal of Environmental Science and Management | sem DOI | R04107.pdf |
| R04124 | B | INCLUIR | N | 2026 | Gungor A. et al. | Trustworthy Data-Driven Hybrid Modeling of Building Energy Performance and Greenhouse Gas Emissions | Buildings | 10.3390/buildings16112260 | R04124.pdf |
| R04139 | B | INCLUIR | N | 2025 | Caspani A.C. et al. | Understanding Academic Transport Emissions – Insights from an Italian Medium-Size Public University | Journal of Sustainability Perspectives | 10.14710/jsp.2025.29838 | R04139.pdf |
| R04142 | B | INCLUIR | N | 2024 | Goldman B. | Understanding and Reducing Greenhouse Gas Emissions in Academic Libraries | Portal | 10.1353/pla.2024.a916987 | R04142.pdf |
| R04149 | B | INCLUIR | S | 2024 | Somerville L. et al. | Understanding the environmental footprint of a Swiss university – mobility, energy and material consumption before and during the SARS-CoV-2 pandemic | International Journal of Sustainability in Higher Education | 10.1108/ijshe-04-2023-0125 | R04149.pdf |
| R04163 | B | INCLUIR | N | 2026 | Döker M.F. et al. | University Campus as a Living Laboratory for Cleaner Energy Transition: Integrating High-Resolution Solar Assessment With Policy Framework for Institutional Decarbonization | International Journal of Energy Research | 10.1155/er/2570282 | R04163.pdf |
| R04165 | B | INCLUIR | S | 2026 | Ronces J.A. et al. | University carbon footprint: Mobility scenarios and alignment with the SDGS; [HUELLA DE CARBONO UNIVERSITARIA: ESCENARIOS DE MOVILIDAD Y ALINEACIÓN CON LOS ODS] | Revista Internacional de Contaminacion Ambiental | 10.20937/rica.55610 | R04165.pdf |
| R04169 | B | INCLUIR | N | 2022 | Lee S. et al. | University leadership in climate mitigation: reducing emissions from waste through carbon pricing | International Journal of Sustainability in Higher Education | 10.1108/ijshe-01-2021-0006 | R04169.pdf |
| R04183 | B | INCLUIR | N | 2023 | Hölbling S. et al. | Unmasking mobility patterns: international travel behavior and emissions of scientists in a higher research institution | International Journal of Sustainability in Higher Education | 10.1108/ijshe-03-2023-0081 | R04183.pdf |
| R04232 | B | INCLUIR | N | 2026 | El Geneidy S. et al. | Value-transforming financial, carbon and biodiversity footprint accounting | Journal of Industrial Ecology | 10.1007/s44498-026-00151-8 | R04232.pdf |
| R04236 | B | INCLUIR | N | 2022 | Ishak, SZ et al. | Vehicle Kilometers Traveled (VKT) for Campus Population: Case study of UiTM Main Campus | ENVIRONMENT-BEHAVIOUR PROCEEDINGS JOURNAL | 10.21834/ebpj.v7isi9.4315 | R04236.pdf |
| R04254 | B | INCLUIR | N | 2023 | Chaisawadi S. et al. | Walk & Bike Society in KMUTT THAILAND | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20854 | R04254.pdf |
| R04266 | B | INCLUIR | N | 2025 | Li R. et al. | Water–energy–carbon nexus among different functional areas of campus: Pattern, flow, and efficiency | Sustainable Cities and Society | 10.1016/j.scs.2024.106039 | R04266.pdf |
| R04267 | B | INCLUIR | N | 2022 | Li R. et al. | Water–energy–carbon nexus at campus scale: Case of North China University of Water Resources and Electric Power | Energy Policy | 10.1016/j.enpol.2022.113001 | R04267.pdf |
| R04271 | B | INCLUIR | N | 2023 | Torres, YS et al. | Well-to-wheel greenhouse gas emissions assessment for diesel and battery electric bus fleets based at the Technical University of Havana | REVISTA CUBANA DE INGENIERIA | sem DOI | R04271.pdf |
| R04280 | B | INCLUIR | S | 2026 | Pinzone M. et al. | What is the environmental impact of digitally enhanced education? Findings from a life cycle assessment of educational scenarios at an Italian university | International Journal of Life Cycle Assessment | 10.1007/s11367-026-02656-7 | R04280.pdf |
| R00024 | B | DUVIDA | N | 2023 | Erasmus S. et al. | A Carbon Reduction and Waste Heat Utilization Strategy for Generators in Scalable PV—Diesel Generator Campus Microgrids | Energies | 10.3390/en16186749 | R00024.pdf |
| R00027 | B | DUVIDA | N | 2025 | Yagasena et al. | A Case Study of Energy Audit and Conservation Measures in the Laboratories of a Higher Learning Institution | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1560/1/012066 | R00027.pdf |
| R00044 | B | DUVIDA | N | 2024 | Gjoka K. et al. | A comparative life cycle assessment of fifth-generation district heating and cooling systems | Energy and Buildings | 10.1016/j.enbuild.2024.114776 | R00044.pdf |
| R00070 | B | DUVIDA | N | 2024 | Wu Z. et al. | A distributionally robust optimization model for building-integrated photovoltaic system expansion planning under demand and irradiance uncertainties | Applied Energy | 10.1016/j.apenergy.2024.123740 | R00070.pdf |
| R00071 | B | DUVIDA | N | 2024 | Nord N. et al. | A dynamic modelling approach to explore zero emission building stock opportunities towards 2050 – Case study of a university campus | Energy and Buildings | 10.1016/j.enbuild.2024.115024 | R00071.pdf |
| R00076 | B | DUVIDA | N | 2025 | Benamer W.H. et al. | A Framework for a Sustainable and Energy-Efficient University Computing Laboratory | E3S Web of Conferences | 10.1051/e3sconf/202568000014 | R00076.pdf |
| R00088 | B | DUVIDA | N | 2023 | Nazaré L. et al. | A HEI strategy to implement solutions aligned with energy and climate change challenges | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20827 | R00088.pdf |
| R00115 | B | DUVIDA | S | 2023 | Shandiz S.C. et al. | A model for energy master planning and resilience assessment of net-zero emissions community | Sustainable and Resilient Infrastructure | 10.1080/23789689.2023.2175133 | R00115.pdf |
| R00126 | B | DUVIDA | N | 2026 | Eryoldaş Y.Ş. | A multi-stage assessment of energy efficiency in universities: evidence from Turkey | Energy and Buildings | 10.1016/j.enbuild.2026.117693 | R00126.pdf |
| R00141 | B | DUVIDA | N | 2024 | Pizzuti A. et al. | A novel approach for multi-stage investment decisions and dynamic variations in medium-term energy planning for multi-energy carriers community | Applied Energy | 10.1016/j.apenergy.2023.122177 | R00141.pdf |
| R00147 | B | DUVIDA | N | 2023 | Hao J. et al. | A Novel Individual Carbon Emission Evaluation and Carbon Trading Model for Low-Carbon University Campuses | Sustainability (Switzerland) | 10.3390/su152215928 | R00147.pdf |
| R00194 | B | DUVIDA | N | 2022 | Buntornwon T. et al. | A successful approach by a small university to transportation management: A case study of Northeastern University, Thailand | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15538 | R00194.pdf |
| R00225 | B | DUVIDA | N | 2022 | Cirrincione L. et al. | A Win-Win Scheme for Improving the Environmental Sustainability of University Commuters’ Mobility and Getting Environmental Credits | Energies | 10.3390/en15020396 | R00225.pdf |
| R00301 | B | DUVIDA | N | 2026 | Sundaram P. et al. | AIoT-based Intelligent Green Building Energy Management System for Sustainable Smart Campuses | 7th International Conference on Electronics and Sustainable Communication Systems, ICESC 2026 - Proceedings | 10.1109/icesc70182.2026.11687197 | R00301.pdf |
| R00305 | B | DUVIDA | N | 2023 | Santillán-Soto N. et al. | Air Temperature Variations Due to Different Roofs and Their Impact on Energy Consumption and Emissions: Mexicali University Campus Case Study | Atmosphere | 10.3390/atmos14060945 | R00305.pdf |
| R00371 | B | DUVIDA | N | 2022 | Mariette J. et al. | An open-source tool to assess the carbon footprint of research | Environmental Research: Infrastructure and Sustainability | 10.1088/2634-4505/ac84a4 | R00371.pdf |
| R00384 | B | DUVIDA | N | 2025 | Bhowmik A. et al. | Analysing the advantages of applying a structured framework to higher education institutes for systematic carbon footprint accounting & insights from the IIT Kanpur case study | Journal of Cleaner Production | 10.1016/j.jclepro.2025.146078 | R00384.pdf |
| R00399 | B | DUVIDA | N | 2023 | Benalcázar-Murillo D. et al. | Analysis of Equivalent CO2 Emissions of the Irrigation System—A Case Study | Sustainability (Switzerland) | 10.3390/su152316240 | R00399.pdf |
| R00445 | B | DUVIDA | N | 2026 | Darweesh R. et al. | Application of near-zero energy strategies to a university building in Egypt: a techno-economic analysis | Solar Energy | 10.1016/j.solener.2026.114590 | R00445.pdf |
| R00469 | B | DUVIDA | N | 2026 | Zhang W. et al. | Artificial intelligence enters higher education: does research drive carbon reduction or accelerate emissions? | International Journal of Sustainability in Higher Education | 10.1108/ijshe-11-2025-1391 | R00469.pdf |
| R00479 | B | DUVIDA | N | 2026 | Su M.-F. et al. | Assessing Carbon Emission and Energy-Related Knowledge, Attitudes and Practices in Higher Education Institutions | Sustainability (Switzerland) | 10.3390/su18115521 | R00479.pdf |
| R00483 | B | DUVIDA | N | 2023 | Abrahamsen F.E. et al. | Assessing Efficiency and Environmental Performance of a Nearly Zero-Energy University Building’s Energy System in Norway | Buildings | 10.3390/buildings13010169 | R00483.pdf |
| R00484 | B | DUVIDA | N | 2025 | Seboka A.D. et al. | Assessing energy consumption patterns and biowaste generation in southern Ethiopian hotels and universities: towards sustainable energy solutions | Discover Sustainability | 10.1007/s43621-025-01099-8 | R00484.pdf |
| R00490 | B | DUVIDA | N | 2024 | Islam M.I. et al. | Assessing On-Grid Rooftop Solar as a Solution for Reducing CO2 Emissions and Addressing Energy Crisis: A Case Study of Green University of Bangladesh | 2024 27th International Conference on Computer and Information Technology, ICCIT 2024 - Proceedings | 10.1109/iccit64611.2024.11021719 | R00490.pdf |
| R00496 | B | DUVIDA | N | 2026 | Choi W.-J. et al. | Assessing the applicability of 5th-generation district heating and cooling for energy-efficient retrofits in a net zero energy campus | Energy and Buildings | 10.1016/j.enbuild.2026.117771 | R00496.pdf |
| R00521 | B | DUVIDA | N | 2025 | Harb C.B. et al. | Assessing the Potential of AI Integration for Energy Management in Lebanon: A Case Study of the Urban Oasis | International Conference on Electrical, Computer, and Energy Technologies, ICECET 2025 | 10.1109/icecet63943.2025.11472547 | R00521.pdf |
| R00533 | B | DUVIDA | N | 2026 | Bilardo M. et al. | Assessment challenges of Zero-emission Buildings: The role of temporal resolution and grid carbon intensity in a monitored European university building | Engineering Science and Technology, an International Journal | 10.1016/j.jestch.2026.102571 | R00533.pdf |
| R00547 | B | DUVIDA | N | 2022 | Dyussembekova N. et al. | Assessment of Energy Efficiency Measures’ Impact on Energy Performance in the Educational Building of Kazakh-German University in Almaty | Sustainability (Switzerland) | 10.3390/su14169813 | R00547.pdf |
| R00549 | B | DUVIDA | N | 2026 | Rehman Q. et al. | Assessment of green practices and retrofitting techniques in research institutions: Case study of Pakistan-based university | Environmental Progress and Sustainable Energy | 10.1002/ep.70319 | R00549.pdf |
| R00566 | B | DUVIDA | N | 2024 | Şahin Körmeçli P. et al. | Assessment of vegetation change using NDVI, LST, and carbon analyses in Çankırı Karatekin University, Turkey | Environmental Monitoring and Assessment | 10.1007/s10661-024-12465-w | R00566.pdf |
| R00597 | B | DUVIDA | S | 2022 | Luttik J. et al. | Best practices in greening transportation at Wageningen University & Research | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15474 | R00597.pdf |
| R00632 | B | DUVIDA | N | 2024 | Sivanandam H. et al. | Board 26: Reducing Environmental Impact in Higher Education: Curriculum Design for the Sustainable-Unit Operations Laboratory | ASEE Annual Conference and Exposition, Conference Proceedings | sem DOI | R00632.pdf |
| R00655 | B | DUVIDA | N | 2024 | Tian X. et al. | Broaden sustainable design and optimization of decarbonized campus Energy systems with scope 3 emissions accounting and social ramification analysis | Applied Energy | 10.1016/j.apenergy.2024.123963 | R00655.pdf |
| R00666 | B | DUVIDA | N | 2022 | Powers A. et al. | Building Energy Use: Modeling and Analysis of Lighting Systems—A Case Study | Sustainability (Switzerland) | 10.3390/su142013181 | R00666.pdf |
| R00683 | B | DUVIDA | N | 2023 | Basnet S. et al. | Campus Photovoltaic Integration for Carbon Emission Reduction Compliance | 2023 North American Power Symposium, NAPS 2023 | 10.1109/naps58826.2023.10318702 | R00683.pdf |
| R00703 | B | DUVIDA | N | 2026 | Li M. et al. | Carbon comfort prediction and innovation enhancement for campus building clusters based on k-means clustering | International Journal of Global Energy Issues | 10.1504/ijgei.2026.152146 | R00703.pdf |
| R00716 | B | DUVIDA | N | 2025 | Jiang L. et al. | Carbon Emission Evaluation Method and Software for Green Campus Energy Systems | 2025 IEEE 4th International Conference on Industrial Electronics for Sustainable Energy Systems, IESES 2025 | 10.1109/ieses66335.2025.11359887 | R00716.pdf |
| R00730 | B | DUVIDA | N | 2024 | Zhang A. et al. | Carbon emissions accounting and estimation of carbon reduction potential in the operation phase of residential areas based on digital twin | Applied Energy | 10.1016/j.apenergy.2024.123155 | R00730.pdf |
| R00754 | B | DUVIDA | N | 2022 | Valls-Val K. et al. | Carbon footprint assessment tool for universities: CO2UNV | Sustainable Production and Consumption | 10.1016/j.spc.2021.11.020 | R00754.pdf |
| R00791 | B | DUVIDA | N | 2026 | Yao Y. et al. | Carbon reduction assessment of campus office buildings in the Yangtze River Delta, China: A user behavior approach | Journal of Engineering Research (Kuwait) | 10.1016/j.jer.2026.10.063 | R00791.pdf |
| R00816 | B | DUVIDA | N | 2024 | Jeyachandran I. et al. | Case Study: Impact Analysis of Roof-Top Green Infrastructure on Urban System Sustainability in San José, CA | Sustainability (Switzerland) | 10.3390/su16229781 | R00816.pdf |
| R00829 | B | DUVIDA | S | 2023 | An N. et al. | Challenges of carbon emission reduction by the workshop education pattern | Heliyon | 10.1016/j.heliyon.2023.e13404 | R00829.pdf |
| R00848 | B | DUVIDA | N | 2024 | Duan H. et al. | Characterizing the packaging waste generation patterns and carbon emissions of university delivery service | Circular Economy | 10.1016/j.cec.2024.100103 | R00848.pdf |
| R00850 | B | DUVIDA | N | 2023 | Bakkalci, D et al. | Charting our sustainability journey within the Division of Surgery and Interventional Science at University College London | ENVIRONMENTAL SUSTAINABILITY | 10.1007/s42398-023-00288-3 | R00850.pdf |
| R00886 | B | DUVIDA | N | 2025 | Wolfson J.A. et al. | Climate change menu labels in a university cafeteria: effects on student's diets, perceptions, and attitudes | Appetite | 10.1016/j.appet.2025.108001 | R00886.pdf |
| R00923 | B | DUVIDA | N | 2024 | Stridsland T. et al. | Collaborative approaches to greenhouse gas inventory in higher education: Insights from the Universities Denmark Group | Heliyon | 10.1016/j.heliyon.2024.e30370 | R00923.pdf |
| R00974 | B | DUVIDA | N | 2025 | Zengin F.H. et al. | Comparison of vegetarian and omnivorous menus in nutrients, diet quality and environmental impact; [Comparação de cardápios vegetarianos e onívoros em termos de nutrientes, qualidade da dieta e impacto ambiental] | Revista de Nutricao | 10.1590/1678-9865202538e230251 | R00974.pdf |
| R00980 | B | DUVIDA | N | 2022 | Su J. et al. | Comprehensive analysis of waterlogging control and carbon emission reduction for optimal LID layout: a case study in campus | Environmental Science and Pollution Research | 10.1007/s11356-022-21877-5 | R00980.pdf |
| R00981 | B | DUVIDA | N | 2025 | Dolino C.S. et al. | Comprehensive Assessment of Roof-Mounted Solar Photovoltaic Systems with Varying Tilt Angles: Case Study at the USTP Claveria Campus Gymnasium | Mindanao Journal of Science and Technology | 10.61310/mjst.v23i1.2380 | R00981.pdf |
| R00984 | B | DUVIDA | N | 2024 | Marc, O et al. | Comprehensive carbon footprint of Earth, environmental and space science laboratories: Implications for sustainable scientific practice | PLOS SUSTAINABILITY AND TRANSFORMATION | 10.1371/journal.pstr.0000135 | R00984.pdf |
| R00995 | B | DUVIDA | N | 2025 | Bushuyev S. et al. | Conceptual Framework for Sustainable Development Projects in a BANI Environment Using AI Tools | Procedia Computer Science | 10.1016/j.procs.2025.10.240 | R00995.pdf |
| R00997 | B | DUVIDA | N | 2022 | Blanchard, M et al. | Concerned yet polluting: A survey on French research personnel and climate change | PLOS CLIMATE | 10.1371/journal.pclm.0000070 | R00997.pdf |
| R01058 | B | DUVIDA | N | 2027 | Di Pilla, L et al. | Cross-typology positive energy district pathways in Mediterranean Southern Italy: harmonised district energy modelling and urban-scale life cycle assessment | BUILDING AND ENVIRONMENT | 10.1016/j.buildenv.2026.115254 | R01058.pdf |
| R01077 | B | DUVIDA | N | 2022 | Zhu M. et al. | Daily Carbon Assessment Framework: Towards Near Real-Time Building Carbon Emission Benchmarking for Operative and Design Insights | Buildings | 10.3390/buildings12081129 | R01077.pdf |
| R01079 | B | DUVIDA | N | 2024 | Traynor D. et al. | Data Centre Refurbishment with the aim of Energy Saving and Achieving Carbon Net Zero | EPJ Web of Conferences | 10.1051/epjconf/202429507012 | R01079.pdf |
| R01085 | B | DUVIDA | N | 2022 | Ajiboye A.A. et al. | Data-driven optimal planning for hybrid renewable energy system management in smart campus: A case study | Sustainable Energy Technologies and Assessments | 10.1016/j.seta.2022.102189 | R01085.pdf |
| R01087 | B | DUVIDA | N | 2024 | Luo L. et al. | Data-Driven Research on Energy-Efficient Retrofit and Multi-Objective Optimization of Urban Building Clusters | E3S Web of Conferences | 10.1051/e3sconf/202456205007 | R01087.pdf |
| R01097 | B | DUVIDA | N | 2022 | Massey D. et al. | Decarbonising Heating Systems for a Net-zero Campus: Case of University of Aberdeen Hillhead Halls | 2022 7th International Conference on Environment Friendly Energies and Applications: Renewable and Sustainable Energy Systems, Hybrid Transportation Systems, Energy Transition, and Energy Security, EFEA 2022 - Proceedings | 10.1109/efea56675.2022.10063823 | R01097.pdf |
| R01103 | B | DUVIDA | N | 2024 | Capet X. et al. | Decarbonization of academic laboratories: On the trade-offs between CO2 emissions, spending, and research output | Cleaner Environmental Systems | 10.1016/j.cesys.2024.100168 | R01103.pdf |
| R01116 | B | DUVIDA | N | 2026 | Allamraju A. et al. | Decomposing the scope 3 carbon footprint of higher education institutions: Methodology and lessons from the university of Toronto | Cleaner Environmental Systems | 10.1016/j.cesys.2025.100376 | R01116.pdf |
| R01151 | B | DUVIDA | S | 2023 | Versteijlen M. et al. | Design and evaluation of a sustainable blended study programme in higher education | Frontiers in Education | 10.3389/feduc.2023.1222962 | R01151.pdf |
| R01180 | B | DUVIDA | N | 2022 | Villacís Á. et al. | Design of a photovoltaic solar system for charging mobilization electric vehicles university; [Diseño de un sistema solar fotovoltaico para la carga de unidades de movilización eléctrica universitaria] | Proceedings of the LACCEI international Multi-conference for Engineering, Education and Technology | 10.18687/laccei2022.1.1.532 | R01180.pdf |
| R01234 | B | DUVIDA | N | 2025 | Ali Z. et al. | Developing Urban Digital Twin For Mobility | ANNSIM 2025 - Annual Modeling and Simulation Conference 2025 | sem DOI | R01234.pdf |
| R01239 | B | DUVIDA | N | 2027 | Sevi, M et al. | Development of a carbon-oriented web assessment framework and composite sustainable web scores: A Türkiye university case study | INFORMATION AND SOFTWARE TECHNOLOGY | 10.1016/j.infsof.2026.108348 | R01239.pdf |
| R01253 | B | DUVIDA | N | 2023 | Zarma, TA et al. | Development of energy demand and carbon emission dataset for Nile University of Nigeria | DATA IN BRIEF | 10.1016/j.dib.2023.109347 | R01253.pdf |
| R01263 | B | DUVIDA | N | 2025 | Selva Vengatesh M. et al. | Development of Smart Controller for Managing EV Energy Flow with Minimal Grid Consumption | 2025 International Conference on Next Generation Computing Systems: Intelligent System for Sustainable Development, ICNGCS 2025 - Conference Proceedings | 10.1109/icngcs64900.2025.11182747 | R01263.pdf |
| R01270 | B | DUVIDA | N | 2026 | Dong W. et al. | Diagnosing and assessing the synergistic cooling and carbon reduction potential of university campus green spaces: a tool for climate-adaptive campus design | Energy and Buildings | 10.1016/j.enbuild.2026.118006 | R01270.pdf |
| R01277 | B | DUVIDA | N | 2026 | Torres-Toukoumidis A. et al. | Digital Eco-Efficiency in Latin American Higher Education Websites: A Comparative Analysis of Ecuador, Peru, and Colombia | Human Ecology | 10.1007/s10745-026-00702-4 | R01277.pdf |
| R01306 | B | DUVIDA | N | 2024 | He B. et al. | Dispatch of Low-carbon Campus Power System Considering Flexible Loads and Green Power | Energy Proceedings | 10.46855/energy-proceedings-10993 | R01306.pdf |
| R01322 | B | DUVIDA | N | 2026 | Arrazat L. et al. | Does eating more frequently at the university cafeteria promote healthier and more environmentally friendly diets in French students? | Peer Community Journal | 10.24072/pcjournal.678 | R01322.pdf |
| R01363 | B | DUVIDA | N | 2026 | Katkar A.B. et al. | Dynamic Stochastic Multi-objective OPF: An Intelligent Decision-Support Ecosystem for Energy Conservation and Implementation in Sustainable University Networks | Proceedings of the National Academy of Sciences India Section A - Physical Sciences | 10.1007/s40010-026-01096-0 | R01363.pdf |
| R01372 | B | DUVIDA | N | 2025 | Rao V. et al. | EasyC: Practical Carbon-Emissions Estimates for Research Computing Systems | PEARC 2025 - Practice and Experience in Advanced Research Computing 2025: The Power of Collaboration | 10.1145/3708035.3736052 | R01372.pdf |
| R01375 | B | DUVIDA | N | 2026 | Ragazou K. et al. | Eco-efficiency and financial sustainability in UK universities: strategic pathways to a carbon-neutral higher education sector | International Journal of Sustainability in Higher Education | 10.1108/ijshe-06-2024-0391 | R01375.pdf |
| R01386 | B | DUVIDA | N | 2026 | Mueen H. et al. | EcoLens AI: A Decentralized Edge-Intelligence Framework for Verifiable Waste Segregation and Institutional ESG Auditing | 2026 17th Student Research Conference on Applied Computing, SRC 2026 | 10.1109/src70627.2026.11550715 | R01386.pdf |
| R01396 | B | DUVIDA | N | 2023 | Aniegbunem G. et al. | Economic Analysis of Sustainable Transportation Transitions: Case Study of the University of Saskatchewan Ground Services Fleet | Sustainability (Switzerland) | 10.3390/su15075926 | R01396.pdf |
| R01412 | B | DUVIDA | N | 2025 | Bacci L. et al. | Economic–Energy–Environmental Optimization of a Multi-Energy System in a University District | Energies | 10.3390/en18020413 | R01412.pdf |
| R01502 | B | DUVIDA | S | 2022 | Louw, T | Enablers and inhibitors of efforts to reduce Scope 3 emissions - The case of an ODeL university | TD-THE JOURNAL FOR TRANSDISCIPLINARY RESEARCH IN SOUTHERN AFRICA | 10.4102/td.v18i1.1104 | R01502.pdf |
| R01532 | B | DUVIDA | N | 2023 | Zublie M.F.M. et al. | Energy Efficiency and Feasibility Analysis of Solar Power Generation Using Hybrid System of an Educational Institution in Malaysia | International Journal of Photoenergy | 10.1155/2023/1673512 | R01532.pdf |
| R01549 | B | DUVIDA | N | 2022 | Ascione F. et al. | Energy refurbishment of a University Mediterranean building: evaluation of the incentive share to achieve a cost-effective nZEB standard | 2022 7th International Conference on Smart and Sustainable Technologies, SpliTech 2022 | 10.23919/splitech55088.2022.9854347 | R01549.pdf |
| R01565 | B | DUVIDA | N | 2025 | Islam M.I. et al. | Energy-Economic-Environmental (3E) Analysis of Rooftop PV Systems for Tropical Universities | IEEE International WIE Conference on Electrical and Computer Engineering/WIECON-ECE | 10.1109/wiecon-ece69386.2025.11526229 | R01565.pdf |
| R01573 | B | DUVIDA | N | 2026 | Luo X. et al. | Energy-exergy-carbon flow coupling analysis and optimal scheduling of a solar-air source heat pump heating system on campus | Energy and Built Environment | 10.1016/j.enbenv.2025.06.003 | R01573.pdf |
| R01595 | B | DUVIDA | N | 2026 | Hiris D.P. et al. | Enhancing Energy Efficiency in DHW System with High-Temperature Heat Pumps in a Student Campus | Buildings | 10.3390/buildings16204153 | R01595.pdf |
| R01609 | B | DUVIDA | N | 2025 | Qu Y. et al. | Enhancing the carbon sequestration potential of urban green space: A water–energy–carbon fluxes perspective | Urban Forestry and Urban Greening | 10.1016/j.ufug.2024.128652 | R01609.pdf |
| R01615 | B | DUVIDA | N | 2022 | Anwar K.M. et al. | Environmental & Financial Benefits of 360 kW Photo Voltaic Solar System (On-Grid) in University of Wah | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15536 | R01615.pdf |
| R01628 | B | DUVIDA | N | 2022 | Ma G. et al. | Environmental assessment of recycling waste corrugated cartons from online shopping of Chinese university students | Journal of Environmental Management | 10.1016/j.jenvman.2022.115625 | R01628.pdf |
| R01656 | B | DUVIDA | N | 2025 | Velastín, N et al. | Environmental Impact of Massive Food Services and Homemade Meals: A Case Study on Stewed Chickpeas | APPLIED SCIENCES-BASEL | 10.3390/app15137141 | R01656.pdf |
| R01657 | B | DUVIDA | S | 2025 | Wang B. et al. | Environmental Impact of Online Versus in-Person Critical Care Education Through the Carbon Footprint Analysis of the CERTAIN Program: Cross-Sectional Study | JMIR Formative Research | 10.2196/63524 | R01657.pdf |
| R01691 | B | DUVIDA | N | 2024 | Bauer D. et al. | Estimating the environmental impact of a large Tier 2 | EPJ Web of Conferences | 10.1051/epjconf/202429507015 | R01691.pdf |
| R01703 | B | DUVIDA | N | 2022 | Fuentes J.E. et al. | Estimation of the setting and infrastructure criterion of the ui greenmetric ranking using unmanned aerial vehicles | Sustainability (Switzerland) | 10.3390/su14010046 | R01703.pdf |
| R01727 | B | DUVIDA | N | 2024 | de Raad I.H. et al. | Evaluating the Environmental Impact of Chemistry Education: A Pilot Extracurricular Activity for Undergraduate Students | Journal of Chemical Education | 10.1021/acs.jchemed.4c00456 | R01727.pdf |
| R01735 | B | DUVIDA | N | 2026 | Chen W. et al. | Evaluation and strategic optimization of public institution energy efficiency: a hybrid framework combining CRITIC weighting and tripartite evolutionary game | Frontiers in Energy Research | 10.3389/fenrg.2026.1794357 | R01735.pdf |
| R01743 | B | DUVIDA | N | 2025 | Harysakti A. et al. | Evaluation of Existing Green Buildings on UPR Campus Using EDGE Application and Climate Consultant Software | Civil Engineering and Architecture | 10.13189/cea.2025.131329 | R01743.pdf |
| R01778 | B | DUVIDA | N | 2026 | Sahebi H.G. et al. | Expansion planning of an existing grid-connected microgrid via coordinated solar and hybrid storage: A study on Deakin University township toward net-zero target | Journal of Energy Storage | 10.1016/j.est.2026.124635 | R01778.pdf |
| R01803 | B | DUVIDA | N | 2026 | Tokar A. et al. | Experimental Study on the Sustainability of Harnessing the Thermal Potential of Surface Waters for Building Decarbonization | Buildings | 10.3390/buildings16020445 | R01803.pdf |
| R01840 | B | DUVIDA | N | 2024 | Kovacic, N et al. | EXPLORING THE SUSTAINABILITY OF STUDENT MOBILITY: CARBON FOOTPRINT OF COMMUTING | BUSINESS LOGISTICS IN MODERN MANAGEMENT, 2024 | sem DOI | R01840.pdf |
| R01856 | B | DUVIDA | N | 2024 | Verhoeven T. et al. | FASTLANE—Dynamic Approach to Low Carbon and Energy Producing Real Estate Portfolios—Case Rotterdam University of Applied Sciences | ASHRAE Transactions | sem DOI | R01856.pdf |
| R01882 | B | DUVIDA | N | 2023 | Petchchedchoo P. et al. | First Step to Carbon Neutrality in Higher Education: A Case Study in a Private University | Asia-Pacific Power and Energy Engineering Conference, APPEEC | 10.1109/appeec57400.2023.10562030 | R01882.pdf |
| R01888 | B | DUVIDA | S | 2024 | Ben-Ari, T et al. | Flight quotas outperform focused mitigation strategies in reducing the carbon footprint of academic travel | ENVIRONMENTAL RESEARCH LETTERS | 10.1088/1748-9326/ad30a6 | R01888.pdf |
| R01899 | B | DUVIDA | N | 2024 | Fatemi S.F. et al. | Food waste reduction and its environmental consequences: a quasi-experimental study in a campus canteen | Agriculture and Food Security | 10.1186/s40066-024-00488-y | R01899.pdf |
| R01903 | B | DUVIDA | N | 2023 | Huang J. et al. | Forecasting Energy Consumption of a Public Building Using Transformer and Support Vector Regression | Energies | 10.3390/en16020966 | R01903.pdf |
| R01924 | B | DUVIDA | S | 2026 | Gonzalez-Carreon K.M. et al. | From annual benchmarks to dynamic behaviour: A scalable multi-level analysis framework for energy performance in buildings | Energy and Buildings | 10.1016/j.enbuild.2025.116894 | R01924.pdf |
| R01933 | B | DUVIDA | N | 2026 | Al-Karsani A.S. et al. | From Cost to Carbon: A Campus Case Study on Storage-Enabled Dispatch and Demand Shaping | IEEE Conference on Technologies for Sustainability, SusTech | 10.1109/sustech67720.2026.11536378 | R01933.pdf |
| R01938 | B | DUVIDA | N | 2026 | Zhu W. et al. | From intention to action: Modeling student lifestyle carbon emissions and reduction scenarios | Cleaner and Responsible Consumption | 10.1016/j.clrc.2026.100391 | R01938.pdf |
| R01951 | B | DUVIDA | N | 2025 | Casals-Francas L. et al. | From vision to action: Boosting building stock decarbonization | Energy and Buildings | 10.1016/j.enbuild.2025.115692 | R01951.pdf |
| R01962 | B | DUVIDA | N | 2026 | Korinek T. et al. | Future of central heating of university campus – Phasing in clean sustainable alternatives | Energy Reports | 10.1016/j.egyr.2025.108954 | R01962.pdf |
| R01987 | B | DUVIDA | N | 2025 | Nzelibe I.U. et al. | Geospatial assessment of electricity demand and rooftop solar PV capacity in FUTA academic buildings | Nova Geodesia | 10.55779/ng53450 | R01987.pdf |
| R01988 | B | DUVIDA | N | 2026 | Alsulaiti N. et al. | Geospatial assessment of rooftop solar photovoltaic potential for university campus decarbonization in hot-arid environments | Solar Energy | 10.1016/j.solener.2026.115215 | R01988.pdf |
| R01991 | B | DUVIDA | N | 2025 | Lee B.L. et al. | Get the balance right: lessons from UK higher education in managing environmental and economic performance | Studies in Higher Education | 10.1080/03075079.2024.2351094 | R01991.pdf |
| R02006 | B | DUVIDA | N | 2024 | Lopez B. et al. | Graph-Based Optimization for Technology Pathway Analysis: A Case Study in the Decarbonization of University Campuses | Industrial and Engineering Chemistry Research | 10.1021/acs.iecr.3c03244 | R02006.pdf |
| R02009 | B | DUVIDA | N | 2025 | Naveen D. et al. | Graphical Digital Models for Green (Paperless) Analysis of Hardware Engineering Lab Experiments to reduce Carbon Emissions | ISED 2025 - 13th International Conference on Intelligent Systems and Embedded Design, Proceedings | 10.1109/ised67359.2025.11404747 | R02009.pdf |
| R02023 | B | DUVIDA | N | 2024 | Prathama G.H. et al. | Green Computing Implementation for Indonesian Higher Education Adopting Serverless Microservices Architecture | 2024 10th International Conference on Smart Computing and Communication, ICSCC 2024 | 10.1109/icscc62041.2024.10690844 | R02023.pdf |
| R02041 | B | DUVIDA | N | 2023 | Zheng X. et al. | Green roof cooling and carbon mitigation benefits in a subtropical city | Urban Forestry and Urban Greening | 10.1016/j.ufug.2023.128018 | R02041.pdf |
| R02053 | B | DUVIDA | N | 2026 | Jones A.D. et al. | Greenhouse Gas Emission Menu Icons Decrease Service of All Menu Items in Residential Dining Halls at a Large, Midwestern Public US University | Journal of the Academy of Nutrition and Dietetics | 10.1016/j.jand.2025.09.008 | R02053.pdf |
| R02083 | B | DUVIDA | N | 2022 | Menghwani V. et al. | Harvesting Local Energy: A Case Study of Community-Led Bioenergy Development in Galena, Alaska | Energies | 10.3390/en15134655 | R02083.pdf |
| R02117 | B | DUVIDA | N | 2025 | Sticher S. et al. | How (not) to incentivize sustainable mobility? Lessons from a swiss mobility competition | International Journal of Sustainable Transportation | 10.1080/15568318.2025.2559981 | R02117.pdf |
| R02136 | B | DUVIDA | N | 2023 | Ali S.B.M. et al. | How many trees are required to offset the CO2 emissions from building operations? A case study of energy efficiency initiatives in Wisma R&D, Universiti Malaya building | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1281/1/012058 | R02136.pdf |
| R02225 | B | DUVIDA | N | 2022 | Yadapadithaya P.S. et al. | Implementation of Environment-Friendly Strategies for Energy Conservation and Mitigation of Climate Change – A Holistic Approach in Mangalagangotri Campus | Journal of Sustainability Perspectives | 10.14710/jsp.2022.15513 | R02225.pdf |
| R02227 | B | DUVIDA | N | 2025 | Almazam K. et al. | Implementation of low-carbon strategies for energy efficiency and climate adaptation: a case study in hot and arid residential buildings | International Journal of Low-Carbon Technologies | 10.1093/ijlct/ctaf068 | R02227.pdf |
| R02243 | B | DUVIDA | N | 2023 | Agyemang H. et al. | Improved Food Waste Processing Through Water Removal in a University Dining Hall | 2023 Systems and Information Engineering Design Symposium, SIEDS 2023 | 10.1109/sieds58326.2023.10137901 | R02243.pdf |
| R02262 | B | DUVIDA | N | 2025 | Mauludin M.S. et al. | In-depth evaluation and enhancement of a PV-wind combined system: A case study at the Engineering Faculty of Wahid Hasyim University | International Journal of Power Electronics and Drive Systems | 10.11591/ijpeds.v16.i2.pp1274-1283 | R02262.pdf |
| R02271 | B | DUVIDA | N | 2023 | Franchini C. et al. | Increasing the Consumption of Environmentally Friendly Foods in a University Dining Hall Using Menu Item Placement | Nutrients | 10.3390/nu15183873 | R02271.pdf |
| R02299 | B | DUVIDA | N | 2026 | Sankar G. | Influencing Sustainable Behavior Through Life Cycle Assessment: A Case Study on Single-Use Plastic Pen Consumption at a Teacher Education Institution in Kerala, India | Journal of Teacher Education for Sustainability | 10.2478/jtes-2026-0004 | R02299.pdf |
| R02331 | B | DUVIDA | N | 2026 | Baswana C.S. et al. | Integrated Framework for Sustainable Power Supply Chain Management in Institutional Establishments | 2026 1st International Conference on Innovation and Growth in Next-Gen Intelligent Technology and Engineering, IGNITE 2026 | 10.1109/ignite69592.2026.11705797 | R02331.pdf |
| R02336 | B | DUVIDA | N | 2024 | Lizana J. et al. | Integrated post-occupancy evaluation and intervention that achieve real-world zero-carbon buildings | Energy and Buildings | 10.1016/j.enbuild.2023.113766 | R02336.pdf |
| R02373 | B | DUVIDA | N | 2025 | Li D. et al. | Interdependent design and operation of solar photovoltaics and battery energy storage for economically viable decarbonisation of local energy systems | Energy and AI | 10.1016/j.egyai.2025.100505 | R02373.pdf |
| R02384 | B | DUVIDA | N | 2024 | Bracho J. et al. | Introduction of hydrogen technologies to mitigate the impact of thermal consumption in a university campus | 2024 3rd International Conference on Energy Transition in the Mediterranean Area, SyNERGY MED 2024 | 10.1109/synergymed62435.2024.10799372 | R02384.pdf |
| R02417 | B | DUVIDA | N | 2023 | Greeshma K.R. et al. | IoT-driven Carbon Footprint Reduction in Higher Educational Institutions | 2023 2nd International Conference on Futuristic Technologies, INCOFT 2023 | 10.1109/incoft60753.2023.10425485 | R02417.pdf |
| R02423 | B | DUVIDA | N | 2024 | Gabrielczak P. et al. | IS ERASMUS GOING GREEN? THE CARBON FOOTPRINT OF EUROPEAN ACADEMIC MOBILITY AND SUSTAINABILITY POLICIES OF EUROPEAN UNIVERSITIES | European Spatial Research and Policy | 10.18778/1231-1952.31.1.03 | R02423.pdf |
| R02463 | B | DUVIDA | N | 2024 | Hemmati M. et al. | LCA Operational Carbon Reduction Based on Energy Strategies Analysis in a Mass Timber Building | Sustainability (Switzerland) | 10.3390/su16156579 | R02463.pdf |
| R02478 | B | DUVIDA | N | 2024 | Lunag M.N. et al. | Life cycle analysis of a solar photovoltaic system in a Philippine university | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1419/1/012044 | R02478.pdf |
| R02480 | B | DUVIDA | N | 2024 | Chowdhury T. et al. | Life Cycle Assessment (LCA) of Package Deliveries: Sustainable Decision-Making for the Academic Institutions | Green and Low-Carbon Economy | 10.47852/bonviewglce3202824 | R02480.pdf |
| R02482 | B | DUVIDA | N | 2024 | Barajas-Alvarez P. et al. | Life Cycle Assessment as a Catalyst for Embedding Sustainability in Waste Management Practices | Eurasia Proceedings of Science, Technology, Engineering and Mathematics | 10.55549/epstem.1521952 | R02482.pdf |
| R02490 | B | DUVIDA | N | 2023 | Loubet P. et al. | Life cycle assessment of ICT in higher education: a comparison between desktop and single-board computers | International Journal of Life Cycle Assessment | 10.1007/s11367-022-02131-z | R02490.pdf |
| R02494 | B | DUVIDA | N | 2025 | You J. et al. | Life cycle assessment of sponge campus systems: Integrated analysis of stormwater, carbon emissions, and economic performance | Journal of Cleaner Production | 10.1016/j.jclepro.2025.146503 | R02494.pdf |
| R02559 | B | DUVIDA | N | 2025 | Cen Z. et al. | Machine learning-assisted investigation on individual emissions of college students: a case study in Southern China | Environment, Development and Sustainability | 10.1007/s10668-025-07035-0 | R02559.pdf |
| R02563 | B | DUVIDA | N | 2026 | Zainuddin S.K. et al. | Machine Learning-Based Short-Term Load Forecasting for Campus Energy Monitoring: A Case Study of UMPSA Region 3 | 2026 IEEE 1st International Conference on Artificial Intelligence Implementation and Applications, ICAIIA 2026 | 10.1109/icaiia70172.2026.11691849 | R02563.pdf |
| R02573 | B | DUVIDA | N | 2023 | Bdour A. et al. | Management strategies for the efficient energy production of brackish water desalination to ensure reliability, cost reduction, and sustainability | Global Journal of Environmental Science and Management | 10.22034/gjesm.2023.09.si.11 | R02573.pdf |
| R02591 | B | DUVIDA | N | 2024 | Lazaroiu A.C. et al. | Maximizing renewable energy and storage integration in university campuses | Renewable Energy | 10.1016/j.renene.2024.120871 | R02591.pdf |
| R02624 | B | DUVIDA | N | 2026 | Rosas D.F. et al. | Methodological Approach of the NEXUS WEF in a University: Sustainable Management in the University Restaurant of UERJ | Lecture Notes in Civil Engineering | 10.1007/978-3-032-34930-9_77 | R02624.pdf |
| R02649 | B | DUVIDA | N | 2026 | Ho E. et al. | Mitigating the Grid Impact of Electrifying Heat: A Case Study Using Solar and Thermal Storage to Achieve a Net-Zero Emission Campus | Lecture Notes in Networks and Systems | 10.1007/978-3-032-09844-3_6 | R02649.pdf |
| R02657 | B | DUVIDA | N | 2025 | Zhang R. et al. | Modeling and optimization of a heating and cooling combined seasonal thermal energy storage system towards a carbon-neutral community: A university campus case study | Energy | 10.1016/j.energy.2025.135122 | R02657.pdf |
| R02658 | B | DUVIDA | N | 2023 | Abdalla E.A.H. et al. | Modeling and Optimization of Isolated Combined Heat and Power Microgrid for Managing Universiti Teknologi PETRONAS Energy | IEEE Access | 10.1109/access.2023.3296428 | R02658.pdf |
| R02662 | B | DUVIDA | N | 2022 | Robinson M. et al. | Modeling the Implications of Fugitive Gas Emissions on Building Heat Upgrade Decisions | 2022 Systems and Information Engineering Design Symposium, SIEDS 2022 | 10.1109/sieds55548.2022.9799411 | R02662.pdf |
| R02687 | B | DUVIDA | N | 2026 | Li X. et al. | Multi-factor optimization of a solar heating system with seasonal thermal energy storage: A case study in northern China | Journal of Energy Storage | 10.1016/j.est.2026.124547 | R02687.pdf |
| R02692 | B | DUVIDA | N | 2026 | Chansaeng T. et al. | Multi-Objective Carbon-Aware Genetic Scheduling for Green University Data Centers | International Conference on Cybernetics and Innovations, ICCI 2026 | 10.1109/icci68752.2026.11506465 | R02692.pdf |
| R02695 | B | DUVIDA | N | 2023 | Tafone A. et al. | Multi-objective design optimization of a cryo-polygeneration system in tropical climates - A techno-economic case study for a large-scale utility customer | 36th International Conference on Efficiency, Cost, Optimization, Simulation and Environmental Impact of Energy Systems, ECOS 2023 | 10.52202/069564-0309 | R02695.pdf |
| R02701 | B | DUVIDA | N | 2025 | Luo L. et al. | Multi-objective optimal energy-efficient retrofit determination using hybrid urban building energy model: Considering uncertainties between models | Building Simulation | 10.1007/s12273-024-1206-6 | R02701.pdf |
| R02715 | B | DUVIDA | N | 2026 | Yasmeena et al. | Multi-objective planning and optimization of campus microgrids with integrated EV charging infrastructure: a XENDEE-based techno-economic and environmental assessment | Results in Engineering | 10.1016/j.rineng.2026.113202 | R02715.pdf |
| R02716 | B | DUVIDA | N | 2025 | Sukumaran S. et al. | Multi-Parametric Analysis of a District Cooling System Integrated with Energy Storage Technologies: A Case Study of a University Campus in Northern Europe | Environmental and Climate Technologies | 10.2478/rtuect-2025-0035 | R02716.pdf |
| R02724 | B | DUVIDA | N | 2026 | Purwa I.G.A. et al. | Multiobjective Deep Reinforcement Learning for Microgrid: Integration EV Charging With Cost, Emission, and Power Quality Optimization | IEEE Systems Journal | 10.1109/jsyst.2026.3707814 | R02724.pdf |
| R02739 | B | DUVIDA | N | 2026 | Delponte I. et al. | Navigating Climate Neutrality Planning: How Mobility Management May Support Integrated University Strategy Development, the Case Study of Genoa | Future Transportation | 10.3390/futuretransp6010019 | R02739.pdf |
| R02765 | B | DUVIDA | N | 2026 | Shanthi P. et al. | Next-Generation Smart Energy Control for Institutional Buildings Using Agentic AI and Transformer-Based Load Forecasting | 2026 4th International Conference on Artificial Intelligence and Machine Learning Applications: Healthcare and Internet of Things, AIMLA 2026 | 10.1109/aimla67915.2026.11522324 | R02765.pdf |
| R02771 | B | DUVIDA | N | 2025 | Relton C. et al. | No-Drive day initiatives towards sustainability in HEI through improved air quality and reduced noise pollution supporting climate action | Discover Sustainability | 10.1007/s43621-025-01857-8 | R02771.pdf |
| R02793 | B | DUVIDA | S | 2022 | Holas A. et al. | On the energy consumption of online and on-site lectures | Environmental Research Communications | 10.1088/2515-7620/ac77df | R02793.pdf |
| R02811 | B | DUVIDA | N | 2025 | Woszczek A. et al. | Opportunities to improve data quality of scope 3 emissions in the context of carbon neutrality: the case study of LUT University | International Journal of Sustainability in Higher Education | 10.1108/ijshe-06-2024-0429 | R02811.pdf |
| R02824 | B | DUVIDA | N | 2025 | Tiam Kapen P. | Optimal design of a photovoltaic/diesel/battery hybrid system: A multidimensional sustainability assessment and sensitivity analysis using an innovative collaborative hybrid meta-heuristic framework | Energy Strategy Reviews | 10.1016/j.esr.2025.101862 | R02824.pdf |
| R02835 | B | DUVIDA | N | 2025 | Anbarasu S. et al. | Optimal operation of multi-plant steam district heating systems for enhanced efficiency and sustainability | Energy Conversion and Management | 10.1016/j.enconman.2024.119298 | R02835.pdf |
| R02850 | B | DUVIDA | N | 2024 | Castillo, MAP et al. | Optimisation of a Theoretical District Heating System with Seasonal Thermal Energy Storage | PROCEEDINGS OF THE INTERNATIONAL RENEWABLE ENERGY STORAGE AND SYSTEMS CONFERENCE, IRES 2023 | 10.2991/978-94-6463-455-6_7 | R02850.pdf |
| R02874 | B | DUVIDA | N | 2025 | Shafiee Roudbari E. et al. | Optimization of energy system retrofitting in urban industrial symbiosis: A case study of heat recovery from a data center | Energy | 10.1016/j.energy.2025.137902 | R02874.pdf |
| R02879 | B | DUVIDA | N | 2025 | Furukakoi M. et al. | Optimization of PV and battery systems in university campuses: A combined planning and operation approach under uncertainties | Energy and Buildings | 10.1016/j.enbuild.2025.115512 | R02879.pdf |
| R02890 | B | DUVIDA | N | 2026 | Chen M. et al. | Optimizing campus energy systems through occupant mobility modeling and flexible load scheduling: integration of PV, ESS and V2B technologies | Energy | 10.1016/j.energy.2026.139952 | R02890.pdf |
| R02893 | B | DUVIDA | N | 2025 | McKahn D. et al. | Optimizing Electrical Demand for a Campus with Geothermal District Heating | Proceedings of the Annual Hawaii International Conference on System Sciences | 10.24251/hicss.2025.349 | R02893.pdf |
| R02907 | B | DUVIDA | N | 2025 | Yeoh J.H. et al. | Optimizing urban energy flows: Integrative vehicle-to-building strategies and renewable energy management | Energy Conversion and Management: X | 10.1016/j.ecmx.2025.100974 | R02907.pdf |
| R02915 | B | DUVIDA | N | 2026 | Wafa W. et al. | Organizational life cycle assessment of Kabul University: evaluating environmental sustainability in a post-conflict higher education institution | Discover Applied Sciences | 10.1007/s42452-025-08194-5 | R02915.pdf |
| R02937 | B | DUVIDA | N | 2023 | Helling K. et al. | Pathways to Sustainable Mobility at Universities-a Case Study at the Environmental Campus Birkenfeld | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20784 | R02937.pdf |
| R02951 | B | DUVIDA | N | 2022 | Gillich A. et al. | Performance analysis for the UK's first 5th generation heat network – The BEN case study at LSBU | Energy | 10.1016/j.energy.2021.122843 | R02951.pdf |
| R02965 | B | DUVIDA | N | 2026 | Liu X. et al. | Performance Evaluation and Selection of LSTM Hybrid Models for Operational Carbon Emission Prediction in University Buildings | Buildings | 10.3390/buildings16193874 | R02965.pdf |
| R02983 | B | DUVIDA | N | 2022 | Araújo I. et al. | Photovoltaic Production Management in a Hall of Residence with High Energy Consumption | Energies | 10.3390/en15228412 | R02983.pdf |
| R03008 | B | DUVIDA | N | 2026 | Lewerenz S. et al. | Policy-based weighting to identify sustainable energy alternatives for non-residential buildings: a case study on transforming a university campus | Sustainable Energy Technologies and Assessments | 10.1016/j.seta.2026.104842 | R03008.pdf |
| R03030 | B | DUVIDA | N | 2024 | Cui G. et al. | Practice and performance of domestic waste source segregation in Chinese universities: A case study in Shanghai | Waste Management and Research | 10.1177/0734242x231187578 | R03030.pdf |
| R03031 | B | DUVIDA | N | 2025 | Herban S. et al. | Practices of BIM-Enabled Assessment of Politehnica University Timisoara Building Stock for a More Sustainable Future | Applied Sciences (Switzerland) | 10.3390/app15094660 | R03031.pdf |
| R03045 | B | DUVIDA | N | 2023 | Hans M. et al. | Predictive Analytics Model for Optimizing Carbon Emission from Student Activity and Behavior with A Design Thinking Approach Case Study: Bandung Institute of Technology | ACM International Conference Proceeding Series | 10.1145/3587828.3587841 | R03045.pdf |
| R03048 | B | DUVIDA | S | 2026 | Bellandi V. et al. | Predictive Modelling of Service Building and Users Mobility Related Energy Consumption Through Machine Learning and Graph Based Analysis | Expert Systems | 10.1111/exsy.70266 | R03048.pdf |
| R03058 | B | DUVIDA | S | 2024 | Berke A. et al. | Preserving Sustainability Gains of the COVID-19 Pandemic: A Case Study of MIT Campus Commuting | Transportation Research Record | 10.1177/03611981221088776 | R03058.pdf |
| R03061 | B | DUVIDA | N | 2026 | Yadav R.K. et al. | PRIORITY SWITCHING BASED ENERGY STORAGE AND MANAGEMENT SCHEME FOR SOLAR POWERED GRID INTEGRATED SYSTEM | Archives for Technical Sciences | 10.70102/afts.2026.1835.527 | R03061.pdf |
| R03096 | B | DUVIDA | N | 2022 | Limpens G. et al. | Providing renewable energy to rural areas: intervention in nine colleges in Uganda | 2022 IEEE PES/IAS PowerAfrica, PowerAfrica 2022 | 10.1109/powerafrica53997.2022.9905380 | R03096.pdf |
| R03121 | B | DUVIDA | N | 2023 | Dollahite R. et al. | Quantifying the Benefits of Mindful Driving Training in Safety and Sustainability | 2023 Systems and Information Engineering Design Symposium, SIEDS 2023 | 10.1109/sieds58326.2023.10137787 | R03121.pdf |
| R03124 | B | DUVIDA | N | 2026 | Jie H.-Y. et al. | Quantifying the environmental impacts of student behavior uncertainty in campus power system: an electricity load forecasting-driven carbon reduction method | Frontiers in Environmental Science | 10.3389/fenvs.2026.1854059 | R03124.pdf |
| R03132 | B | DUVIDA | N | 2027 | Ma, WQ et al. | Quantifying university canteen food waste by a segmentation-stacking model | RESOURCES CONSERVATION AND RECYCLING | 10.1016/j.resconrec.2026.109134 | R03132.pdf |
| R03134 | B | DUVIDA | N | 2022 | Genta C. et al. | Quantitative assessment of environmental impacts at the urban scale: the ecological footprint of a university campus | Environment, Development and Sustainability | 10.1007/s10668-021-01686-5 | R03134.pdf |
| R03178 | B | DUVIDA | N | 2022 | Gillis A. et al. | Reducing fume hood energy use in US undergraduate classes by leveraging interpersonal efficacy and extrinsic rewards | Current Research in Ecological and Social Psychology | 10.1016/j.cresp.2022.100063 | R03178.pdf |
| R03228 | B | DUVIDA | N | 2022 | Stere, S et al. | Reorganizing Students Acces in University Politehnica of Bucharest Campus and Influences on Car Traffic Externalities | ROMANIAN JOURNAL OF TRANSPORT INFRASTRUCTURE | 10.2478/rjti-2022-0015 | R03228.pdf |
| R03230 | B | DUVIDA | N | 2024 | Hall D. | Reporting of and policy on greenhouse gas emissions from air travel at Canadian universities | International Journal of Sustainability in Higher Education | 10.1108/ijshe-03-2023-0102 | R03230.pdf |
| R03241 | B | DUVIDA | N | 2026 | Wang L. | Research on Campus Vehicle Low-Carbon Path Planning Based on Optimized Ant Colony Algorithm | Advances in Transdisciplinary Engineering | 10.3233/atde260210 | R03241.pdf |
| R03254 | B | DUVIDA | N | 2024 | Hu X. et al. | Research on Student Management Platform Based on Big Data Under Low-Carbon Environment | International Journal of e-Collaboration | 10.4018/ijec.348329 | R03254.pdf |
| R03285 | B | DUVIDA | N | 2024 | Zou R. et al. | Responsive District Heating for a Sustainable Power Grid | Proceedings of the Annual Hawaii International Conference on System Sciences | sem DOI | R03285.pdf |
| R03312 | B | DUVIDA | S | 2026 | Yu Y. | Ride-sharing across university campuses: Matching user demands and reducing the carbon footprint | Sustainable Futures | 10.1016/j.sftr.2026.101722 | R03312.pdf |
| R03318 | B | DUVIDA | N | 2024 | Chen C. et al. | Robust multi-scale time series prediction for building carbon emissions with explainable deep learning | Energy and Buildings | 10.1016/j.enbuild.2024.114159 | R03318.pdf |
| R03333 | B | DUVIDA | N | 2023 | Berhamovic A. | Royal College of Music: Carbon Management Plan | Journal of Sustainability Perspectives | 10.14710/jsp.2023.20477 | R03333.pdf |
| R03341 | B | DUVIDA | N | 2026 | Milner D. et al. | Sand-Based Thermal Storage for Building Heating Applications: A District Energy Case Study | Asia-Pacific Journal of Science and Technology | 10.22299/apst.2026.269752 | R03341.pdf |
| R03348 | B | DUVIDA | N | 2026 | Pahlavan H.M. et al. | Scenario-based analysis of energy retrofit strategies and their impacts on building energy demand using a validated multi-building energy model: A university campus case study | Energy and Buildings | 10.1016/j.enbuild.2026.116956 | R03348.pdf |
| R03349 | B | DUVIDA | N | 2025 | Hemmuang C. et al. | Scenario-Based and Sensitivity-Driven Energy Management for Carbon-Neutral University Campuses in KMUTT | 2025 7th International Conference on Power, Energy and Innovations, ICPEI 2025 - Proceedings | 10.1109/icpei66116.2025.11282648 | R03349.pdf |
| R03350 | B | DUVIDA | N | 2025 | Buics L. et al. | Scenario-Based Optimization of Public Service Workflows Using Control Theory and P-graph Methodology | Chemical Engineering Transactions | 10.3303/cet25120068 | R03350.pdf |
| R03358 | B | DUVIDA | N | 2026 | Dhavale T. et al. | Secure Web-based Ride-Sharing Platform using Route Matching | Proceedings of 6th International Conference on Expert Clouds and Applications, ICOECA 2026 | 10.1109/icoeca68095.2026.11485341 | R03358.pdf |
| R03371 | B | DUVIDA | S | 2026 | Prantl T. et al. | Server-side performance and environmental impact evaluation of a hybrid e-learning website | Discover Applied Sciences | 10.1007/s42452-025-08059-x | R03371.pdf |
| R03372 | B | DUVIDA | N | 2025 | Marquet L. et al. | Setting reference GHG emissions for research activities | Journal of Cleaner Production | 10.1016/j.jclepro.2025.147017 | R03372.pdf |
| R03392 | B | DUVIDA | N | 2025 | Langner N. et al. | Simplified Energetic Assessment of Complex Properties through Single-Zone Modeling | Building Simulation Conference Proceedings | 10.26868/25222708.2025.1277 | R03392.pdf |
| R03426 | B | DUVIDA | N | 2025 | Amico D. et al. | Smart Parking Optimal Design for Renewable Energy Communities Integration in Power System | Conference Proceedings - 2025 IEEE International Conference on Environment and Electrical Engineering and 2025 IEEE Industrial and Commercial Power Systems Europe, EEEIC / I and CPS Europe 2025 | 10.1109/eeeic/icpseurope64998.2025.11169292 | R03426.pdf |
| R03428 | B | DUVIDA | N | 2026 | Cuji-Cuji C.C. et al. | Smart Public Lighting as a Massive Data Infrastructure for Sustainable Cities: An IoT-Based Approach to Urban Energy Management | Sustainability (Switzerland) | 10.3390/su18147319 | R03428.pdf |
| R03453 | B | DUVIDA | N | 2022 | Alsulamy S. et al. | Solar PV Penetration Scenarios for a University Campus in KSA | Energies | 10.3390/en15093150 | R03453.pdf |
| R03498 | B | DUVIDA | N | 2025 | Hemmuang C. et al. | Strategic Energy Forecasting and Policy Design for Carbon-Neutral University Campuses in KMUTT | 2025 7th International Conference on Power, Energy and Innovations, ICPEI 2025 - Proceedings | 10.1109/icpei66116.2025.11282842 | R03498.pdf |
| R03536 | B | DUVIDA | N | 2023 | Hane Y. et al. | Study on energy conservation in experimental facilities by changing users’ behavior | BIO Web of Conferences | 10.1051/bioconf/20236205002 | R03536.pdf |
| R03538 | B | DUVIDA | N | 2026 | Ma L. et al. | Study on Low-Carbon Planning and Design Strategies for University Campus Built Environment | Buildings | 10.3390/buildings16071274 | R03538.pdf |
| R03539 | B | DUVIDA | N | 2022 | Wang R. et al. | Study on Prediction of Energy Conservation and Carbon Reduction in Universities Based on Exponential Smoothing | Sustainability (Switzerland) | 10.3390/su141911903 | R03539.pdf |
| R03558 | B | DUVIDA | N | 2025 | Akram M.N. et al. | Supporting Sustainable Development Goals with Second-Life Electric Vehicle Battery: A Case Study | Sustainability (Switzerland) | 10.3390/su17146307 | R03558.pdf |
| R03568 | B | DUVIDA | N | 2025 | Eisinger B. et al. | Sustainability and Energy Efficiency in Administrative Processes: A Control Theory Approach with P-graph Optimization | Chemical Engineering Transactions | 10.3303/cet25120070 | R03568.pdf |
| R03570 | B | DUVIDA | N | 2024 | Buics L. et al. | Sustainability Aspects of Administrative Process Management: a Case Study Analysis | Chemical Engineering Transactions | 10.3303/cet24114081 | R03570.pdf |
| R03572 | B | DUVIDA | N | 2025 | Król K. | Sustainability Audit of University Websites in Poland: Analysing Carbon Footprint and Sustainable Design Conformity | Applied Sciences (Switzerland) | 10.3390/app15158666 | R03572.pdf |
| R03573 | B | DUVIDA | S | 2026 | Slusser V. | Sustainability Challenges and Opportunities in a University Police Fleet: A Case Study of Idling, Emissions, and Electrification Potential | Case Studies in the Environment | 10.1525/cse.2026.2882877 | R03573.pdf |
| R03574 | B | DUVIDA | N | 2025 | Contreras-Nuñez, R et al. | Sustainability diet index: a multi-criteria decision analysis proposal for culinary preparations-A case study | FRONTIERS IN NUTRITION | 10.3389/fnut.2025.1586886 | R03574.pdf |
| R03578 | B | DUVIDA | S | 2023 | Ding Y. et al. | Sustainability in endoscopy: online endoscopy education platform significantly reduces carbon footprint of patient travel | Clinical Medicine, Journal of the Royal College of Physicians of London | 10.7861/clinmed.23-6-s125 | R03578.pdf |
| R03606 | B | DUVIDA | N | 2022 | Tian X. et al. | Sustainable design of Cornell University campus energy systems toward climate neutrality and 100% renewables | Renewable and Sustainable Energy Reviews | 10.1016/j.rser.2022.112383 | R03606.pdf |
| R03616 | B | DUVIDA | N | 2025 | Valai Ganesh S. et al. | Sustainable electronic waste management framework for academic institutions in India | Scientific Reports | 10.1038/s41598-025-24278-z | R03616.pdf |
| R03625 | B | DUVIDA | N | 2025 | Zhu, XR et al. | Sustainable food waste management in university canteens: Life cycle and techno-economic analysis of reactor composting systems | SUSTAINABLE MATERIALS AND TECHNOLOGIES | 10.1016/j.susmat.2025.e01750 | R03625.pdf |
| R03631 | B | DUVIDA | N | 2026 | Srasuay K. et al. | Sustainable Institutional Shuttle Fleet Electrification: Techno-Economic and Carbon-Payback Assessment of Distributed PV–BESS Charging Sized via Closed-Form KKT Active-Constraint Analysis | Sustainability (Switzerland) | 10.3390/su18125951 | R03631.pdf |
| R03635 | B | DUVIDA | N | 2024 | Kaszuba A. et al. | SUSTAINABLE MOBILITY CHALLENGES – CASE STUDY OF THE OFFSHORE CENTER IN GDANSK TRANSPORT ACCESSIBILITY; [WYZWANIA ZRÓWNOWAŻONEJ MOBILNOŚCI – STUDIUM PRZYPADKU DOSTĘPNOŚCI TRANSPORTOWEJ CENTRUM OFFSHORE W GDAŃSKU] | Economics and Environment | 10.34659/eis.2024.90.3.843 | R03635.pdf |
| R03637 | B | DUVIDA | N | 2023 | Kaszuba A. et al. | Sustainable Mobility Planning Prerequisites and Perspectives-Gdynia Maritime University Case Study | TransNav | 10.12716/1001.17.04.25 | R03637.pdf |
| R03638 | B | DUVIDA | N | 2024 | Tolentino, S et al. | Sustainable mobility policies at Universities: What after the pandemic? | CASE STUDIES ON TRANSPORT POLICY | 10.1016/j.cstp.2024.101155 | R03638.pdf |
| R03642 | B | DUVIDA | N | 2024 | Koiwanit J. et al. | Sustainable Practices and Environmental Impact Assessment in a Lifelong Learning Center | Proceedings of the World Congress on New Technologies | 10.11159/icepr24.109 | R03642.pdf |
| R03652 | B | DUVIDA | N | 2024 | Magoo C. et al. | Sustainable Universities Initiative: A Comprehensive approach for assessing and mitigating Carbon Emissions | 2024 5th IEEE Global Conference for Advancement in Technology, GCAT 2024 | 10.1109/gcat62922.2024.10924018 | R03652.pdf |
| R03656 | B | DUVIDA | N | 2024 | Stephan A. et al. | Sustaining the future by using university campuses as material and greenhouse gas emissions banks | Proceedings of the International Conference of Architectural Science Association | sem DOI | R03656.pdf |
| R03663 | B | DUVIDA | N | 2022 | Wai R.-J. | Systematic Design of Energy-Saving Action Plans for Taiwan Campus by Considering Economic Benefits and Actual Demands | Energies | 10.3390/en15186530 | R03663.pdf |
| R03676 | B | DUVIDA | N | 2023 | Sambhi S. et al. | Technical and 2E Analysis of Hybrid Energy Generating System with Hydrogen Production for SRM IST Delhi-NCR Campus | Designs | 10.3390/designs7020055 | R03676.pdf |
| R03680 | B | DUVIDA | N | 2025 | Krstevska M.C. et al. | Technical and Techno-Economic Feasibility Analysis of a University-Scale Virtual Power Plant | 14th International Conference on Renewable Energy Research and Applications, ICRERA 2025 | 10.1109/icrera66237.2025.11283780 | R03680.pdf |
| R03685 | B | DUVIDA | N | 2023 | Lazaroiu A.C. et al. | Technico-economic analysis of EV Charging Station in Smart Grid | 2023 IEEE International Conference on Electrical Systems for Aircraft, Railway, Ship Propulsion and Road Vehicles and International Transportation Electrification Conference, ESARS-ITEC 2023 | 10.1109/esars-itec57127.2023.10114822 | R03685.pdf |
| R03690 | B | DUVIDA | N | 2025 | Strobel M. et al. | Techno-economic analysis of an integrated green hydrogen production into a combined cooling, heating, and power (CCHP) system for a university campus | Applied Thermal Engineering | 10.1016/j.applthermaleng.2025.126997 | R03690.pdf |
| R03701 | B | DUVIDA | N | 2025 | Tariq A.H. et al. | Techno-economic and composite performance assessment of fuel cell-based hybrid energy systems for green hydrogen production and heat recovery | International Journal of Hydrogen Energy | 10.1016/j.ijhydene.2024.04.018 | R03701.pdf |
| R03708 | B | DUVIDA | N | 2025 | Kajal, MKH et al. | Techno-economic and resilience optimization of a university microgrid: A dual-tool approach | ENERGY REPORTS | 10.1016/j.egyr.2025.10.034 | R03708.pdf |
| R03710 | B | DUVIDA | N | 2023 | Islam M.A. et al. | Techno-Economic Assessment of Electric Bus for Student Transportation Services: A Case Study | 2023 5th International Conference on Sustainable Technologies for Industry 5.0, STI 2023 | 10.1109/sti59863.2023.10464424 | R03710.pdf |
| R03715 | B | DUVIDA | N | 2025 | Tacda E.A. et al. | Techno-Economic Evaluation of a Grid-Connected Rooftop Solar PV System at Caraga State University - Cabadbaran Campus Buildings | 2025 5th Asian Conference on Innovation in Technology, ASIANCON 2025 | 10.1109/asiancon66527.2025.11280831 | R03715.pdf |
| R03739 | B | DUVIDA | N | 2023 | Prakash A. et al. | Technological Assessment of a 130 KW Grid-Connected Rooftop Solar Power Plant: A Case Study at BAU Sabour, India | Proceedings of the 2023 1st International Conference on Cyber Physical Systems, Power Electronics and Electric Vehicles, ICPEEV 2023 | 10.1109/icpeev58650.2023.10391924 | R03739.pdf |
| R03741 | B | DUVIDA | N | 2025 | Raho, B et al. | Technological, economic, and emission analysis of the oxy-combustion process | APPLIED ENERGY | 10.1016/j.apenergy.2024.124821 | R03741.pdf |
| R03777 | B | DUVIDA | N | 2024 | Fuchs P.G. et al. | The carbon footprint at quality and environmental university consortium – QualEnv | International Journal of Sustainability in Higher Education | 10.1108/ijshe-11-2022-0376 | R03777.pdf |
| R03789 | B | DUVIDA | N | 2022 | Liu H.-Y. et al. | The Carbon Inventory of the Reuse Phase’s Life Cycle: The Example of the Reconstruction of a Zero-Carbon Campus on an Unused Military Camp | Sustainability (Switzerland) | 10.3390/su14031064 | R03789.pdf |
| R03856 | B | DUVIDA | N | 2026 | Ronaghi M. et al. | The impact of environmental research, climate action and information technology on carbon dioxide emissions at top US universities | Smart and Sustainable Built Environment | 10.1108/sasbe-05-2025-0262 | R03856.pdf |
| R03882 | B | DUVIDA | N | 2024 | Wang J. et al. | The limited potential of soil and vegetation in urban greenspace for nature-based offsetting of institutional carbon emissions | Soil Use and Management | 10.1111/sum.13081 | R03882.pdf |
| R03902 | B | DUVIDA | N | 2023 | Savenkova E. et al. | The practice of waste management in the RUDN University | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1194/1/012025 | R03902.pdf |
| R03919 | B | DUVIDA | N | 2026 | Pei X. et al. | The Role of Campus Buildings in Energy Conservation and Carbon Reduction of China: A Case Study Based on Hybrid Data-Driven Modeling | Energy and Built Environment | 10.1016/j.enbenv.2026.04.003 | R03919.pdf |
| R03962 | B | DUVIDA | N | 2025 | Delfino F. et al. | The University of Genova Climate Policies | Journal of Sustainability Perspectives | 10.4170/jsp.2025.29880 | R03962.pdf |
| R03973 | B | DUVIDA | N | 2024 | Maters E. et al. | The Way Forward in the Energy Transition; Good Practices and Challenges at Wageningen University & Research | Journal of Sustainability Perspectives | 10.14710/jsp.2024.24798 | R03973.pdf |
| R04026 | B | DUVIDA | N | 2026 | Mohseni Pahlavan H. et al. | Towards a Positive Energy District: Energy Efficiency Strategies for an Existing University Campus | Energies | 10.3390/en19030604 | R04026.pdf |
| R04045 | B | DUVIDA | N | 2023 | El-Khattam W. et al. | Towards Efficient Energy Usage at Ain Shams University Campus | Journal of Sustainability Perspectives | 10.14710/jsp.2023.21646 | R04045.pdf |
| R04058 | B | DUVIDA | N | 2025 | Anne O. et al. | Towards Sustainable Campus Development: A Case Study of Klaipeda University | E3S Web of Conferences | 10.1051/e3sconf/202560805015 | R04058.pdf |
| R04060 | B | DUVIDA | N | 2024 | Barragán D.E.C. et al. | Towards Sustainable Development Based on University Microgrids | ETCM 2024 - 8th Ecuador Technical Chapters Meeting | 10.1109/etcm63562.2024.10746179 | R04060.pdf |
| R04067 | B | DUVIDA | N | 2024 | D’Apuzzo M. et al. | Towards the Evaluation of Carbon Footprint for University Communities’ Mobility: Challenges, Opportunities, and Reduction Strategies | 2024 3rd International Conference on Sustainable Mobility Applications, Renewables and Technology, SMART 2024 | 10.1109/smart63170.2024.10815400 | R04067.pdf |
| R04079 | B | DUVIDA | N | 2027 | Waldorf, I et al. | Tradable credit schemes to decarbonize commuting trips: Insights from a field trial in a university setting | TRANSPORTATION RESEARCH PART A-POLICY AND PRACTICE | 10.1016/j.tra.2026.105335 | R04079.pdf |
| R04092 | B | DUVIDA | N | 2025 | Pans M.A. et al. | Transition pathways for a gas supplied district heating network to an ultra low carbon district heating network: A case study for Holywell Park, Loughborough University | Renewable Energy | 10.1016/j.renene.2025.123841 | R04092.pdf |
| R04095 | B | DUVIDA | N | 2022 | Bumbiere K. et al. | Transition to Climate Neutrality at University Campus. Case Study in Europe, Riga | Environmental and Climate Technologies | 10.2478/rtuect-2022-0071 | R04095.pdf |
| R04170 | B | DUVIDA | N | 2023 | Massucco S. et al. | University of Genoa best practices in managing Energy and Climate Change | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1194/1/012001 | R04170.pdf |
| R04181 | B | DUVIDA | N | 2024 | Malatse K.T. et al. | Unlocking Sustainability Potential: UCT's Solar PV Systems as a Living Lab Model | Proceedings of the 32nd Southern African Universities Power Engineering Conference, SAUPEC 2024 | 10.1109/saupec60914.2024.10445041 | R04181.pdf |
| R04200 | B | DUVIDA | N | 2026 | dos Santos N.G. et al. | Use of Emissions Control Indicators as a Tool to Guide NZEB Carbon Retrofits in Brazilian Public Universities: A Case Study | Lecture Notes in Civil Engineering | 10.1007/978-3-032-34930-9_103 | R04200.pdf |
| R04209 | B | DUVIDA | N | 2022 | Johnston A. et al. | Using DIMPACT to calculate the carbon impact of digital publishing at Cambridge University Press & Assessment | Learned Publishing | 10.1002/leap.1506 | R04209.pdf |
| R04286 | B | DUVIDA | N | 2026 | Martínez-Rodríguez L. et al. | Which buildings should be decarbonised first? A bottom-up data-driven method for urban energy planning | Energy Reports | 10.1016/j.egyr.2026.109763 | R04286.pdf |
| R00840 | B | DUVIDA | N | 2024 | Zhang A.W. et al. | Changing the default meal option at university events to reduce harmful environmental impacts: Six randomized controlled trials | Appetite | 10.1016/j.appet.2024.107572 | R00840.pdf |
| RF023 | R | INCLUIR | N | 2026 | Alasem R., Sethi R., Alrahhal M., Nabi S. | Quantifying Carbon Abatement from Campus Solar Photovoltaics: An Empirical Case Study | Sustainability (Switzerland) | 10.3390/su182111422 | RF023.pdf |
| RF030 | R | INCLUIR | N | 2026 | Purwaningsih R., Sinaga R.S.W., Putri A.A.A. | Measuring and Evaluating Carbon Emissions: A Case Study of The Faculty of Engineering, Diponegoro University | E3S Web of Conferences | 10.1051/e3sconf/202675102011 | RF030.pdf |
| RF048 | R | INCLUIR | N | 2026 | Abdullah M., Martuti N.K.T., Prihanto T., Aji A., Therawati C.A., Kaewsong K. | Six-Year Dynamics of Campus Carbon Footprint at Universitas Negeri Semarang as a Basis for a Net-Zero Campus Strategy | IOP Conference Series: Earth and Environmental Science | 10.1088/1755-1315/1671/1/012028 | RF048.pdf |
| RF051 | R | INCLUIR | N | 2026 | Alrehaili O. | Carbon Footprint of King Saud University’s Main Campus: Challenges Toward Carbon Neutrality | Sustainability (Switzerland) | 10.3390/su182111153 | RF051.pdf |
| RF066 | R | INCLUIR | S | 2025 | Giusti G., Farrapo Junior A.C., Silva D.V., Silva D.A.L. | Linking the UN sustainable development goals to life cycle impact applied to a university campus | International Journal of Sustainability in Higher Education | 10.1108/IJSHE-08-2023-0389 | RF066.pdf |
| RF086 | R | INCLUIR | N | 2025 | Garforth P.J., Nealon M.A., Paseiro N., Sinnock H., Albers L.A. | Campus and Community Decarbonization – Campus as a Living Classroom of Transformative Energy Performance | ASEE Annual Conference and Exposition, Conference Proceedings | 10.18260/1-2--56051 | RF086.pdf |
| RF095 | R | INCLUIR | N | 2026 | Singh N., Kushwaha V.B. | Analysis of scope 2 greenhouse gas emissions associated with electricity consumption at Deen Dayal Upadhyaya Gorakhpur University, India | Discover Environment | 10.1007/s44274-026-01073-9 | RF095.pdf |
| RF096 | R | INCLUIR | S | 2023 | Giusti G., Farrapo Junior A.C., Sigahi T.F.A.C., Saltorato P., Vieira J.G.V., Silva D.A.L. | A multicriteria approach for consumption footprint in higher education institutions before and during the COVID-19 pandemic | International Journal of Life Cycle Assessment | 10.1007/s11367-023-02225-2 | RF096.pdf |
| RF118 | R | INCLUIR | N | 2026 | Di Marco G., Heesbeen E.J., Chemtob B., Reiprich J.W., Xenaki K.A.T., van Steenbergen M.J., van den Dikkenberg A., van de Leeuw W., Nelissen A.F., Sprangers J., Schell B., Masereeuw R., Carreon J.R., Vermonden T. | From grassroots to strategy: advancing laboratory sustainability at Utrecht university | RSC Advances | 10.1039/d6ra04362c | RF118.pdf |

## 7. MATRIZES DE EVIDÊNCIA E QUALIDADE

Todas as matrizes abaixo estão **por executar**; nada foi extraído.

- **Planilha de elegibilidade** (uma linha por relatório): ID, revisor, decisão (INCLUIR/EXCLUIR), motivo principal (I01–I06, E01–E08), trecho e página que sustentam a decisão, data. Amostra independente de ≥ 20% para EASP; kappa e concordância bruta; consenso registrado.
- **Formulário de extração, nível 1** (todos os incluídos): identificação, instituição, método, escopos, modalidade, estrutura de unidades e tipo de estudo. **Nível 2** (~50 estudos pela regra de prioridade): todos os campos do Anexo C, seção 5 ("Entities to extract"), cada dado com página ou tabela de origem; ausência = "não informado", sem inferência. Piloto do formulário em 5 estudos; conferência de ≥ 20% por EASP.
- **Transparência T1–T10** (sim, parcial, não), por estudo, com trecho e página. Não somar em escore; não usar para excluir.
- **Matriz estudo × categoria de Escopo 3** (incluída, excluída com justificativa, não informada).
- **Regras:** relatórios múltiplos do mesmo estudo são consolidados em um estudo (ex.: RF066 + RF096 + Silva et al., 2021); estudos com dados insuficientes para I06 são excluídos na elegibilidade com motivo; textos não recuperados ficam no PRISMA (seção 13.3).
- **Síntese:** descritiva e narrativa, organizada por QP1–QP5 e pelos eixos de modalidade e estrutura; proporções com numerador e denominador; "não informado" contado à parte; comparação com as frequências de Paredes-Canencio et al. (2024); análises de sensibilidade por idioma, tipo de documento e origem do registro (bases × rastreio).
- **Critérios de conclusão:** PR1 sustentado se a maioria dos estudos tratar de campus presencial; PR2 se EAD ou operação distribuída forem minoria e sem método compartilhado; PR3 se fronteiras e Escopo 3 diferirem a ponto de impedir comparação direta.

## 8. CORPUS, BIBLIOMETRIA E PLANO DE FIGURAS

- **Corpus A (RSL):** estudos incluídos após a elegibilidade por texto completo (a definir).
- **Corpus B (bibliometria):** pelo protocolo, os registros de Scopus e WoS aprovados na triagem de título e resumo (638), com metadados completos. Os 9 do rastreio podem ser acrescentados com o CSV Scopus do rastreio, identificados à parte. Para montar o Corpus B, filtre as exportações originais pelos DOIs e títulos dos 638 (o vínculo DOI/título está em `triagem_v3_KLP_EASP_consenso.xlsx`; os IDs de origem por cópia estavam em `registros_unicos.csv`, coluna `all_ids`, se o doutorando o fornecer). Use preferencialmente os arquivos BibTeX da Scopus e os `savedrecs` da WoS, que trazem referências citadas. Ao fundir Scopus e WoS no bibliometrix, deduplique de novo e documente.
- O Corpus B não é um subconjunto de acesso aberto e não mede qualidade.

| ID | Figura e propósito | Dado/campo necessário | Função/pacote a verificar | Corpus | Estado |
|---|---|---|---|---|---|
| FIG01 | Fluxograma PRISMA 2020 com "outros métodos" | Contagens das seções 5.3 e da elegibilidade | Modelo oficial PRISMA | A | Realizável após a elegibilidade |
| FIG02 | Produção científica anual | PY | `biblioAnalysis()` / `plot()` | B | Realizável |
| FIG03 | Países, com colaboração nacional e internacional | C1 / AU_CO | `biblioAnalysis()`, `metaTagExtraction()`, `biblioNetwork()` | B | Realizável (verificar afiliações) |
| FIG04 | Periódicos mais relevantes / Bradford | SO | `bradford()` | B | Realizável |
| FIG05 | Coocorrência de palavras-chave | DE / ID | `biblioNetwork()` + `networkPlot()` | B | Realizável |
| FIG06 | Mapa temático | DE / ID | `thematicMap()` | B | Realizável |
| FIG07 | Mapa de lacunas por modalidade e estrutura | Matriz de extração | Tabela ou heatmap próprio | A | Depende da extração |
| FIG08 | Evolução temática | DE / ID / PY | `thematicEvolution()` | B | Só se houver registros por ano suficientes (recorte de 5 anos) |
| FIG09 | Cocitação ou acoplamento | CR | `biblioNetwork()` / `couplingMap()` | B | Opcional; exige referências citadas |
| FIG11 | Transparência T1–T10 | Julgamentos efetivos | Gráfico de barras empilhadas | A | Depende da avaliação |
| FIG12 | Forest plot | — | — | — | **Inaplicável** (sem metanálise) |

Selecione 5 a 7 figuras para caber em ~30 páginas: FIG01, FIG02, FIG03 ou FIG04, FIG05 ou FIG06, FIG07 e FIG11 são as prioritárias.

**Script R reprodutível (esqueleto, não executado):**

```r
# Ajustar formato e caminho de exportações reais e registrar a versão usada.
install.packages('bibliometrix')
library(bibliometrix)
S <- convert2df('export_5b9d0310-f9eb-49ec-831a-2d55ee302db7_2026-11-19T124553.934774306.bib', dbsource='scopus', format='bibtex')
W <- convert2df(c('savedrecs1.txt','savedrecs2.txt','savedrecs3.txt','savedrecs4.txt','savedrecs5.txt','savedrecs6.txt'), dbsource='wos', format='plaintext')
M <- mergeDbSources(S, W, remove.duplicated=TRUE)
# Filtrar M para os 638 registros aprovados na triagem (por DOI e, na falta, por título normalizado) e registrar a contagem final.
results <- biblioAnalysis(M, sep=';')
summary(results, k=10, pause=FALSE)
# Exemplo condicional, apenas se DE/ID estiverem presentes:
Net <- biblioNetwork(M, analysis='co-occurrences', network='keywords', sep=';')
networkPlot(Net, n=30, type='fruchterman', labelsize=0.7)
```

O código acima **não foi executado**; valide os argumentos na documentação da versão instalada e registre versão do R e do pacote, parâmetros, arquivo de entrada e exportações.

## 9. ESTRUTURA DE ARTIGO ABNT — ATÉ ~30 PÁGINAS DIAGRAMADAS

| Seção | Previsão aproximada |
|---|---:|
| Título, resumo, abstract, palavras-chave | 1–2 p. |
| 1. Introdução: justificativa, pergunta (QP1–QP5), objetivos, pressupostos PR1–PR3 | 3–4 p. |
| 2. Fundamentação: pegada de carbono de IES, GHG Protocol e escopos, revisões anteriores (Paredes-Canencio et al., 2024; Valls-Val e Bovea, 2021; Zawacki-Richter e Cefa, 2026), EAD e operação distribuída | 3–4 p. |
| 3. Método: protocolo e emenda, bases e strings, sentinelas, deduplicação, triagem e concordância, rastreio, elegibilidade, extração, transparência, bibliometria, uso de IA | 5–6 p. |
| 4. Resultados: seleção (PRISMA), caracterização, quantificação (QP1), modalidade e estrutura (QP2), Escopo 3 (QP3), indicadores (QP4), lacunas (QP5), bibliometria | 8–9 p. |
| 5. Discussão: comparação com 2024, PR1–PR3, implicações para IES a distância e multicampus, limitações | 3–4 p. |
| 6. Conclusões | 1–2 p. |
| Referências | 3–4 p. |

Normas: NBR 6022:2018 (artigo), NBR 10520:2023 (citações), NBR 6023:2025 (referências), NBR 6028:2021 (resumos); validar versões vigentes e as regras do periódico-alvo, que prevalecem. Incluir seções de financiamento, conflitos de interesse (seção 3.6) e uso de IA. Métodos no pretérito só depois de realizados. Distinguir literatura de fundamentação do corpus de síntese.

**Limitações a relatar (já conhecidas):** duas bases principais; sem terceiro revisor; dupla avaliação de 20%, não do total; 62 textos não recuperados (viés de acesso, sobretudo editoras pagas); idiomas restritos; teses, dissertações e literatura cinzenta fora; o termo "polo" sem equivalente estável em inglês; vínculo dos revisores com o grupo Vitru; ruído da string sensível (muitos estudos citam "universidade" só no resumo).

## 10. AUDITORIA E CHECKLISTS DO MANUSCRITO

Conferir todas as 42 entradas PRISMA 2020 (27 itens principais) e as 16 entradas PRISMA-S do Anexo B. Criar a tabela `item | situação (conforme/não aplicável/pendente) | página/seção | evidência`. Marcar como "não aplicável", com justificativa, os itens de medidas de efeito, métodos de síntese estatística, viés de publicação e certeza da evidência. Para PRISMA-S, documentar bases, plataformas, strings literais, filtros, datas, rastreio de citações, sentinelas e deduplicação (seções 4 e 5 deste dossiê).

## 11. ANEXO A — INFORMAÇÃO 1 INTEGRAL

Inserido integralmente ao final deste arquivo, na seção "ANEXO A — REFERÊNCIA INTEGRAL DA INFORMAÇÃO 1".

## 12. ANEXO B — INFORMAÇÃO 2 INTEGRAL

Inserido integralmente ao final deste arquivo, na seção "ANEXO B — REFERÊNCIA INTEGRAL DA INFORMAÇÃO 2".

## 13. INVENTÁRIO DE ANEXOS TRANSFERÍVEIS

**Este MD não contém os PDFs nem as exportações.** Anexe ou conecte, no Claude Science, os arquivos abaixo.

### 13.1 Obrigatórios

| Arquivo | Conteúdo | Onde está |
|---|---|---|
| Pasta `pdfs` (585 PDFs: `R#####.pdf` e `RF###.pdf`) | Textos completos verificados | Computador do doutorando: `/home/kleber/Doutorado/RSL/pdfs` |
| `inventario_585_textos_completos.csv` | Os 585 com metadados, resumo, palavras-chave, decisão T/A, marcador EAD e arquivo | Enviado junto com este dossiê |
| `nao_recuperados_62_2026-12-21.csv` | Os 62 não recuperados com motivo | Enviado junto com este dossiê |
| `triagem_v3_KLP_EASP_consenso.xlsx` | Triagem T/A dos 4.316 (decisões, códigos, amostra, concordância) | Doutorando |
| `pretriagem_rastreio_QFW_final_2026-12-21.xlsx` e `pretriagem_rastreio_QBW_final_2026-12-21.xlsx` | Triagem do rastreio | Doutorando |

### 13.2 Para a bibliometria (Corpus B)

| Arquivo | Fonte |
|---|---|
| `export_5b9d0310-f9eb-49ec-831a-2d55ee302db7_2026-11-19T124553.934774306.bib` | Scopus, Q-SCO-S (BibTeX) |
| `export_617cbb23-23ad-44b7-96c1-29c6748bbe28_2026-11-19T124407_77408941.csv` | Scopus, Q-SCO-S (CSV) |
| `savedrecs1.txt` a `savedrecs6.txt` | WoS, Q-WOS-S (registro completo com referências) |
| `savedrecs.txt` | SciELO CI, Q-SCI |
| `ERIC2026-11-19_07.47.46.nbib` | ERIC, Q-ERIC |
| `Q-FW-SEED.csv` | Scopus, cited by do rastreio |
| `relatorio_deduplicacao.md`, `regras_pretriagem.md` | Documentação do método |

Outros arquivos da sessão anterior cuja função não está documentada aqui (exportações de 18/11 e `savedrecs8.txt`): `PENDENTE` confirmar com o doutorando se são piloto ou listas de revisões antes de usar.

### 13.3 Os 62 relatórios não recuperados

| Motivo | INCLUIR | DÚVIDA | Total |
|---|---:|---:|---:|
| Pago: periódico ou anais sem assinatura CAPES | 16 | 11 | 27 |
| Pago: capítulo de livro Springer sem assinatura CAPES | 9 | 9 | 18 |
| Texto não localizado | 1 | 10 | 11 |
| Bloqueio técnico ou sem PDF online | 3 | 1 | 4 |
| Pedido ao autor sem resposta (R00131, R00403) | 0 | 2 | 2 |
| **Total** | **29** | **33** | **62** |

Possíveis duplicatas entre os 62: R00809/R02931 e R04027/R04028. Tentativas feitas em 06–08/12/2026 (Portal CAPES, OpenAlex, Google Acadêmico, sites das editoras) e pedidos aos autores.

| ID | T/A | Motivo | Observação | Possível duplicata | DOI | Título |
|---|---|---|---|---|---|---|
| R02061 | INCLUIR | Bloqueio técnico ou sem PDF online | PRISMA: reports not retrieved — site responde 403 (tentado 07-08/12/2026) |  | 10.56899/151.03.10 | Greenhouse Gas Emissions Inventory of a University in the Philippines: the case of UP Cebu |
| R03916 | DUVIDA | Bloqueio técnico ou sem PDF online | PRISMA: reports not retrieved — site com certificado inválido (tentado 07-08/12/2026) |  | 10.37467/revhuman.v12.4710 | The road to sustainability in universities The Case of The Autonomous University of Bucaramanga; [EL CAMINO HACIA LA SOSTENIBILIDAD EN LAS UNIVERSIDADES Caso: Universidad Autónoma de Bucaramanga (Colombia)] |
| R04014 | INCLUIR | Bloqueio técnico ou sem PDF online | PRISMA: reports not retrieved — SciTePress, captcha (tentado 07-08/12/2026) |  | 10.5220/0012436200003639 | Toward Pareto-Optimal Investment Mix to Achieve Carbon Neutrality: A Case Study |
| R04025 | INCLUIR | Bloqueio técnico ou sem PDF online | PRISMA: reports not retrieved — sem PDF online (EnvironmentAsia/NRCT) (tentado 07-08/12/2026) |  | 10.14456/ea.2025.55 | Towards a Low-carbon University: Pathways for Ho Chi Minh City University of Industry and Trade |
| R00499 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-16-5281-3_4 | Assessing the Carbon Foot Print of an Ayurveda Medical Institute: A Case of National Institute of Ayurveda, Jaipur, India |
| R00504 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-032-19652-1_26 | Assessing the Carbon Footprint of Meals: A Case Study from a Portuguese College Canteen |
| R00677 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-98290-3_32 | Calculation of the Carbon Footprint of the Universidad de las Fuerzas Armadas ESPE with the Support of IoT Devices |
| R00712 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-032-01036-0_16 | Carbon Emission Accounting for Green Campuses in a Dual Carbon Context |
| R00751 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-16-7920-9_2 | Carbon Footprint Assessment from Purchased Electricity Consumption and Campus Commute in Universiti Malaysia Perlis (UniMAP): Pre- and During COVID19 Pandemic |
| R00814 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-97-0126-1_69 | Case Study Toward a Smart Building |
| R00937 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-90046-4_19 | Comparative Analysis of Carbon Footprints in Higher Education Institutions: What Can We Learn from University Campuses in Cairo, Beirut, and Cape Town? |
| R00988 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-97-1514-5_8 | Comprehensive Workflow for Documenting Corporate Commuting Emissions: A University Case Study with Two Alternative Approaches |
| R01052 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-42917-0_28 | Critical Evaluation of Methods for Calculating the Carbon Footprint: The Experience of RUDN University |
| R01841 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-71926-4_53 | Exploring University Campus Restaurant Food Waste for Biogas Production Potential |
| R02198 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-97-0751-5_17 | Impact of Movement Control Order on Carbon Footprint Generation from Solid Waste in Higher Learning Institutions |
| R02206 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-95-3853-9_48 | Impact of Rooftop Solar PV Plant on Low Voltage Distribution Power Networks of Educational Building |
| R02270 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-71076-6_16 | Increasing Energy Efficiency in Bosnia and Herzegovina – Investment Analysis of UNMO Rectorate Building |
| R02603 | INCLUIR | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-032-08652-5_38 | Measuring the Carbon Footprint of Selected Schools at the University of Jordan |
| R02681 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-3-031-36957-5_1 | Motorized Mobility on a Latin American University Campus: A Preliminary Study Focused on Sustainability |
| R02751 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-99-8842-6_15 | Net-Zero Development in Educational Campuses—A Case Study of Nalanda University Campus at Rajgir |
| R02857 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-96-5069-9_49 | Optimising University Space Usage for Energy and Carbon Management, a UK Case Study |
| R03821 | DUVIDA | Pago: capítulo de livro Springer sem assinatura CAPES | PRISMA: reports not retrieved — Springer capítulo de livro, sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1007/978-981-96-4301-1_19 | The Energy Transition of a University Campus Through Photovoltaic and Battery Storage Systems |
| R00398 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | referência achada (Filali 2022), sem PDF aberto |  | sem DOI | ANALYSIS OF ENERGY CONSUMPTION AND CO2 EMISSION: CASE SALAH BOUBNIDER CONSTANTINE 3 UNIVERSITY, ALGERIA |
| R00455 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — HSTalks (Henry Stewart), artigo pago, sem assinatura (tentado 07-08/12/2026) |  | 10.69554/beca4976 | Applying whole life carbon assessment to renewable energy infrastructure: Lessons from Lancaster University’s Net Zero Energy Project |
| R00532 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Springer, sem PDF pela CAPES (tentado 07-08/12/2026) |  | 10.1007/s10751-026-02466-1 | Assessment and mitigation of carbon footprint at the UPES, Dehradun, India |
| R00540 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — ASCE, sem assinatura (tentado 07-08/12/2026) |  | 10.1061/9780784486481.023 | Assessment of Carbon Neutrality and Campus Sustainability in an Educational Institution Campus: Case Study of COEP Technological University |
| R00543 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — AIP Conf. Proc., sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1063/5.0080576 | Assessment of CO2emanation in a solar steam cooking plant in Himalayan region: With and without preheated water |
| R00740 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — AIP Conf. Proc., sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1063/5.0110362 | Carbon Footprint and Climate Change: Perspective of Brunei Darussalam |
| R00773 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — AIP Conf. Proc., sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1063/5.0334272 | Carbon Footprint of Universitas Andalas Limau Manis Campus |
| R00809 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | ASHRAE Journal 2025, sem PDF aberto; possível duplicata de R02931 | R02931 | sem DOI | Case Study at the University of Toronto: Pathway to a Net Zero Emission Campus |
| R01032 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — De Gruyter, sem assinatura (tentado 07-08/12/2026) |  | 10.1515/ijeeps-2021-0186 | Correlation between electric energy use and CO2emissions in a university campus in Brazil |
| R01109 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — IIR Fridoc, exige login pago (tentado 07-08/12/2026) |  | 10.18462/iir.gl2024.1307 | Decarbonizing district energy: leveraging CO2 heat pumps at UBC Okanagan (Theoretical evaluation) |
| R01388 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Liebert/SAGE, sem assinatura (tentado 07-08/12/2026) |  | 10.1089/ees.2022.0384 | Ecological Food-Saving Potential of Mini-Grid Plate with Intelligent System: An Estimation from Canteens at a University in Beijing, China |
| R01550 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Taylor & Francis, sem acesso CAPES/CAFe (tentado 07-08/12/2026) |  | 10.1080/09613218.2026.2676149 | Energy rehabilitation of a university building system as a technical response to the Spanish blackout |
| R01771 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — AIP Conf. Proc., sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1063/5.0110628 | Examining Energy Consumption in a Higher Educational Institution - The Role of Smart Analytics |
| R02273 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — U. Chicago Press, sem assinatura (tentado 07-08/12/2026) |  | 10.1086/720450 | Increasing the Selection of Low-Carbon-Footprint Entrées through the Addition of New Menu Items and a Social Marketing Campaign in University Dining |
| R02293 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Journal of Green Building, restricted access, sem assinatura (tentado 07-08/12/2026) |  | 10.3992/jgb.20.3.343 | INFLUENCE OF OCCUPANCY BEHAVIORS ON CARBON EMISSIONS IN UNIVERSITY DORMITORIES USING DNAS FRAMEWORK: A CASE OF SUZHOU IN CHINA |
| R02430 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — AIP Conf. Proc., sem assinatura CAPES (tentado 07-08/12/2026) |  | 10.1063/5.0120221 | Is your web design sustainable? Empirical evaluation of university website top 50 UI greenmetrics rankings |
| R02931 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | ASHRAE Journal 2025, sem PDF aberto; possível duplicata de R00809 | R00809 | sem DOI | Pathway to a Net Zero Emission Campus |
| R03084 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Taylor & Francis, sem acesso CAPES/CAFe (tentado 07-08/12/2026) |  | 10.1080/00207233.2025.2560763 | Promoting sustainable mobility on a Latin American university campus: focus on air quality |
| R03163 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — OUP, sem assinatura (tentado 07-08/12/2026) |  | 10.1093/inteam/vjaf075 | Redefining sustainable commuting: emerging trends and pandemic-induced changes at the University of Wisconsin–Madison |
| R03174 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Inderscience, fora do Portal CAPES (tentado 07-08/12/2026) |  | 10.1504/ijgw.2023.134913 | Reducing carbon footprint: a sustainable and green campus case study |
| R03185 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Taylor & Francis, sem acesso CAPES/CAFe (tentado 07-08/12/2026) |  | 10.1080/17445302.2026.2648806 | Reducing the carbon footprint of hydrographic surveys using satellite-derived bathymetry and machine learning |
| R03822 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Academic Medicine/OUP, sem assinatura (tentado 07-08/12/2026) |  | 10.1097/acm.0000000000006181 | The Environmental and Human Health Impact of Virtual General Surgery Residency Interviews With an In-Person Second Look |
| R03833 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Emerald, sem assinatura (tentado 07-08/12/2026) |  | 10.1108/nfs-10-2022-0364 | The evaluation of menus’ adherence to sustainable nutrition and comparison with sustainable menu example in a Turkish university refectory |
| R04036 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Inderscience, fora do Portal CAPES (tentado 07-08/12/2026) |  | 10.1504/ijgw.2026.10077156 | Towards carbon neutrality in higher education: carbon emission accounting and mitigation pathways in a Chinese university campus |
| R04073 | INCLUIR | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — Inderscience, fora do Portal CAPES (tentado 07-08/12/2026) |  | 10.1504/ijgw.2024.141402 | Towards zero carbon emission at YTU Davutpasa Campus |
| R04098 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — loja Accuris/ASHRAE, pago (tentado 07-08/12/2026) |  | 10.63044/w26azi14 | Transitioning District Energy Systems: Integrating Sustainable Solutions for Efficient Heating |
| R04119 | DUVIDA | Pago: periódico/anais sem assinatura CAPES | PRISMA: reports not retrieved — ASME, sem assinatura (tentado 07-08/12/2026) |  | 10.1115/power2023-108708 | TRIGENERATION SYSTEM REPLACEMENT FOR A UNIVERSITY CENTRAL PLANT BOILER FACILITY |
| R00131 | DUVIDA | Pedido ao autor sem resposta |  |  | 10.1007/978-981-19-9822-5_268 | A New Approach of Energy and Carbon Management for a University Campus |
| R00403 | DUVIDA | Pedido ao autor sem resposta |  |  | 10.1007/978-3-031-67576-8_28 | Analysis of Measures to Increase the Energy Efficiency of Dormitories of the National University of Water and Environmental Engineering |
| R00201 | DUVIDA | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | A sustainable approach in the University′s menus to reduce Food Waste. FEEDING THE CHANGE; [Un enfoque sostenible en los menús de la Universidad para reducir el Desperdicio Alimentario. ALIMENTANDO EL CAMBIO] |
| R00480 | DUVIDA | Texto não localizado | não encontrado; ver MDPI Sustainability 2026 (título diferente) |  | sem DOI | Assessing Carbon Emissions and Energy Use Behaviours among Medical Undergraduate Students in Taiwan |
| R01644 | DUVIDA | Texto não localizado | só citação no Google Acadêmico |  | sem DOI | ENVIRONMENTAL IMPACT AND ENERGY SAVING OF LED LIGHTING IN UNIVERSITY BUILDINGS |
| R02093 | DUVIDA | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | Henry Ford College - Creating a Near Net Zero College and a Living Classroom |
| R02750 | DUVIDA | Texto não localizado | só citação no Google Acadêmico |  | sem DOI | Net-Zero by Retrofit: Data-Driven Construction Facilities Upgrades for Yarmouk University’s Campus |
| R03334 | DUVIDA | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | Rutgers University’s Commitment to Net Zero Decarbonization & Becoming a Catalyst for Neighboring Communities |
| R03531 | INCLUIR | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | Study of the Impacts of COVID-19 Pandemic on Energy Consumption and CO2Emissions in University Campus Buildings |
| R03963 | DUVIDA | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | The university of michigan energy management program-ghg emission reduction to carbon neutrality |
| R04027 | DUVIDA | Texto não localizado | não encontrado; possível duplicata de R04028 | R04028 | sem DOI | Towards A Reduction Of The Impact On The Universities' Activities |
| R04028 | DUVIDA | Texto não localizado | não encontrado; possível duplicata de R04027 | R04027 | sem DOI | Towards A Reduction Of The Impact On The Universities' Activities: Project Nearly Zero Emissions Campus-University of Colima |
| R04044 | DUVIDA | Texto não localizado | não encontrado (OpenAlex e Google Acadêmico) |  | sem DOI | TOWARDS DECARBONIZING DISTRICT HEATING: A CASE STUDY OF AN ITALIAN UNIVERSITY CAMPUS |

### 13.4 Protocolo

O protocolo de trabalho (aba em português do documento usado para o registro) está no **Anexo C**. A versão oficial é a registrada no OSF (https://osf.io/a7cj6/overview), com a emenda 1. A seção 1 ("Estágio atual: busca-piloto"), o item "Software, funding and conflicts" (com campos "PENDENTE") e a seção 8 ("Pendências", "Antes do registro") do Anexo C refletem o estado anterior ao registro; o estado atual é o deste dossiê.

## 14. PENDÊNCIAS, RISCOS E CRITÉRIOS DE CONTINUIDADE

- `PENDÊNCIA CRÍTICA C01`: elegibilidade por texto completo dos 585 relatórios (576 + 9), com motivo principal de exclusão e dupla avaliação independente de ≥ 20% por EASP (kappa e concordância).
- `PENDÊNCIA CRÍTICA C02`: transferência da pasta `pdfs` e das planilhas da seção 13.1 para o Claude Science.
- `PENDÊNCIA C03`: 4 registros com ano 2027 (R01058, R01239, R03132, R04079): decidir pelo I03 com a data de publicação online.
- `PENDÊNCIA C04`: consolidar relatórios ligados (RF066, RF096 e Silva et al., 2021; e outros que surgirem) antes da síntese.
- `PENDÊNCIA C05`: S04 (Louw, 2022, R01502) sem cálculo próprio de emissões, segundo o protocolo; tende a sair por I02 na elegibilidade.
- `PENDÊNCIA C06`: registrar as edições da WoS Core Collection assinadas e confirmar a diferença do ERIC (170 no piloto × 105 na definitiva).
- `PENDÊNCIA C07`: validar com a orientadora a lista T1–T10 e o rótulo final da revisão.
- `BASE NÃO ACESSADA`: PubMed, OpenAlex, Dimensions, Lens, IEEE, ACM (não previstas no protocolo).
- `ARTIGO SEM PDF VERIFICADO`: os 62 da seção 13.3 (contados no PRISMA como não recuperados).
- `CONTAGEM PRISMA AUSENTE`: exclusões na elegibilidade, estudos e relatórios incluídos.
- `MATRIZ NÃO EXECUTADA`: elegibilidade, extração (níveis 1 e 2), T1–T10, Escopo 3, bibliometria.
- `IMPACTO POTENCIAL NO MANUSCRITO`: o número de incluídos e a proporção de estudos de EAD e multicampus só serão conhecidos após a elegibilidade; o artigo não pode antecipar resultados.
- `AÇÃO CONCRETA REQUERIDA`: (1) anexar PDFs e planilhas; (2) gerar a planilha de elegibilidade com sugestões e trechos; (3) KLP e EASP decidem; (4) extrair, avaliar, sintetizar; (5) bibliometria; (6) redigir e auditar.
- **Busca a repetir** perto da qualificação e da defesa.

**Status para transferir:** PRONTO COM RESSALVAS.

## 15. FONTES METODOLÓGICAS E NORMAIS

- PRISMA 2020: https://www.prisma-statement.org/prisma-2020
- Checklist: https://www.prisma-statement.org/prisma-2020-checklist
- Fluxograma: https://www.prisma-statement.org/prisma-2020-flow-diagram
- PRISMA-S: https://www.prisma-statement.org/prisma-search
- Bibliometrix: https://cran.r-project.org/web/packages/bibliometrix/refman/bibliometrix.html
- Cochrane Handbook: https://training.cochrane.org/handbook
- JBI: https://jbi.global/critical-appraisal-tools
- ABNT e atualizações: https://biblioteca.ufes.br/normalizacao
- Paredes-Canencio, K. N. et al. Carbon footprint of higher education institutions. *Environment, Development and Sustainability*, v. 26, p. 30239–30272, 2024. DOI 10.1007/s10668-024-04596-4.
- Zawacki-Richter, O.; Cefa, B. Is Open, Distance, and Digital Education (ODDE) good for the environment? A systematic review of carbon footprint studies. *Online Learning*, v. 30, n. 3, p. 101–126, 2026. DOI 10.24059/olj.v30i3.5370.
- Valls-Val, K.; Bovea, M. D. Carbon footprint in Higher Education Institutions: a literature review and prospects for future research. *Clean Technologies and Environmental Policy*, v. 23, n. 9, p. 2523–2542, 2021. DOI 10.1007/s10098-021-02180-2.
- Silva, D. A. L. et al. The environmental impacts of face-to-face and remote university classes during the COVID-19 pandemic. *Sustainable Production and Consumption*, v. 27, p. 1975–1988, 2021. DOI 10.1016/j.spc.2021.05.002.

---

# ANEXO C — PROTOCOLO DE TRABALHO (ABA EM PORTUGUÊS, ESTADO DE 21/12/2026)

## Protocolo OSF — Pegada de carbono de IES (2022–2026)

Nov 14, 2026 · @Kleber Petry

### 1. Identificação e estado

Este protocolo é um rascunho (v0.1) a ser registrado no OSF antes da busca definitiva. Nenhuma busca definitiva foi executada até 14/11/2026.

**Registro:** protocolo submetido ao OSF em 18/11/2026, modelo Generalized Systematic Review Registration: [osf.io/a7cj6](https://osf.io/a7cj6/overview). A busca definitiva só começa depois da aprovação do registro. Qualquer mudança a partir daqui é uma emenda, registrada no OSF com data e justificativa.

**Registro de decisões após o registro no OSF:**

| Data | Decisão | Tipo |
| --- | --- | --- |
| 19/11/2026 | Estudos de energia do campus: INCLUIR quando trazem emissões reais da instituição (consumo medido ou faturado × fator) ou sistema já instalado com dados de operação; EXCLUIR (E03) quando só simulam ou dimensionam sistema hipotético com CO2 evitado estimado; DUVIDA quando o resumo não deixa claro. | Esclarecimento de E03, sem mudança de critério |
| 19/11/2026 | A triagem de título e resumo começa sem o terceiro revisor. Nessa etapa, registros sem consenso seguem para o texto completo, como previsto. O terceiro revisor deve ser nomeado, por emenda no OSF, antes da avaliação dos textos completos. | Desvio de prazo do protocolo |
| 20/11/2026 | Calibração com 50 registros: concordância bruta de 78% e kappa de 0,55 entre KLP e EASP; 11 divergências resolvidas por consenso. Esclarecimento 2: intervenções comportamentais, educacionais, informativas, de treinamento, sinalização ou de gestão, reais e implementadas ou testadas na operação de uma IES, são INCLUIR quando o estudo quantifica emissões, reduções ou pegada de GEE (efeito observado ou modelado, desde que da intervenção real); simulações, dimensionamentos ou otimizações de sistemas técnicos hipotéticos seguem E03; na dúvida, DUVIDA. | Esclarecimento de I02 e E03, sem mudança de critério |
| 20/11/2026 | Hospital universitário não conta como parte da IES: estudos sobre a operação de hospitais, serviços clínicos ou equipe clínica são EXCLUIR (não cumprem I01), salvo se tratarem do ensino a estudantes. A menção a "equipe clínica" foi retirada do Esclarecimento 2, e o R03901 da calibração passou a EXCLUIR. | Esclarecimento de I01, sem mudança de critério |
| 10/12/2026 | Os 33 registros DUVIDA cujo texto completo não foi recuperado permanecem no protocolo. Entram no PRISMA como relatórios não recuperados, com o viés de acesso declarado como limitação. | Decisão, sem mudança de critério |
| 21/12/2026 | Emenda 1: nenhum terceiro revisor independente foi obtido. Elegibilidade, extração e risco de viés serão feitos por KLP e EASP, com divergências resolvidas por consenso e casos sem consenso relatados como tais. Se um terceiro revisor sem vínculo com o grupo Vitru for nomeado depois, nova emenda o incluirá só para decisões posteriores. | Emenda registrada no OSF |
| 21/12/2026 | Declaração de financiamento e conflitos de interesse registrada no OSF junto com a emenda 1: bolsa da Vitru Educação para KLP e vínculo dos dois revisores com a Unicesumar, instituição do grupo Vitru. | Declaração registrada no OSF |

**Financiamento:** K. L. Petry recebe bolsa de doutorado da Vitru Educação. A financiadora não participou do desenho do estudo, da busca, da seleção, da extração, da análise ou da interpretação dos dados, da redação do manuscrito nem da decisão de publicá-lo.

**Conflito de interesses:** os dois revisores (K. L. Petry e E. A. de S. Paccola) têm vínculo com a Universidade Cesumar (Unicesumar), instituição do grupo Vitru Educação, que atua na educação a distância, modalidade analisada nesta revisão. Para reduzir o risco de viés, o protocolo foi registrado antes da busca (OSF, 18/11/2026), os critérios de elegibilidade foram fixados previamente, as decisões são tomadas em dupla com resolução por consenso, e todas as decisões e motivos de exclusão estão documentados em planilhas disponíveis mediante solicitação.

| Campo | Conteúdo |
| --- | --- |
| Título da revisão | Pegada de carbono de instituições de ensino superior: atualização sistemática (2022–2026) com foco em modalidade de ensino e operação distribuída |
| Autor | Kleber Lopes Petry, Programa de Pós-Graduação em Tecnologias Limpas (PPGTL), Universidade Cesumar (Unicesumar), Maringá, PR |
| Segunda revisora | **Edneia Aparecida de Souza Paccola** Programa de Pós-Graduação em Tecnologias Limpas (PPGTL), Universidade Cesumar (Unicesumar), Maringá, PR |
| Modelo de registro | OSF, Generalized Systematic Review Registration |
| Diretrizes de relato | PRISMA 2020 e PRISMA-S; PRISMA-P no que couber ao protocolo |
| Ordem de execução | Busca-piloto, registro no OSF, busca definitiva |
| Estágio atual | Busca-piloto e calibração das strings |
| Idioma do registro | Português, com rótulos dos campos em inglês, como no formulário |

**Enquadramento adotado:** revisão sistemática de literatura com foco metodológico. A revisão mapeia como os estudos quantificam emissões e não sintetiza efeitos. Por isso, medidas de efeito, metanálise, viés de publicação e certeza da evidência são declarados como não aplicáveis.

**Alternativa a decidir com a orientadora:** o mesmo desenho pode ser rotulado como revisão de escopo (PRISMA-ScR). O modelo do OSF escolhido atende aos dois rótulos, de modo que a troca não altera os campos.

Os rótulos dos campos seguem o modelo como conhecido na redação deste rascunho. Recomenda-se conferi-los no formulário do OSF no momento do registro.

### 2. Review methods

A revisão atualiza a de Paredes-Canencio et al. (2024) para 2022–2026 e acrescenta dois eixos de análise: modalidade de ensino e estrutura de unidades.

#### Type of review

Revisão sistemática de literatura com foco metodológico, do tipo atualização, com análise bibliométrica complementar.

#### Review stages

- **Busca-piloto:** as strings serão calibradas contra o conjunto de estudos sentinela (seção 7);
- **Registro:** o protocolo será registrado no OSF antes da busca definitiva;
- **Busca definitiva:** as strings serão executadas em Scopus e Web of Science, com exportação integral dos registros;
- **Deduplicação:** os registros serão consolidados, com preservação dos arquivos originais;
- **Triagem:** títulos e resumos serão avaliados segundo os critérios da seção 3;
- **Elegibilidade:** os textos completos serão avaliados, com registro do motivo principal de exclusão;
- **Extração:** os dados serão coletados com o formulário da seção 5;
- **Síntese e bibliometria:** os resultados serão sintetizados conforme a seção 6.

**Current review stage:** busca-piloto. **Start date / End date:** PENDENTE.

#### Background

Paredes-Canencio et al. (2024) analisaram 50 relatórios de pegada de carbono de universidades, 94% deles publicados entre 2018 e 2022. As fontes mais avaliadas foram eletricidade (78%), transporte (74%) e combustíveis (64%). A busca daquela revisão usou expressões gerais em sítios de editoras e não é reproduzível por base.

Zawacki-Richter e Cefa (2026) localizaram apenas 17 estudos sobre a pegada de carbono da educação aberta, a distância e digital entre 2002 e 2025. Os autores apontam a falta de método padronizado para comparar modalidades de ensino.

Não se sabe como a literatura recente quantifica emissões em instituições que não se resumem a um campus presencial, como as instituições a distância, multicampus ou com polos e parceiros.

#### Primary research question

**QP1:** como os estudos publicados entre 2022 e 2026 quantificam as emissões de GEE de instituições de ensino superior quanto a fronteira, escopos e categorias, fontes de dados, fatores de emissão, métodos e indicadores, e como essas escolhas variam conforme a modalidade de ensino e a estrutura de unidades da instituição?

#### Secondary research questions

- **QP2:** que modalidades e estruturas de unidades aparecem nos estudos?
- **QP3:** quais categorias de Escopo 3 são incluídas e quais são excluídas?
- **QP4:** que indicadores de normalização são usados (por estudante, por m², outros)?
- **QP5:** que limitações e trabalhos futuros os próprios autores apontam?

#### Expectations / hypotheses

A pesquisa é exploratória e não tem hipóteses formais. Serão verificados três pressupostos:

- **PR1:** a literatura concentra-se em campus presencial;
- **PR2:** a EAD e a operação distribuída aparecem pouco e sem método padronizado;
- **PR3:** as escolhas de fronteira e de Escopo 3 variam a ponto de limitar a comparação entre estudos.

#### Variables

| Campo do modelo | Conteúdo |
| --- | --- |
| Dependent variable(s) / main variables | Características da quantificação: fronteira, escopos e categorias, fontes de dados, fatores de emissão, método ou norma, indicadores |
| Independent variable(s) | Modalidade de ensino (presencial, híbrida, a distância, não informada) e estrutura de unidades (um campus, vários campi, polos ou parceiros, não informada) |
| Additional variable(s) | País, ano avaliado, ano de publicação, idioma, tipo de documento, origem dos dados |

#### Software, funding and conflicts

- **Software:** R com o pacote bibliometrix, com versão registrada na execução. PENDENTE: ferramenta de triagem (Rayyan ou planilha) e gerenciador de referências.
- **Uso de IA:** um assistente de IA (Claude) apoia a redação do protocolo, a montagem das strings, a triagem e a extração. Todas as decisões de inclusão e exclusão são conferidas por revisor humano.
- **Funding:** PENDENTE.
- **Conflicts of interest:** PENDENTE. Recomenda-se declarar vínculo profissional com instituições do setor de EAD, se houver.
- **Overlapping authorships:** não esperadas; a conferir após a seleção.

### 3. Search strategy

A busca será executada pelo autor em Scopus e Web of Science, com dois blocos de conceitos unidos por AND: quantificação de emissões (A) e população (B). As strings abaixo estão prontas e **não foram executadas**.

#### Databases and interfaces

| Fonte | Interface e acesso | Papel | Estado |
| --- | --- | --- | --- |
| Scopus | scopus.com, via Portal de Periódicos CAPES (CAFe Unicesumar) | Base principal | Piloto em 16/11/2026 |
| Web of Science Core Collection | webofscience.com, via Portal de Periódicos CAPES. PENDENTE: registrar as edições assinadas | Base principal | Piloto em 16/11/2026 |
| SciELO Citation Index | Plataforma Web of Science | Complementar, para português e espanhol | Piloto em 16/11/2026 |
| ERIC | eric.ed.gov, acesso livre | Complementar, para educação a distância | Piloto em 16/11/2026 |

A BDTD e o Catálogo de Teses e Dissertações da CAPES foram retirados do protocolo por decisão do autor (16/11/2026). Teses e dissertações não são buscadas.

**Grey literature:** relatórios institucionais e inventários não entram no corpus. Os inventários do Registro Público de Emissões formam um corpus separado, tratado em etapa posterior da tese.

#### Inclusion and exclusion criteria

| Código | Regra | Modo de verificar |
| --- | --- | --- |
| I01 | A unidade de análise é uma instituição de ensino superior, ou seu campus, unidade, polo, curso ou modalidade de ensino | Título, resumo e método |
| I02 | O estudo relata quantificação de emissões de GEE (em CO2 ou CO2e) da instituição ou de parte de sua operação | Resultados com valor de emissão |
| I03 | Publicação entre 01/01/2022 e a data da busca, até 31/12/2026 | Ano de publicação na base |
| I04 | Idioma inglês, português ou espanhol | Campo de idioma |
| I05 | Artigo de periódico ou trabalho completo de congresso | Tipo de documento |
| I06 | O método é descrito a ponto de permitir identificar as fontes de emissão consideradas | Texto completo |
| E01 | Nível de ensino diferente do superior | Título e resumo |
| E02 | Sem quantificação de emissões: percepção, ensino de sustentabilidade, política, sensibilização | Resumo e texto completo |
| E03 | Objeto que não é a operação da instituição: projeto ou material de um edifício, produto, projeto de pesquisa, evento, comportamento individual não atribuído à instituição | Texto completo |
| E04 | Outras pegadas sem GEE (hídrica, ecológica) | Resumo |
| E05 | Revisão, editorial, carta, nota, resumo de congresso. As revisões são listadas para rastreio de citações | Tipo de documento |
| E06 | Tese ou dissertação. Não é buscada | Tipo de documento |
| E07 | Texto integral indisponível após tentativa institucional. Contado no diagrama PRISMA | Registro das tentativas |
| E08 | Relato duplicado do mesmo estudo. Os relatos são consolidados em um estudo | Comparação de autores, instituição e ano avaliado |

Estudos parciais, por fonte única ou por comparação entre modalidades, são incluídos e classificados como tais. A decisão segue Paredes-Canencio et al. (2024), que incluíram estudos restritos a transporte ou eletricidade, e preserva os estudos de EAD.

O acesso aberto não é critério de elegibilidade. O status de acesso é registrado por estudo.

#### Query strings

**Bloco A, quantificação de emissões:**

```
"carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero"
```

**Bloco B, população (IES, EAD e unidades descentralizadas, unidos por OR):**

```
universit* OR "higher educat*" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*"
```

Os termos `universit*` e `campus*` já recuperam "open university", "multi-campus", "branch campus" e "satellite campus".

**Q-SCO-S, Scopus, versão sensível (busca avançada):**

```
TITLE-ABS-KEY ( "carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero" ) AND TITLE-ABS-KEY ( universit* OR "higher educat*" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*" ) AND PUBYEAR > 2021 AND PUBYEAR < 2027 AND ( DOCTYPE ( ar ) OR DOCTYPE ( cp ) ) AND ( LANGUAGE ( english ) OR LANGUAGE ( portuguese ) OR LANGUAGE ( spanish ) )
```

**Q-SCO-P, Scopus, versão precisa (bloco B restrito a título e palavras-chave do autor):**

```
TITLE-ABS-KEY ( "carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero" ) AND ( TITLE ( universit* OR "higher education" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*" ) OR AUTHKEY ( universit* OR "higher education" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*" ) ) AND PUBYEAR > 2021 AND PUBYEAR < 2027 AND ( DOCTYPE ( ar ) OR DOCTYPE ( cp ) ) AND ( LANGUAGE ( english ) OR LANGUAGE ( portuguese ) OR LANGUAGE ( spanish ) )
```

Versão testada no piloto e **não adotada**: perdeu o sentinela S06. Mantida aqui como registro, na forma em que foi executada.

**Q-WOS-S, Web of Science Core Collection, versão sensível (busca avançada):**

```
TS=("carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero") AND TS=(universit* OR "higher educat*" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*") AND PY=(2022-2026) AND DT=(Article OR Proceedings Paper) AND LA=(English OR Portuguese OR Spanish)
```

**Q-WOS-P, Web of Science Core Collection, versão precisa:**

```
TS=("carbon footprint*" OR "greenhouse gas*" OR ghg OR "carbon emission*" OR "CO2 emission*" OR "carbon accounting" OR "carbon inventor*" OR "emission* inventor*" OR "scope 3" OR "carbon neutral*" OR "net zero") AND (TI=(universit* OR "higher education" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*") OR AK=(universit* OR "higher education" OR "tertiary education" OR college* OR campus* OR polytechnic* OR "academic institution*" OR "distance education" OR "distance learning" OR "distance teaching" OR "online education" OR "online learning" OR "online teaching" OR "online course*" OR "e-learning" OR "remote teaching" OR "remote learning" OR "blended learning" OR "hybrid learning" OR "study cent*" OR "learning cent*" OR "regional cent*")) AND PY=(2022-2026) AND DT=(Article OR Proceedings Paper) AND LA=(English OR Portuguese OR Spanish)
```

Versão testada no piloto e **não adotada**: recuperou os 10 sentinelas indexados, mas foi descartada para manter a mesma estratégia nas duas bases.

**Q-SCO-R e Q-WOS-R, lista de revisões para rastreio de citações:** as versões sensíveis com o tipo de documento trocado para `DOCTYPE ( re )` na Scopus e `DT=(Review)` na Web of Science.

**Q-SCI, SciELO Citation Index (a confirmar):**

```
TS=("carbon footprint*" OR "greenhouse gas*" OR "carbon emission*" OR "emission* inventor*" OR "pegada de carbono" OR "gases de efeito estufa" OR "emissões de carbono" OR "inventário de emissões" OR "huella de carbono" OR "gases de efecto invernadero" OR "emisiones de carbono") AND TS=(universit* OR "higher educat*" OR campus* OR "distance education" OR "online learning" OR universidade* OR universidad* OR "ensino superior" OR "educação superior" OR "educación superior" OR "instituição de ensino" OR "educação a distância" OR "educación a distancia" OR "polo* de apoio") AND PY=(2022-2026)
```

Versão trilíngue, adotada no piloto: os registros da SciELO costumam trazer título e resumo também em inglês. O tipo de documento (artigo) é filtrado na barra lateral, e o filtro é registrado.

**Q-ERIC, ERIC (eric.ed.gov), complementar para educação a distância:**

```
("carbon footprint" OR "carbon footprints" OR "greenhouse gas" OR "greenhouse gases" OR "carbon emission" OR "carbon emissions" OR "CO2 emissions" OR "carbon accounting" OR "carbon neutral" OR "carbon neutrality" OR "net zero" OR "scope 3") AND (university OR universities OR "higher education" OR "higher educational" OR college OR colleges OR campus OR "distance education" OR "distance learning" OR "online learning" OR "online education" OR "online courses" OR "e-learning" OR "blended learning" OR "open university")
```

As variantes são escritas por extenso, sem truncamento. Ano (2022 em diante) e tipo de documento são filtrados na interface, e os filtros são registrados.

#### Search validation procedure

A validação usa os 13 estudos sentinela da seção 7. Para cada base, registra-se quantos sentinelas estão indexados e quantos são recuperados por cada versão da string.

Regra de decisão proposta, a fixar antes do registro:

1. A versão adotada deve recuperar todos os sentinelas indexados na base e elegíveis quanto a ano, idioma e tipo de documento.
2. A versão sensível é adotada sempre que a versão precisa perder algum sentinela indexado e elegível. O volume de registros não é critério.
3. A versão precisa só é adotada se recuperar todos os sentinelas indexados e elegíveis nas duas bases.
4. Se a versão sensível não recuperar um sentinela indexado, o bloco responsável é ajustado e o teste é repetido. Cada ajuste é registrado.

A regra original previa um limite de 3.000 registros deduplicados para escolher a versão sensível. Ela foi revista após o piloto e antes do registro, porque a versão precisa perdeu um sentinela.

No piloto também se mede o acréscimo de registros trazido pelos termos de EAD e de unidades. Os termos "online learning" e "e-learning" podem recuperar estudos de aprendizado de máquina, e "regional cent\*" e "learning cent\*", centros sem relação com ensino superior.

#### Busca-piloto (pilot search)

As buscas preliminares já feitas entram aqui como piloto e não valem como busca definitiva. PENDENTE: o autor informa os dados de cada uma.

| ID | Base | Data | String usada | Registros | Sentinelas indexados | Sentinelas recuperados |
| --- | --- | --- | --- | --- | --- | --- |
| P01 | Scopus | 16/11/2026 | Q-SCO-S | 3.594 | 12 | 12 |
| P02 | Scopus | 16/11/2026 | Q-SCO-P | 1.266 | 12 | 11 |
| P03 | Scopus | 16/11/2026 | Q-SCO-R | 155 | n/a | n/a |
| P04 | Web of Science Core Collection | 16/11/2026 | Q-WOS-S | 2.852 | 10 | 10 |
| P05 | Web of Science Core Collection | 16/11/2026 | Q-WOS-P | 912 | 10 | 10 |
| P06 | Web of Science Core Collection | 16/11/2026 | Q-WOS-R | 201 | n/a | n/a |
| P07 | SciELO Citation Index | 16/11/2026 | Q-SCI (versão trilíngue) | 20 | n/a | n/a |
| P08 | ERIC | 16/11/2026 | Q-ERIC | 170 (filtro 2022–2026) | não testado | não testado |

P08 com filtro de ano de 2022 a 2026. O Catálogo de Teses e Dissertações da CAPES foi testado no piloto (484 registros com quatro frases entre aspas; uma string booleana anterior trouxe 814) e retirado do protocolo por decisão do autor.

**Sentinela perdido pela versão precisa (Scopus):** S06, Prasara-A et al. (2024), "Carbon Footprint Reduction Measures for a Higher Educational Institution: Lessons Learned from COVID-19 Pandemic". O título usa "higher educational", que não casa com a frase "higher education"; a versão sensível o recuperou pelo resumo ou pelas palavras-chave.

**Decisão adotada (16/11/2026, confirmada pelo autor):** usar as versões sensíveis (Q-SCO-S e Q-WOS-S), que recuperaram todos os sentinelas indexados nas duas bases; aplicar a regra de validação revista; e trocar "higher education" por "higher educat\*" no bloco B, para cobrir a variante "higher educational". A troca só amplia a busca, de modo que nenhum sentinela recuperado se perde; as contagens finais serão as da busca definitiva.

Contagens informadas pelo autor, sem deduplicação. PENDENTE: buscas preliminares anteriores, se houver, e contagens dos sentinelas.

#### Other search strategies

- **Rastreio retrospectivo:** serão examinadas as listas de referências de Paredes-Canencio et al. (2024), de Zawacki-Richter e Cefa (2026) e das revisões recuperadas por Q-SCO-R e Q-WOS-R.
- **Rastreio prospectivo:** serão examinados, na Scopus e na Web of Science, os documentos de 2022 a 2026 que citam Paredes-Canencio et al. (2024), Valls-Val e Bovea (2021) e os 17 estudos de Zawacki-Richter e Cefa (2026).
- **Os 17 estudos de Zawacki-Richter e Cefa (2026):** os 7 publicados de 2022 a 2025 passam pela avaliação de elegibilidade. Os 10 anteriores a 2022 servem de semente para o rastreio prospectivo e de fundamentação.

Os registros vindos do rastreio são contados em linha própria no diagrama PRISMA.

**Procedures to contact authors:** não previstos, salvo para obter texto integral indisponível.

#### Search expiration and repetition

A busca será repetida com as mesmas strings perto da qualificação e perto da defesa. Cada repetição registra data, contagem e registros novos.

#### Search strategy justification

O recorte de 2022 a 2026 mantém 2022 como ano de sobreposição com Paredes-Canencio et al. (2024), cujo manuscrito foi submetido em outubro de 2022. As restrições de período, idioma e tipo de documento reduzem a abrangência e serão relatadas como limitação.

### 4. Screening

A triagem terá dois estágios, com dupla avaliação independente de pelo menos 20% dos registros em cada um e cálculo de concordância.

#### Screening stages

- **Deduplicação:** os registros de Scopus e Web of Science serão reunidos e as duplicatas removidas por DOI e, na falta dele, por título, ano e primeiro autor. Os casos ambíguos serão conferidos manualmente e as contagens, registradas;
- **Título e resumo:** serão aplicados os critérios I01 a I05 e E01, E02, E04, E05 e E06. Na dúvida, o registro segue para o texto completo;
- **Texto completo:** serão aplicados todos os critérios, com registro de um motivo principal de exclusão por documento.

#### Screening reliability

- **Calibração:** antes da triagem, os dois revisores avaliarão juntos uma amostra de 50 registros para ajustar as instruções;
- **Dupla triagem:** uma amostra aleatória de pelo menos 20% dos títulos e resumos e de 20% dos textos completos será avaliada de forma independente pelo autor e pela orientadora;
- **Concordância:** serão relatados o kappa de Cohen e a concordância bruta. Como as exclusões tendem a predominar, o kappa pode ficar baixo mesmo com concordância alta, problema descrito por Zawacki-Richter e Cefa (2026);
- **Limiar proposto:** kappa de 0,70 ou mais. Abaixo disso, as instruções são revistas e uma nova amostra de 10% é avaliada.

#### Screening reconciliation procedure

As divergências serão resolvidas por consenso entre os dois revisores. Não há terceiro revisor (emenda 1, registrada no OSF em 21/12/2026): na elegibilidade dos textos completos, na extração e na avaliação de risco de viés, os casos sem consenso serão relatados como não resolvidos, e a ausência de terceiro revisor é declarada como limitação.

Se não houver segundo revisor, a triagem será declarada como feita por um revisor com apoio de IA, com conferência humana de todas as inclusões e exclusões, e registrada como limitação.

#### Uso de IA na triagem

O assistente de IA poderá sugerir decisões e motivos. Nenhuma decisão será tomada apenas pela IA: toda inclusão e toda exclusão será conferida por revisor humano. As sugestões da IA não contam como segundo revisor independente.

#### Sampling and sample size

Todos os estudos elegíveis entram na revisão. A meta de cerca de 50 estudos vale apenas para a análise aprofundada (nível 2 da seção 5) e não limita a elegibilidade. Se houver mais de 50 elegíveis, o nível 2 será composto nesta ordem:

1. estudos com modalidade híbrida ou a distância, ou com estrutura de vários campi, polos ou parceiros;
2. estudos que relatam quantificação com dados próprios da instituição;
3. demais estudos, por sorteio estratificado por ano, até completar a meta.

O número de citações não será usado como critério de seleção.

#### Data management

Serão preservados os arquivos originais de exportação, o relatório de deduplicação e a planilha de decisões, com identificador único por registro, revisor, decisão, motivo e data. As contagens do diagrama PRISMA 2020 serão tiradas dessa planilha.

### 5. Extraction

O formulário mantém as categorias de Paredes-Canencio et al. (2024) como núcleo e acrescenta as extensões exigidas por QP1 a QP5. O mesmo formulário será reaproveitado na análise dos inventários do Registro Público de Emissões.

#### Entities to extract

| Grupo | Campo | Origem | Pergunta |
| --- | --- | --- | --- |
| Identificação | Autores, ano, título, periódico ou evento, DOI, idioma, tipo de documento, status de acesso | Núcleo e extensão | Bibliometria |
| Instituição | Nome da IES, país, continente | Núcleo | QP1 |
| Resultado | Ano avaliado, pegada total (tCO2e por ano), pegada per capita | Núcleo | QP1, QP4 |
| Método | Norma, metodologia ou calculadora adotada (GHG Protocol, ISO 14064, outras) | Núcleo | QP1 |
| Escopos | Escopos avaliados, fontes de emissão por escopo, participação percentual por escopo | Núcleo | QP1, QP3 |
| Fatores | Fator de emissão da eletricidade | Núcleo | QP1 |
| Fatores | Origem e ano dos demais fatores de emissão, potencial de aquecimento global usado | Extensão | QP1 |
| Fronteira | Fronteira organizacional declarada, abordagem de consolidação, unidades incluídas e excluídas | Extensão | QP1 |
| Escopo 3 | Categorias incluídas, categorias excluídas e justificativa da exclusão | Extensão | QP3 |
| Dados | Fontes dos dados de atividade (medição, faturas, questionário, estimativa, literatura) e origem (próprios, secundários, mistos) | Extensão | QP1 |
| Indicadores | Indicadores de normalização (por estudante, por pessoa, por m², por crédito, outros) e denominador usado | Extensão | QP4 |
| Modalidade | Presencial, híbrida, a distância, não informada | Extensão | QP2 |
| Estrutura | Um campus, vários campi, polos ou parceiros, não informada | Extensão | QP2 |
| Atribuição | Tratamento das emissões de unidades de terceiros, do estudo em casa e da infraestrutura digital | Extensão | QP1, QP2 |
| Tipo de estudo | Inventário institucional, estudo parcial por fonte, comparação entre modalidades, proposta de método ou ferramenta | Extensão | QP1 |
| Autoavaliação | Limitações e trabalhos futuros declarados pelos autores | Extensão | QP5 |

Cada dado extraído será acompanhado da página ou da tabela de origem. Um dado ausente será registrado como "não informado", sem inferência.

#### Extraction stages

- **Nível 1, mapeamento:** será aplicado a todos os estudos incluídos e cobre identificação, instituição, método, escopos, modalidade, estrutura e tipo de estudo;
- **Nível 2, análise aprofundada:** será aplicado a cerca de 50 estudos, selecionados pela regra da seção 4, e cobre todos os campos.

#### Extraction reliability and reconciliation

- **Piloto:** o formulário será testado em 5 estudos antes da extração;
- **Conferência:** a extração será feita pelo autor, e pelo menos 20% dos estudos serão conferidos pela orientadora;
- **Apoio de IA:** a IA poderá pré-preencher campos a partir do texto integral. Cada campo será conferido contra a página de origem por revisor humano;
- **Divergências:** serão resolvidas por consenso, com registro da decisão.

### 6. Synthesis and quality assessment

A síntese será descritiva e narrativa, sem metanálise, organizada pelas perguntas QP1 a QP5 e pelos eixos de modalidade e de estrutura de unidades.

#### Quality assessment

As ferramentas de risco de viés não se aplicam, porque os estudos não estimam efeitos. Em seu lugar, será avaliada a transparência do relato de cada estudo, com dez itens respondidos como sim, parcial ou não:

- **T1:** a fronteira organizacional é declarada;
- **T2:** os escopos avaliados são identificados;
- **T3:** as categorias de Escopo 3 incluídas são listadas;
- **T4:** as exclusões são justificadas;
- **T5:** as fontes dos dados de atividade são informadas;
- **T6:** a origem e o ano dos fatores de emissão são informados;
- **T7:** o ano ou período avaliado é informado;
- **T8:** a norma ou o método adotado é informado;
- **T9:** o denominador dos indicadores é definido;
- **T10:** a incerteza ou as limitações dos dados são discutidas.

Os itens não serão somados em escore e não serão usados para excluir estudos. A lista é uma proposta deste protocolo, baseada nos campos de extração, e deve ser validada pela orientadora.

#### Synthesis plan

- **Caracterização:** serão apresentadas tabelas de frequência por país, ano, tipo de estudo, modalidade e estrutura de unidades (QP2);
- **Quantificação:** serão cruzados fronteira, escopos, fontes de dados, fatores e métodos com modalidade e estrutura (QP1);
- **Escopo 3:** será construída uma matriz estudo por categoria, com inclusões e exclusões (QP3);
- **Indicadores:** serão listados os indicadores e seus denominadores (QP4);
- **Lacunas:** as limitações e os trabalhos futuros declarados serão codificados por tema e reunidos em um mapa de lacunas por modalidade e estrutura (QP5);
- **Comparação com 2024:** as frequências das categorias do núcleo serão comparadas com as de Paredes-Canencio et al. (2024).

#### Criteria for conclusions

- **PR1** será considerado sustentado se a maioria dos estudos tratar de um campus presencial;
- **PR2** será considerado sustentado se os estudos de EAD ou de operação distribuída forem minoria e não compartilharem método;
- **PR3** será considerado sustentado se as categorias de Escopo 3 e as fronteiras diferirem a ponto de impedir a comparação direta das pegadas.

As proporções serão relatadas com numerador e denominador. Os estudos com modalidade ou estrutura não informada serão contados à parte.

#### Sensitivity analyses

- **Idioma:** os resultados serão apresentados com e sem os estudos em português e espanhol, para permitir a comparação com a revisão de 2024, restrita ao inglês;
- **Tipo de documento:** os resultados serão apresentados com e sem os trabalhos de congresso;
- **Origem do registro:** os estudos vindos do rastreio de citações serão identificados.

#### Itens não aplicáveis

Medidas de efeito, metanálise, análise de viés de publicação e avaliação da certeza da evidência (GRADE) não se aplicam a esta revisão. Os itens correspondentes do PRISMA 2020 serão marcados como não aplicáveis, com justificativa.

#### Bibliometria complementar

A bibliometria caracteriza a produção do período e não substitui a triagem nem a leitura integral. Serão usados dois corpora, com denominadores relatados em separado:

- **Corpus A, revisão:** estudos incluídos após a avaliação do texto completo;
- **Corpus B, bibliometria:** registros de Scopus e Web of Science aprovados na triagem de título e resumo, com metadados completos.

| Figura | Análise | Campos exigidos | Corpus |
| --- | --- | --- | --- |
| FIG01 | Diagrama de fluxo PRISMA 2020 | Planilha de decisões | A |
| FIG02 | Produção anual | Ano | B |
| FIG03 | Países, com colaboração nacional e internacional | Afiliações | B |
| FIG04 | Periódicos mais relevantes | Fonte | B |
| FIG05 | Coocorrência de palavras-chave | Palavras-chave | B |
| FIG06 | Mapa temático | Palavras-chave | B |
| FIG07 | Mapa de lacunas por modalidade e estrutura | Matriz de extração | A |

A evolução temática só será analisada se o número de registros por ano a sustentar, dado o recorte de cinco anos. A contagem de citações não será tratada como indicador de qualidade.

### 7. Estudos sentinela

O conjunto de validação tem 13 estudos publicados de 2022 a 2025: os 7 estudos de Zawacki-Richter e Cefa (2026) dentro do recorte e 6 estudos de 2022 citados por Paredes-Canencio et al. (2024). O estudo de Yin et al. (2022) aparece nas duas revisões.

Os DOIs foram transcritos das listas de referências das duas revisões, com minúsculas e sem os espaços de quebra de linha. A indexação de cada estudo nas bases não foi verificada.

| ID | Estudo | Veículo | DOI | Origem | Observação |
| --- | --- | --- | --- | --- | --- |
| S01 | Yin et al. (2022) | Applied Energy, 314 | 10.1016/j.apenergy.2022.118875 | Ambas |  |
| S02 | Cortes et al. (2022) | Environmental Research: Infrastructure and Sustainability, 2(4) | 10.1088/2634-4505/acaa52 | Zawacki-Richter e Cefa |  |
| S03 | Heller et al. (2022) | F1000Research, 10 | 10.12688/f1000research.55156.5 | Zawacki-Richter e Cefa | Conferir o ano indexado; o volume 10 pode constar como 2021 |
| S04 | Louw (2022) | The Journal for Transdisciplinary Research in Southern Africa, 18(1) | 10.4102/td.v18i1.1104 | Zawacki-Richter e Cefa | Sem cálculo próprio de emissões; serve à busca, não à inclusão |
| S05 | Gümrükçüoğlu Yiğit e Şeneren (2023) | Sakarya University Journal of Science, 27(1) | 10.16984/saufenbilder.1113024 | Zawacki-Richter e Cefa |  |
| S06 | Prasara-A et al. (2024) | Chemical Engineering Transactions, 111 | 10.3303/cet24111112 | Zawacki-Richter e Cefa |  |
| S07 | Patella et al. (2025) | Case Studies on Transport Policy, 19 | 10.1016/j.cstp.2024.101318 | Zawacki-Richter e Cefa |  |
| S08 | Cano et al. (2022) | Environmental Science and Pollution Research | 10.1007/s11356-022-22119-4 | Paredes-Canencio et al. | Conferir ano e volume indexados |
| S09 | García-Alaminos et al. (2022) | Journal of Cleaner Production, 357 | 10.1016/j.jclepro.2022.131783 | Paredes-Canencio et al. |  |
| S10 | Haseeb et al. (2022) | Global NEST Journal, 24(1) | 10.30955/gnj.004222 | Paredes-Canencio et al. |  |
| S11 | Samara et al. (2022) | Sustainability, 14(5) | 10.3390/su14052522 | Paredes-Canencio et al. |  |
| S12 | Vrachni et al. (2022) | Pollutants, 2(3) | 10.3390/pollutants2030024 | Paredes-Canencio et al. |  |
| S13 | Valls-Val e Bovea (2022) | Sustainable Production and Consumption, 29 | 10.1016/j.spc.2021.11.020 | Paredes-Canencio et al. |  |

Ficaram fora do conjunto: Javid (2022), por ser trabalho acadêmico sem DOI, e o estudo da Universidade de Ibadan, cuja referência não foi localizada na lista de Paredes-Canencio et al. (2024).

#### Consultas de verificação

**Scopus, sentinelas indexados:**

```
DOI ( "10.1016/j.apenergy.2022.118875" ) OR DOI ( "10.1088/2634-4505/acaa52" ) OR DOI ( "10.12688/f1000research.55156.5" ) OR DOI ( "10.4102/td.v18i1.1104" ) OR DOI ( "10.16984/saufenbilder.1113024" ) OR DOI ( "10.3303/cet24111112" ) OR DOI ( "10.1016/j.cstp.2024.101318" ) OR DOI ( "10.1007/s11356-022-22119-4" ) OR DOI ( "10.1016/j.jclepro.2022.131783" ) OR DOI ( "10.30955/gnj.004222" ) OR DOI ( "10.3390/su14052522" ) OR DOI ( "10.3390/pollutants2030024" ) OR DOI ( "10.1016/j.spc.2021.11.020" )
```

**Web of Science, sentinelas indexados:**

```
DO=("10.1016/j.apenergy.2022.118875" OR "10.1088/2634-4505/acaa52" OR "10.12688/f1000research.55156.5" OR "10.4102/td.v18i1.1104" OR "10.16984/saufenbilder.1113024" OR "10.3303/cet24111112" OR "10.1016/j.cstp.2024.101318" OR "10.1007/s11356-022-22119-4" OR "10.1016/j.jclepro.2022.131783" OR "10.30955/gnj.004222" OR "10.3390/su14052522" OR "10.3390/pollutants2030024" OR "10.1016/j.spc.2021.11.020")
```

**Teste de recuperação:** no histórico de buscas de cada base, combina-se a consulta de DOIs com cada versão da string por AND. O resultado é o número de sentinelas recuperados. A diferença em relação aos indexados aponta os estudos perdidos.

### 8. Pendências e próximos passos

O protocolo ainda não pode ser registrado: faltam os dados do piloto e seis definições do autor e da orientadora.

#### Antes do registro

- [ ] Informar as buscas preliminares já feitas (base, data, string, contagem) para a tabela de piloto.
- [ ] Rodar no piloto as consultas de sentinelas e as versões sensível e precisa, e anotar as contagens.
- [ ] Fixar a versão da string e o limiar de 3.000 registros, ou outro, pela regra da seção 3.
- [ ] Confirmar o rótulo da revisão (sistemática com foco metodológico ou de escopo) com a orientadora.
- [ ] Informar nome e afiliação da orientadora e definir quem decide divergências sem consenso.
- [ ] Busca complementar: SciELO Citation Index e ERIC mantidos; BDTD e Catálogo da CAPES retirados.
- [ ] Validar a lista de transparência T1 a T10 e o limiar de kappa de 0,70.
- [ ] Informar ferramenta de triagem, financiamento, conflitos de interesse e datas previstas.
- [ ] Registrar as edições da Web of Science Core Collection assinadas pela instituição.

#### Na busca definitiva, depois do registro

Para cada consulta, registrar data e hora, string colada, contagem exibida pela base e nome dos arquivos exportados.

- **Scopus:** exportar em CSV e em BibTeX, com todos os campos, inclusive resumo, palavras-chave e referências. Se a base limitar o número de registros por exportação, dividir por ano.
- **Web of Science:** exportar o registro completo com as referências citadas, em texto simples ou BibTeX, em lotes. O tamanho máximo do lote com referências citadas pode ser menor que 1.000; seguir o limite indicado na tela.
- **Nomes de arquivo sugeridos:** `scopus_Q-SCO-S_AAAA-MM-DD_parte1.csv` e `wos_Q-WOS-S_AAAA-MM-DD_parte1.txt`.
- **Arquivos originais:** não editar; trabalhar sempre em cópias.

#### Limitações já conhecidas

- A busca principal usa duas bases; estudos indexados apenas em outras fontes podem ficar de fora.
- O termo "polo" não tem equivalente estável em inglês, o que pode reduzir a recuperação de estudos sobre unidades descentralizadas.
- A dupla avaliação cobre 20% dos registros, e não o total.
- Teses, dissertações e relatórios institucionais ficam fora do corpus principal.

#### Fontes

- Paredes-Canencio, K. N. et al. Carbon footprint of higher education institutions. *Environment, Development and Sustainability*, v. 26, p. 30239–30272, 2024. [doi:10.1007/s10668-024-04596-4](https://doi.org/10.1007/s10668-024-04596-4)
- Zawacki-Richter, O.; Cefa, B. Is Open, Distance, and Digital Education (ODDE) good for the environment? A systematic review of carbon footprint studies. *Online Learning*, v. 30, n. 3, p. 101–126, 2026. [doi:10.24059/olj.v30i3.5370](https://doi.org/10.24059/olj.v30i3.5370)
- [PRISMA 2020](https://www.prisma-statement.org/prisma-2020) e [PRISMA-S](https://www.prisma-statement.org/prisma-search)


---

# ANEXO A — REFERÊNCIA INTEGRAL DA INFORMAÇÃO 1

# INFORMAÇÃO 1 — Bibliometrix e Biblioshiny: repertório de 236 funcionalidades

**Origem:** consolidação didática da Informação 1 discutida na conversa, convertida em anexo operacional para a skill de RSL. **Não é uma lista oficial de 236 comandos**, nem indica que todas as operações sejam executadas por `bibliometrix` puro: há recursos da interface Biblioshiny, auxiliares R, extensões, integrações externas e atividades manuais. Verificar disponibilidade por versão, formato, metadados e licença de acesso. Verificar funções R no manual CRAN da versão instalada.

**Documentação de referência (consultada em 2026-11-13):** https://cran.r-project.org/web/packages/bibliometrix/refman/bibliometrix.html (pacote 5.5.0 em 2026-08-29), https://cran.r-project.org/package=bibliometrix e https://www.bibliometrix.org/.

**Regra científica:** a bibliometria não substitui triagem sistemática, leitura integral, avaliação de risco de viés e síntese das evidências. Ao propor análises, mapear `funcionalidade → campo necessário → corpus → pergunta → gráfico → execução comprovada`. OA/5 anos são restrições da RSL do usuário, não exigências nativas do Bibliometrix.

## Inventário dos 236 recursos funcionais (nomenclatura didática)

### Módulo 01 — Coleta, importação e integração
1. **Importação da Scopus:** Importar registros bibliográficos exportados da Scopus, se o usuário tiver acesso.
2. **Importação da Web of Science:** Processar dados exportados da Clarivate, se disponíveis.
3. **Importação do PubMed:** Importar publicações biomédicas.
4. **Importação do OpenAlex:** Incorporar metadados de índice aberto.
5. **Importação do Dimensions:** Processar arquivos bibliográficos compatíveis.
6. **Importação do Lens:** Utilizar exportações compatíveis.
7. **Importação da Cochrane Library:** Processar registros pertinentes a revisões/ensaios.
8. **Consulta por API ao OpenAlex:** Recuperar metadados via serviço aberto e registrar consultas.
9. **Consulta por API ao PubMed:** Recuperar registros biomédicos via APIs disponíveis.
10. **Leitura de formatos bibliográficos:** Ler arquivos como BibTeX, CSV e formatos específicos.
11. **Conversão de registros:** Transformar exportações em uma estrutura bibliográfica padronizada.
12. **União de bases:** Concatenar dados de fontes diferentes.
13. **Identificação de registros repetidos:** Encontrar duplicatas reais ou prováveis.
14. **Remoção de duplicatas:** Eliminar registros redundantes com registro de critérios.
15. **Filtragem por ano:** Delimitar períodos de publicação.
16. **Filtragem por periódico:** Selecionar fontes identificáveis.
17. **Filtragem por país:** Selecionar localizações quando o metadado existir.
18. **Filtragem por citações:** Selecionar registros por indicadores de citações.
19. **Filtragem por outros metadados:** Aplicar critérios documentados aos campos existentes.
20. **Identificação de metadados incompletos:** Localizar valores ausentes ou inconsistentes.
21. **Complementação de metadados:** Buscar campos adicionais em fontes verificáveis.
22. **Correspondência de referências:** Relacionar referências citadas a registros da coleção.
23. **Fluxograma PRISMA:** Documentar seleção com contagens reais; recurso PRISMA é complementar à bibliometria.

### Módulo 02 — Tratamento, limpeza e preparação
24. **Padronização de nomes de autores:** Tratar variantes de grafia e desambiguação.
25. **Padronização de periódicos:** Normalizar títulos e abreviações.
26. **Abreviação de títulos:** Utilizar normas bibliográficas apropriadas, inclusive ISO 4.
27. **Normalização de referências citadas:** Tornar comparáveis referências equivalentes.
28. **Tratamento de palavras-chave:** Corrigir e organizar descritores.
29. **Combinação de palavras-chave:** Reunir diferentes campos de palavras-chave quando pertinente.
30. **Extração de metadados derivados:** Criar atributos a partir de informações disponíveis.
31. **Normalização de termos:** Resolver variações ortográficas e semânticas justificadas.
32. **Remoção de palavras irrelevantes:** Aplicar lista documentada de stopwords.
33. **Tratamento de acentos e caracteres:** Corrigir diferenças de codificação e diacríticos.
34. **Limpeza de espaços:** Remover espaços desnecessários.
35. **Segmentação temporal da base:** Dividir corpus por intervalos.
36. **Medição da completude dos dados:** Quantificar ausência de metadados.
37. **Associação entre palavras-chave:** Examinar associações entre termos de autor e indexação.

### Módulo 03 — Indicadores descritivos
38. **Quantidade total de documentos:** Contar publicações no corpus definido.
39. **Período da produção:** Indicar primeiro e último ano da coleção.
40. **Número de fontes:** Contar veículos de publicação.
41. **Número de autores:** Identificar autores únicos.
42. **Número de aparições de autores:** Contabilizar participações de autoria.
43. **Documentos de autoria única:** Contar trabalhos de um autor.
44. **Documentos em coautoria:** Contar trabalhos com múltiplos autores.
45. **Média de coautores por documento:** Medir colaboração média.
46. **Coautoria internacional:** Identificar trabalhos entre países.
47. **Total de referências:** Contar referências bibliográficas disponíveis.
48. **Citações médias por documento:** Calcular citações conforme fonte declarada.
49. **Idade média dos documentos:** Caracterizar recência da coleção.
50. **Tipos documentais:** Distribuir artigos, revisões e outras classes.
51. **Palavras-chave dos autores:** Calcular frequências de termos de autoria.
52. **Palavras-chave indexadas:** Calcular frequências dos termos de indexação.
53. **Visão estatística geral:** Apresentar resumo consolidado da coleção.

### Módulo 04 — Análise temporal
54. **Produção científica anual:** Contar documentos por ano.
55. **Taxa de crescimento anual:** Estimar variação da produção.
56. **Tendências de publicação:** Detectar fases de expansão e redução.
57. **Crescimento de periódicos:** Comparar volumes anuais por fonte.
58. **Produtividade de autores no tempo:** Acompanhar trajetórias de publicação.
59. **Crescimento de palavras-chave:** Medir frequência temporal de termos.
60. **Crescimento de campos bibliográficos:** Examinar tendências de campos selecionados.
61. **Ciclo de vida de área científica:** Estudar maturidade segundo modelo estatístico.
62. **Projeções de crescimento:** Projetar cenários com incerteza explícita.
63. **Picos históricos de referências:** Localizar anos de referências influentes com RPYS.

### Módulo 05 — Fontes e periódicos
64. **Most Relevant Sources:** Classificar fontes por volume de publicações.
65. **Most Local Cited Sources:** Identificar fontes mais citadas dentro da coleção.
66. **Source Impact:** Comparar indicadores bibliométricos locais das fontes.
67. **Índice h dos periódicos:** Medir produtividade/citação no corpus.
68. **Índice g dos periódicos:** Valorizar trabalhos altamente citados.
69. **Índice m dos periódicos:** Ajustar índice h pelo período analisado.
70. **Lei de Bradford:** Identificar núcleo de periódicos mais produtivos.
71. **Source Growth:** Mostrar produção anual das principais fontes.
72. **Dispersão das publicações:** Avaliar concentração entre periódicos.
73. **Redes de periódicos:** Relacionar fontes por citações e referências.

### Módulo 06 — Autores e pesquisadores
74. **Most Relevant Authors:** Identificar autores mais produtivos.
75. **Most Cited Authors:** Classificar autores segundo dados de citações.
76. **Índice h de autores:** Medir produção e citações.
77. **Índice g de autores:** Considerar concentração de citações.
78. **Índice m de autores:** Ajustar produção ao tempo.
79. **Lei de Lotka:** Examinar distribuição de produtividade.
80. **Authors’ Productivity over Time:** Exibir trajetória temporal.
81. **Total de citações por autor:** Somar citações segundo a base.
82. **Citações locais de autores:** Contar citações internas ao corpus.
83. **Dominância autoral:** Avaliar frequência como primeiro autor.
84. **Documentos por autor:** Contabilizar contribuições.
85. **Autores de publicação única:** Encontrar participantes ocasionais.
86. **Autores recorrentes:** Encontrar participantes persistentes.
87. **Busca de trabalhos de autores:** Recuperar registros por autor.
88. **Consulta de informações biográficas:** Consultar dados em plataformas disponíveis.
89. **Consulta de identificadores:** Usar IDs de autor de plataformas compatíveis.
90. **Análise de coautoria:** Identificar pares e redes colaborativas.
91. **Colaboração ao longo do tempo:** Comparar redes em recortes temporais.

### Módulo 07 — Artigos e documentos científicos
92. **Most Global Cited Documents:** Classificar citações globais disponíveis.
93. **Most Local Cited Documents:** Classificar citações recebidas na coleção.
94. **Total de citações por documento:** Contar citações registradas.
95. **Citações médias anuais:** Relacionar citações e idade do artigo.
96. **Citações normalizadas:** Padronizar contagens conforme método.
97. **Distribuição das citações:** Examinar a dispersão de impacto.
98. **Documentos sem citações:** Identificar contagens zero na base.
99. **Ranking de documentos:** Ordenar por indicadores explícitos.
100. **Histórico de referências:** Examinar trajetória das referências.
101. **Redes de citação direta:** Representar quem cita quem.
102. **Acoplamento bibliográfico documental:** Ligar documentos por referências comuns.
103. **Cocitação de documentos:** Ligar documentos citados em conjunto.
104. **Historiografia científica:** Visualizar linhagens históricas.
105. **Análise RPYS:** Identificar picos de ano de publicação das referências.
106. **Documentos representativos:** Identificar trabalhos centrais, sem equiparar centralidade a qualidade.

### Módulo 08 — Países, regiões e instituições
107. **Produção por país:** Contar publicações por país.
108. **Produção por instituição:** Classificar organizações produtivas.
109. **País do autor correspondente:** Identificar afiliação correspondente quando disponível.
110. **Single Country Publications:** Contar colaborações de um único país.
111. **Multiple Country Publications:** Contar colaborações internacionais.
112. **Taxa de colaboração internacional:** Comparar proporções.
113. **Citações por país:** Comparar impacto por país.
114. **Mapa mundial de colaboração:** Representar redes entre países.
115. **Redes de colaboração institucional:** Mapear vínculos institucionais.
116. **Redes de colaboração regional:** Mapear vínculos por regiões.
117. **Identificação de polos de produção:** Identificar regiões centrais.
118. **Comparações temporais geográficas:** Comparar períodos de colaboração.

### Módulo 09 — Redes científicas
119. **Rede de cocitação:** Ligar referências/autores citados conjuntamente.
120. **Rede de acoplamento bibliográfico:** Ligar documentos que compartilham referências.
121. **Rede de coocorrência:** Ligar termos que aparecem em conjunto.
122. **Rede de coautoria:** Ligar autores que publicaram juntos.
123. **Rede de instituições:** Visualizar organizações conectadas.
124. **Rede de países:** Visualizar conexões internacionais.
125. **Matriz de adjacência:** Representar matematicamente ligações.
126. **Matriz bipartida:** Relacionar dois tipos de entidades.
127. **Cálculo de similaridade:** Comparar proximidade entre itens.
128. **Centralidade de grau:** Contar ligações diretas por nó.
129. **Centralidade de proximidade:** Medir proximidade estrutural.
130. **Centralidade de intermediação:** Medir posições de ponte.
131. **Centralidade de autovetor:** Estimar influência por vizinhos influentes.
132. **PageRank:** Estimar importância em redes direcionadas.
133. **Hub score:** Medir autoridade de conexão de hubs.
134. **Authority score:** Medir reconhecimento por hubs.
135. **Densidade de rede:** Medir conexões existentes versus possíveis.
136. **Identificação de comunidades:** Detectar clusters de nós.
137. **Clustering Louvain:** Detectar comunidades por modularidade.
138. **Clustering Leiden:** Detectar comunidades por algoritmo Leiden quando suportado.
139. **Clustering Walktrap:** Identificar comunidades por passeios aleatórios.
140. **Outros algoritmos de clustering:** Utilizar Infomap, Fast Greedy etc. conforme versão e dependências.
141. **Redes ponderadas:** Considerar intensidade das ligações.
142. **Remoção de nós isolados:** Omitir nós sem conexões na visualização.
143. **Filtragem de conexões fracas:** Definir limiares mínimos.
144. **Distribuição visual de redes:** Selecionar layouts de posicionamento.
145. **Estatísticas da rede:** Calcular indicadores estruturais.
146. **Visualização das comunidades:** Colorir/organizar clusters identificados.

### Módulo 10 — Estrutura conceitual
147. **Conceptual Structure:** Mapear a organização conceitual da literatura.
148. **Análise de Correspondência (CA):** Identificar associações entre categorias.
149. **Análise de Correspondência Múltipla (MCA):** Representar variáveis categóricas.
150. **Escalonamento Multidimensional (MDS):** Projetar distâncias num espaço reduzido.
151. **Agrupamento conceitual:** Identificar conjuntos de temas.
152. **Mapeamento de palavras-chave:** Visualizar associações de descritores.
153. **Análise de títulos:** Extrair temas de títulos.
154. **Análise de resumos:** Extrair temas de abstracts.
155. **Mapas fatoriais:** Posicionar conceitos estatisticamente.
156. **Documentos representativos de clusters:** Localizar artigos associados a grupos.
157. **Clustering automático:** Estimar agrupamentos no espaço conceitual.
158. **Dendrogramas:** Representar relações hierárquicas.
159. **Extração de expressões:** Identificar n-gramas em textos.
160. **Tratamento de sinônimos:** Padronizar termos por decisão documentada.

### Módulo 11 — Estrutura intelectual
161. **Cocitação de autores:** Detectar autores citados em conjunto.
162. **Cocitação de documentos:** Detectar documentos citados em conjunto.
163. **Cocitação de fontes:** Detectar periódicos citados em conjunto.
164. **Acoplamento de documentos:** Comparar bibliografias compartilhadas.
165. **Acoplamento de autores:** Examinar proximidade por referências comuns.
166. **Acoplamento de fontes:** Comparar repertórios de referências.
167. **Identificação de escolas de pensamento:** Interpretar agrupamentos intelectuais com cautela.
168. **Referências fundadoras:** Localizar trabalhos historicamente influentes.
169. **Historiograph:** Representar conexões históricas de citações.
170. **Frentes de pesquisa:** Localizar conjuntos de trabalhos próximos.

### Módulo 12 — Estrutura social
171. **Comunidades de pesquisadores:** Identificar grupos de colaboração.
172. **Redes de coautoria:** Mapear ligações entre pesquisadores.
173. **Redes institucionais:** Mapear colaboração entre universidades.
174. **Redes internacionais:** Mapear parceiros por país.
175. **Pesquisadores intermediários:** Identificar pontes entre grupos.
176. **Instituições centrais:** Reconhecer posições de destaque na rede.
177. **Comunidades isoladas:** Localizar clusters pouco conectados.
178. **Estrutura social por períodos:** Comparar colaboração temporal.

### Módulo 13 — Evolução temática
179. **Thematic Map:** Produzir mapa estratégico dos temas.
180. **Motor Themes:** Identificar temas motores por centralidade/densidade.
181. **Basic Themes:** Identificar temas básicos e transversais.
182. **Emerging/Declining Themes:** Identificar temas emergentes ou declinantes, sem confundir classificação com previsão.
183. **Niche Themes:** Identificar temas altamente especializados.
184. **Centralidade temática:** Medir conexões entre clusters.
185. **Densidade temática:** Medir coesão interna dos clusters.
186. **Thematic Evolution:** Comparar agrupamentos entre períodos.
187. **Fluxos temáticos:** Identificar continuidade, fusão ou separação.
188. **Linhagens temáticas:** Visualizar conexões históricas.
189. **Trend Topics:** Localizar assuntos em evidência em períodos.
190. **Crescimento de termos:** Medir expansão de descritores.
191. **Ciclo de vida dos temas:** Examinar maturidade e saturação aparente.

### Módulo 14 — Análise textual e de conteúdo
192. **Extração de termos:** Obter expressões a partir de campos textuais.
193. **Frequência de palavras:** Contabilizar termos.
194. **Análise de expressões compostas:** Identificar sequências de palavras.
195. **Análise lexical de títulos:** Mapear vocabulário de títulos.
196. **Análise lexical de resumos:** Mapear vocabulário de abstracts.
197. **TF-IDF:** Ponderar termos por documento/corpus com ferramentas apropriadas.
198. **RAKE:** Extrair expressões-chave se integração/ferramenta disponível.
199. **YAKE:** Extrair palavras-chave com método apropriado se disponível.
200. **Análise de texto completo:** Examinar texto integral quando efetivamente obtido.
201. **Análise do contexto de citações:** Interpretar passagens em torno de referências.
202. **Classificação da função de citações:** Caracterizar uso de citação por método verificável.
203. **Análise temporal textual:** Comparar vocabulários em períodos.
204. **Análise de seções IMRaD:** Examinar introdução, métodos, resultados e discussão.
205. **Análise de legibilidade:** Utilizar métricas lexicais e sintáticas adequadas.
206. **Modelagem de tópicos:** Identificar tópicos latentes com pacote adequado.

### Módulo 15 — Gráficos e visualizações
207. **Three-Field Plot:** Criar Sankey com três campos.
208. **Gráfico de produção anual:** Mostrar tendência de publicações.
209. **Gráfico dos autores mais produtivos:** Classificar autores.
210. **Gráfico de impacto de fontes:** Comparar periódicos.
211. **Gráfico da Lei de Bradford:** Mostrar núcleo de fontes.
212. **Gráfico da Lei de Lotka:** Mostrar distribuição de produtividade.
213. **Mapa de colaboração mundial:** Mostrar coautoria internacional.
214. **Mapa de cocitações:** Visualizar bases intelectuais.
215. **Mapa de coocorrência:** Visualizar termos conectados.
216. **Mapa fatorial:** Mostrar proximidades conceituais.
217. **Mapa temático estratégico:** Posicionar temas por centralidade/densidade.
218. **Diagrama de evolução temática:** Comparar períodos.
219. **Historiografia gráfica:** Visualizar cronologia de citações.
220. **Gráficos de produtividade temporal:** Mostrar autores no tempo.
221. **Gráficos de frequência de termos:** Comparar descritores.
222. **Visualizações de redes:** Mostrar nós, arestas e agrupamentos.

### Módulo 16 — Exportação e automação
223. **Exportação de matrizes:** Exportar dados estruturais de análise.
224. **Exportação de tabelas:** Gerar resultados tabulares.
225. **Exportação de gráficos:** Salvar visualizações em formatos disponíveis.
226. **Exportação para Pajek:** Gerar rede para Pajek.
227. **Integração com VOSviewer:** Transferir redes para visualização externa.
228. **Integração com R:** Trabalhar com outros pacotes R.
229. **Automação de análises:** Executar scripts reproduzíveis.
230. **Reprodutibilidade:** Preservar dados, versões, parâmetros e scripts.
231. **Personalização gráfica:** Ajustar parâmetros visuais documentados.

### Módulo 17 — IA e apoio à síntese (conexões dependentes da versão)
232. **Biblio AI:** Assistente de IA, quando habilitado na versão/interface.
233. **Interpretação de resultados:** Apoio narrativo, sujeito a validação humana.
234. **Síntese de achados:** Auxílio na redação de resultados já verificados.
235. **Resumos assistidos por IA:** Apoio à curadoria sem substituir leitura integral.
236. **Apoio à narrativa científica:** Assistência de escrita sem inventar dados ou referências.

## Lista dos 58 nomes de funções R mencionados na Informação 1 anterior

**Atenção de consistência:** a lista de 58 itens abaixo preserva a **seleção mencionada na conversa**, não prova que sejam exatamente as 58 funções exportadas da versão 5.5.0. O manual CRAN atual enumera 78 tópicos de documentação, que incluem funções e objetos adicionais, como `countries()`, `customTheme()` e métodos `plot.*`, além de documentação e dados. Para cada análise nova, confirmar `help(package='bibliometrix')`, `getNamespaceExports('bibliometrix')` e `packageVersion('bibliometrix')`. Nunca presumir funcionalidade e assinatura sem conferir.

1. `Hindex()`
2. `KeywordGrowth()`
3. `applyCitationMatching()`
4. `applyReferenceMatching()`
5. `assignEvolutionColors()`
6. `authorBio()`
7. `authorProdOverTime()`
8. `biblioAnalysis()`
9. `biblioNetwork()`
10. `biblioshiny()`
11. `bradford()`
12. `citations()`
13. `cocMatrix()`
14. `collabByRegionPlot()`
15. `completeMetadata()`
16. `conceptualStructure()`
17. `convert2df()`
18. `couplingMap()`
19. `dominance()`
20. `duplicatedMatching()`
21. `fieldByYear()`
22. `findAuthorWorks()`
23. `get_authors_summary()`
24. `histNetwork()`
25. `histPlot()`
26. `idByAuthor()`
27. `keywordAssoc()`
28. `lifeCycle()`
29. `loadBookDataset()`
30. `localCitations()`
31. `lotka()`
32. `mergeDbSources()`
33. `mergeKeywords()`
34. `metaTagExtraction()`
35. `missingData()`
36. `net2Pajek()`
37. `net2VOSviewer()`
38. `networkPlot()`
39. `networkStat()`
40. `normalizeCitationScore()`
41. `normalizeSimilarity()`
42. `normalize_citations()`
43. `plotThematicEvolution()`
44. `print_author_works_summary()`
45. `readFiles()`
46. `retrievalByAuthorID()`
47. `rpys()`
48. `sourceGrowth()`
49. `splitCommunities()`
50. `tableTag()`
51. `termExtraction()`
52. `thematicEvolution()`
53. `thematicMap()`
54. `threeFieldsPlot()`
55. `timeslice()`
56. `trim()`
57. `trim.leading()`
58. `trimES()`

### Recomendações de análise para a tese

- **Descritiva:** total por ano, fontes, autores, países, temas. Requisitos: `PY`, `SO`, `AU`, `C1/AU_CO`, `DE/ID` conforme o gráfico.
- **Estrutura intelectual:** cocitação/acoplamento somente se as referências `CR` estiverem disponíveis e limpas.
- **Estrutura conceitual:** rede de coocorrência, mapas fatoriais/temáticos com quantidade suficiente de documentos e palavras-chave padronizadas.
- **Estrutura social:** coautoria/collaboration com nomes e afiliações desambiguados.
- **Evolução:** dividir períodos de modo defensável; em janela curta de 5 anos, considerar limitação de estabilidade.
- **Tabelas de resultados da RSL e avaliação crítica:** realizar por instrumentos metodológicos próprios, não apenas Bibliometrix.
- **Não gerar figura sem dados:** registrar n, recorte, filtros, pacote/versão e métodos usados. Figuras esquemáticas devem ser rotuladas.


---

# ANEXO B — REFERÊNCIA INTEGRAL DA INFORMAÇÃO 2

# INFORMAÇÃO 2 — Revisão sistemática de excelência: 180 pontos operacionais, PRISMA 2020 e PRISMA-S

**Origem e status:** consolidação da Informação 2 da conversa. Os **180 pontos abaixo são uma lista operacional DIDÁTICA e NÃO itens oficiais do PRISMA**. Os **27 itens principais do PRISMA 2020 (42 entradas com subdivisões)** e os **16 itens PRISMA-S** aparecem em seções próprias com numeração oficial resumida/parafraseada. PRISMA 2020 e PRISMA-S são **normas de relato**, não métodos suficientes para executar uma boa RSL. Combinar, quando cabível, Cochrane Handbook, JBI e diretrizes da disciplina.

Links oficiais: https://www.prisma-statement.org/prisma-2020, https://www.prisma-statement.org/prisma-2020-checklist, https://www.prisma-statement.org/prisma-search, https://www.prisma-statement.org/protocols.

## Parte I — Checklist operacional de 180 pontos

### Etapa 01 — Fundamentação e definição do problema
1. **Definir o tema central:** Especificar o campo de estudo.
2. **Delimitar o problema científico:** Formular a dificuldade central.
3. **Identificar a lacuna do conhecimento:** Mostrar o que falta investigar.
4. **Justificar a relevância científica:** Explicar contribuição ao conhecimento.
5. **Justificar a relevância prática:** Identificar possíveis usos.
6. **Verificar revisões anteriores:** Localizar revisões já publicadas.
7. **Avaliar a necessidade de atualização:** Distinguir revisão nova de atualização.
8. **Definir o tipo de revisão:** Selecionar modalidade metodológica adequada.
9. **Definir população/unidade de análise:** Delimitar quem ou o que é estudado.
10. **Estabelecer pergunta de pesquisa:** Redigir questão respondível.
11. **Selecionar estrutura para pergunta:** PICO/PICOS/PECO/PICo/SPIDER ou justificativa.
12. **Definir objetivo geral:** Declarar propósito principal.
13. **Definir objetivos específicos:** Detalhar subquestões.
14. **Estabelecer conceitos fundamentais:** Precisar constructos e definições.
15. **Verificar viabilidade:** Avaliar fontes, equipe e recursos.

### Etapa 02 — Planejamento metodológico e protocolo
16. **Elaborar protocolo:** Registrar métodos antes da seleção.
17. **Utilizar PRISMA-P quando apropriado:** Conferir diretriz de relato de protocolos.
18. **Definir equipe de pesquisadores:** Distribuir tarefas e responsabilidades.
19. **Estabelecer independência de revisores:** Priorizar avaliação duplicada e humana.
20. **Definir mediador de divergências:** Estabelecer decisão por consenso/terceiro.
21. **Definir critérios de inclusão:** Estabelecer regras verificáveis.
22. **Definir critérios de exclusão:** Explicitar situações excludentes.
23. **Delimitar período de publicação:** Justificar recorte temporal.
24. **Definir idiomas aceitos:** Registrar possíveis vieses de idioma.
25. **Definir tipos de estudo aceitos:** Adequar desenhos à pergunta.
26. **Definir variáveis e desfechos:** Predefinir o que será extraído.
27. **Planejar síntese de evidências:** Antecipar análises adequadas.
28. **Planejar avaliação de viés:** Selecionar instrumentos por desenho.
29. **Registrar/disponibilizar protocolo:** Usar repositório elegível quando viável.
30. **Estabelecer controle de versões:** Documentar emendas e suas razões.

### Etapa 03 — Estratégia de busca bibliográfica
31. **Identificar bases adequadas:** Escolher fontes relevantes.
32. **Justificar a escolha de bases:** Apontar cobertura e complementaridade.
33. **Incluir bases multidisciplinares:** Scopus/WoS quando houver acesso.
34. **Incluir bases especializadas:** PubMed/ERIC/IEEE/etc. conforme área.
35. **Considerar literatura cinzenta:** Justificar inclusão ou exclusão.
36. **Considerar registros de estudos:** Investigar pesquisas em andamento quando pertinente.
37. **Pesquisar referências relevantes:** Realizar busca retrospectiva.
38. **Pesquisar citações posteriores:** Realizar busca prospectiva quando pertinente.
39. **Identificar descritores controlados:** Usar MeSH/DeCS/tesauros relevantes.
40. **Identificar palavras-chave livres:** Incluir linguagem dos autores.
41. **Identificar sinônimos:** Expandir termos pertinentes.
42. **Identificar variantes terminológicas:** Considerar grafias, siglas e formas linguísticas.
43. **Construir blocos conceituais:** Organizar os elementos da pergunta.
44. **Empregar operadores booleanos:** Usar AND/OR/NOT de forma documentada.
45. **Empregar operadores de proximidade:** Adaptar à plataforma.
46. **Utilizar truncamentos/curingas:** Registrar sintaxe específica.
47. **Adaptar sintaxe por base:** Preservar consulta exata de cada fonte.
48. **Validar estratégia:** Testar recuperação de estudos sentinela.
49. **Executar e registrar cada busca:** Guardar datas, filtros e N reais.
50. **Planejar atualização da busca:** Considerar atualização antes de concluir.

### Etapa 04 — Organização e gerenciamento de referências
51. **Exportar registros completos:** Preservar metadados disponíveis.
52. **Preservar arquivos originais:** Guardar exportação bruta por base.
53. **Registrar origem de cada registro:** Manter proveniência.
54. **Consolidar registros:** Integrar dados em ambiente único.
55. **Identificar duplicatas:** Comparar IDs e campos.
56. **Remover duplicatas verdadeiras:** Evitar perdas indevidas.
57. **Verificar falsas duplicatas:** Conferir casos ambíguos.
58. **Identificar publicações do mesmo estudo:** Evitar duplicar estudos.
59. **Preservar histórico da deduplicação:** Registrar método e quantidades.
60. **Atribuir IDs únicos:** Permitir auditoria.
61. **Escolher plataforma de gerenciamento:** Usar ferramenta apropriada.
62. **Criar base auditável:** Manter decisões e versões.

### Etapa 05 — Triagem e seleção
63. **Construir formulário de triagem:** Padronizar decisões.
64. **Definir motivos de exclusão:** Criar códigos de motivos.
65. **Realizar calibração inicial:** Testar critérios em amostra.
66. **Revisar ambiguidades:** Resolver inconsistências.
67. **Executar triagem por título:** Avaliar pertinência inicial.
68. **Executar triagem por resumo:** Avaliar elegibilidade aparente.
69. **Utilizar revisores independentes:** Preferir avaliação duplicada.
70. **Registrar todas as decisões:** Incluir justificativas.
71. **Resolver divergências:** Consenso/terceiro avaliador.
72. **Recuperar textos completos:** Obter arquivos legalmente.
73. **Registrar textos não recuperados:** Documentar tentativas.
74. **Avaliar textos completos:** Aplicar critérios definidos.
75. **Registrar razão principal de exclusão:** Manter rastro por documento.
76. **Consolidar relatórios do mesmo estudo:** Evitar dupla contagem.
77. **Determinar conjunto final de estudos:** Definir inclusão apenas após avaliação.
78. **Validar consistência:** Conciliar contagens e IDs.

### Etapa 06 — Extração estruturada
79. **Criar formulário de extração:** Definir variáveis ligadas à pergunta.
80. **Testar formulário:** Piloto em estudos reais.
81. **Registrar identificação bibliográfica:** Documentar título/autor/DOI.
82. **Registrar localização do estudo:** Contexto geográfico e institucional.
83. **Identificar desenho metodológico:** Classificar estudo corretamente.
84. **Registrar objetivos:** Extrair pergunta do estudo primário.
85. **Registrar características amostrais:** Coletar tamanho e perfil.
86. **Registrar procedimentos:** Documentar métodos/intervenções.
87. **Registrar comparadores:** Identificar condições de controle.
88. **Extrair desfechos:** Registrar medidas e momentos.
89. **Extrair resultados quantitativos:** Guardar estimativas e precisão.
90. **Extrair resultados qualitativos:** Preservar temas e contexto.
91. **Registrar limitações declaradas:** Extrair limitações autorrelatadas.
92. **Registrar financiamento/conflitos:** Documentar influências potenciais.
93. **Tratar dados ausentes/ambíguos:** Preservar lacunas.
94. **Validar extração:** Conferir de modo independente.

### Etapa 07 — Avaliação crítica e risco de viés
95. **Escolher instrumentos adequados:** Associar ferramenta ao desenho.
96. **Avaliar randomização:** Quando houver ensaios randomizados.
97. **Avaliar desvios de intervenções:** Examinar cointervenções e aderência.
98. **Avaliar dados de desfechos ausentes:** Investigar perdas e impacto.
99. **Avaliar mensuração dos desfechos:** Conferir validade e cegamento.
100. **Avaliar seleção dos resultados relatados:** Investigar relato seletivo.
101. **Avaliar confundimento:** Identificar ameaças à inferência.
102. **Avaliar viés de seleção:** Verificar composição dos grupos.
103. **Avaliar adequação dos instrumentos:** Examinar pertinência metodológica.
104. **Avaliar coerência métodos-conclusões:** Evitar extrapolação.
105. **Aplicar avaliação independente:** Registrar revisor/decisão.
106. **Classificar julgamentos de risco de viés:** Usar domínios específicos.
107. **Examinar influência do risco de viés:** Interpretar/analisar sensibilidade.
108. **Evitar escores arbitrários:** Não criar somatórios inválidos.
109. **Registrar avaliação por estudo:** Manter evidências das decisões.

### Etapa 08 — Síntese e integração
110. **Definir grupos de síntese:** Selecionar estudos comparáveis.
111. **Avaliar comparabilidade:** Confrontar contextos e desfechos.
112. **Escolher modalidade de síntese:** Narrativa/temática/meta/mista.
113. **Preparar dados:** Padronizar unidades e orientações.
114. **Construir tabelas de síntese:** Reunir resultados por desfecho.
115. **Identificar resultados convergentes:** Mostrar padrões de concordância.
116. **Identificar resultados divergentes:** Expor discordâncias.
117. **Investigar divergências:** Examinar métodos e contextos.
118. **Identificar padrões recorrentes:** Sustentar categorias com evidência.
119. **Construir categorias analíticas:** Explicar método de codificação.
120. **Avaliar viabilidade da metanálise:** Exigir compatibilidade adequada.
121. **Selecionar medidas de efeito:** Escolher estimadores pertinentes.
122. **Escolher modelo estatístico:** Justificar efeitos comuns/aleatórios.
123. **Avaliar heterogeneidade:** Utilizar medidas adequadas.
124. **Explorar heterogeneidade:** Grupos/metarregressão se possível.
125. **Realizar sensibilidade:** Testar robustez das escolhas.
126. **Investigar resultados ausentes:** Considerar viés de publicação.
127. **Utilizar síntese estruturada sem meta:** Aplicar método apropriado.
128. **Evitar contagem por significância isolada:** Considerar tamanho/precisão.
129. **Integrar risco de viés:** Calibrar interpretação dos achados.

### Etapa 09 — Certeza das evidências
130. **Selecionar abordagem de certeza:** Aplicar GRADE ou alternativa adequada.
131. **Avaliar limitações metodológicas:** Considerar viés.
132. **Avaliar inconsistência:** Examinar disparidade entre resultados.
133. **Avaliar indireção:** Conferir aderência à pergunta.
134. **Avaliar imprecisão:** Examinar intervalos e informação.
135. **Avaliar viés de publicação:** Verificar estudos possivelmente ausentes.
136. **Considerar fatores adicionais:** Aplicar critérios válidos do instrumento.
137. **Classificar certeza das evidências:** Justificar níveis de confiança.
138. **Justificar julgamentos:** Registrar motivos.
139. **Construir Summary of Findings:** Resumir evidências por desfecho.

### Etapa 10 — Apresentação dos resultados
140. **Apresentar fluxograma PRISMA:** Usar contagens reais.
141. **Informar registros por fonte:** Documentar proveniência.
142. **Informar duplicatas removidas:** Reconciliar deduplicação.
143. **Informar registros triados:** Apresentar N efetivo.
144. **Informar registros excluídos:** Documentar triagem.
145. **Informar publicações buscadas:** Diferenciar registros e relatórios.
146. **Informar publicações não recuperadas:** Relatar tentativas.
147. **Informar publicações avaliadas:** Declarar elegibilidade completa.
148. **Informar motivos de exclusão:** Classificar por causa.
149. **Informar estudos incluídos:** Distinguir estudos de publicações.
150. **Apresentar tabela de características:** Caracterizar estudos.
151. **Apresentar avaliações críticas:** Expor julgamentos de viés.
152. **Apresentar resultados de síntese:** Relatar estimativas e interpretações.
153. **Apresentar certeza da evidência:** Expor níveis por desfecho.

### Etapa 11 — Discussão e conclusões
154. **Responder à pergunta de pesquisa:** Vincular conclusão às evidências.
155. **Integrar resultados aos objetivos:** Conferir cobertura das questões.
156. **Comparar com conhecimento anterior:** Confrontar revisões e estudos.
157. **Interpretar mecanismos:** Sustentar explicações teoricamente.
158. **Explicar resultados contraditórios:** Examinar hipóteses plausíveis.
159. **Discutir heterogeneidade:** Contextualizar diferenças.
160. **Discutir limitações dos estudos:** Evitar generalizar fragilidades.
161. **Discutir limitações da revisão:** Explicitar restrições do método.
162. **Considerar certeza das evidências:** Ajustar força das afirmações.
163. **Identificar lacunas remanescentes:** Mostrar ausência de dados.
164. **Apresentar implicações práticas:** Identificar aplicações condicionais.
165. **Apresentar implicações teóricas:** Relacionar aos conceitos.
166. **Propor pesquisas futuras:** Especificar próximos testes.
167. **Elaborar conclusão proporcional:** Não exagerar causalidade.

### Etapa 12 — Transparência, reprodutibilidade e publicação
168. **Identificar revisão no título:** Declarar revisão sistemática.
169. **Elaborar resumo estruturado:** Atender ao checklist de resumo.
170. **Selecionar palavras-chave:** Usar descritores adequados.
171. **Apresentar métodos reproduzíveis:** Descrever execução efetiva.
172. **Documentar desvios de protocolo:** Justificar alterações.
173. **Disponibilizar buscas integrais:** Registrar strings por base.
174. **Disponibilizar materiais suplementares:** Oferecer instrumentos e matrizes.
175. **Compartilhar dados/códigos quando possível:** Respeitar direitos e licenças.
176. **Declarar financiamento/apoio:** Identificar fontes e seu papel.
177. **Declarar conflitos de interesse:** Informar conflitos ou ausência.
178. **Declarar ferramentas de IA:** Relatar uso e verificação humana.
179. **Conferir checklist PRISMA:** Mapear itens às seções.
180. **Realizar revisão científica final:** Auditar dados e conclusões.

## Parte II — Checklist oficial PRISMA 2020 (27 itens, 42 entradas)

Paráfrases do checklist oficial, conservar **códigos** e consultar o original para detalhe: https://www.prisma-statement.org/prisma-2020-checklist.

### Título e resumo

- [ ] **1 — Título:** identificar o trabalho como revisão sistemática.
- [ ] **2 — Resumo:** relatar os componentes da checklist de resumo PRISMA.

### Introdução

- [ ] **3 — Justificativa:** explicar a necessidade da revisão diante da literatura.
- [ ] **4 — Objetivos:** especificar pergunta(s) e objetivos.

### Métodos

- [ ] **5 — Critérios de elegibilidade:** delimitar inclusão/exclusão e agrupamento.
- [ ] **6 — Fontes de informação:** identificar fontes e data da última busca.
- [ ] **7 — Estratégias de busca:** reproduzir a consulta integral de cada fonte.
- [ ] **8 — Processo de seleção:** relatar revisores, independência, ferramentas e decisões.
- [ ] **9 — Processo de coleta:** relatar coleta, verificação e tratamento de dados.
- [ ] **10a — Desfechos:** definir desfechos e resultados procurados.
- [ ] **10b — Outras variáveis:** definir demais dados, dados ausentes e pressupostos.
- [ ] **11 — Risco de viés:** explicar instrumentos e avaliadores.
- [ ] **12 — Medidas de efeito:** especificar medidas usadas em cada desfecho.
- [ ] **13a — Elegibilidade para síntese:** indicar como estudos se associaram a sínteses.
- [ ] **13b — Preparação para síntese:** relatar transformações de dados.
- [ ] **13c — Exibição:** explicar métodos de tabelas/gráficos.
- [ ] **13d — Síntese:** detalhar métodos, modelos, heterogeneidade e software.
- [ ] **13e — Exploração da heterogeneidade:** explicar investigações planejadas.
- [ ] **13f — Sensibilidade:** descrever análises de robustez.
- [ ] **14 — Viés por resultados ausentes:** descrever como foi avaliado.
- [ ] **15 — Certeza das evidências:** explicar método de avaliação.

### Resultados

- [ ] **16a — Seleção:** relatar contagens e fluxograma.
- [ ] **16b — Exclusões aparentes:** citar estudos aparentemente elegíveis e excluídos e suas razões.
- [ ] **17 — Características dos estudos:** citar estudos e sintetizar características.
- [ ] **18 — Risco de viés:** apresentar julgamentos por estudo.
- [ ] **19 — Resultados individuais:** mostrar resultados e precisão quando apropriado.
- [ ] **20a — Sínteses, características:** resumir estudos de cada síntese.
- [ ] **20b — Sínteses estatísticas:** apresentar estimativas, precisão e heterogeneidade.
- [ ] **20c — Heterogeneidade:** apresentar investigações de causas.
- [ ] **20d — Sensibilidade:** apresentar análises de robustez.
- [ ] **21 — Viés por resultados ausentes:** apresentar julgamentos.
- [ ] **22 — Certeza:** apresentar níveis de certeza por desfecho.

### Discussão

- [ ] **23a — Interpretação:** contextualizar os resultados.
- [ ] **23b — Limitações dos estudos:** relatar problemas das evidências primárias.
- [ ] **23c — Limitações da revisão:** relatar problemas do processo de revisão.
- [ ] **23d — Implicações:** discutir prática, política e pesquisa futura.

### Outras informações

- [ ] **24a — Registro:** fornecer identificação ou declarar inexistência.
- [ ] **24b — Protocolo:** fornecer localização ou declarar inexistência.
- [ ] **24c — Emendas:** relatar mudanças do protocolo e motivos.
- [ ] **25 — Apoio:** declarar financiamento e papel de financiadores.
- [ ] **26 — Conflitos:** declarar conflitos de interesses.
- [ ] **27 — Disponibilidade:** indicar materiais, dados e códigos.

## Parte III — PRISMA-S (2021): 16 itens específicos de relato de buscas

- [ ] **S1** — Informar base e plataforma de cada consulta.
- [ ] **S2** — Registrar buscas simultâneas em múltiplas bases.
- [ ] **S3** — Descrever registros de estudos pesquisados.
- [ ] **S4** — Descrever fontes online, impressas e navegação deliberada.
- [ ] **S5** — Informar busca retrospectiva/prospectiva de citações.
- [ ] **S6** — Informar contatos para localizar estudos/dados.
- [ ] **S7** — Informar outros métodos de busca.
- [ ] **S8** — Reproduzir estratégias completas exatamente como executadas.
- [ ] **S9** — Identificar filtros e limites empregados e justificativas.
- [ ] **S10** — Identificar filtros de busca publicados e adaptações.
- [ ] **S11** — Identificar estratégias anteriores reutilizadas.
- [ ] **S12** — Descrever processo de atualização de buscas.
- [ ] **S13** — Informar data de última execução de cada busca.
- [ ] **S14** — Informar revisão por pares das estratégias de busca.
- [ ] **S15** — Informar total de registros recuperados por fonte.
- [ ] **S16** — Descrever métodos e ferramentas de deduplicação.

Fonte: https://www.prisma-statement.org/prisma-search.

## Parte IV — Dossiê de auditoria: 16 artefatos recomendados

1. Protocolo de revisão e emendas.
2. Identificador de registro ou declaração de não registro.
3. Estratégias integrais por base, plataforma e data.
4. Exportações bibliográficas brutas, quando compartilháveis.
5. Relatório de deduplicação.
6. Matriz de triagem, decisores e razões.
7. Fluxograma PRISMA com contagens conciliadas.
8. Lista de estudos incluídos e referências.
9. Matriz de extração de dados.
10. Avaliação de risco de viés por estudo.
11. Tabelas e textos de síntese das evidências.
12. Avaliação de certeza de evidências, quando aplicável.
13. Scripts e logs de análise reproduzíveis.
14. Manuscrito do artigo.
15. Checklist PRISMA preenchida com localização de itens.
16. Material suplementar e relatórios de limitações.

## Parte V — Critérios de aplicação ao Claude Science

- Marque cada um dos 180 itens como `APLICÁVEL / NÃO APLICÁVEL / PENDENTE`, com justificativa. Não trate todos como obrigatórios para qualquer disciplina.
- Use os 27 itens PRISMA e subitens **somente com evidências reais no artigo**. PRISMA cumprido na redação não assegura execução metodológica adequada.
- Cumprir PRISMA-S com consultas literais reais e datas verificadas.
- Respeitar regra de elegibilidade decidida antes da seleção, evitando revisão oportunista.
- Risco de viés e certeza de evidências exigem instrumentos apropriados à pergunta e aos desenhos, não contagem de citações.
- A janela de 5 anos, a preferência por inglês/português e OA são decisões do usuário; descrever viés potencial e exceções pré-estabelecidas.
- Separar estudos efetivamente **incluídos** de artigos **candidatos encontrados apenas por metadados**.
- Não simular dois revisores humanos independentes.
- No manuscrito final, distinguir claramente revisão sistemática, análises bibliométricas complementares, narrativa teórica e perspectivas futuras.

