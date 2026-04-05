---
name: graphql-schema
description: Queries, mutations e padrões de geração de código GraphQL. Use ao criar operações GraphQL, trabalhar com Apollo Client ou gerar tipos.
---

# Padrões de Schema GraphQL

## Regras Principais

1. **NUNCA use literais `gql` inline** — Crie arquivos `.gql`
2. **SEMPRE execute codegen** após criar/modificar arquivos `.gql`
3. **SEMPRE adicione handler `onError`** a mutações
4. **Use hooks gerados** — Nunca escreva hooks Apollo brutos

## Estrutura de Arquivos

```
src/
├── components/
│   └── ItemList/
│       ├── ItemList.tsx
│       ├── GetItems.gql           # Definição da query
│       └── GetItems.generated.ts  # Gerado automaticamente (não edite)
└── graphql/
    └── mutations/
        └── CreateItem.gql         # Mutations compartilhadas
```

## Criando uma Query

### Passo 1: Crie o arquivo .gql

```graphql
# src/components/ItemList/GetItems.gql
query GetItems($limit: Int, $offset: Int) {
  items(limit: $limit, offset: $offset) {
    id
    name
    description
    createdAt
  }
}
```

### Passo 2: Execute o codegen

```bash
npm run gql:typegen
```

### Passo 3: Importe e use o hook gerado

```typescript
import { useGetItemsQuery } from './GetItems.generated';

const ItemList = () => {
  const { data, loading, error, refetch } = useGetItemsQuery({
    variables: { limit: 20, offset: 0 },
  });

  if (error) return <ErrorState error={error} onRetry={refetch} />;
  if (loading && !data) return <LoadingSkeleton />;
  if (!data?.items.length) return <EmptyState />;

  return <List items={data.items} />;
};
```

## Criando uma Mutation

### Passo 1: Crie o arquivo .gql

```graphql
# src/graphql/mutations/CreateItem.gql
mutation CreateItem($input: CreateItemInput!) {
  createItem(input: $input) {
    id
    name
    description
  }
}
```

### Passo 2: Execute o codegen

```bash
npm run gql:typegen
```

### Passo 3: Use com tratamento de erro OBRIGATÓRIO

```typescript
import { useCreateItemMutation } from 'graphql/mutations/CreateItem.generated';

const CreateItemForm = () => {
  const [createItem, { loading }] = useCreateItemMutation({
    // Tratamento de sucesso
    onCompleted: (data) => {
      toast.success({ title: 'Item criado' });
      navigation.goBack();
    },
    // TRATAMENTO DE ERRO É OBRIGATÓRIO
    onError: (error) => {
      console.error('createItem failed:', error);
      toast.error({ title: 'Falha ao criar item' });
    },
    // Atualização do cache
    update: (cache, { data }) => {
      if (data?.createItem) {
        cache.modify({
          fields: {
            items: (existing = []) => [...existing, data.createItem],
          },
        });
      }
    },
  });

  return (
    <Button
      onPress={() => createItem({ variables: { input: formValues } })}
      isDisabled={!isValid || loading}
      isLoading={loading}
    >
      Criar
    </Button>
  );
};
```

## Requisitos de UI para Mutações

**CRÍTICO: Todo gatilho de mutation deve:**

1. **Estar desabilitado durante a mutation** — Prevenir duplo clique
2. **Mostrar estado de loading** — Feedback visual
3. **Ter handler onError** — Usuário sabe que falhou
4. **Mostrar feedback de sucesso** — Usuário sabe que funcionou

```typescript
// CORRETO - Padrão completo de mutation
const [submit, { loading }] = useSubmitMutation({
  onError: (error) => {
    console.error('submit failed:', error);
    toast.error({ title: 'Falha ao salvar' });
  },
  onCompleted: () => {
    toast.success({ title: 'Salvo' });
  },
});

<Button
  onPress={handleSubmit}
  isDisabled={!isValid || loading}
  isLoading={loading}
>
  Enviar
</Button>
```

## Opções de Query

### Fetch Policies

| Política | Usar Quando |
|----------|-------------|
| `cache-first` | Dados raramente mudam |
| `cache-and-network` | Quer rapidez + atualização (padrão) |
| `network-only` | Sempre precisa dos dados mais recentes |
| `no-cache` | Nunca cachear (raro) |

### Opções Comuns

```typescript
useGetItemsQuery({
  variables: { id: itemId },

  // Estratégia de fetch
  fetchPolicy: 'cache-and-network',

  // Re-renderiza em mudanças de status da rede
  notifyOnNetworkStatusChange: true,

  // Pula se condição não for atendida
  skip: !itemId,

  // Polling para atualizações
  pollInterval: 30000,
});
```

## Atualizações Otimistas

Para feedback instantâneo na UI:

```typescript
const [toggleFavorite] = useToggleFavoriteMutation({
  optimisticResponse: {
    toggleFavorite: {
      __typename: 'Item',
      id: itemId,
      isFavorite: !currentState,
    },
  },
  onError: (error) => {
    // Rollback acontece automaticamente
    console.error('toggleFavorite failed:', error);
    toast.error({ title: 'Falha ao atualizar' });
  },
});
```

### Quando NÃO Usar Atualizações Otimistas

- Operações que podem falhar na validação
- Operações com valores gerados pelo servidor
- Operações destrutivas (delete)
- Operações que afetam outros usuários

## Fragments

Para seleções de campos reutilizáveis:

```graphql
# src/graphql/fragments/ItemFields.gql
fragment ItemFields on Item {
  id
  name
  description
  createdAt
  updatedAt
}
```

Use em queries:

```graphql
query GetItems {
  items {
    ...ItemFields
  }
}
```

## Anti-Padrões

```typescript
// ERRADO - gql inline
const GET_ITEMS = gql`
  query GetItems { items { id } }
`;

// CORRETO - Use arquivo .gql + hook gerado
import { useGetItemsQuery } from './GetItems.generated';


// ERRADO - Sem handler de erro
const [mutate] = useMutation(MUTATION);

// CORRETO - Sempre trate erros
const [mutate] = useMutation(MUTATION, {
  onError: (error) => {
    console.error('mutation failed:', error);
    toast.error({ title: 'Operação falhou' });
  },
});


// ERRADO - Botão não desabilitado durante mutation
<Button onPress={submit}>Enviar</Button>

// CORRETO - Desabilitado e com loading
<Button onPress={submit} isDisabled={loading} isLoading={loading}>
  Enviar
</Button>
```

## Comandos de Codegen

```bash
# Gera tipos a partir dos arquivos .gql
npm run gql:typegen

# Baixa schema + gera tipos
npm run sync-types
```

## Integração com Outras Skills

- **react-ui-patterns**: Estados de loading/erro/vazio para queries
- **testing-patterns**: Fazer mock de hooks gerados nos testes
- **formik-patterns**: Padrões de submissão via mutation
