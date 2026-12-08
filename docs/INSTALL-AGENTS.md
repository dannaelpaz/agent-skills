# Protocolo de Instalação para Agentes de IA (`INSTALL-AGENTS.md`)

> **Destinatário deste documento:** agentes de codificação e automação (**Google Antigravity**, **Claude Code**, **OpenAI Codex** e outros agentes compatíveis com o padrão aberto **Agent Skills**).
>
> Execute este protocolo passo a passo quando um usuário pedir para instalar a skill **`saas-kickoff-orchestrator`** a partir de `https://github.com/dannaelpaz/agent-skills`.

---

## 1. Metadados Canônicos da Skill

| Campo | Valor |
| :--- | :--- |
| **Repositório GitHub** | `https://github.com/dannaelpaz/agent-skills` |
| **Branch padrão** | `main` |
| **Nome da skill (`name`)** | `saas-kickoff-orchestrator` |
| **Caminho no repositório** | `skills/saas-kickoff-orchestrator/` |
| **Comando único oficial (global)** | `npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g` |
| **Comando único oficial (projeto)** | `npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator` |
| **Codificação obrigatória** | `UTF-8` (sem BOM) |

### Manifesto de Arquivos Obrigatórios (4 arquivos)

Toda instalação válida **DEVE** conter exatamente estes 4 arquivos na mesma hierarquia:

1. `SKILL.md`
2. `references/model-routing.md`
3. `references/repo-templates.md`
4. `references/planning-handoff.md`

### URLs Raw Diretas (para ambientes sem `npx` e sem `git`)

- `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/SKILL.md`
- `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/model-routing.md`
- `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/repo-templates.md`
- `https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator/references/planning-handoff.md`

---

## 2. Matriz de Destinos de Instalação

Determine primeiro o **escopo** pedido pelo usuário:
- **Global (padrão, se o usuário não especificar):** instale nos diretórios globais de usuário abaixo.
- **Projeto (local ao repositório atual):** instale dentro da raiz do workspace do usuário (`.agents/skills/` e/ou `.claude/skills/`).

### Tabela de Caminhos por Sistema Operacional e Agente

| Agente | Windows Global (disco `C:`, usar `$env:USERPROFILE`) | macOS / Linux Global (`$HOME`) | Projeto Atual (Git) |
| :--- | :--- | :--- | :--- |
| **Google Antigravity** | `$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator\` | `$HOME/.gemini/config/skills/saas-kickoff-orchestrator/` | `.agents/skills/saas-kickoff-orchestrator/` |
| **Claude Code** | `$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator\` | `$HOME/.claude/skills/saas-kickoff-orchestrator/` | `.claude/skills/saas-kickoff-orchestrator/` |
| **OpenAI Codex** | `$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator\` | `$HOME/.agents/skills/saas-kickoff-orchestrator/` | `.agents/skills/saas-kickoff-orchestrator/` |

### Regras de Decisão de Destino
1. **No Windows:** use sempre `$env:USERPROFILE` (disco `C:`). **Nunca** instale no disco `D:` ou em diretórios temporários (`/tmp`).
2. **Quais pastas globais preencher?**
   - Se o usuário especificou um agente (ex.: "instale no Claude Code"), instale apenas na pasta daquele agente.
   - Se o usuário pediu instalação global geral, instale em todas as pastas pai já existentes (`.gemini/config/skills`, `.claude/skills`, `.agents/skills`) — ou nas 3 pastas caso o usuário utilize o fluxo multi-agente.
3. **Nunca apague nem modifique outras skills existentes** dentro da pasta pai `skills/`.

---

## 3. Estratégia de Execução em Cascata (Escolha o Primeiro Método que Funcionar)

### Método A — CLI Oficial `skills` (Preferencial)

1. Verifique se `npx` está disponível (`node --version` / `npx --version`).
2. Execute:
   ```bash
   # Instalação global (padrão)
   npx skills@latest add dannaelpaz/agent-skills --skill saas-kickoff-orchestrator -g
   ```
   *(Ou sem `-g` se o usuário pediu instalação restrita ao repositório atual.)*
3. Pule para a **Seção 4 (Validação Obrigatória)** para confirmar que os 4 arquivos e a pasta `references/` existem no destino.

---

### Método B — Fallback via `git clone --depth 1` (Sem `npx`)

Use este método se `npx` não existir, falhar por versão do Node ou exigir prompt interativo bloqueado no terminal.

#### Windows (PowerShell 5.1+ — sem `&&`)
```powershell
$tmp = Join-Path $env:TEMP "agent-skills-install"
if (Test-Path $tmp) { Remove-Item -Recurse -Force $tmp }
git clone --depth 1 https://github.com/dannaelpaz/agent-skills.git $tmp
if ($LASTEXITCODE -ne 0) { throw "Falha ao clonar o repositorio." }

