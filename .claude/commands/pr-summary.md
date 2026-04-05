---
description: Gerar um sumário para as mudanças da branch atual
allowed-tools: Bash(git:*)
---

# Sumário de PR

Gere um sumário de pull request para a branch atual.

## Instruções

1. **Analise as mudanças**:
   ```bash
   git log main..HEAD --oneline
   git diff main...HEAD --stat
   ```

2. **Gere o sumário** com:
   - Breve descrição do que mudou
   - Lista de arquivos modificados
   - Breaking changes (se houver)
   - Notas de teste

3. **Formate como corpo do PR**:
   ```markdown
   ## Sumário
   [1-3 bullets descrevendo as mudanças]

   ## Mudanças
   - [Lista de mudanças significativas]

   ## Plano de Teste
   - [ ] [Itens do checklist de teste]
   ```
