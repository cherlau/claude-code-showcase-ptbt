---
name: testing-patterns
description: Padrões de teste Jest, funções factory, estratégias de mocking e fluxo TDD. Use ao escrever testes unitários, criar factories de teste ou seguir o ciclo TDD vermelho-verde-refatorar.
---

# Padrões e Utilitários de Teste

## Filosofia de Testes

**Desenvolvimento Orientado a Testes (TDD):**
- Escreva o teste com falha PRIMEIRO
- Implemente o código mínimo para passar
- Refatore após o verde
- Nunca escreva código de produção sem um teste com falha

**Testes Orientados a Comportamento:**
- Teste comportamento, não implementação
- Foque em APIs públicas e requisitos de negócio
- Evite testar detalhes de implementação
- Use nomes de teste descritivos que descrevem o comportamento

**Padrão Factory:**
- Crie funções `getMockX(overrides?: Partial<X>)`
- Forneça defaults sensatos
- Permita sobrescrever propriedades específicas
- Mantenha os testes DRY e manuteníveis

## Utilitários de Teste

### Função de Render Customizada

Crie um render customizado que envolve componentes com os providers necessários:

```typescript
// src/utils/testUtils.tsx
import { render } from '@testing-library/react-native';
import { ThemeProvider } from './theme';

export const renderWithTheme = (ui: React.ReactElement) => {
  return render(
    <ThemeProvider>{ui}</ThemeProvider>
  );
};
```

**Uso:**
```typescript
import { renderWithTheme } from 'utils/testUtils';
import { screen } from '@testing-library/react-native';

it('deve renderizar o componente', () => {
  renderWithTheme(<MyComponent />);
  expect(screen.getByText('Olá')).toBeTruthy();
});
```

## Padrão Factory

### Factory de Props de Componente

```typescript
import { ComponentProps } from 'react';

const getMockMyComponentProps = (
  overrides?: Partial<ComponentProps<typeof MyComponent>>
) => {
  return {
    title: 'Título Padrão',
    count: 0,
    onPress: jest.fn(),
    isLoading: false,
    ...overrides,
  };
};

// Uso nos testes
it('deve renderizar com título customizado', () => {
  const props = getMockMyComponentProps({ title: 'Título Customizado' });
  renderWithTheme(<MyComponent {...props} />);
  expect(screen.getByText('Título Customizado')).toBeTruthy();
});
```

### Factory de Dados

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

const getMockUser = (overrides?: Partial<User>): User => {
  return {
    id: '123',
    name: 'João Silva',
    email: 'joao@exemplo.com',
    role: 'user',
    ...overrides,
  };
};

// Uso
it('deve exibir badge de admin para usuários admin', () => {
  const user = getMockUser({ role: 'admin' });
  renderWithTheme(<UserCard user={user} />);
  expect(screen.getByText('Admin')).toBeTruthy();
});
```

## Padrões de Mocking

### Fazendo Mock de Módulos

```typescript
// Mock de módulo completo
jest.mock('utils/analytics');

// Mock com função factory
jest.mock('utils/analytics', () => ({
  Analytics: {
    logEvent: jest.fn(),
  },
}));

// Acessa o mock no teste
const mockLogEvent = jest.requireMock('utils/analytics').Analytics.logEvent;
```

### Fazendo Mock de Hooks GraphQL

```typescript
jest.mock('./GetItems.generated', () => ({
  useGetItemsQuery: jest.fn(),
}));

const mockUseGetItemsQuery = jest.requireMock(
  './GetItems.generated'
).useGetItemsQuery as jest.Mock;

// No teste
mockUseGetItemsQuery.mockReturnValue({
  data: { items: [] },
  loading: false,
  error: undefined,
});
```

## Estrutura de Teste

```typescript
describe('NomeDoComponente', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  describe('Renderização', () => {
    it('deve renderizar o componente com props padrão', () => {});
    it('deve renderizar estado de loading quando carregando', () => {});
  });

  describe('Interações do usuário', () => {
    it('deve chamar onPress quando o botão for clicado', async () => {});
  });

  describe('Casos extremos', () => {
    it('deve tratar dados vazios graciosamente', () => {});
  });
});
```

## Padrões de Query

```typescript
// Elemento deve existir
expect(screen.getByText('Olá')).toBeTruthy();

// Elemento não deve existir
expect(screen.queryByText('Tchau')).toBeNull();

// Elemento aparece de forma assíncrona
await waitFor(() => {
  expect(screen.findByText('Carregado')).toBeTruthy();
});
```

## Padrões de Interação do Usuário

```typescript
import { fireEvent, screen } from '@testing-library/react-native';

it('deve submeter o formulário ao clicar no botão', async () => {
  const onSubmit = jest.fn();
  renderWithTheme(<LoginForm onSubmit={onSubmit} />);

  fireEvent.changeText(screen.getByLabelText('Email'), 'usuario@exemplo.com');
  fireEvent.changeText(screen.getByLabelText('Senha'), 'senha123');
  fireEvent.press(screen.getByTestId('login-button'));

  await waitFor(() => {
    expect(onSubmit).toHaveBeenCalled();
  });
});
```

## Anti-Padrões a Evitar

### Testar o Comportamento do Mock em Vez do Comportamento Real

```typescript
// Ruim - testando o mock
expect(mockFetchData).toHaveBeenCalled();

// Bom - testando o comportamento real
expect(screen.getByText('João Silva')).toBeTruthy();
```

### Não Usar Factories

```typescript
// Ruim - dados de teste duplicados e inconsistentes
it('teste 1', () => {
  const user = { id: '1', name: 'João', email: 'joao@test.com', role: 'user' };
});
it('teste 2', () => {
  const user = { id: '2', name: 'Maria', email: 'maria@test.com' }; // Falta o role!
});

// Bom - factory reutilizável
const user = getMockUser({ name: 'Nome Customizado' });
```

## Melhores Práticas

1. **Sempre use funções factory** para props e dados
2. **Teste comportamento, não implementação**
3. **Use nomes de teste descritivos**
4. **Organize com blocos describe**
5. **Limpe os mocks entre os testes**
6. **Mantenha os testes focados** — um comportamento por teste

## Executando os Testes

```bash
# Executa todos os testes
npm test

# Executa com cobertura
npm run test:coverage

# Executa arquivo específico
npm test NomeDoComponente.test.tsx
```

## Integração com Outras Skills

- **react-ui-patterns**: Teste todos os estados de UI (loading, erro, vazio, sucesso)
- **systematic-debugging**: Escreva o teste que reproduz o bug antes de corrigir