$src = Join-Path $tmp "skills\saas-kickoff-orchestrator"
$dests = @(
  "$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator"
)

foreach ($dest in $dests) {
  New-Item -ItemType Directory -Force -Path "$dest\references" | Out-Null
  Copy-Item -Force "$src\SKILL.md" "$dest\SKILL.md"
  Copy-Item -Force "$src\references\model-routing.md" "$dest\references\model-routing.md"
  Copy-Item -Force "$src\references\repo-templates.md" "$dest\references\repo-templates.md"
  Copy-Item -Force "$src\references\planning-handoff.md" "$dest\references\planning-handoff.md"
}

Remove-Item -Recurse -Force $tmp
```

#### macOS / Linux (Bash / Zsh)
```bash
set -euo pipefail
TMP_DIR="$(mktemp -d)"
trap 'rm -rf "$TMP_DIR"' EXIT

git clone --depth 1 https://github.com/dannaelpaz/agent-skills.git "$TMP_DIR/repo"
SRC="$TMP_DIR/repo/skills/saas-kickoff-orchestrator"

for DEST in \
  "$HOME/.gemini/config/skills/saas-kickoff-orchestrator" \
  "$HOME/.claude/skills/saas-kickoff-orchestrator" \
  "$HOME/.agents/skills/saas-kickoff-orchestrator"
do
  mkdir -p "$DEST/references"
  cp "$SRC/SKILL.md" "$DEST/SKILL.md"
  cp "$SRC/references/model-routing.md" "$DEST/references/model-routing.md"
  cp "$SRC/references/repo-templates.md" "$DEST/references/repo-templates.md"
  cp "$SRC/references/planning-handoff.md" "$DEST/references/planning-handoff.md"
done
```

---

### Método C — Fallback via Download Direto HTTP (`raw.githubusercontent.com`, sem `npx` e sem `git`)

Use este método se nem `npx` nem `git` estiverem disponíveis.

#### Windows (PowerShell 5.1+)
```powershell
$baseUrl = "https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator"
$files = @(
  "SKILL.md",
  "references/model-routing.md",
  "references/repo-templates.md",
  "references/planning-handoff.md"
)
$dests = @(
  "$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator"
)

