# Agent Skills

Repositório de skills no padrão aberto **Agent Skills** compatíveis com **Google Antigravity**, **Claude Code** e **OpenAI Codex**.

## Skills Disponíveis

### `saas-kickoff-orchestrator` (v3)

Orquestra o kickoff estruturado de projetos de software e SaaS usando roteamento híbrido multi-modelo (Google Antigravity / Gemini 4, Claude Code / Claude 5 e 5.5, OpenAI Codex / GPT-6), cria a memória compartilhada em arquivos Markdown no repositório (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md` e `specs/`) com regras anti-desperdício de tokens e entrega o pacote de handoff em 3 estágios para acionar skills robustas de planejamento de mercado (`Grill Me`, `OpenSpec`, `Superpowers`, `Spec Kit`, `BMAD` ou `GSD`).

#### Estrutura Modular (Progressive Disclosure)

```text
skills/saas-kickoff-orchestrator/
├── SKILL.md                      # Fluxo enxuto de 5 passos, regras centrais, DoD e Gotchas
└── references/
    ├── model-routing.md          # Matriz completa (OpenAI, Google, Anthropic), regras por provedor e Playbook
    ├── repo-templates.md         # Templates prontos para CLAUDE.md, GEMINI.md, AGENTS.md e specs/*
    └── planning-handoff.md       # Skills de planejamento de mercado, instalação e prompts de handoff (3 estágios)
```

## Instalação Global

Após publicar este repositório no GitHub, instale a skill globalmente com:

```bash
npx skills@latest add SEU-USUARIO/agent-skills --skill saas-kickoff-orchestrator -g
```

### Caminhos de Instalação (Windows - Disco `C:`) e Invocação

| Agente | Pasta Global (Recomendada) | Pasta no Projeto (Git) | Como Invocar / Recarregar |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `%USERPROFILE%\.gemini\config\skills\saas-kickoff-orchestrator\` | `.agents\skills\saas-kickoff-orchestrator\` | Automático ou citando o nome; na CLI rode `/skills reload`; no App confira em `Settings > Projects > Customizations` |
| **Claude Code** | `%USERPROFILE%\.claude\skills\saas-kickoff-orchestrator\` | `.claude\skills\saas-kickoff-orchestrator\` | `/saas-kickoff-orchestrator` em uma nova sessão |
| **OpenAI Codex** | `%USERPROFILE%\.agents\skills\saas-kickoff-orchestrator\` | `.agents\skills\saas-kickoff-orchestrator\` | `$saas-kickoff-orchestrator` em uma nova sessão |

*Nota:* No nível de projeto, Antigravity e Codex compartilham `.agents/skills/`.

## Publicação no GitHub

Na raiz deste repositório (`%USERPROFILE%\dev\agent-skills`):

```bash
gh repo create agent-skills --public --source=. --remote=origin --push
```

Ou configure o remoto manualmente e execute `git push -u origin main`.
