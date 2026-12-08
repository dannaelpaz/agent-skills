# Matriz de Modelos, Guias por Fornecedor e Playbook Universal

## 1. Matriz Comparativa Consolidada (Modelos 2026)

| Camada / Papel | OpenAI (Familia GPT-6) | Google (Gemini 4 / Antigravity) | Anthropic (Claude 5 / 5.5) | Melhor Aplicacao |
| :--- | :--- | :--- | :--- | :--- |
| **Fronteira / Raciocinio Pesado** | GPT-6.2 Astra (`gpt-6.2-astra`) - US$ 8 / US$ 40 (cache US$ 0,40; 1,05M ctx) | Gemini 4 Carbon (~56 tok/s) - US$ 4 / US$ 20 (1M ctx) | Claude Fable 5.2 (`claude-fable-5-2`) - US$ 8 / US$ 40 (cache US$ 0,20; 1M ctx / 128K out) | Arquitetura critica, especificacoes complexas, auditoria de seguranca, edge cases e sessoes autonomas longas. |
| **Padrao de Engenharia / Producao** | GPT-6.2 Sol (`gpt-6.2-sol`) - US$ 2 / US$ 10 (cache US$ 0,10; 1,05M ctx) | Gemini 4 Neon (~110 tok/s) - US$ 3 / US$ 15 (1M ctx) | Claude Opus 5.5 (`claude-opus-5-5`) - US$ 4 / US$ 20 (cache US$ 0,20; 1M ctx / 128K out) | Motor principal de codificacao agentica, refatoracoes multi-arquivo e decisoes tecnicas diarias. |
| **Velocidade / Execucao Escopada** | GPT-6.1 Terra (`gpt-6.1-terra`) - US$ 1 / US$ 5 (1,05M ctx) | Gemini 4 Hydrogen (~170 tok/s) - US$ 1,50 / US$ 7,50 (1M ctx) | Claude Sonnet 5.5 (`claude-sonnet-5-5`) - US$ 2 / US$ 10 (cache US$ 0,10; 1M ctx) | Implementacao rapida de tarefas escopadas, testes, subagentes paralelos e QA visual/UI (Terra). |
| **Alto Volume / Baixo Custo** | GPT-6 Luna (`gpt-6-luna`) - US$ 0,10 / US$ 0,50 (1,05M ctx) | Gemini Flash-Lite (API) | Claude Haiku 5.5 (`claude-haiku-5-5`) - US$ 0,10 / US$ 0,50 ate 100K; US$ 0,50 / US$ 2,50 acima (1M ctx) | Classificacao, extracao JSON, roteamento, subagentes de leitura e IA rodando dentro do SaaS em producao. |

*Precos de API em dolares por 1M de tokens (Entrada / Saida).*

## 2. Regras Especificas por Fornecedor

### OpenAI (Familia GPT-6 / Codex)
- **Planeje com Astra (ou Sol em `high`/`max`), codifique com Sol (`medium`/`high`):** no FrontierCode 2.0, o `GPT-6.2 Sol` fica a 0,5 ponto do Astra por 1/4 do preco, gerando codigo mais limpo e menos retrabalho.
- **Armadilha do Terra:** NAO force `GPT-6.1 Terra` em esforco alto para engenharia de software pesada. Ele brilha em *computer use* (interacao com tela/UI), leitura de screenshots de bugs visuais, resumos e documentacao/copy.
- **Proteja o Cache de Prefixo:** mantenha prompt de sistema, regras e contexto base intactos no inicio da conversa e apenas adicione instrucoes novas ao final (cache 60% mais barato no 6.2 Astra: US$ 0,40; e US$ 0,10 no Sol).
- **Producao instantanea:** `GPT-6 Luna` e o unico GPT-6 que aceita `reasoning: none`, ideal para baixa latencia dentro do SaaS.
- **Especializados:** `GPT-Live 1` (voz full-duplex US$ 0,05/min), `gpt-realtime-2.1`/`mini`, `Images 2.6`, `gpt-oss-120b`/`20b` (Apache 2.0 local), `text-embedding-3`, `omni-moderation`, `GPT-6 Cyber`.

### Google (Familia Gemini 4 no Antigravity)
- **Use o Orchestrator:** pareie **Neon + Hydrogen** (ou **Carbon + Hydrogen**). O modelo principal planeja, delega tarefas rotineiras ao Hydrogen (~170 tok/s) e reassume automaticamente se houver bloqueio tecnico.
- **Alterne os 2 modos de interface (`Settings > General > Interface Layout`):**
  - **Knowledge Work:** pesquisa, PRD, planejamento estrategico, roteiros, organizacao de pastas e documentos (oculta diffs, Git e Terminal).
  - **Software Engineering:** implementacao, diffs em linha, PR review, branches, worktrees e terminal integrado.
- **Ferramentas nativas:** `/browser` (Chrome isolado para QA de UI), servidores **MCP**, regras em `GEMINI.md`, `SKILL.md` e rotinas agendadas com `/automation` e `/schedule`.

