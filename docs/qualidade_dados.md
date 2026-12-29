# Qualidade dos dados

Regras executadas no notebook `04_qualidade_dados` e gravadas em `passos_magicos_v2.gold.dq_log`.

| Regra | Descrição | Severidade | Falhas | Base | Status |
|---|---|---|---|---|---|
| R01 | Linhas Silver = Bronze | Bloqueante | 0 | 4.092 | OK |
| R02 | Chave única (ra + ano) | Bloqueante | 0 | 4.092 | OK |
| R03 | Fase padronizada preenchida | Bloqueante | 0 | 4.092 | OK |
| R04 | IAA entre 0 e 10 | Alerta | 122 | 3.927 | ATENÇÃO |
| R05 | IPV entre 0 e 10 | Alerta | 26 | 3.914 | ATENÇÃO |
| R06 | INDE preenchido | Informativo | 185 | 4.092 | ATENÇÃO |
| R07 | INDE recalculado = informado (±0,1) | Bloqueante | 0 | 2.992 | OK |
| R08 | RA consistente entre anos (gênero igual em ≥ 95% dos RAs repetidos) | Alerta | 1 | 3 pares de anos | ATENÇÃO |

## Interpretação
- Nenhuma regra bloqueante falhou: base apta para análise.
- R04/R05: valores como 10,002 (arredondamento da origem). Mantidos.
- R06: 83 alunos (2023) e 102 (2024) sem avaliação completa. Excluídos das médias de INDE.
- R07: a fórmula oficial do INDE (fases 0–7) reproduz o valor da planilha em 100% dos 2.992 casos testados.
- R08: o gênero dos RAs repetidos bate em 98% (2022→23, 600 RAs) e 100% (2023→24, 765 RAs), mas só em 49% (2024→25, 621 RAs). A base de 2025 foi renumerada, então o par 2024→2025 foi excluído da `fato_trajetoria`. Achado de governança de dados a reportar à ONG.
