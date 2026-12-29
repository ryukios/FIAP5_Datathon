# Decisões técnicas

## Bronze
| # | Decisão | Motivo |
|---|---|---|
| B1 | Gravar todas as colunas como texto | Preservar o dado original; tipagem fica na Silver |
| B2 | Padronizar nomes de colunas (minúsculo, sem acento, `_`) | Compatibilidade com Delta/SQL |
| B3 | Colunas `ano_ref` e `dt_carga` | Rastreabilidade |

## Silver (`silver.pede_alunos`)
| # | Decisão | Motivo |
|---|---|---|
| S1 | Unificar os 4 anos com dicionário de nomes por ano | Mesma métrica tinha nomes diferentes (ex.: `inde_22`, `inde_2023`) |
| S2 | `fase_num`: ALFA = 0; número extraído de "FASE 3", "3B", "11A" | Em 2024/25 fase e turma vinham juntas |
| S3 | `fase_comparavel`: fases 2025 convertidas para a escala 2022–24 | Reestruturação de fases em 2025 (doc. PEDE 2025) |
| S4 | `casa_magica` = 2025 Fase 11 ou 2024 turma 7E | INDE da Casa Mágica tem fórmula própria; permite separar nas análises |
| S5 | Idade 2023 no formato `1900-01-DD` convertida para DD | Erro do Excel: idade lida como data (399 casos) |
| S6 | INDE/Pedra "INCLUIR" (2024) viram nulo | Valor não numérico (38 casos) |
| S7 | Gênero Menina/Menino → Feminino/Masculino; "Agata" → "Ágata" | Unificar categorias entre anos |
| S8 | `pedra_ordem` (Quartzo 1 … Topázio 4) | Ordenação e medida de evolução |

## Gold
| # | Decisão | Motivo |
|---|---|---|
| G1 | `fato_aluno_ano`: colunas de negócio (`nivel_defasagem`, `fase_label`, `tipo_escola`, `anos_no_programa`, `avaliado`) | Linguagem do gestor e menos ambiguidade para o Genie |
| G2 | `nivel_defasagem` a partir do IAN (10 / 5 / 2,5) | Regra oficial do PEDE |
| G3 | `fato_trajetoria`: self-join por `ra` com o ano seguinte (LEFT JOIN), apenas pares 2022→2023 e 2023→2024 | Medir evolução, movimento de Pedra e permanência. O par 2024→2025 é excluído porque o RA de 2025 foi renumerado (R08) |
| G4 | `dim_indicadores` como tabela | Glossário consultável pelo Genie e pelo dashboard |
| G5 | `dq_log` com regras e severidade | Evidência de qualidade reproduzível |

## Genie (notebooks 09 e 10)
| # | Decisão | Motivo |
|---|---|---|
| GN1 | Descrições de tabelas e colunas gravadas no Unity Catalog (`COMMENT`), não só na tela do Genie | Contexto versionado e reproduzível; o Genie usa a descrição do catálogo como padrão |
| GN2 | Chaves primárias e estrangeiras informativas (`ra + ano`) | O Genie transforma as chaves em joins; documenta o modelo |
| GN3 | View `vw_kpis_ano` como fonte única dos KPIs anuais | Dashboard e Genie dão o mesmo número para a mesma pergunta |
| GN4 | Ocultar `fase_num` no espaço Genie | Numeração de 2025 diferente; evita comparar fases erradas entre anos |
| GN5 | 13 perguntas de validação, 3 delas armadilhas (RA 2025, IPP 2022, Pedra × fase) | Medir se o Genie recusa ou esclarece quando a base não permite responder |
| GN6 | Tabela `genie_validacao` atualizada por `MERGE` | Rodar de novo atualiza a referência sem apagar o registro dos testes |
| GN7 | Pedra usada como vem em cada aba (faixas da ONG em cada ano), sem recalcular pelas faixas de 2025 | Mantém a classificação oficial; a limitação de comparar Pedras entre anos fica documentada |

## Premissas e limitações conhecidas
- IPP não existe em 2022.
- `atingiu_pv`, `rec_psicologia` e `destaque_*` só existem em 2022.
- `escola` só existe em 2024–25; `data_de_nasc` não existe em 2022.
- INDE nulo em 83 alunos (2023) e 102 (2024): avaliação incompleta.
- 13 alunos da turma 7E em 2023 **não** foram marcados como Casa Mágica (o documento só cita 2024→2025). A confirmar com a ONG.
- IAA e IPV têm alguns valores levemente acima de 10 (ex.: 10,002): mantidos e tratados na checagem de qualidade.

- **RA de 2025 renumerado (RA-1 a RA-1062):** o RA de 2025 não identifica o mesmo aluno de 2024. Entre os RAs repetidos em anos seguidos, o gênero bate em 98% (2022→23) e 100% (2023→24), mas só em 49% (2024→25), o que equivale ao acaso (regra R08). Por isso, trajetória, permanência e coortes usam apenas 2022→2024. Médias e correlações por ano, inclusive de 2025, continuam válidas. A coluna `anos_no_programa` não é afetada (é calculada na própria linha). Recomendação à ONG: manter um RA fixo entre os ciclos ou publicar a correspondência RA antigo → RA novo.
- Faixas de Pedra são recalculadas a cada ano (média ± desvio do INDE): comparar Pedras entre anos com cautela.