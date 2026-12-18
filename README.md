# Datathon FIAP – Fase 5 | Passos Mágicos

Análise do desenvolvimento educacional dos alunos da Associação Passos Mágicos (PEDE 2022–2025), com Databricks, AI/BI Dashboard e Genie.

## Objetivo
Mostrar o que aconteceu, entender por que aconteceu, indicar onde agir e como acompanhar os resultados.

## Arquitetura (Medallion)
| Camada | Schema | Conteúdo |
|---|---|---|
| Bronze | `passos_magicos.bronze` | Dados brutos do Excel, 1 tabela por ano, tudo como texto |
| Silver | `passos_magicos.silver` | Dados limpos, tipados e unificados (em construção) |
| Gold   | `passos_magicos.gold`   | Tabelas analíticas para dashboard e Genie (em construção) |

## Estrutura do repositório
- `notebooks/` – código de ingestão, preparação e análise
- `docs/` – decisões técnicas, dicionário de métricas, qualidade e validação do Genie

## Como reproduzir
1. Criar o catálogo `passos_magicos` com os schemas `bronze`, `silver` e `gold`.
2. Criar o volume `bronze.raw` e subir a base como `pede.xlsx`.
3. Executar os notebooks em ordem numérica (`01_`, `02_`, ...).

## Entregáveis
- [ ] Camada analítica no Databricks
- [ ] Dashboard executivo (AI/BI)
- [ ] Genie configurado e validado
- [ ] Apresentação gerencial
- [ ] Vídeo demonstrativo