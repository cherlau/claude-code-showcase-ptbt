# Skills do Claude Code

Este diretório contém skills específicas do projeto que fornecem ao Claude conhecimento de domínio e melhores práticas para este codebase.

## Skills por Categoria

### Qualidade e Padrões de Código
| Skill | Descrição |
|-------|-----------|
| [testing-patterns](./testing-patterns/SKILL.md) | Testes Jest, funções factory, estratégias de mocking, fluxo TDD |
| [systematic-debugging](./systematic-debugging/SKILL.md) | Metodologia de debugging em quatro fases, análise de causa raiz |

### React e UI
| Skill | Descrição |
|-------|-----------|
| [react-ui-patterns](./react-ui-patterns/SKILL.md) | Padrões React, estados de loading, tratamento de erros, hooks GraphQL |
| [core-components](./core-components/SKILL.md) | Componentes do design system, tokens, biblioteca de componentes |
| [formik-patterns](./formik-patterns/SKILL.md) | Manipulação de formulários, validação, padrões de submissão |

### Dados e API
| Skill | Descrição |
|-------|-----------|
| [graphql-schema](./graphql-schema/SKILL.md) | Queries, mutations e geração de código GraphQL |

## Combinações de Skills para Tarefas Comuns

### Construindo uma Nova Feature
1. **react-ui-patterns** — Estados de loading/erro/vazio
2. **graphql-schema** — Criar queries/mutations
3. **core-components** — Implementação da UI
4. **testing-patterns** — Escrever testes (TDD)

### Construindo um Formulário
1. **formik-patterns** — Estrutura e validação do formulário
2. **graphql-schema** — Mutation para submissão
3. **react-ui-patterns** — Tratamento de loading/erro

### Depurando um Problema
1. **systematic-debugging** — Análise de causa raiz
2. **testing-patterns** — Escrever teste com falha primeiro

## Como as Skills Funcionam

As skills são invocadas automaticamente quando o Claude reconhece contexto relevante. Cada skill fornece:

- **Quando Usar** — Condições de gatilho
- **Padrões Principais** — Melhores práticas e exemplos
- **Anti-Padrões** — O que evitar
- **Integração** — Como as skills se conectam

## Adicionando Novas Skills

1. Crie o diretório: `.claude/skills/nome-da-skill/`
2. Adicione `SKILL.md` (case-sensitive) com frontmatter YAML:
   ```yaml
   ---
   # Campos obrigatórios
   name: nome-da-skill              # Minúsculas, hífens, máx. 64 chars
   description: O que faz e quando usar. Inclua palavras-chave de gatilho.  # Máx. 1024 chars

   # Campos opcionais
   allowed-tools: Read, Grep, Glob    # Restringe ferramentas disponíveis
   model: claude-sonnet-4-20250514    # Modelo específico a usar
   ---
   ```
3. Inclua as seções padrão: Quando Usar, Padrões Principais, Anti-Padrões, Integração
4. Adicione a este README
5. Adicione gatilhos em `.claude/hooks/skill-rules.json`

**Importante:** O campo `description` é crítico — o Claude usa correspondência semântica nele para decidir quando aplicar a skill. Inclua palavras-chave que os usuários mencionariam naturalmente.

## Manutenção

- Atualize as skills quando os padrões mudarem
- Remova informações desatualizadas
- Adicione novos padrões conforme surgem
- Mantenha os exemplos atualizados com o codebase
