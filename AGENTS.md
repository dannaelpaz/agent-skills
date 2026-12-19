# AGENTS.md

Instruções para agentes de IA (Claude Code, OpenAI Codex, Google Antigravity) que trabalham neste repositório.

## O que é este repositório

Coleção pública de skills no padrão aberto **Agent Skills**. Contém só Markdown: não há código, dependências nem build.

```text
skills/<nome-da-skill>/
├── SKILL.md            # frontmatter YAML (name, description) + fluxo da skill
└── references/*.md     # material carregado sob demanda (progressive disclosure)
docs/                   # guias de instalação (usuários e agentes)
README.md               # vitrine e comando de instalação
```

## Verificação antes de abrir PR

Não há suíte de testes. Rode esta checagem estrutural na raiz; ela precisa terminar sem `ERRO`:

```bash
for d in skills/*/; do
  n=$(basename "$d"); f="$d/SKILL.md"
  [ -f "$f" ] || { echo "ERRO: $f ausente"; continue; }
  head -1 "$f" | grep -qx -- '---' || echo "ERRO: $f sem frontmatter"
  grep -qx "name: $n" "$f" || echo "ERRO: name em $f difere da pasta $n"
  grep -q '^description: ' "$f" || echo "ERRO: description ausente em $f"
done
for r in model-routing repo-templates planning-handoff; do
  [ -f "skills/saas-kickoff-orchestrator/references/$r.md" ] || echo "ERRO: references/$r.md ausente"
done
grep -rnIE '(sk-[A-Za-z0-9]{20}|ghp_[A-Za-z0-9]{20}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY)' --exclude-dir=.git . && echo "ERRO: possível segredo"
echo "checagem concluída"
```

Lint de Markdown (opcional, ainda não exigido): `npx -y markdownlint-cli2 "**/*.md"`.

## Convenções

- Textos em português do Brasil, UTF-8 sem BOM.
- O nome da pasta da skill é igual ao campo `name` do `SKILL.md`.
- `SKILL.md` fica enxuto; detalhes vão para `references/`.
- Ao adicionar, renomear ou mover arquivos de uma skill, atualize o README, `docs/INSTALL-USERS.md` e `docs/INSTALL-AGENTS.md` (o manifesto de arquivos e as URLs raw).
- Repositório público: nada de dados pessoais, caminhos internos ou informações privadas.

## Regras para agentes

- Trabalhe em branch própria com o prefixo do agente (`claude/`, `codex/`, `antigravity/`), nunca na `main`.
- Toda mudança entra por PR; rode a verificação acima antes de abrir.
- Nunca commite segredos, tokens ou dados pessoais.
- Um agente não mexe na branch de outro.
