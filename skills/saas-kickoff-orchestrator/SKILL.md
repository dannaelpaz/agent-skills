---
name: saas-kickoff-orchestrator
description: Orquestra o inicio de projetos de software e SaaS usando o workflow hibrido multi-modelo (Google Antigravity, Claude Code e OpenAI Codex), gera a estrutura base de memoria no repositorio (CLAUDE.md, GEMINI.md, AGENTS.md e specs/) com regras anti-desperdicio de tokens e prepara o handoff completo para invocar skills robustas de planejamento de mercado (Grill Me, OpenSpec, Superpowers, Spec Kit, BMAD ou GSD). Use sempre que o usuario quiser iniciar um novo projeto, comecar um SaaS ou app do zero, estruturar um repositorio para agentes de IA, definir o roteamento de modelos ou preparar contexto antes de chamar uma skill de planejamento mais robusta.
---

# saas-kickoff-orchestrator

## Summary

Conduz o kickoff estruturado de projetos de software e SaaS usando roteamento hibrido entre Google Antigravity (Gemini 4), Claude Code (Claude 5/5.5) e OpenAI Codex (GPT-6), cria a memoria compartilhada em arquivos Markdown no repositorio e entrega o pacote de handoff para acionar skills robustas de planejamento de mercado sem desperdicar tokens.

## When to Use

- O usuario quer iniciar um novo SaaS, aplicativo, micro-SaaS ou automacao com agentes de IA.
- O usuario pede para estruturar o repositorio inicial (`CLAUDE.md`, `GEMINI.md`, `AGENTS.md` e `specs/`) antes de escrever codigo.
- O usuario deseja definir qual ferramenta, modo e modelo usar em cada fase do projeto sem queimar cota.
- O usuario precisa consolidar premissas, escopo e restricoes para alimentar uma skill robusta de planejamento (`Grill Me`, `OpenSpec`, `Superpowers`, `Spec Kit`, `BMAD` ou `GSD`).

## Reference Files (Progressive Disclosure)

Leia os arquivos de referencia abaixo sob demanda conforme a etapa executada:

- `references/model-routing.md`: Matriz comparativa completa (OpenAI GPT-6, Google Gemini 4/Antigravity, Anthropic Claude 5/5.5), regras por fornecedor e o Playbook Universal das 7 praticas.
- `references/repo-templates.md`: Templates enxutos e prontos para `CLAUDE.md`, `GEMINI.md`, `AGENTS.md` e os arquivos de `specs/`.
- `references/planning-handoff.md`: Criterios de escolha das skills de mercado, comandos de instalacao e os 3 prompts prontos de handoff (Planejamento, Revisao Cruzada e Execucao).

## Steps

### 1. Coletar o Briefing Minimo do Projeto

Antes de criar arquivos ou propor arquitetura, verifique se o usuario ja forneceu os 5 blocos abaixo. Se faltarem informacoes essenciais, faca no maximo 3 a 5 perguntas diretas em um unico turno:

- **Problema e publico:** qual dor o produto resolve e quem vai usar.
- **Escopo do MVP e Fora de Escopo:** as 3 a 5 funcionalidades obrigatorias da v1 e o que fica explicitamente de fora.
- **Stack e restricoes:** linguagens/frameworks preferidos, requisitos de seguranca/LGPD, integracoes externas e orcamento.
- **Tipo de base:** projeto novo (*greenfield*) ou evolucao de codigo existente (*brownfield*).
- **Agentes disponiveis:** quais ferramentas o usuario vai usar (Google Antigravity, Claude Code, OpenAI Codex ou subconjunto).

### 2. Estruturar a Memoria Compartilhada no Repositorio

Leia `references/repo-templates.md` e gere (ou proponha) a estrutura minima abaixo na raiz do projeto, mantendo cada arquivo de instrucao abaixo de 45 linhas para evitar poluicao de contexto:

- `CLAUDE.md`
- `GEMINI.md`
- `AGENTS.md`
- `specs/kickoff.md`
- `specs/prd.md`
- `specs/arch.md`
- `specs/tasks.md`

