# Guia Detalhado de Instalação para Usuários

Este guia explica passo a passo como instalar, testar, atualizar e remover a skill **`saas-kickoff-orchestrator`** no **Windows**, **macOS** e **Linux** para **Google Antigravity**, **Claude Code** e **OpenAI Codex**.

---

## Comando Único (Forma Mais Rápida)

Se você já tem **Node.js 18+** instalado, abra seu terminal (PowerShell, Terminal do macOS ou Bash/Zsh) e execute apenas este comando:

```bash
npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
```

### O que esse comando faz?
- Baixa automaticamente os 4 arquivos oficiais da skill `saas-kickoff-orchestrator` deste repositório.
- Instala globalmente (`-g`) nos diretórios de skills detectados para seus agentes (Antigravity, Claude Code e Codex).
- Mantém a estrutura modular `SKILL.md` + `references/` intacta em UTF-8.

### Variante: instalar apenas em um projeto específico (versionado no Git)
Se você quiser que toda a equipe receba a skill ao clonar o projeto, rode **na raiz do seu repositório** sem a flag `-g`:

```bash
npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator
```

---

## Preferiu pedir para seu Agente instalar para você?

Você nem precisa abrir o terminal manualmente. Basta abrir o **Google Antigravity**, **Claude Code** ou **OpenAI Codex** e enviar esta mensagem:

```text
Instale globalmente a skill saas-kickoff-orchestrator do repositório https://github.com/dannaelpaz/agent-skills seguindo exatamente o guia em docs/INSTALL-AGENTS.md. Valide se os 4 arquivos foram instalados corretamente em UTF-8 antes de encerrar.
```

---

## Método 2: Instalação Manual (Sem Node.js / Sem `npx`)

Caso você não tenha Node.js instalado ou queira instalar manualmente via Git:

### Windows (PowerShell 5.1 ou PowerShell 7+)

> **Importante:** no Windows, instale sempre no disco `C:` usando `$env:USERPROFILE`.

```powershell
# 1. Clonar o repositório localmente
git clone https://github.com/dannaelpaz/agent-skills.git "$env:USERPROFILE\dev\agent-skills"

# 2. Copiar a skill para os 3 agentes (Antigravity, Claude Code e Codex)
$src = "$env:USERPROFILE\dev\agent-skills\skills\saas-kickoff-orchestrator"
$dests = @(
  "$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator"
)

foreach ($dest in $dests) {
  New-Item -ItemType Directory -Force -Path "$dest\references" | Out-Null
  Copy-Item -Force "$src\SKILL.md" "$dest\SKILL.md"
  Copy-Item -Force "$src\references\*" "$dest\references\"
}
```

### macOS e Linux (Bash / Zsh)

```bash
# 1. Clonar o repositório localmente
git clone https://github.com/dannaelpaz/agent-skills.git "$HOME/dev/agent-skills"

# 2. Copiar a skill para os 3 agentes (Antigravity, Claude Code e Codex)
SRC="$HOME/dev/agent-skills/skills/saas-kickoff-orchestrator"
for DEST in \
  "$HOME/.gemini/config/skills/saas-kickoff-orchestrator" \
  "$HOME/.claude/skills/saas-kickoff-orchestrator" \
  "$HOME/.agents/skills/saas-kickoff-orchestrator"
do
  mkdir -p "$DEST/references"
  cp "$SRC/SKILL.md" "$DEST/SKILL.md"
  cp "$SRC/references/"* "$DEST/references/"
done
```

---

## Verificação e Como Usar em Cada Agente

### Google Antigravity
1. **Recarregar:** na CLI execute `/skills reload`. No App desktop, confira em `Settings > Projects > Customizations`.
2. **Invocar:** abra uma nova conversa e descreva que deseja iniciar um novo SaaS/projeto (ativação automática) ou cite explicitamente `saas-kickoff-orchestrator`.
   - Exemplo: *"Use a skill saas-kickoff-orchestrator para estruturar o kickoff do meu novo micro-SaaS de gestão de clínica."*

### Claude Code
1. **Recarregar:** abra uma **nova sessão** do Claude Code.
2. **Invocar:** digite `/saas-kickoff-orchestrator` e confirme que aparece no menu de autocompletar.
   - Exemplo: `/saas-kickoff-orchestrator Quero começar um SaaS B2B em Next.js + Postgres com foco em LGPD.`

### OpenAI Codex
1. **Recarregar:** abra uma **nova sessão** do Codex (App ou CLI).
2. **Invocar:** digite `$saas-kickoff-orchestrator`.
   - Exemplo: `$saas-kickoff-orchestrator Quero estruturar o repositório e o plano inicial de um app SaaS.`

---

## Como Atualizar a Skill

Para atualizar para a versão mais recente publicada no GitHub:

- **Via comando único:**
  ```bash
  npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
  ```
- **Via clone manual:**
  ```bash
  git -C ~/dev/agent-skills pull --ff-only
  ```
  Em seguida, repita o bloco de cópia para os diretórios dos seus agentes.

---

## Como Remover a Skill

Se desejar desinstalar globalmente, basta apagar a pasta `saas-kickoff-orchestrator` nos diretórios dos agentes:

- **Windows (PowerShell):**
  ```powershell
  Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator" -ErrorAction SilentlyContinue
  Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator" -ErrorAction SilentlyContinue
  Remove-Item -Recurse -Force "$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator" -ErrorAction SilentlyContinue
  ```
- **macOS / Linux:**
  ```bash
  rm -rf ~/.gemini/config/skills/saas-kickoff-orchestrator \
         ~/.claude/skills/saas-kickoff-orchestrator \
         ~/.agents/skills/saas-kickoff-orchestrator
  ```

---

## Perguntas Frequentes (FAQ)

**1. Preciso instalar os 3 agentes para usar esta skill?**
Não. No Passo 1 do kickoff, a skill pergunta quais agentes você realmente utiliza e adapta todo o roteamento de modelos e os templates apenas às ferramentas que você tem.

**2. A skill ocupa muito contexto em toda conversa?**
Não. Ela usa **Progressive Disclosure**: o agente carrega apenas o resumo/frontmatter e lê os 3 arquivos de `references/` (`model-routing.md`, `repo-templates.md`, `planning-handoff.md`) somente sob demanda quando a skill é acionada.

**3. O comando `npx` deu erro de política de execução no PowerShell do Windows. Como resolver?**
Execute via `cmd /c npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g` ou use o **Método 2 (Instalação Manual)** acima.
