---
name: systematic-debugging
description: Metodologia de debugging em quatro fases com análise de causa raiz. Use ao investigar bugs, corrigir falhas em testes ou depurar comportamentos inesperados. Enfatiza: NENHUMA CORREÇÃO SEM CAUSA RAIZ PRIMEIRO.
---

# Debugging Sistemático

## Princípio Fundamental

**NENHUMA CORREÇÃO SEM INVESTIGAÇÃO DA CAUSA RAIZ PRIMEIRO.**

Nunca aplique correções focadas em sintomas que mascaram problemas subjacentes. Entenda POR QUE algo falha antes de tentar corrigi-lo.

## O Framework de Quatro Fases

### Fase 1: Investigação da Causa Raiz

Antes de tocar qualquer código:

1. **Leia as mensagens de erro completamente** — Cada palavra importa
2. **Reproduza o problema de forma consistente** — Se não conseguir reproduzir, não conseguirá verificar a correção
3. **Examine mudanças recentes** — O que mudou antes de começar a falhar?
4. **Colete evidências de diagnóstico** — Logs, stack traces, dumps de estado
5. **Trace o fluxo de dados** — Siga a cadeia de chamadas para encontrar onde os valores ruins se originam

**Técnica de Rastreamento da Causa Raiz:**
```
1. Observe o sintoma - Onde o erro se manifesta?
2. Encontre a causa imediata - Qual código produz diretamente o erro?
3. Pergunte "O que chamou isso?" - Mapeie a cadeia de chamadas para cima
4. Continue rastreando - Siga os dados inválidos de volta pelo stack
5. Encontre o gatilho original - Onde o problema realmente começou?
```

**Princípio-chave:** Nunca corrija problemas apenas onde os erros aparecem — sempre rastreie até o gatilho original.

### Fase 2: Análise de Padrões

1. **Localize exemplos funcionando** — Encontre código similar que funciona corretamente
2. **Compare as implementações completamente** — Não apenas dê uma olhada rápida
3. **Identifique as diferenças** — O que é diferente entre o funcionando e o quebrado?
4. **Entenda as dependências** — Do que esse código depende?

### Fase 3: Hipótese e Teste

Aplique o método científico:

1. **Formule UMA hipótese clara** — "O erro ocorre porque X"
2. **Projete um teste mínimo** — Mude UMA variável de cada vez
3. **Preveja o resultado** — O que deveria acontecer se a hipótese estiver correta?
4. **Execute o teste** — Rode e observe
5. **Verifique os resultados** — Comportou-se como previsto?
6. **Itere ou prossiga** — Refine a hipótese se errada, implemente se correta

### Fase 4: Implementação

1. **Crie um caso de teste com falha** — Captura o comportamento do bug
2. **Implemente uma única correção** — Trate a causa raiz, não os sintomas
3. **Verifique se o teste passa** — Confirma que a correção funciona
4. **Execute o suite completo de testes** — Garanta que não há regressões
5. **Se a correção falhar, PARE** — Reavalie a hipótese

**Regra crítica:** Se TRÊS ou mais correções consecutivas falharem, PARE. Isso sinaliza problemas arquiteturais que requerem discussão, não mais patches.

## Sinais de Alerta — Violações de Processo

Pare imediatamente se se pegar pensando:

- "Correção rápida por enquanto, investigo depois"
- "Mais uma tentativa de correção" (após múltiplas falhas)
- "Isso deveria funcionar" (sem entender por quê)
- "Deixa eu tentar..." (sem hipótese)
- "Funciona na minha máquina" (sem investigar a diferença)

## Sinais de Problemas Mais Profundos

**Correções consecutivas revelando novos problemas em áreas diferentes** indica problemas arquiteturais:

- Pare de aplicar patches
- Documente o que encontrou
- Discuta com a equipe antes de prosseguir
- Considere se o design precisa ser repensado

## Cenários Comuns de Debugging

### Falhas em Testes

```
1. Leia a mensagem de erro COMPLETA e o stack trace
2. Identifique qual assertion falhou e por quê
3. Verifique o setup do teste — o ambiente está correto?
4. Verifique os dados do teste — mocks/fixtures estão corretos?
5. Rastreie até a fonte do valor inesperado
```

### Erros em Runtime

```
1. Capture o stack trace completo
2. Identifique a linha que lança a exceção
3. Verifique quais valores estão undefined/null
4. Rastreie de volta para encontrar onde o valor ruim se originou
5. Adicione validação na fonte
```

### "Funcionava antes"

```
1. Use git bisect para encontrar o commit que quebrou
2. Compare a mudança com a versão anterior funcionando
3. Identifique qual premissa mudou
4. Corrija na fonte da violação da premissa
```

### Falhas Intermitentes

```
1. Procure por condições de corrida
2. Verifique estado mutável compartilhado
3. Examine a ordenação de operações assíncronas
4. Procure por dependências de timing
5. Adicione waits determinísticos ou sincronização adequada
```

## Checklist de Debugging

Antes de declarar que um bug foi corrigido:

- [ ] Causa raiz identificada e documentada
- [ ] Hipótese formada e testada
- [ ] Correção trata a causa raiz, não os sintomas
- [ ] Caso de teste com falha criado que reproduz o bug
- [ ] Teste agora passa com a correção
- [ ] Suite completo de testes passa
- [ ] Nenhuma racionalização de "correção rápida" usada
- [ ] Correção é mínima e focada

## Métricas de Sucesso

O debugging sistemático alcança ~95% de taxa de correção na primeira tentativa vs ~40% com abordagens ad-hoc.

Sinais de que você está fazendo certo:
- Correções não criam novos bugs
- Você consegue explicar POR QUE o bug ocorreu
- Bugs similares não recorrem
- O código está melhor após a correção, não apenas "funcionando"

## Integração com Outras Skills

- **testing-patterns**: Crie um teste que reproduza o bug antes de corrigir
