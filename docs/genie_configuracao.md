# Configuração do Genie – Passos Mágicos

Guia para montar o espaço Genie do Datathon. Cada bloco está pronto para copiar e colar no Databricks. Ele cobre os Requisitos 1, 2 e 4 do Datathon; o Requisito 3 (validação) está em `10_validacao_genie.ipynb` e `genie_validacao.md`.

**Pré-requisito:** rodar os notebooks 01 → 04, 08 e depois o `09_genie_semantica` (descrições de tabelas e colunas, chaves e a view `vw_kpis_ano`).

---

## 1. Criar o espaço

| Campo | Valor |
|---|---|
| Nome | Passos Mágicos – Analista PEDE |
| Descrição | Pergunte sobre os indicadores educacionais (INDE, IAN, IDA, IEG, IAA, IPS, IPP, IPV), as Pedras, a defasagem, o risco e a permanência dos alunos da Passos Mágicos de 2022 a 2025. |
| SQL warehouse | Serverless Starter Warehouse (Free Edition) |
| Tabelas | `passos_magicos_v2.gold.fato_aluno_ano`, `fato_trajetoria`, `risco_alunos`, `dim_indicadores`, `vw_kpis_ano`, `dq_log` |

Fora do espaço de propósito: Bronze e Silver (dado não tratado) e `genie_validacao` (é a prova dos testes, não dado de negócio).

---

## 2. Instruções gerais (Configure → Instructions → Text)

Copie o bloco inteiro:

```text
Você é o analista de dados da Passos Mágicos, ONG que acompanha crianças e jovens de baixa renda por meio da educação. Responda em português, com linguagem de gestor, e diga sempre o ano e o filtro usados.

TABELAS
- fato_aluno_ano: 1 linha por aluno (ra) por ano. Tabela padrão para médias, contagens e correlações.
- fato_trajetoria: mesmo aluno de um ano para o seguinte. Use para permanência, movimento de Pedra e variação dos indicadores (colunas delta_). Só tem 2022->2023 e 2023->2024.
- risco_alunos: regra de risco (6 sinais, nivel_risco). Use para alunos que precisam de acompanhamento.
- vw_kpis_ano: KPIs oficiais por ano. Prefira esta view para perguntas de KPI geral por ano.
- dim_indicadores: glossário. Use para explicar o que um indicador significa.
- dq_log: regras de qualidade dos dados.

REGRAS DE NEGÓCIO
1. Casa Mágica: exclua casa_magica = true de médias e correlações de INDE e IDA (fórmula própria). Diga que excluiu.
2. Alunos sem avaliação: inde nulo = sem avaliação completa. Médias ignoram nulos; contagem de alunos conta todas as linhas.
3. Pedra NÃO é fase. Pedras, da menor para a maior: Quartzo, Ágata, Ametista, Topázio. "Pedras altas" = Ametista + Topázio. Se o usuário disser "fase Ametista", explique que Ametista é Pedra e responda pela Pedra.
4. Fase: para comparar anos use fase_comparavel (0 = ALFA) ou fase_label. Não use fase_num entre anos, porque 2025 tem outra numeração.
5. IAN/defasagem: 10 = Adequado, 5 = moderada, 2,5 = severa. Em 2025 a régua da fase ideal mudou: avise que 2025 não é diretamente comparável a 2022-2024. Nas fases 7 a 9 o IAN é sempre 10; para analisar defasagem use fase_comparavel <= 6.
6. IAA = 0 significa questionário não respondido: trate como ausente (iaa > 0).
7. IPP não existe em 2022; atingiu_pv só existe em 2022. Se pedirem esses dados nesses anos, diga que não existem.
8. RA de 2025 foi renumerado: o mesmo RA em 2024 e 2025 é, em geral, outro aluno. NUNCA calcule permanência, evolução ou trajetória entre 2024 e 2025. Explique a limitação.
9. Percentuais: calcule dentro de cada ano (o número de alunos muda de 860 a 1.156).
10. Correlação: use CORR (Pearson) e escreva "está associado a", nunca "causa".
11. Grupos com menos de 30 alunos: avise que a amostra é pequena.
12. Sem ano informado: mostre todos os anos; se a pergunta for sobre "hoje" ou "atual", use 2025 e diga isso.
13. Privacidade: identifique alunos apenas pelo RA. Não há nomes nas tabelas Gold.
```

