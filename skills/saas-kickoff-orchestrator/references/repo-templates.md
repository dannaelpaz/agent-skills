# Templates de Memoria Compartilhada do Repositorio

Mantenha os arquivos de instrucao na raiz curtos (abaixo de 45 linhas) e sem contradicoes entre si.

## 1. `CLAUDE.md` (Claude Code)

# <Nome do Projeto>

## Contexto Rapido
- Objetivo: <1 frase clara>
- Stack: <frontend, backend, banco, infra>
- Fonte de verdade: `@specs/kickoff.md`, `@specs/prd.md`, `@specs/arch.md`, `@specs/tasks.md`

## Fluxo Obrigatorio no Claude Code
- Sempre iniciar novas features em Plan Mode (`/plan`) com Opus 5.5 ou Fable 5.2 antes de editar arquivos.
- Apos aprovacao do plano, alternar para `/model sonnet` para implementar tarefas escopadas uma por vez.
- Delegar buscas e leitura exploratoria para subagentes com Haiku 5.5.
- Calibrar `effort`: evitar `max` em tarefas rotineiras.

## Regras Anti-Desperdicio e Qualidade
- 1 Commit = 1 Sessao Limpa: valide a tarefa, faca commit atomico e execute `/clear`.
- Referencie caminhos (`@arquivo`) em vez de colar trechos grandes no chat.
- Verificacao obrigatoria (Stop hook): nao finalize sem passar `<comando de testes, lint e typecheck>`.

## Restricoes Absolutas (Aplicar tambem via Hooks/Permissoes)
- Nunca editar migrations ja aplicadas nem commitar segredos ou credenciais (`.env`).
- <Regras especificas de LGPD, seguranca ou negocio>

---

## 2. `GEMINI.md` (Google Antigravity)

# <Nome do Projeto>

## Contexto Rapido
- Objetivo: <1 frase clara>
- Stack: <frontend, backend, banco, infra>
- Fonte de verdade: `@specs/kickoff.md`, `@specs/prd.md`, `@specs/arch.md`, `@specs/tasks.md`

## Modos e Orquestracao no Antigravity
- Modo Knowledge Work: usar para pesquisa, PRD, documentos, roteiros e automacoes (`/automation`, `/schedule`).
- Modo Software Engineering: usar com Orchestrator (`Neon + Hydrogen`) para scaffolding, UI e iteracao rapida; escalar para `Carbon` apenas em bugs criticos ou edge cases.
- QA Visual e E2E: validar fluxos de interface rodando localmente via `/browser`.

## Regras Anti-Desperdicio e Qualidade
- 1 Commit = 1 Sessao Limpa: finalizar tarefa validada, commitar e abrir nova sessao para a proxima.
- Referencie caminhos (`@specs/arch.md`) em vez de repetir contexto longo.
- Verificacao obrigatoria: rodar `<comando de build, testes e typecheck>` antes de concluir.

## Restricoes Criticas
- Nunca editar migrations ja aplicadas nem expor segredos ou dados sensiveis (LGPD).

---

## 3. `AGENTS.md` (OpenAI Codex)

# <Nome do Projeto>

## Contexto Rapido
- Objetivo: <1 frase clara>
- Stack: <frontend, backend, banco, infra>
- Fonte de verdade: `@specs/kickoff.md`, `@specs/prd.md`, `@specs/arch.md`, `@specs/tasks.md`

## Regras de Modelo e Cache no Codex
- Codigo e testes: usar `GPT-6.2 Sol` (`medium` para tarefas padrao; `high` para logica densa).
- Revisao de arquitetura e auditoria critica: usar `GPT-6.2 Astra` ou `Sol` em `high` (maximo 2 rodadas de revisao).
- Nao usar `GPT-6.1 Terra` para engenharia pesada; reservar `Terra` para QA visual/screenshots e docs.
- Proteger cache de prefixo: manter instrucoes base intactas no inicio da sessao e anexar novos comandos ao final.

## Regras Anti-Desperdicio e Qualidade
- Atuar preferencialmente em branches isoladas para tarefas paralelas, suites de testes ou integracoes.
- Verificacao obrigatoria: rodar `<comando de testes e lint>` antes de declarar concluido.
- Nunca editar migrations ja aplicadas nem commitar credenciais.

---

## 4. `specs/kickoff.md`

# Kickoff: <Nome do Projeto>

- **Tipo:** Greenfield | Brownfield
- **Problema e Publico:** <quem sente a dor e qual resultado busca>
- **Stack Definida:** <linguagens, frameworks, banco, deploy>
- **Agentes Ativos:** <ex.: Google Antigravity, Claude Code, OpenAI Codex>
- **Restricoes (Seguranca, LGPD, Orcamento, Prazo):** <lista objetiva>

## Escopo do MVP (Entra na v1)
1. <Funcionalidade 1 essencial>
2. <Funcionalidade 2 essencial>
3. <Funcionalidade 3 essencial>

## Fora de Escopo (Explicitamente fora da v1)
- <Item 1 que nao sera construido agora>
- <Item 2 que nao sera construido agora>

## Criterios Objetivos de Aceite
- <Comando de testes, lint e build que deve passar>
- <Fluxo ponta a ponta validavel no navegador ou via API>

---

## 5. Escopo dos demais arquivos em `specs/`

- `specs/prd.md`: Personas, jornadas principais, regras de negocio, estados de erro e metricas de sucesso.
- `specs/arch.md`: Modelo de dados (tabelas, indices, RLS), autenticacao, contratos de API, integracoes externas e decisoes tecnicas (ADRs).
- `specs/tasks.md`: Lista ordenada de tarefas atomicas, cada uma com arquivos esperados e comando exato de validacao.
