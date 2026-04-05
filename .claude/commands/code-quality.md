---
description: Executar verificações de qualidade de código em um diretório
allowed-tools: Read, Glob, Grep, Bash(npm:*), Bash(npx:*)
---

# Review de Qualidade de Código

Revise a qualidade do código em: $ARGUMENTS

## Instruções

1. **Identifique os arquivos para revisar**:
   - Encontre todos os arquivos `.ts` e `.tsx` no diretório
   - Exclua arquivos de teste e arquivos gerados

2. **Execute verificações automatizadas**:
   ```bash
   npm run lint -- $ARGUMENTS
   npm run typecheck
   ```

3. **Checklist de revisão manual**:
   - [ ] Sem tipos `any` do TypeScript
   - [ ] Tratamento de erros adequado
   - [ ] Estados de loading tratados corretamente
   - [ ] Estados vazios para listas
   - [ ] Mutações têm handlers de onError
   - [ ] Botões desabilitados durante operações assíncronas

4. **Reporte os achados** organizados por severidade:
   - Crítico (deve corrigir)
   - Aviso (deveria corrigir)
   - Sugestão (poderia melhorar)
