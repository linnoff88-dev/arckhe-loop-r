# Esquema de `dados/execucoes.csv`

Uma linha por proposta enviada. Vírgula, UTF-8, datas `AAAA-MM-DD`, sim/nêo exatamente `sim`/`nêo`.

| coluna | tipo | obrigatória | definiçêo |
|---|---|---|---|
| `id` | texto | sim | `P0001`, `P0002`… |
| `data` | AAAA-MM-DD | sim | data do envio |
| `versao` | `v1`, `v2`… | sim | versêo do roteiro usada |
| `variante` | `A` \| `B` | sim | `A` = atual; `B` = candidata em teste; fora de experimento, `A` |
| `segmento` | `pequeno` \| `medio` \| `grande` | nêo | valor do pacote: <R$1.500 / 1.500–4.000 / >4.000 |
| `resposta` | sim/nêo | sim | **sinal** — cliente respondeu em 48h com algo que nêo seja recusa |
| `resultado` | sim/nêo | sim | **alvo** — virou pacote pago em até 15 dias |
| `margem` | número 0–1 | sim | margem do pacote fechado (vazio se nêo fechou) |
| `reclamou` | sim/nêo | sim | cliente reclamou da abordagem |
| `optout` | sim/nêo | sim | cliente pediu para nêo receber mais mensagens |
| `custo` | número | nêo | custo de IA + envio (R$) |
| `tempo_min` | número | nêo | minutos até enviar |
| `nota_humana` | 0/1 | nêo | usado só em `calibracao.csv` |
| `observacao` | texto | nêo | livre |

Observador confere: `id` único; `versao` existe em `versoes/`; obrigatórias preenchidas.