---

## 3. Relacionamentos (joins)

As chaves do notebook 09 viram joins automaticamente. Confira em Configure → Joins:

| Tabela esquerda | Tabela direita | Condição | Tipo |
|---|---|---|---|
| `fato_trajetoria` | `fato_aluno_ano` | `fato_trajetoria.ra = fato_aluno_ano.ra AND fato_trajetoria.ano_anterior = fato_aluno_ano.ano` | Muitos para um |
| `risco_alunos` | `fato_aluno_ano` | `risco_alunos.ra = fato_aluno_ano.ra AND risco_alunos.ano = fato_aluno_ano.ano` | Um para um |
| `vw_kpis_ano` | `fato_aluno_ano` | `vw_kpis_ano.ano = fato_aluno_ano.ano` | Um para muitos |

---

## 4. Colunas: ocultar, sinônimos e valores

**Ocultar (ícone de olho):** `fato_aluno_ano.fase_num` (numeração de 2025 diferente; induz erro entre anos).

**Sinônimos (lápis na coluna):**

| Coluna | Sinônimos |
|---|---|
| `fase_label` | fase, etapa, nível do programa |
| `pedra` | classificação, pedra preciosa, faixa de desempenho |
| `nivel_defasagem` | defasagem, atraso escolar, adequação |
| `ieg` | engajamento |
| `ida` | desempenho acadêmico, nota |
| `iaa` | autoavaliação |
| `ips` | psicossocial |
| `ipp` | psicopedagógico |
| `ipv` | ponto de virada |
| `inde` | índice geral, nota global |
| `permaneceu` | retenção, continuou, não evadiu |
| `nivel_risco` | risco, prioridade |

**Entity matching (Advanced, ligar):** `fase_label`, `pedra`, `nivel_defasagem`, `genero`, `tipo_escola`, `nivel_risco`, `movimento_pedra`.

---

## 5. Expressões SQL (Configure → Examples → Add → SQL expression)

### Medidas
| Nome | Código | Sinônimos |
|---|---|---|
| INDE médio | `AVG(CASE WHEN NOT fato_aluno_ano.casa_magica THEN fato_aluno_ano.inde END)` | média do INDE, índice médio |
| IDA médio | `AVG(CASE WHEN NOT fato_aluno_ano.casa_magica THEN fato_aluno_ano.ida END)` | desempenho médio |
| % adequados | `100.0 * COUNT_IF(fato_aluno_ano.nivel_defasagem = 'Adequado') / COUNT(fato_aluno_ano.ian)` | percentual sem defasagem |
| % pedras altas | `100.0 * COUNT_IF(NOT fato_aluno_ano.casa_magica AND fato_aluno_ano.pedra IN ('Ametista','Topázio')) / COUNT(CASE WHEN NOT fato_aluno_ano.casa_magica THEN fato_aluno_ano.pedra END)` | Ametista e Topázio |
| Taxa de permanência | `100.0 * COUNT_IF(fato_trajetoria.permaneceu) / COUNT(*)` | retenção, % que continuou |
| Alunos em risco alto | `COUNT_IF(risco_alunos.nivel_risco = '3. Alto')` | risco alto |

### Filtros
| Nome | Código | Instrução |
|---|---|---|
| Sem Casa Mágica | `NOT fato_aluno_ano.casa_magica` | Usar em médias e correlações de INDE e IDA |
| Alunos avaliados | `fato_aluno_ano.avaliado` | Alunos com INDE no ano |
| Fases com IAN aplicável | `fato_aluno_ano.fase_comparavel <= 6` | Usar em análises de defasagem |
| Autoavaliação respondida | `fato_aluno_ano.iaa > 0` | Usar em qualquer análise de IAA |

### Campos (dimensões)
| Nome | Código |
|---|---|
| Faixa de engajamento | `CASE WHEN fato_aluno_ano.ieg < 5 THEN '1. Baixo (< 5)' WHEN fato_aluno_ano.ieg < 7 THEN '2. Médio (5 a 7)' WHEN fato_aluno_ano.ieg < 8.5 THEN '3. Alto (7 a 8,5)' ELSE '4. Muito alto (≥ 8,5)' END` |
| Faixa de IPV | `CASE WHEN fato_aluno_ano.ipv < 6.5 THEN '1. Baixo (< 6,5)' WHEN fato_aluno_ano.ipv < 8 THEN '2. Médio (6,5 a 8)' ELSE '3. Alto (≥ 8)' END` |
| Superestima o desempenho | `fato_aluno_ano.iaa > 0 AND fato_aluno_ano.iaa - (fato_aluno_ano.ida + fato_aluno_ano.ieg) / 2 > 2` |

