---
description: Trabalhar em um ticket JIRA/Linear do início ao fim
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(git:*), Bash(gh:*), Bash(npm:*), mcp__jira__*, mcp__github__*, mcp__linear__*
---

# Fluxo de Ticket

Trabalhe no ticket: $ARGUMENTS

## Instruções

### 1. Leia o Ticket

Primeiro, busque e entenda o ticket:

```
Use as ferramentas MCP do JIRA/Linear para:
- Obter detalhes do ticket (título, descrição, critérios de aceite)
- Verificar tickets ou epics vinculados
- Revisar comentários ou anexos
```

Resuma:
- O que precisa ser feito
- Critérios de aceite
- Bloqueadores ou dependências

### 2. Explore o Codebase

Antes de codificar:
- Busque por código relacionado
- Entenda a implementação atual
- Identifique os arquivos que precisam de mudanças

### 3. Crie uma Branch

```bash
git checkout -b {iniciais}/{id-do-ticket}-{breve-descrição}
```

### 4. Implemente as Mudanças

- Siga os padrões do projeto (verifique as skills relevantes)
- Escreva os testes primeiro (TDD)
- Faça commits incrementais

### 5. Atualize o Ticket

Conforme trabalha:
- Adicione comentários com atualizações de progresso
- Atualize o status (Em Andamento → Em Review)
- Registre bloqueadores ou dúvidas

### 6. Crie o PR e Vincule

Quando pronto:
- Crie o PR com `gh pr create`
- Vincule o PR ao ticket
- Adicione o ID do ticket ao título do PR: `feat(PROJ-123): descrição`

### 7. Se Encontrar um Bug

Se descobrir um bug não relacionado durante o trabalho:
1. Crie um novo ticket com os detalhes
2. Vincule-o ao ticket atual se relacionado
3. Mencione na descrição do PR
4. Continue com a tarefa original

## Exemplo de Fluxo

```
Eu: /ticket PROJ-123

Claude:
1. Buscando PROJ-123 no JIRA...
   Título: Adicionar upload de avatar no perfil do usuário
   Descrição: Usuários devem poder fazer upload de uma foto de perfil...
   Critérios de Aceite:
   - [ ] Botão de upload na página de perfil
   - [ ] Suporte a JPG/PNG até 5MB
   - [ ] Mostrar estado de loading durante o upload

2. Buscando código relacionado a perfil no codebase...
   Encontrado: src/screens/Profile/ProfileScreen.tsx
   Encontrado: src/components/Avatar/Avatar.tsx

3. Criando branch: cw/PROJ-123-avatar-upload

4. [Implementa a feature com abordagem TDD]

5. Atualizando status do JIRA para "Em Review"...
   Adicionando comentário: "Implementação completa, PR pronto para review"

6. Criando PR e vinculando ao PROJ-123...
   PR #456 criado: feat(PROJ-123): add avatar upload to profile
```
