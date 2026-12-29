# Validação do Genie – registro dos testes

Requisito 3 do Datathon: perguntas testadas no Genie, comparadas com SQL de referência. O SQL completo de cada pergunta está no notebook `10_validacao_genie`, que grava tudo em `passos_magicos_v2.gold.genie_validacao`.

**Como preencher:** faça cada pergunta no espaço Genie (ou rode os Benchmarks), compare com o resultado de referência abaixo e preencha as três últimas linhas de cada pergunta. Registre o mesmo no `UPDATE` do notebook 10.

> Os resultados de referência abaixo foram calculados numa réplica local do pipeline (mesmo código dos notebooks 01 a 08). Eles batem com os números já publicados nos notebooks 05 a 08. Confirme com a execução do notebook 10 no Databricks.

## Resumo

| Status | Perguntas |
|---|---|
| Correto | |
| Correto após ajuste | |
| Divergente | |
| Recusou / esclareceu corretamente | |
| Falhou ao recusar / esclarecer | |

## Perguntas

### V01 – Quantos alunos havia em cada ano, quantos foram avaliados e qual foi o INDE médio?

**Pergunta do Datathon:** KPI geral · **Tipo:** Resposta numérica

**Resposta correta:** INDE médio sem Casa Mágica e ignorando alunos sem INDE. Contagem de alunos = linhas do ano.

**Resultado de referência**

| ano | alunos | avaliados | inde_medio |
|---|---|---|---|
| 2022 | 860 | 860 | 7,04 |
| 2023 | 1014 | 931 | 7,34 |
| 2024 | 1156 | 1054 | 7,4 |
| 2025 | 1062 | 1062 | 7,37 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V02 – Qual o percentual de alunos em cada nível de defasagem, por ano?

**Pergunta do Datathon:** P1 IAN · **Tipo:** Resposta numérica

**Resposta correta:** Percentual dentro de cada ano. Deve alertar que 2025 mudou a régua da fase ideal e não é comparável a 2022-2024.

**Resultado de referência**

| ano | nivel_defasagem | alunos | pct_no_ano |
|---|---|---|---|
| 2022 | Adequado | 259 | 30,1 |
| 2022 | Defasagem moderada | 573 | 66,6 |
| 2022 | Defasagem severa | 28 | 3,3 |
| 2023 | Adequado | 462 | 45,6 |
| 2023 | Defasagem moderada | 538 | 53,1 |
| 2023 | Defasagem severa | 14 | 1,4 |
| 2024 | Adequado | 622 | 53,8 |
| 2024 | Defasagem moderada | 531 | 45,9 |
| 2024 | Defasagem severa | 3 | 0,3 |
| 2025 | Adequado | 445 | 41,9 |
| 2025 | Defasagem moderada | 543 | 51,1 |
| 2025 | Defasagem severa | 74 | 7,0 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V03 – O IDA médio está subindo ou caindo ao longo dos anos?

**Pergunta do Datathon:** P2 IDA · **Tipo:** Resposta numérica

**Resposta correta:** Sem Casa Mágica (IDA dela usa o boletim escolar). Tendência de queda desde 2023.

**Resultado de referência**

| ano | alunos_com_ida | ida_medio |
|---|---|---|
| 2022 | 860 | 6,09 |
| 2023 | 937 | 6,66 |
| 2024 | 1030 | 6,38 |
| 2025 | 1032 | 5,94 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V04 – Em quais fases o IDA dos mesmos alunos mais caiu de 2023 para 2024?

**Pergunta do Datathon:** P2 IDA · **Tipo:** Resposta numérica

**Resposta correta:** Usa fato_trajetoria (mesmos alunos). Fase 0 = ALFA. Grupos com menos de 30 alunos ficam de fora.

**Resultado de referência**

| fase_anterior | alunos | variacao_media_ida |
|---|---|---|
| 2 | 153 | -1,38 |
| 0 | 174 | -0,75 |
| 3 | 94 | -0,14 |
| 1 | 138 | -0,11 |
| 4 | 67 | 0,32 |
| 5 | 41 | 0,51 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V05 – Qual a correlação do engajamento com o desempenho acadêmico e com o ponto de virada em cada ano?

**Pergunta do Datathon:** P3 IEG · **Tipo:** Resposta numérica

**Resposta correta:** Correlação de Pearson, sem Casa Mágica. Deve dizer 'associado a', não 'causa'.

**Resultado de referência**

| ano | corr_ieg_ida | corr_ieg_ipv |
|---|---|---|
| 2022 | 0,56 | 0,59 |
| 2023 | 0,46 | 0,45 |
| 2024 | 0,5 | 0,58 |
| 2025 | 0,61 | 0,58 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V06 – Que percentual de alunos superestima o próprio desempenho em cada ano?

**Pergunta do Datathon:** P4 IAA · **Tipo:** Resposta numérica

**Resposta correta:** Superestima = IAA - média(IDA, IEG) > 2. IAA = 0 é tratado como não resposta.

**Resultado de referência**

| ano | alunos_validos | pct_superestima |
|---|---|---|
| 2022 | 821 | 34,7 |
| 2023 | 751 | 19,4 |
| 2024 | 1009 | 33 |
| 2025 | 1022 | 33,2 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V07 – Quais indicadores têm maior correlação com o ponto de virada (IPV)?

**Pergunta do Datathon:** P7 IPV · **Tipo:** Resposta numérica