---

## 6. Consultas SQL de exemplo (Configure → Examples → Add → SQL query)

Com título igual ao jeito que o gestor pergunta. A última é parametrizada (vira *trusted asset*: resposta marcada como verificada).

**Qual o percentual de alunos em cada nível de defasagem por ano?**
```sql
SELECT ano, nivel_defasagem, COUNT(*) AS alunos,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY ano), 1) AS pct_no_ano
FROM passos_magicos_v2.gold.fato_aluno_ano
GROUP BY ano, nivel_defasagem
ORDER BY ano, nivel_defasagem
```

**O IDA dos mesmos alunos caiu de um ano para o outro? Em quais fases?**
```sql
SELECT ano_anterior, ano_seguinte, fase_anterior,
       COUNT(delta_ida) AS alunos,
       ROUND(AVG(delta_ida), 2) AS variacao_media_ida,
       ROUND(100.0 * COUNT_IF(delta_ida < 0) / COUNT(delta_ida), 1) AS pct_piorou
FROM passos_magicos_v2.gold.fato_trajetoria
WHERE permaneceu
GROUP BY ano_anterior, ano_seguinte, fase_anterior
HAVING COUNT(delta_ida) >= 30
ORDER BY ano_anterior, variacao_media_ida
```

**Como o engajamento se relaciona com o desempenho e o ponto de virada?**
```sql
SELECT CASE WHEN ieg < 5 THEN '1. Baixo (< 5)' WHEN ieg < 7 THEN '2. Médio (5 a 7)'
            WHEN ieg < 8.5 THEN '3. Alto (7 a 8,5)' ELSE '4. Muito alto (≥ 8,5)' END AS faixa_engajamento,
       COUNT(*) AS alunos, ROUND(AVG(ida), 2) AS ida_medio, ROUND(AVG(ipv), 2) AS ipv_medio
FROM passos_magicos_v2.gold.fato_aluno_ano
WHERE NOT casa_magica AND ieg IS NOT NULL
GROUP BY 1
ORDER BY 1
```

**Quem sai do programa tinha indicadores diferentes de quem fica?**
```sql
SELECT CASE WHEN t.permaneceu THEN 'Permaneceu' ELSE 'Saiu' END AS situacao_ano_seguinte,
       COUNT(*) AS alunos, ROUND(AVG(a.inde), 2) AS inde, ROUND(AVG(a.ida), 2) AS ida, ROUND(AVG(a.ieg), 2) AS ieg
FROM passos_magicos_v2.gold.fato_trajetoria t
JOIN passos_magicos_v2.gold.fato_aluno_ano a ON a.ra = t.ra AND a.ano = t.ano_anterior
WHERE NOT a.casa_magica
GROUP BY 1
```

**Quais alunos de uma fase precisam de acompanhamento?** (parâmetros `ano` = 2025 e `fase`, tipo String)
```sql
SELECT r.ra, r.fase_label, r.nivel_risco, r.pontuacao_risco,
       CONCAT_WS(', ',
         IF(r.s_desempenho = 1, 'IDA baixo', NULL), IF(r.s_engajamento = 1, 'IEG baixo', NULL),
         IF(r.s_ponto_virada = 1, 'IPV baixo', NULL), IF(r.s_psicossocial = 1, 'IPS baixo', NULL),
         IF(r.s_autopercepcao = 1, 'Superestima', NULL), IF(r.s_defasagem = 1, 'Defasagem crítica', NULL)
       ) AS sinais_de_alerta
FROM passos_magicos_v2.gold.risco_alunos r
WHERE r.ano = :ano AND r.fase_label = :fase AND r.nivel_risco IN ('3. Alto', '2. Médio')
ORDER BY r.pontuacao_risco DESC
```

---

## 7. Perguntas sugeridas (Requisito 2)

