ï»¿# ê°Å¸âÂ LOOP-R ê¢â¬â Framework para Sistemas e Empresas AutoaperfeiêÂ§oêÂ¡veis

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

> NêÂ£o peêÂ§a para a IA melhorar. FaêÂ§a cada execuêÂ§êÂ£o produzir evidêÂªncia, cada evidêÂªncia gerar uma hipêÂ³tese, cada hipêÂ³tese virar um experimento ê¢â¬â e sêÂ³ o que for comprovado entrar na prêÂ³xima versêÂ£o.

O LOOP-R transforma um processo do seu negêÂ³cio (propostas, atendimento, conteêÂºdoê¢â¬Â¦) em um **loop de melhoria com registro e botêÂ£o de voltar**: 9 assistentes de IA com funêÂ§êÂµes separadas executam, medem, criticam, propêÂµem, testam, julgam, guardam a memêÂ³ria e vigiam o prêÂ³prio custo ê¢â¬â e **nenhuma versêÂ£o pior substitui a atual por decisêÂ£o do sistema**.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=Jv9QHUQQi0Q

## ê°Å¸Å½â Curso

**LOOP-R: Sua Empresa que Aprende Sozinha** ê¢â¬â 5 trilhas, 21 aulas (~7,5 h), para donos e gestores 40+ sem base têÂ©cnica: **https://linnoff88-dev.github.io/arckhe-/curso/**

## O que ele garante (e o que nêÂ£o)

| Garante | NêÂ£o garante |
|---|---|
| **NêÂ£o-regressêÂ£o** ê¢â¬â versêÂ£o pior nunca entra | que o nêÂºmero sobe |
| **Auditabilidade** ê¢â¬â toda versêÂ£o, teste e decisêÂ£o registrados; `reverter` em um comando | que cada ciclo gere uma hipêÂ³tese boa |
| **ConstêÂ¢ncia de processo** ê¢â¬â o ciclo roda toda vez, do mesmo jeito | que o custo compense sem vocêÂª olhar |
| **Teto de custo** ê¢â¬â para quando atinge | ê¢â¬â |

Leia [docs/06-critica-e-viabilidade.md](docs/06-critica-e-viabilidade.md) antes de esperar mais que isso.

## ComeêÂ§ar (Claude Code)

```bash
git clone https://github.com/linnoff88-dev/loop-r && cd loop-r
claude
> /loop-r iniciar
```

O `iniciar` faz **5 perguntas** e monta tudo:

1. Qual processo, e qual nêÂºmero mover de quanto para quanto?
2. Onde fica registrado o resultado de cada execuêÂ§êÂ£o? (planilha)
3. O que a IA nunca pode mudar sozinha? O que nêÂ£o pode piorar?
4. Quanto pode gastar por ciclo? Semanal ou mensal?
5. VocêÂª aprova cada mudanêÂ§a (L1) ou sêÂ³ quer ver propostas (L0)?

Depois:

```
/loop-r ciclo      # roda os 9 agentes ê¢â â ciclos/NNNN/
/loop-r decidir    # cartêÂ£o de 5 linhas: aprovar / rejeitar / esperar
/loop-r promover   # a candidata vira a versêÂ£o oficial (commit)
/loop-r reverter   # volta a anterior (commit)
/loop-r status
```

## Estrutura

```
loop-r.yaml          ficha do loop (5 respostas + inferidos)         docs/03
.claude/agents/      9 agentes: o que lêÂª, escreve, decide, nunca faz  docs/04
.claude/skills/arckhe-loop-r/  o runner (/loop-r ...)
versoes/             v1, v2ê¢â¬Â¦ + atual ê¢â â vN  (git = promoêÂ§êÂ£o/rollback)
dados/               execucoes.csv (adaptador universal) + esquema
evals/               rubrica sim/nêÂ£o, amostra mêÂ­nima, casos
ciclos/NNNN/         manifesto + saêÂ­da de cada agente + decisêÂ£o
memoria/             ledger, aprendizados, descartados, observado-nêÂ£o-testado
exemplos/vendas-whatsapp/   loop completo de referêÂªncia (4 ciclos rodados)
docs/                visêÂ£o, crêÂ­tica, arquitetura, spec, agentes, mediêÂ§êÂ£o, roadmap, curso
```

## Exemplo que jêÂ¡ rodou

[`exemplos/vendas-whatsapp/`](exemplos/vendas-whatsapp/) ê¢â¬â clêÂ­nica de estêÂ©tica, propostas por WhatsApp, 1.500 linhas sintêÂ©ticas, 4 ciclos rodados de verdade pelos agentes: amostra insuficiente (0001), descarte por guarda-corpo ê¢â¬â e a correêÂ§êÂ£o da tolerêÂ¢ncia que isso ensinou (0002), novo experimento (0003), promoêÂ§êÂ£o para v2 (0004). **Leia primeiro o [README do exemplo](exemplos/vendas-whatsapp/README.md)** ê¢â¬â diz o que êÂ© real (os agentes) e o que êÂ© simulado (dados e decisêÂµes). Depois `memoria/ledger.md` e os `ciclos/*/manifesto.md`.

## DocumentaêÂ§êÂ£o

[docs/README.md](docs/README.md) ê¢â¬â comece pela **visêÂ£o** (01) e pela **crêÂ­tica** (06).

## VersêÂ£o

`0.1.0` ê¢â¬â runner Claude Code, adaptador CSV, L0/L1, meta-agente em modo relatar. Roadmap em [docs/07-roadmap.md](docs/07-roadmap.md).

---

ARCKHÉ êÂ· [ARCKHÉ AI](https://ARCKHÉ AI) êÂ· [ARCKHÉ.pro](https://ARCKHÉ.pro)

## VêÂ­deos

[Assistir êÂ s 5 trilhas em vêÂ­deo](https://linnoff88-dev.github.io/arckhe-/videos/) (PT/EN/ES), com capêÂ­tulos e legendas. Produzido com [Explicavideos](https://linnoff88-dev.github.io/arckhe-/guia/).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>