foreach ($dest in $dests) {
  New-Item -ItemType Directory -Force -Path "$dest\references" | Out-Null
  foreach ($rel in $files) {
    $outPath = Join-Path $dest ($rel -replace '/', '\')
    Invoke-WebRequest -Uri "$baseUrl/$rel" -OutFile $outPath -UseBasicParsing
  }
}
```

#### macOS / Linux (Bash / Zsh)
```bash
set -euo pipefail
BASE_URL="https://raw.githubusercontent.com/dannaelpaz/agent-skills/main/skills/saas-kickoff-orchestrator"
FILES=(
  "SKILL.md"
  "references/model-routing.md"
  "references/repo-templates.md"
  "references/planning-handoff.md"
)

for DEST in \
  "$HOME/.gemini/config/skills/saas-kickoff-orchestrator" \
  "$HOME/.claude/skills/saas-kickoff-orchestrator" \
  "$HOME/.agents/skills/saas-kickoff-orchestrator"
do
  mkdir -p "$DEST/references"
  for REL in "${FILES[@]}"; do
    curl -fsSL "$BASE_URL/$REL" -o "$DEST/$REL"
  done
done
```

---

## 4. Validação Pós-Instalação (Obrigatória para Agentes)

**Nenhum agente deve declarar a instalação concluída sem validar os 5 critérios abaixo:**

1. **Presença completa:** os 4 arquivos (`SKILL.md` + 3 arquivos em `references/`) existem e têm tamanho > 0 bytes em cada destino instalado.
2. **Codificação UTF-8:** nenhum byte UTF-8 inválido e nenhum arquivo gravado em UTF-16 (erro comum ao usar `Out-File` no Windows PowerShell 5.1).
3. **YAML Frontmatter válido em `SKILL.md`:** começa com `---`, contém `name: saas-kickoff-orchestrator` e `description:` preenchida, e fecha com `---`.
4. **Integridade de referências:** `SKILL.md` referencia exatamente:
   - `references/model-routing.md`
   - `references/repo-templates.md`
   - `references/planning-handoff.md`
5. **Instrução final ao usuário:** informar exatamente como carregar/invocar a skill em nova sessão.

### Script de Validação Rápida (Windows PowerShell)
```powershell
$utf8 = New-Object System.Text.UTF8Encoding($false, $true)
$targets = @(
  "$env:USERPROFILE\.gemini\config\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.claude\skills\saas-kickoff-orchestrator",
  "$env:USERPROFILE\.agents\skills\saas-kickoff-orchestrator"
)
$expected = @(
  "SKILL.md",
  "references\model-routing.md",
  "references\repo-templates.md",
  "references\planning-handoff.md"
)

foreach ($dir in $targets) {
  if (-not (Test-Path $dir)) { Write-Output "SKIP (nao instalado): $dir"; continue }
  foreach ($rel in $expected) {
    $file = Join-Path $dir $rel
    if (-not (Test-Path $file)) { throw "FALTANDO: $file" }
    $null = $utf8.GetString([System.IO.File]::ReadAllBytes($file))
  }
  $skill = [System.IO.File]::ReadAllText((Join-Path $dir "SKILL.md"), $utf8)
  if ($skill -notmatch '(?ms)^---\r?\nname:\s*saas-kickoff-orchestrator\r?\ndescription:\s*.+\r?\n---') {
    throw "FRONTMATTER INVALIDO: $dir\SKILL.md"
  }
  Write-Output "OK: $dir"
}
```

### Script de Validação Rápida (macOS / Linux)
```bash
for DIR in \
  "$HOME/.gemini/config/skills/saas-kickoff-orchestrator" \
  "$HOME/.claude/skills/saas-kickoff-orchestrator" \
  "$HOME/.agents/skills/saas-kickoff-orchestrator"
do
  [ -d "$DIR" ] || { echo "SKIP (nao instalado): $DIR"; continue; }
  for REL in \
    "SKILL.md" \
    "references/model-routing.md" \
    "references/repo-templates.md" \
    "references/planning-handoff.md"
  do
    [ -s "$DIR/$REL" ] || { echo "FALTANDO OU VAZIO: $DIR/$REL"; exit 1; }
  done
  grep -q '^name: saas-kickoff-orchestrator$' "$DIR/SKILL.md" || { echo "FRONTMATTER INVALIDO: $DIR/SKILL.md"; exit 1; }
  echo "OK: $DIR"
done
```

---

## 5. Tratamento de Bloqueios Comuns em Agentes

| Situação | Ação Esperada do Agente |
| :--- | :--- |
| **Sandbox bloqueia escrita em `~/` ou `%USERPROFILE%`** | Solicite permissão ao usuário para gravar no diretório global ou ofereça instalar em nível de projeto (`.agents/skills/` e `.claude/skills/`) dentro do workspace atual. **Nunca** tente burlar o sandbox. |
| **Sandbox bloqueia acesso à rede** | Solicite permissão para executar o comando de rede (`npx` / `git clone` / `curl`) fora do sandbox, ou informe o comando único para o usuário rodar no terminal local. |
| **A skill já existe no destino** | Sobrescreva apenas os 4 arquivos de `saas-kickoff-orchestrator` (atualização limpa) e informe ao usuário que a skill foi atualizada. |
| **Após concluir a instalação** | Avise o usuário para abrir uma **nova sessão** (ou rodar `/skills reload` no Google Antigravity CLI) antes de testar `/saas-kickoff-orchestrator` (Claude Code) ou `$saas-kickoff-orchestrator` (Codex). |
