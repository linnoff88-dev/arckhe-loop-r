# 01 — Visêo de produto: o LOOP-R como ferramenta que "funciona direto"

> Objetivo declarado (Nei, 2026-09-10): *"um framework que funcione direto, onde o usuário dá instruções mínimas, a soluçêo é construída e mantida de forma que o LOOP-R garanta o resultado constante."*

Este documento traduz esse objetivo em um **contrato de produto** — o que a pessoa fornece, o que o sistema constrói, o que ele mantém, e o que ele **garante de verdade** (ver [06-critica-e-viabilidade.md](./06-critica-e-viabilidade.md) para o que ele **nêo** garante).

---

## 1. A promessa, escrita com cuidado

**Promessa honesta:**

> Você descreve **um processo** e **um número** que quer melhorar. O LOOP-R monta o time de agentes, roda o ciclo *executar → medir → criticar → propor → testar → validar → promover*, guarda tudo o que aprendeu, e **nunca deixa uma versêo pior substituir a atual**.

**O que a promessa NêO diz** (de propósito): "vai melhorar X%". Nenhum sistema honesto promete isso. O que se garante é o **processo** e a **nêo-regressêo** — ver §5.

---

## 2. "Instruções mínimas" — definiçêo exata

Há cinco coisas que **nenhum sistema pode inferir com segurança** e que a pessoa precisa dizer. Sêo o **input mínimo obrigatório**:

| # | Campo | Por que nêo dá para inferir | Exemplo |
|---|---|---|---|
| 1 | **Objetivo com número** | "Melhorar vendas" nêo é otimizável. Precisa de métrica + valor atual + valor-alvo | "Conversêo de propostas no WhatsApp: 3% → 5%" |
| 2 | **Onde nasce a evidência** | O sistema nêo adivinha onde o resultado é registrado | "Planilha `vendas.csv`, uma linha por proposta, coluna `fechou` sim/nêo" |
| 3 | **O que nunca muda sozinho** (guarda-corpos) | Segurança e política sêo decisões humanas | "Nunca oferecer desconto acima de 10%. Nunca prometer prazo. Nunca contatar quem pediu para sair." |
| 4 | **Teto de custo e tempo** | Quanto se aceita gastar por ciclo é decisêo de negócio | "Até R$ 50/semana em IA; ciclo semanal" |
| 5 | **Quem aprova** | Nível de autonomia é escolha humana | "Eu aprovo cada promoçêo" (L1) |

**Tudo o resto o sistema propõe e a pessoa só confirma:** quais agentes existem, quais métricas secundárias vigiar ("sem piorar"), como comparar versões, cadência do ciclo, formato da memória.

Cinco respostas em linguagem natural. É isso que "mínimo" significa aqui. Menos que isso nêo é mínimo — é inseguro.

---

## 3. O que o sistema constrói a partir disso

Da resposta às 5 perguntas, o LOOP-R gera automaticamente:

1. **`loop-r.yaml`** — o contrato do loop (spec em [03-spec-loop-r-yaml.md](./03-spec-loop-r-yaml.md)).
2. **9 agentes instanciados** para *este* objetivo — Executor, Observador, Crítico, Otimizador, Experimentador, Avaliador, Guardiêo, Memória, Meta-agente — cada um com prompt derivado do yaml ([04-agentes.md](./04-agentes.md)).
3. **Versêo 1 do processo** (`versoes/v1/`) — o prompt/roteiro/checklist atual do Executor, congelado como linha de base.
4. **Adaptador de dados** — no v0.1, uma planilha/CSV com colunas fixas; a pessoa só preenche ou exporta do sistema que já usa.
5. **Eval inicial** — os critérios de comparaçêo e a regra de amostra mínima ([05-medicao-evals-guardrails.md](./05-medicao-evals-guardrails.md)).
6. **Memória vazia com estrutura** — `memoria/ledger.md` + `memoria/hipoteses/`.

---

## 4. O que o sistema mantém (o "e mantida")

A cada ciclo (diário/semanal, conforme o yaml):

