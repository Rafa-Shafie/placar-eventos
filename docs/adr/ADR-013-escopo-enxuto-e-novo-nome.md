# ADR-013: Escopo Enxuto e Novo Nome (placar-eventos)

## Status
Aceito (15/12/2026). Altera o ADR-012 (formas comparadas e ordem das fatias) e o
ADR-007 (temas e critério de conclusão). Os ADRs 008 a 011 seguem valendo.

## Contexto
Com o ADR-012, o projeto chegou a 11 fatias obrigatórias, cerca de 3,5 meses,
escritas pelo autor. A partir de janeiro de 2027 ele concilia estágio, faculdade
e cursos, e o projeto ficou grande demais para o que precisa provar. Além disso,
o nome "Liga Familiar Gamificada" descreve um app de família que o projeto deixou
de ser no ADR-007: hoje ele é um laboratório de Postgres com volume e de event
sourcing medido.

## Decisão
**Escopo definitivo, em 5 fatias (tamanho M):**

| Fatia | Origem | Entrega |
|---|---|---|
| 1 | antiga 1 | Família, membro, tarefa e a tabela `evento` imutável; placar da semana; Testcontainers e CI |
| 2 | antiga 2 | Penalidade, estorno e placar reconstruído por replay, com `registrado_em` |
| 3 | antiga 3 | Gerador de dados sintéticos (100 mil e 1 milhão; 10 milhões só se o notebook aguentar) |
| 4 | antigas 4a e 4b | Medição: harness, `EXPLAIN ANALYZE`, window functions, placar numa data passada (Q8) e tempo de replay |
| 5 | antiga 5 e relatório final | Índices antes e depois, e o relatório **SQL direto × projeção incremental × replay completo**: quando o event sourcing compensa |

**Saem de vez:** 1b (cadastro CRUD), 6 (particionamento), 7 (rollups e view
materializada), 8a (snapshots), 8b (versionamento de eventos) e a detecção de
trapaça. Não ficam como opcionais.

**Projeto concluído** = as 5 fatias, com teste no CI e o relatório de medição em
`docs/medicoes/` a partir da Fatia 4.

**Novo nome:** `placar-eventos`, tanto no repositório quanto no portfólio. O placar
da família continua como domínio de exemplo.

## Alternativas consideradas
- **Manter as 11 fatias:** cobre mais, mas não termina num ritmo compatível com o estágio.
- **Encerrar o projeto:** Postgres com volume não aparece em nenhum outro projeto do roadmap.
- **Manter snapshots como opcional:** descartado para o escopo ficar fechado. Se o
  relatório mostrar que o replay dói, isso é registrado como conclusão, não como fatia nova.

## Consequências
- O relatório final compara três formas (SQL direto, projeção e replay), não cinco.
- Rollup, view materializada e snapshot deixam de ser medidos.
- Mudar o escopo de novo exige outro ADR.
