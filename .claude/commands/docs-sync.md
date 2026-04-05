---
description: Verificar se a documentação está sincronizada com o código
allowed-tools: Read, Glob, Grep, Bash(git:*)
---

# Sincronização de Documentação

Verifique se a documentação está de acordo com o estado atual do código.

## Instruções

1. **Encontre mudanças recentes no código**:
   ```bash
   git log --since="30 days ago" --name-only --pretty=format: -- "*.ts" "*.tsx" | sort -u
   ```

2. **Encontre a documentação relacionada**:
   - Pesquise em `/docs/` por arquivos que mencionam o código alterado
   - Verifique arquivos README próximos ao código alterado
   - Procure comentários TSDoc nos arquivos alterados

3. **Verifique a precisão da documentação**:
   - Os exemplos de código ainda funcionam?
   - As assinaturas de API estão corretas?
   - Os tipos de props estão atualizados?

4. **Reporte apenas problemas reais**:
   - A documentação é um documento vivo
   - Marque apenas o que está ERRADO, não o que está faltando
   - Não sugira documentação por documentação

5. **Produza um checklist** da documentação que precisa ser atualizada
