# Frontend Animations — Agent Skill

Skill portátil para analisar, planejar, implementar e auditar motion design em interfaces web. Ela usa o padrão aberto Agent Skills: um `SKILL.md` com frontmatter simples, instruções em Markdown e referências carregadas sob demanda.

## Compatibilidade

O núcleo não depende de ferramentas exclusivas de um produto. A mesma pasta pode ser usada por qualquer agente compatível com Agent Skills.

| Agente | Projeto | Usuário/global |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` ou `.cursor/skills/` | `~/.agents/skills/` ou `~/.cursor/skills/` |
| GitHub Copilot | `.agents/skills/` ou `.github/skills/` | `~/.agents/skills/` ou `~/.copilot/skills/` |
| Gemini CLI | `.agents/skills/` ou `.gemini/skills/` | `~/.agents/skills/` ou `~/.gemini/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

O arquivo `agents/openai.yaml` adiciona metadados de interface para produtos OpenAI. Ele é opcional e não altera o funcionamento nos demais agentes.

## Instalação compartilhada em um projeto

Para Codex, Cursor, GitHub Copilot e Gemini CLI, usar o diretório interoperável `.agents/skills`:

```bash
mkdir -p .agents/skills
cp -R "/caminho/para/frontend-animations" .agents/skills/frontend-animations
```

A estrutura deve ficar assim:

```text
projeto/
└── .agents/
    └── skills/
        └── frontend-animations/
            ├── SKILL.md
            ├── references/
            └── agents/
```

Para disponibilizar a mesma cópia ao Claude Code sem duplicar os arquivos, criar um link simbólico:

```bash
mkdir -p .claude/skills
ln -s ../../.agents/skills/frontend-animations .claude/skills/frontend-animations
```

Se links simbólicos não forem adequados ao ambiente, copiar a pasta para `.claude/skills/frontend-animations` e manter as duas cópias sincronizadas.

## Instalação pessoal

Para Codex, Cursor, GitHub Copilot e Gemini CLI:

```bash
mkdir -p "$HOME/.agents/skills"
cp -R "/caminho/para/frontend-animations" "$HOME/.agents/skills/frontend-animations"
```

Para Claude Code, apontar o diretório nativo para a mesma cópia:

```bash
mkdir -p "$HOME/.claude/skills"
ln -s "$HOME/.agents/skills/frontend-animations" "$HOME/.claude/skills/frontend-animations"
```

## Verificação

Reiniciar ou recarregar o catálogo de skills quando o agente não detectar mudanças automaticamente. Em seguida, testar com um pedido explícito:

```text
Use a skill frontend-animations para analisar esta landing page e implementar as animações mais apropriadas.
```

Formas de descoberta e invocação variam entre produtos:

- Codex: executar `/skills` ou mencionar `$frontend-animations`.
- Claude Code e Cursor: procurar `/frontend-animations` no menu de comandos.
- GitHub Copilot: invocar `/frontend-animations` ou deixar o agente selecionar pela descrição.
- Gemini CLI: executar `/skills list` e pedir explicitamente para usar `frontend-animations`.

## Portabilidade da implementação

A skill foi mantida portátil de propósito:

- usa apenas `name` e `description` no frontmatter obrigatório;
- referencia arquivos por caminhos relativos;
- não exige MCP, navegador ou biblioteca de animação específicos;
- descreve operações por capacidade, permitindo que cada agente use suas ferramentas equivalentes;
- preserva fallbacks quando o agente não tem preview visual ou permissão para instalar dependências.

## Documentação oficial

- [Agent Skills specification](https://agentskills.io/specification)
- [OpenAI — Build skills](https://learn.chatgpt.com/docs/build-skills)
- [Claude Code — Skills](https://code.claude.com/docs/en/skills)
- [Cursor — Agent Skills](https://cursor.com/docs/skills)
- [GitHub Copilot — Adding agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
- [Gemini CLI — Agent Skills](https://geminicli.com/docs/cli/skills/)
