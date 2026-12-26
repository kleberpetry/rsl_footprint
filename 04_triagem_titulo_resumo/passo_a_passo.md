# Etapa 3 — Triagem de título e resumo: passo a passo

Nov 19, 2026 · @Kleber Petry

A triagem tem seis passos: preparar os arquivos, calibrar com 50 registros, triar de forma independente, calcular a concordância, resolver divergências e entregar a planilha. Kleber decide os 4.316 registros; a orientadora decide 864, sem ver a IA nem as decisões de Kleber.

## Os arquivos

São três arquivos, e a orientadora nunca recebe o primeiro. Isso mantém a triagem dela independente da IA e de Kleber, como o protocolo exige.

| Arquivo | Quem usa | O que tem |
| --- | --- | --- |
| `triagem_titulo_resumo_v2.xlsx` | Só Kleber | Os 4.316 registros com a sugestão da IA; abas Triagem, Amostra\_EASP, Concordancia e Resumo |
| `triagem_amostra_orientadora.xlsx` | Só a orientadora | Os 864 registros da amostra, sem a sugestão da IA nem as decisões de Kleber |
| `calibracao_50.xlsx` | Os dois | 50 registros fora da amostra, sem a sugestão da IA, para alinhar os critérios antes de começar |

Os códigos de exclusão e o Esclarecimento 1 (energia do campus) estão na aba Leia-me de cada arquivo.

## Passo 1 — Preparar

1. Suba `triagem_titulo_resumo_v2.xlsx` na sua pasta do Google Drive. Abra-o e use **Arquivo → Salvar como Planilhas Google**. Trabalhe só nessa versão, que é o registro da triagem exigido pelo protocolo.
2. Envie à orientadora `triagem_amostra_orientadora.xlsx` e `calibracao_50.xlsx`. Ela pode fazer o mesmo no Drive dela. **Não compartilhe a sua planilha com ela antes do fim da triagem dela.**
3. Confira se as listas suspensas aparecem nas colunas amarelas. Se a conversão tiver perdido alguma, use **Dados → Validação de dados** com os valores INCLUIR, EXCLUIR, DUVIDA.

## Passo 2 — Calibrar com 50 registros

A calibração está prevista no protocolo e alinha a leitura dos critérios antes da triagem de verdade.

1. Cada um abre `calibracao_50.xlsx` e preenche **sozinho** as suas colunas: Kleber nas colunas E e F, a orientadora nas G e H. Não conversem durante essa parte.
2. Juntem as decisões num só arquivo. A coluna **concordam** mostra SIM ou NAO, e a concordância bruta aparece embaixo da tabela.
3. Numa reunião curta, discutam cada NAO e escrevam a decisão final na coluna **consenso**.
4. Se uma divergência revelar uma regra que falta, anotem na aba **Ajustes** com S em "vira esclarecimento". Me mandem essas regras, que eu registro no protocolo antes da triagem.

Os 50 registros da calibração estão fora da amostra de 20%, então não contaminam o kappa.

## Passo 3 — Triar de forma independente

### Kleber: aba Triagem (4.316 registros)

Os registros já estão ordenados: primeiro os 373 com sugestão INCLUIR, depois os 391 com DUVIDA, depois os 3.552 com EXCLUIR, agrupados por código.

Para cada registro:

1. Leia o título (coluna B) e, se precisar, o resumo (coluna S).
2. Compare com a sugestão da IA (colunas L a N, em cinza).
3. Escolha a sua decisão na coluna **O (decisao\_KLP)**. Ela vale mesmo quando concorda com a IA: não deixe em branco.
4. Se for EXCLUIR, escolha o código na coluna **P (codigo\_KLP)**.
5. Se discordar da IA, escreva o motivo em uma linha na coluna **Q (obs\_KLP)**. Isso vai servir para relatar o desempenho da IA no artigo.

Regras práticas:

- **Na dúvida, DUVIDA.** Nesta etapa, excluir por engano custa mais do que levar um registro a mais para o texto completo.
- **Nos 3.552 de EXCLUIR,** a maioria se decide pelo título: turbinas, hospitais, agricultura, materiais. Leia o resumo só quando o título mencionar universidade, campus, ensino ou emissões institucionais.
- **Os registros com S na coluna J (amostra\_20)** são os que a orientadora também vai decidir. Trate-os como qualquer outro.
- **Não apague nem reordene linhas.** Para filtrar, use o filtro da linha de cabeçalho.

### Orientadora: aba Amostra (864 registros)

1. Para cada registro, ler título e resumo e escolher a decisão na coluna **G (decisao\_EASP)**.
2. Se for EXCLUIR, escolher o código na coluna **H**.
3. Usar a coluna **I** para observações, se quiser.
4. Não consultar Kleber nem a IA durante a triagem; ao terminar, devolver o arquivo a Kleber.

## Passo 4 — Calcular a concordância

1. Quando os dois terminarem, abra o arquivo da orientadora e copie as colunas **G, H e I** dos 864 registros.
2. Cole na aba **Amostra\_EASP** da sua planilha, nas mesmas colunas G, H e I. As duas listas estão na mesma ordem de rec\_id; confira a primeira e a última linha antes de colar.
3. Abra a aba **Concordancia**. O kappa e a concordância bruta aparecem sozinhos. Para o cálculo, INCLUIR e DUVIDA contam juntos como "segue para o texto completo".
4. Se o kappa der **0,70 ou mais**, siga para o passo 5. Se der menos, as divergências são discutidas, as instruções revistas (como esclarecimento) e uma nova amostra de 10% é triada pelos dois. Eu gero essa amostra.

## Passo 5 — Resolver as divergências

1. Na aba Amostra\_EASP, filtre as linhas em que as colunas K e L são diferentes.
2. Discutam cada uma. A decisão final fica na coluna O da aba Triagem, com "consenso" na coluna Q.
3. Se não houver consenso, o registro fica como **DUVIDA** e segue para o texto completo, como o protocolo prevê. Não é preciso o terceiro revisor nesta etapa.

## Passo 6 — Entregar

1. Confira na aba **Resumo** que a linha "Sem decisão humana" está em zero.
2. Baixe a planilha do Google em **Arquivo → Fazer download → Microsoft Excel (.xlsx)** e me envie, junto com o arquivo de calibração preenchido.
3. Com isso eu calculo os números do PRISMA, faço o rastreio de citações nas revisões e monto a lista de PDFs.

## Tempo estimado

| Tarefa | Quem | Registros | Tempo aproximado |
| --- | --- | --: | --- |
| Calibração | Os dois | 50 | 1 h cada + 1 h de reunião |
| INCLUIR e DUVIDA | Kleber | 764 | 12 a 15 h (cerca de 1 min cada) |
| EXCLUIR | Kleber | 3.552 | 8 a 10 h (cerca de 10 s cada, pelo título) |
| Amostra | Orientadora | 864 | 12 a 15 h (cerca de 1 min cada, sem a IA) |
| Divergências | Os dois | depende do kappa | 1 a 2 h |

São estimativas para planejar. Blocos de 1 a 2 horas por dia rendem mais do que sessões longas, porque a atenção cai e os critérios começam a variar.
