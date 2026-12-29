# Datathon FIAP – Fase 5 | Passos Mágicos

Análise do desenvolvimento educacional dos alunos da Associação Passos Mágicos (PEDE 2022–2025), com Databricks, AI/BI Dashboard e Genie.

## Versão 2 (em desenvolvimento)
Esta é a branch `v2`, onde entram as mudanças. A versão inicial está congelada na branch `v1-inicial`.

- A v2 usa um catálogo próprio, `passos_magicos_v2`. Assim, rodar estes notebooks não sobrescreve as tabelas da versão inicial (catálogo `passos_magicos`).
- O link do dashboard mais abaixo ainda é o da versão inicial.

## Objetivo
Mostrar o que aconteceu, entender por que aconteceu, indicar onde agir e como acompanhar os resultados.

## Arquitetura (Medallion)
| Camada | Schema | Conteúdo |
|---|---|---|
| Bronze | `passos_magicos_v2.bronze` | Dados brutos do Excel, 1 tabela por ano, tudo como texto |
| Silver | `passos_magicos_v2.silver` | Dados limpos, tipados e unificados (em construção) |
| Gold   | `passos_magicos_v2.gold`   | Tabelas analíticas para dashboard e Genie (em construção) |

## Estrutura do repositório
- `notebooks/` – código de ingestão, preparação e análise
- `docs/` – decisões técnicas, dicionário de métricas, qualidade e validação do Genie

## Como reproduzir
1. Criar o catálogo `passos_magicos_v2` com os schemas `bronze`, `silver` e `gold`.
2. Criar o volume `bronze.raw` e subir a base como `pede.xlsx`.
3. Executar os notebooks em ordem numérica (`01_`, `02_`, ...).

## Entregáveis
- [ ] Camada analítica no Databricks
- [ ] Dashboard executivo (AI/BI)
- [ ] Genie configurado e validado
- [ ] Apresentação gerencial
- [ ] Vídeo demonstrativo

## Dashboard (Databricks AI/BI)

**Nome:** Passos Magicos - PEDE 2022-2025
**Link (requer acesso ao workspace):** https://dbc-4c28e600-1567.cloud.databricks.com/dashboardsv3/01f1fb50c08419d6861f3592caa270f4/published?o=7474643720848830&f_d15210d3%7E3a520dc0.i=2024&f_925efe60%7E4c77745e.i=2025

| Página | Público | O que mostra |
|---|---|---|
| 1. Visão Executiva | Diretoria | 5 KPIs do ano escolhido + tendência 2022-2025 (IDA, INDE, defasagem, Pedras altas) |
| 2. Diagnóstico | Coordenação pedagógica | Por fase: IDA médio, IDA × engajamento (IEG), % que superestima (IAA), % com IPS baixo |
| 3. Risco e Ações | Equipe de atendimento | Alunos em risco Alto por fase, lista priorizada (só RA) e matriz de recomendações R1-R9 |

**Datasets:** `alunos`, `alunos_historico`, `diagnostico`, `risco_painel`, `recomendacoes`, todos lidos da camada Gold.
**Filtro global:** ano (padrão 2025). Os gráficos de tendência ignoram o filtro de propósito.
**Privacidade:** nenhuma tela mostra nome de aluno; a lista de risco usa só o RA.