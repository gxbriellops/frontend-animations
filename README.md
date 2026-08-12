# Frontend Animations para Codex

A skill `frontend-animations` ajuda o Codex a analisar landing pages e escolher animações, transições, efeitos de scroll e microinterações adequados ao projeto. Ela considera hierarquia visual, narrativa, conversão, acessibilidade, desempenho e comportamento responsivo antes de implementar o movimento.

## Requisitos

- Codex CLI, extensão do Codex para IDE ou aplicativo desktop do ChatGPT com Codex;
- acesso à pasta ou ao repositório desta skill.

## Instalação recomendada

Abra o Codex e peça ao instalador de skills para baixar esta skill a partir do repositório em que ela está hospedada:

```text
$skill-installer Instale a skill frontend-animations deste repositório: <URL_DO_REPOSITORIO>
```

Substitua `<URL_DO_REPOSITORIO>` pela URL do repositório. O Codex detecta novas skills automaticamente. Se ela não aparecer, reinicie o Codex.

## Instalação manual para o usuário

Use esta opção para disponibilizar a skill em todos os projetos da pessoa.

### macOS e Linux

1. Baixe ou copie a pasta `frontend-animations`.
2. No terminal, crie a pasta pessoal de skills:

   ```bash
   mkdir -p "$HOME/.agents/skills"
   ```

3. Copie a skill para essa pasta:

   ```bash
   cp -R "/caminho/para/frontend-animations" "$HOME/.agents/skills/"
   ```

### Windows (PowerShell)

1. Baixe ou copie a pasta `frontend-animations`.
2. No PowerShell, execute:

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
   Copy-Item -Recurse -Force "C:\caminho\para\frontend-animations" "$HOME\.agents\skills\frontend-animations"
   ```

Ao final, o arquivo principal deve estar neste caminho:

```text
macOS/Linux: ~/.agents/skills/frontend-animations/SKILL.md
Windows:     %USERPROFILE%\.agents\skills\frontend-animations\SKILL.md
```

## Instalação somente em um projeto

Para compartilhar a skill com a equipe sem instalá-la globalmente, copie-a para `.agents/skills` na raiz do repositório:

```text
meu-projeto/
├── .agents/
│   └── skills/
│       └── frontend-animations/
│           └── SKILL.md
└── ...
```

No macOS ou Linux, a partir da raiz do projeto:

```bash
mkdir -p .agents/skills
cp -R "/caminho/para/frontend-animations" .agents/skills/
```

Essa instalação fica disponível quando o Codex é iniciado nesse repositório ou em uma de suas subpastas.

## Como verificar a instalação

1. Reinicie o Codex caso ele já estivesse aberto durante a instalação.
2. No Codex CLI ou na extensão para IDE, execute `/skills` ou digite `$` e procure por `frontend-animations`.
3. Teste a invocação explícita dentro de um projeto frontend:

   ```text
   $frontend-animations analise esta landing page e implemente as animações mais apropriadas
   ```

O Codex também pode ativar a skill automaticamente quando o pedido envolver animações, transições, efeitos de scroll ou microinterações em páginas de marketing.

## Solução de problemas

### A skill não aparece

- Confirme que o arquivo se chama exatamente `SKILL.md`.
- Confirme que não existe uma pasta duplicada, como `frontend-animations/frontend-animations/SKILL.md`.
- Verifique se a instalação pessoal está em `$HOME/.agents/skills` ou se a instalação do projeto está em `.agents/skills`.
- Reinicie o Codex depois de corrigir o caminho.

### A skill aparece, mas não é ativada automaticamente

Use a invocação explícita com `$frontend-animations`. A ativação automática depende da correspondência entre o pedido e a descrição da skill.

### O Codex não consegue editar o projeto

Abra o Codex na pasta correta do projeto e confira as permissões concedidas ao ambiente. A skill orienta o trabalho, mas não amplia automaticamente as permissões de leitura, escrita ou execução.

## Referência

Consulte a [documentação oficial da OpenAI sobre criação e instalação de skills](https://learn.chatgpt.com/docs/build-skills).
