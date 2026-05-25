# claude-prd-spec-writer

Duas skills do [Claude Code](https://claude.com/claude-code) que cobrem o fluxo de produto **WHAT → HOW**:

| Skill | O que faz |
|-------|-----------|
| **prd-writer** | Gera PRDs completos (Product Requirements Documents) em 9 seções com IDs de feature (F01–F99), grafo de dependências e ondas de execução. Adapta-se ao tipo de projeto: web, mobile, backend API, CLI, data pipeline ou genérico. |
| **spec-writer** | A partir do PRD + análise do código existente, gera `spec.md` (especificação técnica) e `plan.md` (roadmap de implementação) por feature. Suporta modo single-feature (interativo) ou batch (várias features de uma onda em paralelo via sub-agentes). |

O fluxo recomendado é: descrever o produto → `/prd-writer` → revisar PRD → `/spec-writer <FXX>` (ou `wave N`) → codar com base no `spec.md` e `plan.md`.

---

## Instalação

As skills do Claude Code ficam em `~/.claude/skills/`. Clone este repositório e copie (ou faça symlink) das pastas:

```bash
git clone https://github.com/<seu-usuario>/claude-prd-spec-writer.git
cd claude-prd-spec-writer

# Opção 1: copiar
cp -R skills/prd-writer  ~/.claude/skills/
cp -R skills/spec-writer ~/.claude/skills/

# Opção 2: symlink (mantém atualizado via git pull)
ln -s "$(pwd)/skills/prd-writer"  ~/.claude/skills/prd-writer
ln -s "$(pwd)/skills/spec-writer" ~/.claude/skills/spec-writer
```

Reinicie o Claude Code (ou abra uma nova sessão) e as skills aparecerão como `/prd-writer` e `/spec-writer`.

---

## Uso

### prd-writer

```
/prd-writer <descrição livre do produto ou feature>
```

A skill detecta o tipo de projeto, faz perguntas para preencher lacunas e gera o PRD em inglês (formato portável entre times/ferramentas). Veja `skills/prd-writer/SKILL.md` para o fluxo completo das 5 fases.

### spec-writer

```
/spec-writer F03                  # single-feature, interativo
/spec-writer wave 2               # batch: todas features da onda 2
/spec-writer F01 F02 F03          # batch: features específicas
```

Saída: `docs/<feature-id>-<kebab-name>/spec.md` e `plan.md`. Veja `skills/spec-writer/SKILL.md` para detalhes.

---

## Estrutura

```
skills/
├── prd-writer/
│   ├── SKILL.md
│   └── references/        # templates por tipo de projeto
│       ├── backend-api.md
│       ├── cli-tool.md
│       ├── data-pipeline.md
│       ├── generic.md
│       ├── mobile-app.md
│       └── web-app.md
└── spec-writer/
    ├── SKILL.md
    └── references/
        └── feature-template.md
```

---

## Licença

MIT — veja [LICENSE](LICENSE).
