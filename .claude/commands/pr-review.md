---
description: Revisar um pull request usando os padrões do projeto
allowed-tools: Read, Glob, Grep, Bash(git:*), Bash(gh:*)
---

# Review de PR

Revise o pull request: $ARGUMENTS

## Instruções

1. **Obtenha informações do PR**:
   - Execute `gh pr view $ARGUMENTS` para obter os detalhes do PR
   - Execute `gh pr diff $ARGUMENTS` para ver as mudanças

2. **Leia os padrões de review**:
   - Leia `.claude/agents/code-reviewer.md` para o checklist de review

3. **Aplique o checklist** a todos os arquivos alterados:
   - Conformidade com TypeScript strict mode
   - Padrões de tratamento de erros
   - Estados de loading/erro/vazio
   - Cobertura de testes
   - Atualizações de documentação

4. **Forneça feedback estruturado**:
   - **Crítico**: Deve corrigir antes do merge
   - **Aviso**: Deveria corrigir
   - **Sugestão**: Seria bom ter

5. **Poste comentários de review** usando `gh pr comment`
