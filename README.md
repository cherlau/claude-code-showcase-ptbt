# Vitrine de Configuração do Claude Code

> A maioria dos engenheiros de software está gravemente subestimando o quão bons os agentes LLM são agora, especialmente algo como o Claude Code.

Depois de configurar o Claude Code, você pode apontá-lo para o seu codebase, fazer com que ele aprenda suas convenções, absorva melhores práticas e refine tudo até que funcione basicamente como um colega de equipe turbinado. **O verdadeiro diferencial é construir um conjunto sólido de "[skills](#skills---conhecimento-de-domínio)" reutilizáveis mais alguns "[agents](#agents---assistentes-especializados)" para as coisas que você faz o tempo todo.**

### Como Isso Funciona na Prática

**UI Library customizada?** Temos uma [skill que explica exatamente como usá-la](.claude/skills/core-components/SKILL.md). O mesmo vale para [como escrevemos testes](.claude/skills/testing-patterns/SKILL.md), [como estruturamos GraphQL](.claude/skills/graphql-schema/SKILL.md), e basicamente como queremos que tudo seja feito no nosso repositório. Então quando o Claude gera código, ele já segue nossos padrões e convenções nativamente.

**Gates de Qualidade Automatizados?** Usamos [hooks](.claude/settings.json) para formatar código automaticamente, executar testes quando arquivos de teste mudam, verificar tipos TypeScript e até mesmo [bloquear edições na branch main](.claude/settings.md). O Claude Code também criou várias automações de ESLint, incluindo regras customizadas e verificações de lint que detectam problemas antes de chegarem ao review.

**Code Review Aprofundado?** Temos um [agent de code review](.claude/agents/code-reviewer.md) que o Claude executa após alterações. Ele segue um checklist detalhado cobrindo TypeScript strict mode, tratamento de erros, estados de loading, padrões de mutação e muito mais. Quando um PR é aberto, temos uma [GitHub Action](.github/workflows/pr-claude-code-review.yml) que faz um review completo automaticamente.

**Manutenção Agendada?** Temos agents de workflow do GitHub que rodam em schedule:
- [Sincronização mensal de docs](.github/workflows/scheduled-claude-code-docs-sync.yml) — lê os commits do último mês e garante que os docs ainda estão alinhados
- [Qualidade de código semanal](.github/workflows/scheduled-claude-code-quality.yml) — revisa diretórios aleatórios e corrige problemas automaticamente
- [Auditoria de dependências quinzenal](.github/workflows/scheduled-claude-code-dependency-audit.yml) — atualizações seguras de dependências com verificação de testes

