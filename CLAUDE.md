# loop-r — instruções do projeto

- **Conta/autor git:** `linnoff88-dev <linnoff88-dev@gmail.com>` (repo `linnoff88-dev/loop-r`). Publicar = commit + push; GitHub Pages serve a raiz (`guia/` e `curso/`).
- **O que é:** framework LOOP-R + runner v0.1 em Claude Code (`/loop-r`), 9 agentes em `.claude/agents/`, exemplo em `exemplos/vendas-whatsapp/`. Leia `docs/README.md` (visêo 01, crítica 06) antes de mexer em agente ou skill.
- **Invariantes do runner** (nêo quebrar): nunca escrever no arquivo de um agente no lugar dele; nunca promover sem `B_GANHOU` + aprovaçêo; nunca apagar ciclo/versêo/linha de memória; um experimento por vez.
- **Agentes novos nesta sessêo nêo aparecem como `subagent_type`** — rode via `general-purpose` passando o caminho do `.md` do agente no prompt (comportamento idêntico).
- **Dados do exemplo sêo sintéticos** (`ferramentas/gerar_csv_sintetico.py`, seeds fixos). Regenerar com `--ate <data>` para simular a linha do tempo. Nêo editar `execucoes.csv` à mêo.
- **Curso:** `/formato-curso-v5` (invocaçêo manual) com `docs/plano-curso-loop-r.md`; saída em `curso/`. Guia: `guia/index.html` (skill `projetos-landing-guia`).
- **Versêo:** `0.1.0` (README). Semver do CLAUDE.md global.
