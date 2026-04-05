# Documentação de Configurações do Claude Code

## Variáveis de Ambiente

- `INSIDE_CLAUDE_CODE`: "1" — Indica que o código está rodando dentro do Claude Code
- `BASH_DEFAULT_TIMEOUT_MS`: Timeout padrão para comandos bash (7 minutos)
- `BASH_MAX_TIMEOUT_MS`: Timeout máximo para comandos bash

## Hooks

### UserPromptSubmit

- **Avaliação de Skills**: Analisa prompts e sugere skills relevantes
  - **Script**: `.claude/hooks/skill-eval.sh`
  - **Comportamento**: Faz correspondência de palavras-chave, caminhos de arquivo e padrões para sugerir skills

### PreToolUse

- **Proteção da Branch Main**: Previne edições na branch main (timeout de 5s)
  - **Gatilhos**: Antes de editar arquivos com as ferramentas Edit, MultiEdit ou Write
  - **Comportamento**: Bloqueia edições de arquivo quando na branch main, sugere criar uma branch de feature

### PostToolUse

1. **Formatação de Código**: Auto-formata arquivos JS/TS (timeout de 30s)
   - **Gatilhos**: Após editar arquivos `.js`, `.jsx`, `.ts`, `.tsx`
   - **Comando**: `npx prettier --write` (ou Biome)
   - **Comportamento**: Formata o código, mostra feedback se houver erros

2. **NPM Install**: Auto-instala dependências após mudanças no package.json (timeout de 60s)
   - **Gatilhos**: Após editar arquivos `package.json`
   - **Comando**: `npm install`
   - **Comportamento**: Instala dependências, falha a edição se a instalação falhar

3. **Executor de Testes**: Roda testes após mudanças em arquivos de teste (timeout de 90s)
   - **Gatilhos**: Após editar arquivos `.test.js`, `.test.jsx`, `.test.ts`, `.test.tsx`
   - **Comando**: `npm test -- --findRelatedTests <file> --passWithNoTests`
   - **Comportamento**: Executa testes relacionados, mostra resultados, não-bloqueante

4. **Verificação TypeScript**: Verifica tipos em arquivos TS/TSX (timeout de 30s)
   - **Gatilhos**: Após editar arquivos `.ts`, `.tsx`
   - **Comando**: `npx tsc --noEmit`
   - **Comportamento**: Mostra apenas os primeiros erros, não-bloqueante

## Formato de Resposta do Hook

```json
{
  "feedback": "Mensagem a mostrar",
  "suppressOutput": true,
  "block": true,
  "continue": false
}
```

## Variáveis de Ambiente nos Hooks

- `$CLAUDE_TOOL_INPUT_FILE_PATH`: Arquivo sendo editado
- `$CLAUDE_TOOL_NAME`: Ferramenta sendo usada
- `$CLAUDE_PROJECT_DIR`: Diretório raiz do projeto

## Códigos de Saída

- `0`: Sucesso
- `1`: Erro não-bloqueante (mostra feedback)
- `2`: Erro bloqueante (apenas PreToolUse — bloqueia a ação)
