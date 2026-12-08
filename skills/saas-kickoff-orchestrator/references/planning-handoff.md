# Skills de Planejamento de Mercado e Prompts de Handoff

## 1. Guia de Escolha das Skills Robustas

### Padrao Recomendado (maioria dos SaaS e apps)

1. **Grill Me (Matt Pocock):** questiona premissas, lacunas de negocio e decisoes dependentes em rodadas curtas antes de especificar.
2. **OpenSpec (`@fission-ai/openspec`):** cria e versiona proposta, design tecnico e checklist de tarefas sem travas burocraticas.
3. **Superpowers (`obra/superpowers`):** assume a disciplina de execucao da sessao (`writing-plans` em micro-tarefas + TDD + subagentes + revisao antes do merge) a partir da pasta aprovada.

**Regra anti-duplicacao:** ao combinar `OpenSpec` (ou `Spec Kit`) com `Superpowers`, NAO execute o `brainstorming` do Superpowers por cima do explore/propose do OpenSpec. O OpenSpec escreve a especificacao e o design; o Superpowers planeja e executa o codigo a partir da spec aprovada.

### Alternativas (Escape Hatches)

- **GitHub Spec Kit (`specify init`):** substitui o OpenSpec em projetos *greenfield* complexos que exigem constituicao formal e fases rigidas (`constitution -> specify -> clarify -> plan -> tasks -> implement -> converge`).
- **BMAD:** indicado quando o projeto exige separacao explicita de papeis ageis (PM, Arquiteto, Dev, QA).
- **GSD (`@opengsd/gsd-core`):** framework unico de 5 fases (`discuss`, `plan`, `execute`, `verify`, `ship`) com estado em `STATE.md` e `CONTEXT.md`.
- **Plan Mode nativo (sem framework extra):** ideal para bugfixes pontuais ou scripts simples de um arquivo.

## 2. Comandos de Instalacao (usar apenas se faltar no ambiente)

- Grill Me (3 agentes): `npx skills@latest add mattpocock/skills --skill grill-me --skill grilling -g`
- OpenSpec (CLI global + por projeto): `irm https://openspec.dev/cli/install.ps1 | iex` e depois `openspec init` na raiz do projeto.
- Superpowers:
  - Google Antigravity (terminal): `agy plugin install https://github.com/obra/superpowers`
  - Claude Code (sessao): `/plugin install superpowers@claude-plugins-official`
  - OpenAI Codex: App -> Plugins -> Coding -> Superpowers (+) ou CLI `/plugins`.

## 3. Prompts Prontos de Handoff (3 Estagios)

### Estagio 1: Stress-Test e Especificacao (Claude Code em `/plan` ou Antigravity)

Leia `@specs/kickoff.md` antes de responder.
NAO escreva nenhum codigo de producao ainda.

Passo 1: Execute /grill-me (ou $grill-me no Codex) sobre @specs/kickoff.md para questionar premissas, casos extremos, seguranca/LGPD, modelo de dados e decisoes dependentes.
Passo 2: Apos minhas respostas, execute `/opsx:propose` (ou `$openspec-propose` no Codex) para gerar a proposta, atualizar `@specs/prd.md` e `@specs/arch.md`, e fatiar `@specs/tasks.md` em tarefas atomicas com criterio objetivo de validacao em cada item.
Passo 3: Pare e aguarde minha aprovacao explicita antes de acionar Superpowers ou editar qualquer arquivo de codigo.

### Estagio 2: Revisao Cruzada Opcional (OpenAI Codex com GPT-6.2 Sol high ou Astra)

Leia apenas `@specs/kickoff.md` e `@specs/arch.md`.
NAO escreva codigo. Faca uma revisao tecnica critica procurando falhas de seguranca, gargalos de banco de dados, acoplamento desnecessario ou edge cases omitidos.
Liste apenas riscos concretos e sugestoes objetivas (esta revisao tem teto de no maximo 2 rodadas).

### Estagio 3: Execucao Controlada (Apos aprovacao do plano)

- **No Claude Code (Core de negocio):**
  Troque para `/model sonnet`.
  Leia a pasta de especificacao aprovada pelo OpenSpec e `@specs/tasks.md`.
  Use Superpowers (`writing-plans` + TDD) pulando a fase de brainstorming (o design ja esta aprovado em `@specs/arch.md`).
  Implemente apenas a Tarefa `#<N>`, rode `<comando de teste/lint/typecheck>` e pare apos validacao para fazermos commit atomico e `/clear`.
- **No Google Antigravity (UI e Scaffolding em modo Software Engineering):**
  Usando o Orchestrator (`Neon + Hydrogen`), leia `@specs/arch.md` e implemente apenas a Tarefa `#<N>` de `@specs/tasks.md`.
  Valide visualmente o fluxo no `/browser` e rode `<comando de build/testes>` antes de concluir.
