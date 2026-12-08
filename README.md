# Agent Skills (`dannaelpaz/agent-skills`)

Repositório oficial de skills no padrão aberto **Agent Skills**, compatível com **Google Antigravity**, **Claude Code** e **OpenAI Codex**.

---

## Instalação em 1 Comando (para repassar ao usuário)

Execute este único comando no terminal (PowerShell, macOS ou Linux) para instalar globalmente a skill **`saas-kickoff-orchestrator`** nos seus agentes:

```bash
npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
```

> **Prefere pedir para o seu agente de IA instalar sozinho?** Copie e cole esta frase no Google Antigravity, Claude Code ou OpenAI Codex:
>
> ```text
> Instale globalmente a skill saas-kickoff-orchestrator a partir de https://github.com/dannaelpaz/agent-skills seguindo as instruções de docs/INSTALL-AGENTS.md e valide os 4 arquivos após a instalação.
> ```

| O que você quer fazer | Comando |
| :--- | :--- |
| **Instalar globalmente (recomendado)** | `npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g` |
| **Instalar apenas no projeto atual (Git)** | `npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator` |
| **Instalar todas as skills do repositório** | `npx skills@latest add dannaelpaz/agent-skills -g` |

---

## Navegação Rápida

- [Skills Disponíveis](#skills-disponíveis)
- [Guia para Usuários (Resumo)](#guia-para-usuários-resumo) — guia passo a passo completo em **[docs/INSTALL-USERS.md](docs/INSTALL-USERS.md)**
- [Protocolo de Instalação para Agentes de IA](#protocolo-de-instalação-para-agentes-de-ia) — especificação operacional completa em **[docs/INSTALL-AGENTS.md](docs/INSTALL-AGENTS.md)**
- [Como Invocar em Cada Agente](#como-invocar-e-recarregar-em-cada-agente)
- [Solução de Problemas (Troubleshooting)](#solução-de-problemas-troubleshooting)

---

## Skills Disponíveis

### `saas-kickoff-orchestrator` (v3)

Orquestra o kickoff estruturado de projetos de software e SaaS usando o workflow híbrido multi-modelo (**Google Antigravity / Gemini 4**, **Claude Code / Claude 5 e 5.5** e **OpenAI Codex / GPT-6**):

- Coleta o briefing mínimo em 5 blocos (problema, escopo do MVP vs. fora de escopo, stack/LGPD, tipo de base e agentes ativos).
- Gera a memória compartilhada enxuta no repositório (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md` e `specs/`), aplicando as regras anti-desperdício de tokens (`1 Commit = 1 Sessão Limpa`).
- Define o roteamento econômico de modelos por camada e fase do SaaS.
- Prepara o pacote completo de handoff em 3 estágios para acionar skills robustas de planejamento de mercado (**Grill Me**, **OpenSpec**, **Superpowers**, **Spec Kit**, **BMAD** ou **GSD**) sem duplicar fases de design.

#### Arquitetura Modular (*Progressive Disclosure*)

```text
skills/saas-kickoff-orchestrator/
├── SKILL.md                      # Fluxo enxuto de 5 passos, regras centrais, DoD e Gotchas
└── references/
    ├── model-routing.md          # Matriz completa (OpenAI, Google, Anthropic), regras por provedor e Playbook
    ├── repo-templates.md         # Templates prontos para CLAUDE.md, GEMINI.md, AGENTS.md e specs/*
    └── planning-handoff.md       # Skills de planejamento de mercado, instalação e prompts de handoff (3 estágios)
```

---

## Guia para Usuários (Resumo)

> Para o passo a passo completo (incluindo instalação sem Node.js, atualização, remoção e exemplos de uso), consulte **[docs/INSTALL-USERS.md](docs/INSTALL-USERS.md)**.

### 1. Pré-requisito para o comando único
- **Node.js 18+** instalado (necessário apenas para o `npx`).
- Sem Node.js? Use a instalação manual via `git clone` descrita em [docs/INSTALL-USERS.md](docs/INSTALL-USERS.md#método-2-instalação-manual-sem-nodejs).

### 2. Instale com 1 comando
```bash
npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
```

### 3. Caminhos onde a skill fica instalada

| Agente | Global no Windows (`C:`) | Global no macOS / Linux | Nível de Projeto (Git) |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `%USERPROFILE%\.gemini\config\skills\saas-kickoff-orchestrator\` | `~/.gemini/config/skills/saas-kickoff-orchestrator/` | `.agents/skills/saas-kickoff-orchestrator/` |
| **Claude Code** | `%USERPROFILE%\.claude\skills\saas-kickoff-orchestrator\` | `~/.claude/skills/saas-kickoff-orchestrator/` | `.claude/skills/saas-kickoff-orchestrator/` |
| **OpenAI Codex** | `%USERPROFILE%\.agents\skills\saas-kickoff-orchestrator\` | `~/.agents/skills/saas-kickoff-orchestrator/` | `.agents/skills/saas-kickoff-orchestrator/` |

*Nota:* No nível de projeto, **Google Antigravity** e **OpenAI Codex** compartilham a mesma pasta `.agents/skills/`. No Windows, utilize sempre o disco `C:` (`%USERPROFILE%`).

---

## Como Invocar e Recarregar em Cada Agente

| Agente | Como ativar / recarregar após instalar | Como invocar em uma nova sessão |
| :--- | :--- | :--- |
| **Google Antigravity** | Na CLI rode `/skills reload`; no App confira em `Settings > Projects > Customizations` | Automático ao pedir kickoff de SaaS/app ou citando `saas-kickoff-orchestrator` |
| **Claude Code** | Abrir uma **nova sessão** do Claude Code | Digitar `/saas-kickoff-orchestrator` |
| **OpenAI Codex** | Abrir uma **nova sessão** do Codex | Digitar `$saas-kickoff-orchestrator` |

---

## Protocolo de Instalação para Agentes de IA

> **Atenção, Agente Executor:** se um usuário pediu para você instalar esta skill, siga o protocolo determinístico abaixo. Para scripts completos de fallback (PowerShell 5.1+, Bash/Zsh, download via `raw.githubusercontent.com` sem `git`/`npx` e validação automatizada), leia **[docs/INSTALL-AGENTS.md](docs/INSTALL-AGENTS.md)**.

### Passo 1 — Tentar a instalação oficial via CLI (preferencial)

Execute primeiro o comando único abaixo:

```bash
npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
```

*(Se o usuário pediu instalação apenas no repositório atual e não global, remova a flag `-g`.)*

### Passo 2 — Fallback determinístico (se `npx` não existir ou falhar)

Caso `npx` não esteja disponível ou o ambiente restrinja a CLI:

1. Baixe os **4 arquivos exatos** em **UTF-8** (preservando a subpasta `references/`):
   - `skills/saas-kickoff-orchestrator/SKILL.md`
   - `skills/saas-kickoff-orchestrator/references/model-routing.md`
   - `skills/saas-kickoff-orchestrator/references/repo-templates.md`
   - `skills/saas-kickoff-orchestrator/references/planning-handoff.md`
2. URLs diretas (`raw.githubusercontent.com`, branch `main`):
   - `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/SKILL.md`
   - `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/model-routing.md`
   - `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/repo-templates.md`
   - `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/planning-handoff.md`
3. Copie a pasta completa para os diretórios dos agentes presentes na máquina:
   - **Windows (`$env:USERPROFILE`, sempre disco `C:`):**
     - Antigravity: `$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator\`
     - Claude Code: `$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator\`
     - Codex: `$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator\`
   - **macOS / Linux (`$HOME`):**
     - Antigravity: `$HOME/.gemini/config/skills/saas-kickoff-orchestrator/`
     - Claude Code: `$HOME/.claude/skills/saas-kickoff-orchestrator/`
     - Codex: `$HOME/.agents/skills/saas-kickoff-orchestrator/`

### Passo 3 — Validação obrigatória antes de concluir (*Definition of Done*)

Antes de responder ao usuário que a instalação terminou, o agente **DEVE** verificar todos os itens:

- [ ] Os **4 arquivos** existem no(s) destino(s) escolhido(s) e não estão vazios.
- [ ] Todos os arquivos estão codificados em **UTF-8 válido**.
- [ ] `SKILL.md` inicia com YAML frontmatter válido contendo `name: saas-kickoff-orchestrator` e `description:` preenchida.
- [ ] As 3 referências apontadas em `SKILL.md` (`references/model-routing.md`, `references/repo-templates.md`, `references/planning-handoff.md`) existem dentro da pasta `references/`.
- [ ] Informar ao usuário como acionar a skill em uma **nova sessão** (`/skills reload` no Antigravity, `/saas-kickoff-orchestrator` no Claude Code ou `$saas-kickoff-orchestrator` no Codex).

---

## Solução de Problemas (Troubleshooting)

- **`npx` não encontrado:** instale o Node.js LTS ou use o método manual (`git clone` / download direto) descrito em [docs/INSTALL-USERS.md](docs/INSTALL-USERS.md) e [docs/INSTALL-AGENTS.md](docs/INSTALL-AGENTS.md).
- **Skill não aparece no autocompletar:** abra uma **nova sessão** do Claude Code ou Codex; no Google Antigravity, execute `/skills reload` na CLI ou verifique em `Settings > Projects > Customizations`.
- **Agente sem acesso de escrita fora do workspace (sandbox):** peça aprovação para gravar em `%USERPROFILE%` (Windows) ou `~/` (macOS/Linux), ou instale em nível de projeto (`.agents/skills/` e `.claude/skills/`) dentro do workspace atual.
- **Erro de codificação de caracteres no Windows:** ao gravar arquivos via PowerShell 5.1, use sempre UTF-8 sem BOM (`[System.Text.UTF8Encoding]::new($false)`), nunca `Out-File` padrão (que grava UTF-16).