Garanta que os arquivos reflitam a regra de ouro: nunca transferir conversas longas entre agentes; usar `specs/` como memoria compartilhada e aplicar os 4 habitos anti-desperdicio (`1 Commit = 1 Sessao Limpa`, referencia por `@arquivo`, verificacao objetiva obrigatoria e esforco de raciocinio calibrado).

### 3. Definir o Roteamento Hibrido de Modelos e o Playbook

Leia `references/model-routing.md` e monte o plano de uso adaptado apenas as ferramentas que o usuario possui, separando claramente os 3 papeis:

1. **Arquiteto / Planejador** (modelos de fronteira apenas onde o erro custa caro).
2. **Executor / Implementador** (modelos rapidos e economicos para 80% da engenharia diaria).
3. **Operador / Subagente de Alto Volume** (modelos ultraleves para busca em repositorio, tarefas em lote e IA dentro do SaaS em producao).

Inclua sempre os alertas criticos de cada plataforma: nao usar `GPT-6.1 Terra` para codigo pesado; ativar `Orchestrator` e separar `Knowledge Work` vs. `Software Engineering` no Antigravity; usar `Plan Mode` + troca para `/model sonnet` + `Hooks` no Claude Code.

### 4. Escolher a Skill Robusta de Planejamento

Leia `references/planning-handoff.md` e selecione a combinacao adequada:

- **Padrao recomendado (maioria dos SaaS e apps):** `Grill Me` -> `OpenSpec` -> `Superpowers` (`writing-plans` + TDD a partir da pasta aprovada, sem duplicar `brainstorming`).
- **Alternativas (escape hatches):** `GitHub Spec Kit` (greenfield complexo com fases rigidas), `BMAD` (papeis ageis separados), `GSD` (framework unico de 5 fases) ou apenas `Plan Mode` nativo (para tarefas pequenas ou scripts de um arquivo).

### 5. Entregar o Pacote Completo de Handoff

Usando os templates de `references/planning-handoff.md`, entregue ao usuario:

1. O conteudo preenchido de `specs/kickoff.md` e dos arquivos de configuracao dos agentes selecionados.
2. Comandos de instalacao/ativacao das skills de planejamento apenas se o usuario ainda nao as tiver configuradas.
3. Os prompts de handoff preenchidos com a sintaxe correta de cada agente (Estagio 1: Planejamento sem codigo; Estagio 2: Revisao cruzada opcional com teto de 2 rodadas; Estagio 3: Execucao controlada).

## Definition of Done (Checklist de Saida do Kickoff)

Antes de encerrar, confirme que todos os itens foram cumpridos:

- [ ] `specs/kickoff.md` registra explicitamente Escopo do MVP, **Fora de Escopo**, restricoes e criterios objetivos de aceite.
- [ ] `CLAUDE.md`, `GEMINI.md` e `AGENTS.md` estao enxutos, sem regras contraditorias e com as especificidades corretas de cada ferramenta.
- [ ] O roteamento de modelos cobre apenas as ferramentas disponiveis para o usuario e respeita a separacao por camada de custo.
- [ ] O prompt de handoff contem a trava explicita de **nao escrever codigo antes da aprovacao do plano** e a sintaxe certa do agente alvo (`/` vs `$`).
- [ ] Nenhuma fase de design foi duplicada entre framework de specs e framework de execucao.

## Gotchas

- **Nunca duplicar design:** ao combinar `OpenSpec` (ou `Spec Kit`) com `Superpowers`, nao rode o `brainstorming` do Superpowers por cima do `explore/propose` do OpenSpec.
- **Nunca usar `GPT-6.1 Terra` para codificacao pesada:** mesmo em esforco `high`, prefira `GPT-6.2 Sol` (`medium`/`high`) para codigo e reserve `Terra` para QA visual, *computer use* e docs.
- **Teto na revisao cruzada:** limite revisoes de arquitetura entre fornecedores (ex.: Claude + Codex) a no maximo 2 rodadas para evitar loops de otimizacao prematura.
- **Sem burocracia em mudancas triviais:** para bugs pontuais ou scripts simples, dispense frameworks de specs e use apenas `Plan Mode` nativo.
- **Regras absolutas viram Hooks, nao promessas:** no Claude Code, bloqueios criticos (`migrations/`, `.env`, testes obrigatorios ao finalizar via `Stop hook`) devem ser configurados via Hooks ou permissoes.
