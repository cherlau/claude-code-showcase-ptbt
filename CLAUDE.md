# Nome do Projeto

> Este é um exemplo de arquivo CLAUDE.md mostrando como configurar o Claude Code para o seu projeto.

## Informações Rápidas

- **Stack**: React, TypeScript, Node.js
- **Comando de Teste**: `npm test`
- **Comando de Lint**: `npm run lint`
- **Comando de Build**: `npm run build`

## Diretórios Principais

- `src/components/` - Componentes React
- `src/hooks/` - Hooks React customizados
- `src/utils/` - Funções utilitárias
- `src/api/` - Código do cliente de API
- `tests/` - Arquivos de teste

## Estilo de Código

- TypeScript no modo strict habilitado
- Prefira `interface` a `type` (exceto unions/intersections)
- Sem `any` — use `unknown`
- Use early returns, evite condicionais aninhados
- Prefira composição a herança

## Convenções Git

- **Nomeação de branch**: `{iniciais}/{descrição}` (ex: `jd/fix-login`)
- **Formato de commit**: Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- **Títulos de PR**: Mesmo formato dos commits

## Regras Críticas

### Tratamento de Erros
- NUNCA engula erros silenciosamente
- Sempre mostre feedback ao usuário em caso de erro
- Registre erros para depuração

### Estados de UI
- Trate sempre: loading, erro, vazio, sucesso
- Mostre loading APENAS quando não houver dados
- Toda lista precisa de um estado vazio

### Mutações
- Desabilite botões durante operações assíncronas
- Mostre indicador de loading nos botões
- Sempre tenha handler de onError com feedback ao usuário

## Testes

- Escreva o teste com falha primeiro (TDD)
- Use o padrão factory: `getMockX(overrides)`
- Teste comportamento, não implementação
- Execute os testes antes de fazer commit

## Ativação de Skills

Antes de implementar QUALQUER tarefa, verifique se alguma skill se aplica:

- Criando testes → skill `testing-patterns`
- Construindo formulários → skill `formik-patterns`
- Operações GraphQL → skill `graphql-schema`
- Depurando problemas → skill `systematic-debugging`
- Componentes de UI → skill `react-ui-patterns`

## Comandos Comuns

```bash
# Desenvolvimento
npm run dev          # Inicia servidor de desenvolvimento
npm test             # Executa os testes
npm run lint         # Executa o linter
npm run typecheck    # Verifica os tipos

# Git
npm run commit       # Commit interativo
gh pr create         # Cria PR
```