**Sugestão Inteligente de Skills?** Construímos um [sistema de avaliação de skills](#hooks-de-avaliação-de-skills) que analisa cada prompt e sugere automaticamente quais skills o Claude deve ativar com base em palavras-chave, caminhos de arquivo e padrões de intenção.

Uma tonelada de trabalho de manutenção e qualidade está simplesmente... automatizada. Funciona de forma ridiculamente fluida.

**Integração com JIRA/Linear?** Conectamos o Claude Code ao nosso sistema de tickets via [servidores MCP](.mcp.json). Agora o Claude pode ler o ticket, entender os requisitos, implementar a feature, atualizar o status do ticket e até criar novos tickets se encontrar bugs no caminho. O [comando `/ticket`](.claude/commands/ticket.md) cuida de todo o fluxo — desde a leitura dos critérios de aceite até a vinculação do PR ao ticket.

Usamos o Claude Code até para triagem de tickets. Ele lê o ticket, vasculha o codebase e deixa um comentário com o que acha que deve ser feito. Então quando um engenheiro pega o ticket, já está basicamente na metade do caminho.

**Há tanto espaço para ganhos aqui que honestamente fico impressionado que as pessoas não estejam por cima disso.**

---

## Sumário

- [Estrutura de Diretórios](#estrutura-de-diretórios)
- [Início Rápido](#início-rápido)
- [Referência de Configuração](#referência-de-configuração)
  - [CLAUDE.md - Memória do Projeto](#claudemd---memória-do-projeto)
  - [settings.json - Hooks e Ambiente](#settingsjson---hooks-e-ambiente)
  - [Servidores MCP - Integrações Externas](#servidores-mcp---integrações-externas)
  - [Servidores LSP - Inteligência de Código em Tempo Real](#servidores-lsp---inteligência-de-código-em-tempo-real)
  - [Hooks de Avaliação de Skills](#hooks-de-avaliação-de-skills)
  - [Skills - Conhecimento de Domínio](#skills---conhecimento-de-domínio)
  - [Agents - Assistentes Especializados](#agents---assistentes-especializados)
  - [Commands - Slash Commands](#commands---slash-commands)
- [Workflows do GitHub Actions](#workflows-do-github-actions)
- [Melhores Práticas](#melhores-práticas)
- [Exemplos Neste Repositório](#exemplos-neste-repositório)

---

## Estrutura de Diretórios

```
seu-projeto/
├── CLAUDE.md                      # Memória do projeto (localização alternativa)
├── .mcp.json                      # Configuração de servidores MCP (JIRA, GitHub, etc.)
├── .claude/
│   ├── settings.json              # Hooks, ambiente, permissões
│   ├── settings.local.json        # Substituições pessoais (no .gitignore)
│   ├── settings.md                # Documentação de hooks legível por humanos
│   ├── .gitignore                 # Ignora arquivos locais/pessoais
│   │
│   ├── agents/                    # Agents de IA customizados
│   │   └── code-reviewer.md       # Agent proativo de code review
│   │
│   ├── commands/                  # Slash commands (/nome-do-comando)
│   │   ├── onboard.md             # Exploração profunda de tarefas
│   │   ├── pr-review.md           # Fluxo de review de PR
│   │   └── ...
│   │
│   ├── hooks/                     # Scripts de hook
│   │   ├── skill-eval.sh          # Correspondência de skills no envio do prompt
│   │   ├── skill-eval.js          # Motor de correspondência de skills em Node.js
│   │   └── skill-rules.json       # Configuração de correspondência por padrões
│   │
│   ├── skills/                    # Documentos de conhecimento de domínio
│   │   ├── README.md              # Visão geral das skills
│   │   ├── testing-patterns/
│   │   │   └── SKILL.md
│   │   ├── graphql-schema/
│   │   │   └── SKILL.md
│   │   └── ...
│   │
│   └── rules/                     # Instruções modulares (opcional)
│       ├── code-style.md
│       └── security.md
│
└── .github/
    └── workflows/
        ├── pr-claude-code-review.yml           # Review automático de PR
        ├── scheduled-claude-code-docs-sync.yml # Sincronização mensal de docs
        ├── scheduled-claude-code-quality.yml   # Review semanal de qualidade
        └── scheduled-claude-code-dependency-audit.yml
```

---

## Início Rápido

### 1. Crie o diretório `.claude`

```bash
mkdir -p .claude/{agents,commands,hooks,skills}
```

### 2. Adicione um arquivo CLAUDE.md

Crie `CLAUDE.md` na raiz do projeto com as informações principais. Veja [CLAUDE.md](CLAUDE.md) para um exemplo completo.

```markdown
# Nome do Projeto

## Informações Rápidas
- **Stack**: React, TypeScript, Node.js
- **Comando de Teste**: `npm run test`
- **Comando de Lint**: `npm run lint`

## Diretórios Principais
- `src/components/` - Componentes React
- `src/api/` - Camada de API
- `tests/` - Arquivos de teste

## Estilo de Código
- TypeScript strict mode
- Prefira interfaces a types
- Sem `any` - use `unknown`
```

### 3. Adicione settings.json com hooks

Crie `.claude/settings.json`. Veja [settings.json](.claude/settings.json) para um exemplo completo com formatação automática, testes e mais.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "[ \"$(git branch --show-current)\" != \"main\" ] || { echo '{\"block\": true, \"message\": \"Cannot edit on main branch\"}' >&2; exit 2; }",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

### 4. Adicione sua primeira skill

Crie `.claude/skills/testing-patterns/SKILL.md`. Veja [testing-patterns/SKILL.md](.claude/skills/testing-patterns/SKILL.md) para um exemplo abrangente.

```markdown
---
name: testing-patterns
description: Padrões de teste Jest para este projeto. Use ao escrever testes, criar mocks ou seguir o fluxo TDD.
---

# Padrões de Teste

## Estrutura do Teste
- Use blocos `describe` para agrupamento
- Use `it` para testes individuais
- Siga o padrão AAA: Arrange, Act, Assert

## Mocking
- Use funções factory: `getMockUser(overrides)`
- Faça mock de dependências externas, não de módulos internos
```

> **Dica:** O campo `description` é crítico — o Claude usa correspondência semântica na descrição para decidir quando aplicar a skill. Inclua palavras-chave que os usuários mencionariam naturalmente.

---

## Referência de Configuração

### CLAUDE.md - Memória do Projeto

O CLAUDE.md é a memória persistente do Claude, carregada automaticamente no início de cada sessão.

**Localizações (em ordem de precedência):**
1. `.claude/CLAUDE.md` (projeto, dentro da pasta .claude)
2. `./CLAUDE.md` (raiz do projeto)
3. `~/.claude/CLAUDE.md` (nível do usuário, todos os projetos)

**O que incluir:**
- Stack e visão geral da arquitetura do projeto
- Comandos principais (test, build, lint, deploy)
- Diretrizes de estilo de código
- Diretórios importantes e seus propósitos
- Regras críticas e restrições

**📄 Exemplo:** [CLAUDE.md](CLAUDE.md)

---

### settings.json - Hooks e Ambiente

O arquivo principal de configuração para hooks, variáveis de ambiente e permissões.

**Localização:** `.claude/settings.json`

**📄 Exemplo:** [settings.json](.claude/settings.json) | [Documentação legível](.claude/settings.md)

#### Eventos de Hook

| Evento | Quando Dispara | Caso de Uso |
|--------|----------------|-------------|
| `PreToolUse` | Antes da execução da ferramenta | Bloquear edições na main, validar comandos |
| `PostToolUse` | Após a ferramenta completar | Auto-formatar, executar testes, lint |
| `UserPromptSubmit` | Usuário envia um prompt | Adicionar contexto, sugerir skills |
| `Stop` | Agent termina | Decidir se o Claude deve continuar |

#### Formato de Resposta do Hook

```json
{
  "block": true,           // Bloqueia a ação (apenas PreToolUse)
  "message": "Motivo",     // Mensagem para mostrar ao usuário
  "feedback": "Info",      // Feedback não-bloqueante
  "suppressOutput": true,  // Oculta a saída do comando
  "continue": false        // Se deve continuar
}
```

#### Códigos de Saída
- `0` — Sucesso
- `2` — Erro bloqueante (apenas PreToolUse, bloqueia a ferramenta)
- Outros — Erro não-bloqueante

---

### Servidores MCP - Integrações Externas

Servidores MCP (Model Context Protocol) permitem que o Claude Code se conecte a ferramentas externas como JIRA, GitHub, Slack, bancos de dados e muito mais. É assim que você habilita fluxos como "leia um ticket, implemente-o e atualize o status do ticket."

**Localização:** `.mcp.json` (raiz do projeto, commitado no git para compartilhamento com a equipe)

**📄 Exemplo:** [.mcp.json](.mcp.json)

#### Como o MCP Funciona

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Claude Code   │────▶│  Servidor MCP   │────▶│   API Externa   │
│                 │◀────│  (bridge local) │◀────│  (JIRA, GitHub) │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

Servidores MCP rodam localmente e fornecem ao Claude ferramentas para interagir com serviços externos. Quando você configura um servidor MCP para JIRA, o Claude ganha ferramentas como `jira_get_issue`, `jira_update_issue`, `jira_create_issue`, etc.

#### Formato do .mcp.json

```json
{
  "mcpServers": {
    "nome-do-servidor": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-name"],
      "env": {
        "API_KEY": "${API_KEY}"
      }
    }
  }
}
```

**Campos:**

| Campo | Obrigatório | Descrição |
|-------|-------------|-----------|
| `type` | Sim | Tipo do servidor: `stdio` (processo local) ou `http` (remoto) |
| `command` | Para stdio | Executável a rodar (ex: `npx`, `python`) |
| `args` | Não | Argumentos de linha de comando |
| `env` | Não | Variáveis de ambiente (suporta expansão `${VAR}`) |
| `url` | Para http | URL do servidor remoto |
| `headers` | Para http | Headers HTTP para autenticação |

#### Exemplo: Integração com JIRA

```json
{
  "mcpServers": {
    "jira": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-jira"],
      "env": {
        "JIRA_HOST": "${JIRA_HOST}",
        "JIRA_EMAIL": "${JIRA_EMAIL}",
        "JIRA_API_TOKEN": "${JIRA_API_TOKEN}"
      }
    }
  }
}
```

**O que isso habilita:**
- Ler detalhes do ticket, critérios de aceite e comentários
- Atualizar status do ticket (A Fazer → Em Andamento → Em Review)
- Adicionar comentários com atualizações de progresso
- Criar novos tickets para bugs encontrados durante o desenvolvimento
- Vincular PRs a tickets

**Exemplo de fluxo com o [comando `/ticket`](.claude/commands/ticket.md):**
```
Você: /ticket PROJ-123

Claude:
1. Buscando PROJ-123 no JIRA...
   "Adicionar upload de avatar no perfil do usuário"

2. Lendo critérios de aceite...
   - Botão de upload na página de perfil
   - Suporte a JPG/PNG até 5MB
   - Mostrar estado de loading

3. Buscando arquivos relacionados no codebase...
   Encontrado: src/screens/Profile/ProfileScreen.tsx

4. Criando branch: cw/PROJ-123-avatar-upload

5. [Implementa a feature...]

6. Atualizando status do JIRA para "Em Review"
   Adicionando comentário: "PR #456 pronto para review"

7. Criando PR vinculado ao PROJ-123...
```

#### Configurações Comuns de Servidores MCP

**Rastreamento de Issues:**
```json
{
  "jira": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-jira"],
    "env": {
      "JIRA_HOST": "${JIRA_HOST}",
      "JIRA_EMAIL": "${JIRA_EMAIL}",
      "JIRA_API_TOKEN": "${JIRA_API_TOKEN}"
    }
  },
  "linear": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-linear"],
    "env": { "LINEAR_API_KEY": "${LINEAR_API_KEY}" }
  }
}
```

**Código e DevOps:**
```json
{
  "github": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-github"],
    "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
  },
  "sentry": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-sentry"],
    "env": {
      "SENTRY_AUTH_TOKEN": "${SENTRY_AUTH_TOKEN}",
      "SENTRY_ORG": "${SENTRY_ORG}"
    }
  }
}
```

**Comunicação:**
```json
{
  "slack": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-slack"],
    "env": {
      "SLACK_BOT_TOKEN": "${SLACK_BOT_TOKEN}",
      "SLACK_TEAM_ID": "${SLACK_TEAM_ID}"
    }
  }
}
```

**Bancos de Dados:**
```json
{
  "postgres": {
    "type": "stdio",
    "command": "npx",
    "args": ["-y", "@anthropic/mcp-postgres"],
    "env": { "DATABASE_URL": "${DATABASE_URL}" }
  }
}
```

#### Variáveis de Ambiente

Configurações MCP suportam expansão de variáveis:
- `${VAR}` — Expande para a variável de ambiente (falha se não definida)
- `${VAR:-padrão}` — Usa o valor padrão se VAR não estiver definida

Defina estas variáveis no seu perfil de shell ou arquivo `.env` (não faça commit de segredos!):
```bash
export JIRA_HOST="https://suaempresa.atlassian.net"
export JIRA_EMAIL="voce@empresa.com"
export JIRA_API_TOKEN="seu-api-token"
```

#### Configurações para MCP

Em `settings.json`, você pode aprovar automaticamente os servidores MCP:

```json
{
  "enableAllProjectMcpServers": true
}
```

Ou aprovar servidores específicos:
```json
{
  "enabledMcpjsonServers": ["jira", "github", "slack"]
}
```

---

### Servidores LSP - Inteligência de Código em Tempo Real

LSP (Language Server Protocol) dá ao Claude compreensão em tempo real do seu código — informações de tipos, erros, completions e navegação. Em vez de apenas ler texto, o Claude pode "enxergar" seu código da mesma forma que sua IDE enxerga.

**Por que isso importa:** Quando você edita TypeScript, o Claude sabe imediatamente se você introduziu um erro de tipo. Quando você referencia uma função, o Claude pode ir direto para a definição. Isso melhora drasticamente a qualidade do código gerado.

#### Habilitando LSP

O suporte a LSP é habilitado através de plugins em `settings.json`:

```json
{
  "enabledPlugins": {
    "typescript-lsp@claude-plugins-official": true,
    "pyright-lsp@claude-plugins-official": true
  }
}
```

#### O que o Claude Ganha com LSP

| Recurso | Descrição |
|---------|-----------|
| **Diagnósticos** | Erros e avisos em tempo real após cada edição |
| **Informações de Tipo** | Info de hover, assinaturas de funções, definições de tipo |
| **Navegação de Código** | Ir para definição, encontrar referências |
| **Completions** | Sugestões de símbolos baseadas em contexto |

#### Plugins LSP Disponíveis

| Plugin | Linguagem | Instale o Binário Antes |
|--------|-----------|------------------------|
| `typescript-lsp` | TypeScript/JavaScript | `npm install -g typescript-language-server typescript` |
| `pyright-lsp` | Python | `pip install pyright` |
| `rust-lsp` | Rust | `rustup component add rust-analyzer` |

#### Configuração Avançada de LSP

Para configurações avançadas, crie `.lsp.json`:

```json
{
  "typescript": {
    "command": "typescript-language-server",
    "args": ["--stdio"],
    "extensionToLanguage": {
      ".ts": "typescript",
      ".tsx": "typescriptreact"
    },
    "initializationOptions": {
      "preferences": {
        "quotePreference": "single"
      }
    }
  }
}
```

#### Solução de Problemas

Se o LSP não estiver funcionando:

1. **Verifique se o binário está instalado:**
   ```bash
   which typescript-language-server  # Deve retornar um caminho
   ```

2. **Habilite o log de depuração:**
   ```bash
   claude --enable-lsp-logging
   ```

3. **Verifique o status do plugin:**
   ```bash
   claude /plugin  # Veja a aba Errors
   ```

---

### Hooks de Avaliação de Skills

Uma das nossas automações mais poderosas é o **sistema de avaliação de skills**. Ele roda a cada envio de prompt e sugere inteligentemente quais skills o Claude deve ativar.

**📄 Arquivos:** [skill-eval.sh](.claude/hooks/skill-eval.sh) | [skill-eval.js](.claude/hooks/skill-eval.js) | [skill-rules.json](.claude/hooks/skill-rules.json)

#### Como Funciona

Quando você envia um prompt, o hook `UserPromptSubmit` aciona nosso motor de avaliação de skills:

1. **Análise do Prompt** — O motor analisa seu prompt em busca de:
   - **Palavras-chave**: Correspondência simples de palavras (`test`, `form`, `graphql`, `bug`)
   - **Padrões**: Correspondência com regex (`\btest(?:s|ing)?\b`, `\.stories\.`)
   - **Caminhos de Arquivo**: Extrai arquivos mencionados (`src/components/Button.tsx`)
   - **Intenção**: Detecta o que você está tentando fazer (`create.*test`, `fix.*bug`)

2. **Mapeamento de Diretórios** — Caminhos de arquivo são mapeados para skills relevantes:
   ```json
   {
     "src/components/core": "core-components",
     "src/graphql": "graphql-schema",
     ".github/workflows": "github-actions",
     "src/hooks": "react-ui-patterns"
   }
   ```

3. **Pontuação de Confiança** — Cada tipo de gatilho tem um valor em pontos:
   ```json
   {
     "keyword": 2,
     "keywordPattern": 3,
     "pathPattern": 4,
     "directoryMatch": 5,
     "intentPattern": 4
   }
   ```

4. **Sugestão de Skills** — Skills que superam o limiar de confiança são sugeridas com justificativa:
   ```
   ATIVAÇÃO DE SKILL NECESSÁRIA

   Caminhos de arquivo detectados: src/components/UserForm.tsx

   Skills correspondentes (classificadas por relevância):
   1. formik-patterns (confiança ALTA)
      Correspondência: palavra-chave "form", caminho "src/components/UserForm.tsx"
   2. react-ui-patterns (confiança MÉDIA)
      Correspondência: mapeamento de diretório, palavra-chave "component"
   ```

#### Configuração

As skills são definidas em [skill-rules.json](.claude/hooks/skill-rules.json):

```json
{
  "testing-patterns": {
    "description": "Padrões de teste Jest e fluxo TDD",
    "priority": 9,
    "triggers": {
      "keywords": ["test", "jest", "spec", "tdd", "mock"],
      "keywordPatterns": ["\\btest(?:s|ing)?\\b", "\\bspec\\b"],
      "pathPatterns": ["**/*.test.ts", "**/*.test.tsx"],
      "intentPatterns": [
        "(?:write|add|create|fix).*(?:test|spec)",
        "(?:test|spec).*(?:for|of|the)"
      ]
    },
    "excludePatterns": ["e2e", "maestro", "end-to-end"]
  }
}
```

#### Adicionando ao Seu Projeto

1. Copie os hooks para o seu projeto:
   ```bash
   cp -r .claude/hooks/ seu-projeto/.claude/hooks/
   ```

2. Adicione o hook ao seu `settings.json`:
   ```json
   {
     "hooks": {
       "UserPromptSubmit": [
         {
           "hooks": [
             {
               "type": "command",
               "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/skill-eval.sh",
               "timeout": 5
             }
           ]
         }
       ]
     }
   }
   ```

3. Personalize [skill-rules.json](.claude/hooks/skill-rules.json) com as skills e gatilhos do seu projeto.

---

### Skills - Conhecimento de Domínio

Skills são documentos markdown que ensinam ao Claude padrões e convenções específicos do projeto.

**Localização:** `.claude/skills/{nome-da-skill}/SKILL.md`

**📄 Exemplos:**
- [testing-patterns](.claude/skills/testing-patterns/SKILL.md) — TDD, funções factory, mocking
- [systematic-debugging](.claude/skills/systematic-debugging/SKILL.md) — Metodologia de debugging em quatro fases
- [react-ui-patterns](.claude/skills/react-ui-patterns/SKILL.md) — Estados de loading, erro e vazio
- [graphql-schema](.claude/skills/graphql-schema/SKILL.md) — Queries, mutations, codegen
- [core-components](.claude/skills/core-components/SKILL.md) — Design system, tokens
- [formik-patterns](.claude/skills/formik-patterns/SKILL.md) — Manipulação de formulários, validação

#### Campos do Frontmatter do SKILL.md

| Campo | Obrigatório | Tamanho Máx. | Descrição |
|-------|-------------|--------------|-----------|
| `name` | **Sim** | 64 chars | Letras minúsculas, números e hífens apenas. Deve corresponder ao nome do diretório. |
| `description` | **Sim** | 1024 chars | O que a skill faz e quando usá-la. O Claude usa isso para decidir quando aplicar a skill. |
| `allowed-tools` | Não | — | Lista de ferramentas separadas por vírgula que o Claude pode usar (ex: `Read, Grep, Bash(npm:*)`). |
| `model` | Não | — | Modelo específico a usar (ex: `claude-sonnet-4-20250514`). |

#### Formato do SKILL.md

```markdown
---
name: nome-da-skill
description: O que esta skill faz e quando usá-la. Inclua palavras-chave que os usuários mencionariam.
allowed-tools: Read, Grep, Glob
model: claude-sonnet-4-20250514
---

# Título da Skill

## Quando Usar
- Condição de gatilho 1
- Condição de gatilho 2

## Padrões Principais

### Nome do Padrão
```typescript
// Exemplo de código
```

## Anti-Padrões

### O que NÃO Fazer
```typescript
// Exemplo ruim
```

## Integração
- Skill relacionada: `outra-skill`
```

#### Melhores Práticas para Skills

1. **Mantenha o SKILL.md focado** — Menos de 500 linhas; coloque docs detalhados em arquivos separados referenciados
2. **Escreva descrições ricas em gatilhos** — O Claude usa correspondência semântica nas descrições para decidir quando aplicar skills
3. **Inclua exemplos** — Mostre tanto padrões bons quanto ruins com código
4. **Referencie outras skills** — Mostre como as skills trabalham juntas
5. **Use o nome exato do arquivo** — Deve ser `SKILL.md` (case-sensitive)

---

### Agents - Assistentes Especializados

Agents são assistentes de IA com propósitos focados e seus próprios prompts.

**Localização:** `.claude/agents/{nome-do-agent}.md`

**📄 Exemplos:**
- [code-reviewer.md](.claude/agents/code-reviewer.md) — Code review abrangente com checklist
- [github-workflow.md](.claude/agents/github-workflow.md) — Commits, branches, PRs

#### Formato do Agent

```markdown
---
name: code-reviewer
description: Revisa código quanto a qualidade, segurança e convenções. Use após escrever ou modificar código.
model: opus
---

# Prompt do Sistema do Agent

Você é um revisor de código sênior...

## Seu Processo
1. Execute `git diff` para ver as mudanças
2. Aplique o checklist de review
3. Forneça feedback

## Checklist
- [ ] Sem TypeScript `any`
- [ ] Tratamento de erros presente
- [ ] Testes incluídos
```

#### Campos de Configuração do Agent

| Campo | Obrigatório | Descrição |
|-------|-------------|-----------|
| `name` | Sim | Minúsculas com hífens |
| `description` | Sim | Quando/por que usar (máx. 1024 chars) |
| `model` | Não | `sonnet`, `opus` ou `haiku` |
| `tools` | Não | Lista de ferramentas separadas por vírgula |

---

### Commands - Slash Commands

Comandos customizados invocados com `/nome-do-comando`.

**Localização:** `.claude/commands/{nome-do-comando}.md`

**📄 Exemplos:**
- [onboard.md](.claude/commands/onboard.md) — Exploração profunda de tarefa
- [pr-review.md](.claude/commands/pr-review.md) — Fluxo de review de PR
- [pr-summary.md](.claude/commands/pr-summary.md) — Gera descrição de PR
- [code-quality.md](.claude/commands/code-quality.md) — Verificações de qualidade
- [docs-sync.md](.claude/commands/docs-sync.md) — Alinhamento de documentação

#### Formato do Command

```markdown
---
description: Breve descrição exibida na lista de comandos
allowed-tools: Bash(git:*), Read, Grep
---

# Instruções do Comando

Sua tarefa é: $ARGUMENTS

## Passos
1. Faça isso primeiro
2. Depois faça isso
```

#### Variáveis

- `$ARGUMENTS` — Todos os argumentos como string única
- `$1`, `$2`, `$3` — Argumentos posicionais individuais

#### Bash Inline

```markdown
Branch atual: !`git branch --show-current`
Commits recentes: !`git log --oneline -5`
```

---

## Workflows do GitHub Actions

Automatize code review, verificações de qualidade e manutenção com o Claude Code.

**📄 Exemplos:**
- [pr-claude-code-review.yml](.github/workflows/pr-claude-code-review.yml) — Review automático de PR
- [scheduled-claude-code-docs-sync.yml](.github/workflows/scheduled-claude-code-docs-sync.yml) — Sincronização mensal de docs
- [scheduled-claude-code-quality.yml](.github/workflows/scheduled-claude-code-quality.yml) — Review semanal de qualidade
- [scheduled-claude-code-dependency-audit.yml](.github/workflows/scheduled-claude-code-dependency-audit.yml) — Atualizações quinzenais de dependências

### Review de PR com Code Review

Faz review automático de PRs e responde a menções `@claude`.

```yaml
name: PR - Claude Code Review
on:
  pull_request:
    types: [opened, synchronize, reopened]
  issue_comment:
    types: [created]

jobs:
  review:
    if: |
      github.event_name == 'pull_request' ||
      (github.event_name == 'issue_comment' &&
       github.event.issue.pull_request &&
       contains(github.event.comment.body, '@claude'))
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@beta
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          model: claude-opus-4-5-20251101
          prompt: |
            Revise este PR usando os padrões de .claude/agents/code-reviewer.md.
            Execute `git diff origin/main...HEAD` para ver as mudanças.
```

### Workflows Agendados

| Workflow | Frequência | Propósito |
|----------|------------|-----------|
| [Qualidade de Código](.github/workflows/scheduled-claude-code-quality.yml) | Semanal (domingo) | Revisa diretórios aleatórios e corrige problemas automaticamente |
| [Sync de Docs](.github/workflows/scheduled-claude-code-docs-sync.yml) | Mensal (dia 1) | Garante que os docs estão alinhados com as mudanças de código |
| [Auditoria de Dependências](.github/workflows/scheduled-claude-code-dependency-audit.yml) | Quinzenal (dias 1 e 15) | Atualizações seguras de dependências com testes |

### Configuração Necessária

Adicione `ANTHROPIC_API_KEY` aos segredos do repositório:
- Settings → Secrets and variables → Actions → New repository secret

### Estimativa de Custos

| Workflow | Frequência | Custo Est. |
|----------|------------|-----------|
| Review de PR | Por PR | ~$0,05 - $0,50 |
| Sync de Docs | Mensal | ~$0,50 - $2,00 |
| Auditoria de Dependências | Quinzenal | ~$0,20 - $1,00 |
| Qualidade de Código | Semanal | ~$1,00 - $5,00 |

**Total mensal estimado:** ~$10 - $50 (dependendo do volume de PRs)

---

## Melhores Práticas

### 1. Comece com o CLAUDE.md

Seu `CLAUDE.md` é a base. Inclua:
- Visão geral da stack
- Comandos principais
- Regras críticas
- Estrutura de diretórios

### 2. Construa Skills Incrementalmente

Não tente documentar tudo de uma vez:
1. Comece com seus padrões mais comuns
2. Adicione skills conforme os problemas surgem
3. Mantenha cada skill focada em um domínio

### 3. Use Hooks para Automação

Deixe os hooks cuidarem das tarefas repetitivas:
- Auto-formatar ao salvar
- Executar testes quando arquivos de teste mudam
- Regenerar tipos quando schemas mudam
- Bloquear edições em branches protegidas

### 4. Crie Agents para Fluxos Complexos

Agents são ótimos para:
- Code review (com o checklist da sua equipe)
- Criação e gerenciamento de PRs
- Fluxos de debugging
- Onboarding em tarefas

### 5. Aproveite os GitHub Actions

Automatize a manutenção:
- Reviews de PR em cada PR
- Varreduras semanais de qualidade
- Alinhamento mensal de docs
- Atualizações de dependências

### 6. Versione Suas Configurações

Faça commit de tudo, exceto:
- `settings.local.json` (preferências pessoais)
- `CLAUDE.local.md` (notas pessoais)
- Credenciais específicas do usuário

---

## Exemplos Neste Repositório

| Arquivo | Descrição |
|---------|-----------|
| [CLAUDE.md](CLAUDE.md) | Exemplo de arquivo de memória do projeto |
| [.claude/settings.json](.claude/settings.json) | Configuração completa de hooks |
| [.claude/settings.md](.claude/settings.md) | Documentação de hooks legível por humanos |
| [.mcp.json](.mcp.json) | Configuração de servidores MCP (JIRA, GitHub, Slack, etc.) |
| **Agents** | |
| [.claude/agents/code-reviewer.md](.claude/agents/code-reviewer.md) | Agent abrangente de code review |
| [.claude/agents/github-workflow.md](.claude/agents/github-workflow.md) | Agent de fluxo Git |
| **Commands** | |
| [.claude/commands/onboard.md](.claude/commands/onboard.md) | Exploração profunda de tarefa |
| [.claude/commands/ticket.md](.claude/commands/ticket.md) | **Fluxo completo de ticket JIRA/Linear (ler → implementar → atualizar)** |
| [.claude/commands/pr-review.md](.claude/commands/pr-review.md) | Fluxo de review de PR |
| [.claude/commands/pr-summary.md](.claude/commands/pr-summary.md) | Geração de sumário de PR |
| [.claude/commands/code-quality.md](.claude/commands/code-quality.md) | Verificações de qualidade |
| [.claude/commands/docs-sync.md](.claude/commands/docs-sync.md) | Sync de documentação |
| **Hooks** | |
| [.claude/hooks/skill-eval.sh](.claude/hooks/skill-eval.sh) | Wrapper de avaliação de skills |
| [.claude/hooks/skill-eval.js](.claude/hooks/skill-eval.js) | Motor de correspondência de skills em Node.js |
| [.claude/hooks/skill-rules.json](.claude/hooks/skill-rules.json) | Regras de correspondência por padrões |
| **Skills** | |
| [.claude/skills/testing-patterns/SKILL.md](.claude/skills/testing-patterns/SKILL.md) | TDD, funções factory, mocking |
| [.claude/skills/systematic-debugging/SKILL.md](.claude/skills/systematic-debugging/SKILL.md) | Debugging em quatro fases |
| [.claude/skills/react-ui-patterns/SKILL.md](.claude/skills/react-ui-patterns/SKILL.md) | Estados de loading/erro/vazio |
| [.claude/skills/graphql-schema/SKILL.md](.claude/skills/graphql-schema/SKILL.md) | Queries, mutations, codegen |
| [.claude/skills/core-components/SKILL.md](.claude/skills/core-components/SKILL.md) | Design system, tokens |
| [.claude/skills/formik-patterns/SKILL.md](.claude/skills/formik-patterns/SKILL.md) | Manipulação de formulários, validação |
| **GitHub Workflows** | |
| [.github/workflows/pr-claude-code-review.yml](.github/workflows/pr-claude-code-review.yml) | Review automático de PR |
| [.github/workflows/scheduled-claude-code-docs-sync.yml](.github/workflows/scheduled-claude-code-docs-sync.yml) | Sync mensal de docs |
| [.github/workflows/scheduled-claude-code-quality.yml](.github/workflows/scheduled-claude-code-quality.yml) | Review semanal de qualidade |
| [.github/workflows/scheduled-claude-code-dependency-audit.yml](.github/workflows/scheduled-claude-code-dependency-audit.yml) | Auditoria quinzenal de dependências |

---

## Saiba Mais

- [Documentação do Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Code Action](https://github.com/anthropics/claude-code-action) — GitHub Action
- [Anthropic API](https://docs.anthropic.com/en/api)

---

## Licença

Baseado em claude-code-showcase por ChrisWiles
MIT License — https://github.com/ChrisWiles/claude-code-showcase
