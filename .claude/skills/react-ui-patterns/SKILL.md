---
name: react-ui-patterns
description: Padrões modernos de UI React para estados de loading, tratamento de erros e busca de dados. Use ao construir componentes de UI, tratar dados assíncronos ou gerenciar estados de UI.
---

# Padrões de UI React

## Princípios Fundamentais

1. **Nunca mostre UI desatualizada** — Spinners de loading apenas quando realmente está carregando
2. **Sempre exiba erros** — Os usuários precisam saber quando algo falha
3. **Atualizações otimistas** — Faça a UI parecer instantânea
4. **Divulgação progressiva** — Mostre o conteúdo conforme fica disponível
5. **Degradação graciosa** — Dados parciais são melhores que nenhum dado

## Padrões de Estado de Loading

### A Regra de Ouro

**Mostre o indicador de loading APENAS quando não há dados para exibir.**

```typescript
// CORRETO - Mostra loading apenas quando não há dados
const { data, loading, error } = useGetItemsQuery();

if (error) return <ErrorState error={error} onRetry={refetch} />;
if (loading && !data) return <LoadingState />;
if (!data?.items.length) return <EmptyState />;

return <ItemList items={data.items} />;
```

```typescript
// ERRADO - Mostra spinner mesmo quando temos dados em cache
if (loading) return <LoadingState />; // Pisca ao refetch!
```

### Árvore de Decisão para Estado de Loading

```
Há um erro?
  → Sim: Mostrar estado de erro com opção de retry
  → Não: Continuar

Está carregando E não temos dados?
  → Sim: Mostrar indicador de loading (spinner/skeleton)
  → Não: Continuar

Temos dados?
  → Sim, com itens: Mostrar os dados
  → Sim, mas vazio: Mostrar estado vazio
  → Não: Mostrar loading (fallback)
```

### Skeleton vs Spinner

| Use Skeleton Quando | Use Spinner Quando |
|--------------------|--------------------|
| Formato do conteúdo é conhecido | Formato do conteúdo é desconhecido |
| Layouts de lista/card | Ações em modal |
| Carregamento inicial da página | Submissões de botão |
| Placeholders de conteúdo | Operações inline |

## Padrões de Tratamento de Erros

### A Hierarquia de Tratamento de Erros

```
1. Erro inline (nível de campo) → Erros de validação de formulário
2. Notificação toast → Erros recuperáveis, usuário pode tentar novamente
3. Banner de erro → Erros no nível da página, dados ainda parcialmente utilizáveis
4. Tela de erro completa → Irrecuperável, requer ação do usuário
```

### Sempre Mostre Erros

**CRÍTICO: Nunca engula erros silenciosamente.**

```typescript
// CORRETO - Erro sempre exibido ao usuário
const [createItem, { loading }] = useCreateItemMutation({
  onCompleted: () => {
    toast.success({ title: 'Item criado' });
  },
  onError: (error) => {
    console.error('createItem failed:', error);
    toast.error({ title: 'Falha ao criar item' });
  },
});

// ERRADO - Erro capturado silenciosamente, usuário não sabe
const [createItem] = useCreateItemMutation({
  onError: (error) => {
    console.error(error); // Usuário não vê nada!
  },
});
```

### Padrão de Componente de Estado de Erro

```typescript
interface ErrorStateProps {
  error: Error;
  onRetry?: () => void;
  title?: string;
}

const ErrorState = ({ error, onRetry, title }: ErrorStateProps) => (
  <div className="error-state">
    <Icon name="exclamation-circle" />
    <h3>{title ?? 'Algo deu errado'}</h3>
    <p>{error.message}</p>
    {onRetry && (
      <Button onClick={onRetry}>Tentar Novamente</Button>
    )}
  </div>
);
```

## Padrões de Estado do Botão

### Estado de Loading do Botão

```tsx
<Button
  onClick={handleSubmit}
  isLoading={isSubmitting}
  disabled={!isValid || isSubmitting}
>
  Enviar
</Button>
```

### Desabilitar Durante Operações

**CRÍTICO: Sempre desabilite gatilhos durante operações assíncronas.**

```tsx
// CORRETO - Botão desabilitado enquanto carregando
<Button
  disabled={isSubmitting}
  isLoading={isSubmitting}
  onClick={handleSubmit}
>
  Enviar
</Button>

// ERRADO - Usuário pode tocar várias vezes
<Button onClick={handleSubmit}>
  {isSubmitting ? 'Enviando...' : 'Enviar'}
</Button>
```

## Estados Vazios

### Requisitos de Estado Vazio

Toda lista/coleção DEVE ter um estado vazio:

```tsx
// ERRADO - Sem estado vazio
return <FlatList data={items} />;

// CORRETO - Estado vazio explícito
return (
  <FlatList
    data={items}
    ListEmptyComponent={<EmptyState />}
  />
);
```

### Estados Vazios Contextuais

```tsx
// Busca sem resultados
<EmptyState
  icon="search"
  title="Nenhum resultado encontrado"
  description="Tente termos de busca diferentes"
/>

// Lista sem itens ainda
<EmptyState
  icon="plus-circle"
  title="Nenhum item ainda"
  description="Crie seu primeiro item"
  action={{ label: 'Criar Item', onClick: handleCreate }}
/>
```

## Padrão de Submissão de Formulário

```tsx
const MyForm = () => {
  const [submit, { loading }] = useSubmitMutation({
    onCompleted: handleSuccess,
    onError: handleError,
  });

  const handleSubmit = async () => {
    if (!isValid) {
      toast.error({ title: 'Por favor corrija os erros' });
      return;
    }
    await submit({ variables: { input: values } });
  };

  return (
    <form>
      <Input
        value={values.name}
        onChange={handleChange('name')}
        error={touched.name ? errors.name : undefined}
      />
      <Button
        type="submit"
        onClick={handleSubmit}
        disabled={!isValid || loading}
        isLoading={loading}
      >
        Enviar
      </Button>
    </form>
  );
};
```

## Anti-Padrões

### Estados de Loading

```typescript
// ERRADO - Spinner quando dados existem (causa flash)
if (loading) return <Spinner />;

// CORRETO - Mostra loading apenas sem dados
if (loading && !data) return <Spinner />;
```

### Tratamento de Erros

```typescript
// ERRADO - Erro engolido
try {
  await mutation();
} catch (e) {
  console.log(e); // Usuário não sabe de nada!
}

// CORRETO - Erro exibido
onError: (error) => {
  console.error('operation failed:', error);
  toast.error({ title: 'Operação falhou' });
}
```

### Estados do Botão

```typescript
// ERRADO - Botão não desabilitado durante submissão
<Button onClick={submit}>Enviar</Button>

// CORRETO - Desabilitado e mostra loading
<Button onClick={submit} disabled={loading} isLoading={loading}>
  Enviar
</Button>
```

## Checklist

Antes de finalizar qualquer componente de UI:

**Estados de UI:**
- [ ] Estado de erro tratado e mostrado ao usuário
- [ ] Estado de loading mostrado apenas quando não há dados
- [ ] Estado vazio fornecido para coleções
- [ ] Botões desabilitados durante operações assíncronas
- [ ] Botões mostram indicador de loading quando apropriado

**Dados e Mutações:**
- [ ] Mutações têm handler onError
- [ ] Todas as ações do usuário têm feedback (toast/visual)

## Integração com Outras Skills

- **graphql-schema**: Use padrões de mutation com tratamento de erro adequado
- **testing-patterns**: Teste todos os estados de UI (loading, erro, vazio, sucesso)
- **formik-patterns**: Aplique padrões de submissão de formulário
