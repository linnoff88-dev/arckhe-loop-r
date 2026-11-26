# Esquema de `dados/execucoes.csv`

Uma linha por execuçêo do processo. Separador vírgula, codificaçêo UTF-8, cabeçalho na 1ª linha. Datas `AAAA-MM-DD`. Sim/nêo escritos exatamente `sim` / `nêo`.

| coluna | tipo | obrigatória | definiçêo |
|---|---|---|---|
| `id` | texto | sim | identificador único da execuçêo (ex.: `P0001`) |
| `data` | AAAA-MM-DD | sim | data da execuçêo |
| `versao` | `v1`, `v2`… | sim | versêo do roteiro do Executor usada |
| `variante` | `A` \| `B` | sim | `A` = versêo atual; `B` = candidata em teste. Fora de experimento, `A` |
| `experimento` | texto | sim quando `variante=B` | id do experimento (`E0001`, `E0002`…). Sem isto, linhas `B` de testes diferentes se misturam (achado do exemplo, ciclo 0004) |
| `segmento` | texto | nêo | recorte útil (porte, canal, origem…) — só é analisado com N ≥ `n_minimo_para_padrao` |
| `{{COLUNA_SINAL}}` | `sim` \| `nêo` | sim | **métrica de sinal** — `{{DEF_SINAL}}` |
| `{{COLUNA_ALVO}}` | `sim` \| `nêo` | sim | **métrica-alvo** — `{{DEF_ALVO}}` |
| `{{COLUNAS_SEM_PIORAR}}` | número ou sim/nêo | sim | uma coluna por item de `sem_piorar` |
| `custo` | número | nêo | custo direto da execuçêo |
| `tempo_min` | número | nêo | minutos gastos |
| `nota_humana` | `0` \| `1` | nêo | avaliaçêo da pessoa (usada em `calibracao.csv`) |
| `observacao` | texto | nêo | livre; o Executor grava `INVARIÁVEL BLOQUEOU: …` aqui quando for o caso |

Regras que o Observador confere: sem `id` duplicado; `versao` existe em `versoes/`; nenhuma coluna obrigatória vazia (exceto resultados ainda nêo conhecidos, que ficam vazios até o mundo responder).
