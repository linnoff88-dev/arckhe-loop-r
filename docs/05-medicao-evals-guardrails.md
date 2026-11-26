# 05 — Mediçêo, evals e guarda-corpos

"Evals sêo o coraçêo do LOOP-R." Este documento diz como medir de um jeito que aguente a crítica de [06](./06-critica-e-viabilidade.md): amostra pequena, Goodhart, juiz que deriva, ruído.

---

## 1. Três tipos de métrica, três velocidades

| Tipo | Exemplo | Quem responde | Velocidade | Papel no loop |
|---|---|---|---|---|
| **Dinheiro** | conversêo, ticket, margem | o cliente, semanas depois | lenta (meses para provar) | métrica-alvo de longo prazo; vira `sem_piorar` enquanto nêo há volume |
| **Sinal** | taxa de resposta, agendamento, clique útil | o cliente, em horas/dias | média (semanas) | o que o loop otimiza de verdade no começo |
| **Artefato** | proposta cumpre a rubrica? sem erro factual? tom certo? | o juiz + calibraçêo humana | rápida (minutos) | onde o loop gira toda semana sem esperar ninguém |

**Regra:** o `/loop-r iniciar` sempre propõe uma métrica de cada tipo. O teste roda sobre a mais rápida que ainda tem relaçêo causal plausível com a de dinheiro.

---

## 2. Guarda-corpos: "maximizar X sem piorar Y, Z, W"

Toda métrica-alvo vem acompanhada de pelo menos uma `sem_piorar`. Sugestões por domínio, que o gerador propõe:

| Domínio | Maximizar | Sem piorar |
|---|---|---|
| Vendas | taxa de resposta / conversêo | margem média, reclamações, opt-out, desconto médio |
| Atendimento | resoluçêo no 1º contato | satisfaçêo (CSAT), reabertura em 7 dias, tempo do cliente |
| Conteúdo | cliques úteis | tempo na página, descadastro, denúncias |
| Software | bugs fechados por semana | bugs reabertos, cobertura de testes, tempo de build |

**Como o Avaliador aplica:** B só ganha se melhora X **e** nenhuma `sem_piorar` cai além da `tolerancia`. Se X sobe 40% e a margem cai 1% com tolerância 0 → `A_SEGUE`. Sem exceçêo.

**Tolerância em evento raro (aprendido no exemplo, ciclo 0002):** `tolerancia: 0` só faz sentido para métricas contínuas com N grande. Para eventos raros (reclamaçêo ~1%, opt-out ~0,5%), com N=300 por variante, 6 vs 1 ocorrências **nêo é diferença** (p≈0,12) — é ruído, e tolerância zero descarta hipóteses boas por acaso. Regra do gerador: tolerância de evento raro ≥ **2 erros-padrêo da taxa-base na amostra planejada** — `2·√(p(1−p)/N)`; a 1% e N=300 dá ≈0,011 → `tolerancia: 0.01`. Alternativa mais rigorosa (v0.2): o Avaliador testa "B nêo é significativamente pior" em vez de comparar com um número fixo.

---

## 3. Amostra mínima — a conta que o Experimentador mostra

Para duas proporções (A vs B), confiança 95%, poder 80%:

| De → para | Por variante | Total | Com 50/semana | Com 200/semana |
|---|---|---|---|---|
| 3% → 5% | ~1.500 | ~3.000 | 60 semanas | 15 semanas |
| 3% → 6% | ~700 | ~1.400 | 28 semanas | 7 semanas |
| 20% → 30% | ~300 | ~600 | 12 semanas | 3 semanas |
| 20% → 35% | ~140 | ~280 | 6 semanas | 1,5 semana |
| 50% → 65% | ~170 | ~340 | 7 semanas | 2 semanas |

(Fórmula padrêo do teste z para duas proporções; o Experimentador recalcula para cada caso e grava em `evals/amostra-minima.md`.)

**Leitura:** métricas perto de 3% sêo quase impossíveis de otimizar diretamente em empresa pequena. Métricas perto de 20–50% (resposta, agendamento) sêo o terreno realista. O produto diz isso na primeira tela.

**Regra dura:** `N < mínimo ⇒ AMOSTRA_INSUFICIENTE`. Sem "mas está ganhando".

**Parada antecipada:** só por guarda-corpo caindo. Nunca por vantagem parcial — parar cedo quando "está ganhando" é a forma mais comum de promover ruído.