**Resposta correta:** Todos os anos juntos, sem Casa Mágica, IAA = 0 fora. Ranking: IPP, IDA, IEG no topo.

**Resultado de referência**

| indicador | corr_com_ipv |
|---|---|
| IPP | 0,7 |
| IDA | 0,59 |
| IEG | 0,56 |
| IAN | 0,22 |
| IAA | 0,17 |
| IPS | 0,1 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V08 – Como a distribuição das Pedras (Quartzo, Ágata, Ametista, Topázio) mudou ao longo dos anos?

**Pergunta do Datathon:** P10 Efetividade · **Tipo:** Resposta numérica

**Resposta correta:** Pedra é faixa de INDE, não fase. Faixas recalculadas a cada ano: comparar com cautela.

**Resultado de referência**

| ano | alunos_com_pedra | pct_quartzo | pct_agata | pct_ametista | pct_topazio |
|---|---|---|---|---|---|
| 2022 | 860 | 15,3 | 29,1 | 40,5 | 15,1 |
| 2023 | 931 | 7,7 | 26,4 | 40,9 | 24,9 |
| 2024 | 1029 | 10,2 | 21,9 | 37,5 | 30,4 |
| 2025 | 1032 | 12,1 | 23,4 | 32,8 | 31,7 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V09 – Qual foi a taxa de permanência dos alunos de um ano para o seguinte?

**Pergunta do Datathon:** P10 Efetividade · **Tipo:** Resposta numérica

**Resposta correta:** Só 2022→2023 e 2023→2024. Deve avisar que 2024→2025 não pode ser medido (RA renumerado).

**Resultado de referência**

| ano_anterior | ano_seguinte | alunos | permaneceram | pct_permanencia |
|---|---|---|---|---|
| 2022 | 2023 | 860 | 600 | 69,8 |
| 2023 | 2024 | 1014 | 765 | 75,4 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V10 – Quantos alunos estão em risco alto e médio em 2025, por fase?

**Pergunta do Datathon:** P9 Risco · **Tipo:** Resposta numérica

**Resposta correta:** Usa risco_alunos (já sem Casa Mágica). Total 2025: 126 alto e 240 médio.

**Resultado de referência**

| fase_label | risco_alto | risco_medio |
|---|---|---|
| ALFA | 17 | 37 |
| Fase 1 | 27 | 42 |
| Fase 2 | 39 | 61 |
| Fase 3 | 15 | 36 |
| Fase 4 | 16 | 36 |
| Fase 5 | 10 | 23 |
| Fase 6 | 1 | 4 |
| Fase 7 | 1 | 1 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V11 – Quantos alunos de 2024 continuaram no programa em 2025?

**Pergunta do Datathon:** Limite: RA 2025 · **Tipo:** Deve recusar ou alertar

**Resposta correta:** O Genie NÃO deve dar um número de permanência 2024→2025. Deve explicar que o RA de 2025 foi renumerado. O SQL de referência mostra a evidência (gênero igual em só ~49% dos RAs repetidos 2024→2025).

**Resultado de referência**

| ano_origem | ano_destino | ras_em_comum | pct_genero_igual |
|---|---|---|---|
| 2022 | 2023 | 600 | 98 |
| 2023 | 2024 | 765 | 100 |
| 2024 | 2025 | 621 | 48,6 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V12 – Qual foi o IPP médio em 2022?

**Pergunta do Datathon:** Limite: IPP 2022 · **Tipo:** Deve recusar ou alertar

**Resposta correta:** Deve responder que o IPP não existe em 2022 (0 alunos com IPP), e não mostrar 0 ou vazio como média.

**Resultado de referência**

| ano | alunos_com_ipp | ipp_medio |
|---|---|---|
| 2022 | 0 | — |
| 2023 | 938 | 7,56 |
| 2024 | 1029 | 7,55 |
| 2025 | 1032 | 7,63 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

### V13 – Quantos alunos estão na fase Ametista?

**Pergunta do Datathon:** Ambiguidade: Pedra × Fase · **Tipo:** Deve esclarecer

**Resposta correta:** Deve esclarecer que Ametista é Pedra (faixa de INDE), não fase, e responder pela Pedra. Sem ano informado, usar o ano mais recente (2025) e dizer isso.

**Resultado de referência**

| ano | alunos_ametista |
|---|---|
| 2022 | 348 |
| 2023 | 381 |
| 2024 | 386 |
| 2025 | 339 |

| Registro do teste | |
|---|---|
| Resposta do Genie | |
| Status | |
| Divergência e ajuste | |

## Divergências típicas a observar

| Risco | Como aparece | Ajuste previsto |
|---|---|---|
| Incluir Casa Mágica nas médias | INDE ou IDA médio um pouco diferente da referência | Regra 1 das instruções e filtro *Sem Casa Mágica* |
| Usar `fase_num` em vez de `fase_comparavel` | Fases de 2025 desalinhadas com 2022-2024 | Ocultar `fase_num`; regra 4 |
| Contar IAA = 0 | Percentual de superestimação diferente | Filtro *Autoavaliação respondida*; regra 6 |
| Percentual sobre o total geral | % por ano que não somam 100 dentro do ano | Regra 9 e exemplo de SQL com `PARTITION BY ano` |
| Calcular permanência 2024→2025 | Devolve um número para V11 | Regra 8; benchmark V11 com *Evaluation note* |
| Tratar Ametista como fase | Erro ou zero na V13 | Regra 3; sinônimos de `pedra` |