Cadastre como *sample questions* do espaço. Cobrem comparação entre anos, fases, grupos e indicadores associados a resultados.

1. Como evoluiu o percentual de alunos adequados ao nível entre 2022 e 2024?
2. Em quais fases o desempenho acadêmico (IDA) dos mesmos alunos mais caiu?
3. Alunos mais engajados têm melhor desempenho e ponto de virada?
4. Que percentual de alunos superestima o próprio desempenho em cada fase?
5. Quais indicadores estão mais associados ao ponto de virada?
6. A proporção de alunos em Ametista e Topázio aumentou ao longo dos anos?
7. Quem sai do programa tinha engajamento menor do que quem fica?
8. Quantos alunos estão em risco alto em 2025 e quais sinais são mais comuns?
9. Há diferença de IPS entre meninas e meninos ou por tipo de escola?
10. Quais limitações da base devo considerar antes de comparar 2025 com 2024?

---

## 8. Benchmarks (Requisito 3)

Aba **Benchmarks → Add benchmark**: para cada pergunta V01 a V13 do `10_validacao_genie`, cole a pergunta e o SQL de referência em *SQL Answer*. Nas armadilhas (V11 a V13), use também o campo *Evaluation note* com o comportamento esperado. Depois, **Run benchmarks** e registre o resultado em `gold.genie_validacao` e em `genie_validacao.md`.

---

## 9. Exploração além do dashboard (Requisito 4)

Roteiros para o vídeo e para a apresentação: partir de um número do dashboard, aprofundar no Genie e chegar a uma hipótese e uma recomendação. Os números abaixo vêm de uma réplica local do pipeline e devem ser conferidos no Databricks.

### Roteiro A – A queda do IDA
| Passo | Onde | Pergunta / ação | O que aparece |
|---|---|---|---|
| 1 | Dashboard | KPI "IDA médio" por ano | 6,66 (2023) → 6,38 (2024) → 5,94 (2025) |
| 2 | Genie | "Em quais fases o IDA dos mesmos alunos mais caiu de 2023 para 2024?" | Fase 2: −1,38; ALFA: −0,75; Fase 3 a 5: estável ou melhora |
| 3 | Genie | "Para esses alunos da Fase 2, a queda foi em Matemática ou Português?" | Português −2,49; Matemática −0,54 |
| 4 | Hipótese | — | A queda da Fase 2 se concentra em Português, na passagem para a Fase 3. Pode ser mudança no conteúdo ou na prova (efeito de método) ou dificuldade real de leitura e escrita |
| 5 | Recomendação | — | Conferir com a equipe pedagógica se a prova de Português mudou entre as fases 2 e 3; se não mudou, reforço de leitura e escrita na Fase 2 |

### Roteiro B – Quem atender primeiro
| Passo | Onde | Pergunta / ação | O que aparece |
|---|---|---|---|
| 1 | Dashboard | KPI "alunos em risco alto" em 2025 | 126 alunos (mais 240 em risco médio) |
| 2 | Genie | "Quais sinais de alerta são mais comuns entre os alunos de risco alto em 2025?" | IPV baixo 94%, IDA baixo 93%, superestima 91%, IEG baixo 68% |
| 3 | Genie | "Quais alunos da Fase 2 precisam de acompanhamento?" (consulta parametrizada) | Lista por RA com os sinais de cada aluno |
| 4 | Hipótese | — | O aluno de risco alto típico tem nota baixa mas acha que vai bem: sem devolutiva clara, não busca ajuda |
| 5 | Recomendação | — | Devolutiva individual de desempenho para quem superestima, junto com reforço acadêmico; acompanhar mensalmente pelo IEG |

---

## 10. Decisões e limitações do contexto

- **Pedra:** usamos a Pedra registrada em cada aba do Excel, com as faixas definidas pela ONG em cada ano. Não recalculamos pelas faixas de 2025, então comparações de Pedra entre anos devem ser lidas com cautela (já dito nas instruções).
- **Contexto no catálogo, não só no Genie:** descrições e chaves ficam no Unity Catalog (notebook 09), versionadas no GitHub. O espaço Genie herda esse contexto e pode ser recriado a partir deste guia.
- **Casa Mágica:** os 13 alunos da turma 7E de 2023 não estão marcados como Casa Mágica (o documento PEDE só cita 2024 e 2025).