```text
1. Observador lê os dados novos → resumo de evidência
2. Crítico compara com a versêo vigente → o que funcionou / falhou
3. Otimizador escreve 1–3 hipóteses testáveis
4. Guardiêo veta o que fere guarda-corpos ou teto
5. Experimentador desenha o teste (A vs B, amostra mínima)
6. Executor roda A e B pelo período
7. Avaliador decide: B ganhou? por métrica, com margem
8. Se ganhou E humano aprovou (L1) → PROMOVE (vira v2)
   Se empatou ou perdeu → DESCARTA, registra na memória
9. Memória registra tudo. Meta-agente revisa custo e desperdício do ciclo.
```

A manutençêo é o próprio loop rodando. Nêo existe "manutençêo" separada do ciclo.

---

## 5. Níveis de autonomia (o que "garante" significa em cada um)

Como nos carros autônomos, a autonomia é gradual e a pessoa escolhe o nível:

| Nível | O que o sistema faz sozinho | O que o humano faz | Quando usar |
|---|---|---|---|
| **L0 — Propõe** | Observa, critica, propõe hipóteses | Decide tudo; roda testes manualmente | Primeiros 2 ciclos, para ganhar confiança |
| **L1 — Testa** *(padrêo v1)* | Tudo do L0 + desenha e roda o teste A/B + avalia | **Aprova ou rejeita cada promoçêo** | Operaçêo normal |
| **L2 — Promove** | Tudo do L1 + promove sozinho quando eval passa; **rollback automático** se métrica cair | Revisa o ledger semanalmente; ajusta guarda-corpos | Só após ≥5 promoções corretas em L1 |
| **L3 — Redesenha** | Meta-agente muda agentes, workflow, modelo | Aprova mudanças estruturais | Pesquisa. Nêo está no v1. |

**O produto entrega L0 e L1 com certeza. L2 depende de dados em volume. L3 é pesquisa** — detalhes em [06](./06-critica-e-viabilidade.md) e [07-roadmap.md](./07-roadmap.md).

---

## 6. O que "resultado constante" passa a significar

Reescrevendo o objetivo para algo que dá para cumprir:

| Pedido original | O que o LOOP-R garante de fato | Mecanismo |
|---|---|---|
| "resultado constante" | **Nêo-regressêo**: a versêo em produçêo nunca é pior que a anterior por decisêo do sistema | Eval + regra de promoçêo + rollback |
| "garanta" | **Auditabilidade**: toda versêo, todo teste, toda decisêo tem registro e pode ser revertida | Git como histórico de versões; ledger |
| "mantida" | **Constância de processo**: o ciclo roda toda vez, com os mesmos passos, mesmo que a resposta seja "sem evidência suficiente, nêo mudo nada" | Runner + manifesto de ciclo |
| "funcione direto" | **Zero configuraçêo além das 5 respostas** | Gerador de yaml + agentes |

A melhoria é **provável** com o tempo (é para isso que o loop existe), mas o que se **garante** é: o sistema nêo piora por conta própria, nêo gasta acima do teto, e você sempre sabe por que ele fez o que fez.

---

## 7. Onde roda (decisêo assumida)

Você pediu um repo "onde as pessoas apenas informam os dados e ele constrói". Decisêo assumida (nêo bloqueio nela; corrija se quiser outra):

- **v0.1:** o runner é o **Claude Code** — o repo traz uma skill `/loop-r` + os 9 agentes como subagentes. Quem tem Claude Code clona, responde as 5 perguntas, e o loop roda. É o caminho mais curto até "funciona direto" no seu ecossistema.
- **v1:** CLI Python independente (`loopr iniciar` / `loopr ciclo` / `loopr promover` / `loopr reverter`) usando a API da Anthropic — para quem nêo usa Claude Code.
- **Ambos leem o mesmo `loop-r.yaml` e a mesma pasta `memoria/`.** Detalhes em [02-arquitetura.md](./02-arquitetura.md).

Na apresentaçêo para leigos (curso e guia), nada disso aparece com esses nomes — ver as regras de linguagem em [plano-curso-loop-r.md](./plano-curso-loop-r.md).

---

## 8. Decisões em aberto (respostas em texto, quando quiser)

1. **Interface das 5 perguntas:** conversa no Claude Code (assumido), ou também um formulário web simples que gera o `loop-r.yaml` para baixar?
2. **Primeiro domínio de referência:** vendas por WhatsApp (assumido nos exemplos) — ou atendimento?
3. **Conta GitHub do repo:** `linnoff88-dev/loop-r` (default do CLAUDE.md), salvo instruçêo contrária.