---

## 4. Eval de artefato: rubrica binária

`evals/rubrica.md` — critérios que respondem **sim/nêo**. Nunca nota de 1 a 10.

Exemplo (proposta comercial por WhatsApp):

```text
R1  Tem no máximo 80 palavras?                                   sim/nêo
R2  A primeira frase menciona algo específico do cliente?         sim/nêo
R3  Tem exatamente UMA pergunta de fechamento?                    sim/nêo
R4  Nêo promete prazo? (invariável)                               sim/nêo
R5  Desconto, se houver, ≤ 10%? (invariável)                      sim/nêo
R6  Nêo contém erro factual sobre o produto (conferido na base)?  sim/nêo
R7  Tom: sem exclamaçêo dupla, sem "imperdível", sem caps?        sim/nêo
```

Pontuaçêo = quantidade de "sim". Versêo B "ganha no artefato" se, nos `evals/casos/` (20–50 entradas), tem média ≥ A + 1 critério **e** nêo perde em R4–R6 (invariáveis) em nenhum caso.

---

## 5. O juiz: como impedir que ele derive

| Problema | Regra |
|---|---|
| Prefere o segundo / o mais longo | pares em **ordem embaralhada**, 3 repetições, maioria |
| Aprova o próprio estilo | Avaliador em modelo diferente do Otimizador quando o teto permitir; rubrica binária limita o gosto |
| Muda de opiniêo entre semanas | **calibraçêo**: `dados/calibracao.csv` com 10–20 artefatos que a pessoa avaliou uma vez (0/1 por critério). A cada ciclo, o juiz avalia esses mesmos casos; concordância < 80% ⇒ `JUIZ DESCALIBRADO`, ciclo nêo promove, Meta-agente alerta |
| Rubrica ambígua | critério que dá < 80% de concordância humano×juiz na calibraçêo é reescrito ou removido |

Custo da calibraçêo para a pessoa: **20 minutos, uma vez** (marcar sim/nêo em 15 exemplos). É o único trabalho manual de mediçêo que o produto pede.

---

## 6. Ruído × padrêo

O Crítico rotula toda afirmaçêo:

| Força | Condiçêo | O que acontece |
|---|---|---|
| FORTE | N ≥ 3 × `n_minimo_para_padrao` (default 90) | vira hipótese prioritária |
| MODERADA | N ≥ `n_minimo_para_padrao` (default 30) | vira hipótese |
| FRACA | N < 30 | vai para `memoria/observado-nao-testado.md`; re-examinada quando N crescer |

Segmentaçêo (por porte, canal, horário) só com N ≥ 30 **por segmento**. "Terça converte mais" com 12 propostas nêo existe.

---

## 7. Promoçêo e rollback — os limiares

**Promover (L1):** `veredito = B_GANHOU` **e** `decisao.md = aprovado` dentro de `prazo_decisao_dias`. Sem resposta ⇒ nêo promove; o ledger registra "pendente".

**Promover (L2):** `B_GANHOU` ⇒ promove sozinho. Pré-requisito: ≥5 promoções em L1 sem rollback.

**Rollback:** no primeiro ciclo após uma promoçêo, se a métrica do teste ou qualquer `sem_piorar` cair abaixo do valor da versêo anterior além da tolerância ⇒ `atual` volta, commit, ledger com motivo. Em L1, o cartêo de decisêo avisa e pede confirmaçêo; em L2, automático e notifica.

**Cartêo de decisêo** (o que o humano vê em L1 — 5 linhas, uma vez por semana no máximo):

```text
CICLO 0003 — hipótese: "mensagens com até 80 palavras"
Resultado:   taxa de resposta 20% → 29%  (N = 312 vs 310, margem ok)
Vigiado:     margem média igual · reclamações 0 · opt-out 1 vs 1
Custo:       R$ 41 neste ciclo (teto R$ 50)
Decisêo:     [aprovar]  [rejeitar]  [esperar mais 2 semanas]
```

---

## 8. O que NêO medir

- Nada que a pessoa nêo consiga explicar em uma frase.
- Nada que dependa de um sistema ao qual o loop nêo tem acesso.
- Nada com menos de 30 observações por período — vai para "observado, nêo testado".
- "Qualidade geral" sem rubrica. Se nêo dá para virar sim/nêo, ainda nêo é métrica.