### Anthropic (Familia Claude 5 / 5.5 no Claude Code)
- **Fable 5.2 vs. Opus 5.5:** use **Opus 5.5** como planejador padrao. Suba para **Fable 5.2** (`/model fable`) em arquiteturas criticas ou sessoes autonomas longas: em `high`, o Fable iguala o desempenho maximo do Opus 5.5 no FrontierCode por metade do custo total por tarefa por errar menos; em `xhigh`, atinge o teto (49,1%).
- **Troca limpa na sessao:** comece no **Plan Mode** (`/plan` ou `Shift+Tab`, somente-leitura) com Opus/Fable, salve o plano em `specs/`, aprove e troque com `/model sonnet` (Sonnet 5.5: 30%+ mais rapido e metade do preco do Opus) para implementar tarefa por tarefa.
- **Subagentes baratos:** configure **Haiku 5.5** (90% mais barato que Haiku 4.5 ate 100K tokens) para buscas em repositorio e leitura em segundo plano.
- **Adaptive Thinking (`effort`):** calibre entre `low`, `medium`, `high` e `xhigh`/`max`; nunca deixe `max` ligado em tarefas triviais.
- **Os 3 Pilares Oficiais do Claude Code:**
  1. **Diga o que ele nao ve:** `CLAUDE.md` curto + *Skills* para procedimentos da equipe + servidores MCP.
  2. **De verificacao objetiva (*check*):** teste, linter, build ou screenshot para o agente provar que concluiu.
  3. **Imponha regras sem excecao com Hooks:** bloqueio de pastas sensiveis (`migrations/`, `.env`) e `Stop hook` exigindo testes passando devem ser Hooks ou permissoes, nunca apenas avisos em texto.
- **API:** **Prompt Caching** (US$ 0,20 no Fable/Opus e US$ 0,10 no Sonnet — ate 90% de economia), **Batch API** (50% de desconto) e **Fast Mode** (2x preco base).

## 3. Roteamento Hibrido por Fase do SaaS

1. **Fase 1 (Descoberta, PRD e Docs):** Google Antigravity (*Knowledge Work*) com Gemini 4 Neon.
2. **Fase 2 (Arquitetura e Plano):** Claude Code (*Plan Mode*) com Opus 5.5 ou Fable 5.2 (`high`) + 1 a 2 rodadas de revisao cruzada no OpenAI Codex com GPT-6.2 Sol (`high`) ou Astra.
3. **Fase 3 (Implementacao em 3 trilhos):**
   - *Trilho A (UI, scaffolding e iteracao rapida):* Antigravity (*Software Engineering*) com Orchestrator (`Neon + Hydrogen`).
   - *Trilho B (Core de negocio e refatoracao guiada):* Claude Code com `/model sonnet` + Haiku 5.5 em subagentes + `Stop hook`.
   - *Trilho C (Branches paralelas, testes pesados e integracoes isoladas):* Codex com GPT-6.2 Sol (`medium`/`high`).
4. **Fase 4 (QA Visual, E2E e Auditoria Pre-Deploy):** `/browser` no Antigravity ou GPT-6.1 Terra para QA visual; auditoria cirurgica apenas nos arquivos criticos (auth, RLS, billing, webhooks) com Fable 5.2, Astra ou Carbon.
5. **Fase 5 (Producao e Rotinas):** GPT-6 Luna (`reasoning: none`), Haiku 5.5 ou Flash-Lite dentro do SaaS; `/automation` e `/schedule` no Antigravity (*Knowledge Work*) para changelogs, docs e monitoramento.

## 4. Playbook Universal: 7 Praticas Multi-Fornecedor

1. **Separe Exploracao, Planejamento e Execucao:** nunca peca codigo no primeiro prompt; exija mapa do problema, contrato de dados e plano de testes antes.
2. **Revisao Cruzada com Limite:** use um segundo fornecedor para eliminar pontos cegos em arquitetura/seguranca, mas pare em no maximo **2 rodadas**.
3. **Escopo Cirurgico e Exemplos Reais:** aponte arquivos reais do repo (`@arquivo`), sintoma exato, localizacao e criterio objetivo de pronto.
4. **Verificacao Automatizada (Loop Fechado):** nenhum agente declara tarefa concluida sem rodar testes, linter, type-check ou checagem visual.
5. **Commits Atomicos e Reversiveis:** faca commit a cada marco validado e revise diffs buscando falhas de seguranca.
6. **Higiene de Contexto (`1 Commit = 1 Sessao Limpa`):** mesmo com 1M de tokens, contexto poluido degrada precisao e encarece cada turno; use `/clear` ou nova thread a cada tarefa concluida.
7. **Roteamento Economico por Camada:** fronteira (US$ 8/40) onde o erro custa caro; engenharia (US$ 2-4) em 80% do trabalho; ultraleve (US$ 0,10-1,50) para subagentes, lotes e producao.
