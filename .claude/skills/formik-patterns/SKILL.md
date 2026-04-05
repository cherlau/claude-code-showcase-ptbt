---
name: formik-patterns
description: Manipulação de formulários com Formik e padrões de validação. Use ao construir formulários, implementar validação ou tratar submissão de formulários.
---

# Padrões Formik

## Configuração Básica de Formulário

```tsx
import { useFormik } from 'formik';
import * as yup from 'yup';

const validationSchema = yup.object({
  email: yup.string().email('Email inválido').required('Email é obrigatório'),
  password: yup.string().min(8, 'Mínimo 8 caracteres').required('Senha é obrigatória'),
});

const LoginForm = () => {
  const formik = useFormik({
    initialValues: {
      email: '',
      password: '',
    },
    validationSchema,
    onSubmit: async (values) => {
      await loginMutation({ variables: { input: values } });
    },
  });

  return (
    <VStack gap="$4">
      <Input
        label="Email"
        value={formik.values.email}
        onChangeText={formik.handleChange('email')}
        onBlur={formik.handleBlur('email')}
        error={formik.touched.email ? formik.errors.email : undefined}
        keyboardType="email-address"
        autoCapitalize="none"
      />

      <Input
        label="Senha"
        value={formik.values.password}
        onChangeText={formik.handleChange('password')}
        onBlur={formik.handleBlur('password')}
        error={formik.touched.password ? formik.errors.password : undefined}
        secureTextEntry
      />

      <Button
        onPress={formik.handleSubmit}
        isDisabled={!formik.isValid || formik.isSubmitting}
        isLoading={formik.isSubmitting}
      >
        Entrar
      </Button>
    </VStack>
  );
};
```

## Schemas de Validação

### Padrões Comuns

```typescript
import * as yup from 'yup';

// Email
email: yup.string()
  .email('Endereço de email inválido')
  .required('Email é obrigatório')

// Senha com requisitos
password: yup.string()
  .min(8, 'Deve ter pelo menos 8 caracteres')
  .matches(/[a-z]/, 'Deve conter letra minúscula')
  .matches(/[A-Z]/, 'Deve conter letra maiúscula')
  .matches(/[0-9]/, 'Deve conter número')
  .required('Senha é obrigatória')

// Confirmação de senha
confirmPassword: yup.string()
  .oneOf([yup.ref('password')], 'As senhas devem ser iguais')
  .required('Por favor confirme a senha')

// Número de telefone
phone: yup.string()
  .matches(/^\+?[1-9]\d{1,14}$/, 'Número de telefone inválido')
  .required('Telefone é obrigatório')

// Campo opcional com validação quando presente
website: yup.string()
  .url('Deve ser uma URL válida')
  .nullable()

// Número com intervalo
quantity: yup.number()
  .min(1, 'Mínimo 1')
  .max(100, 'Máximo 100')
  .required('Quantidade obrigatória')

// Array com mínimo de itens
tags: yup.array()
  .of(yup.string())
  .min(1, 'Selecione pelo menos uma tag')
```

### Validação Condicional

```typescript
const schema = yup.object({
  hasCompany: yup.boolean(),
  companyName: yup.string().when('hasCompany', {
    is: true,
    then: (schema) => schema.required('Nome da empresa obrigatório'),
    otherwise: (schema) => schema.nullable(),
  }),
});
```

## Helpers de Campo de Formulário

### Helper de Input

```tsx
const getFieldProps = (name: keyof typeof formik.values) => ({
  value: formik.values[name],
  onChangeText: formik.handleChange(name),
  onBlur: formik.handleBlur(name),
  error: formik.touched[name] ? formik.errors[name] : undefined,
});

// Uso
<Input label="Email" {...getFieldProps('email')} />
```

### Helper de Select/Picker

```tsx
<Select
  label="País"
  value={formik.values.country}
  onValueChange={(value) => formik.setFieldValue('country', value)}
  error={formik.touched.country ? formik.errors.country : undefined}
  options={countryOptions}
/>
```

## Submissão de Formulário com GraphQL

```tsx
const CreateItemForm = () => {
  const [createItem] = useCreateItemMutation({
    onCompleted: () => {
      toast.success({ title: 'Item criado' });
      navigation.goBack();
    },
    onError: (error) => {
      console.error('createItem failed:', error);
      toast.error({ title: 'Falha ao criar item' });
    },
  });

  const formik = useFormik({
    initialValues: { name: '', description: '' },
    validationSchema,
    onSubmit: async (values, { setSubmitting }) => {
      try {
        await createItem({ variables: { input: values } });
      } finally {
        setSubmitting(false);
      }
    },
  });

  return (
    <VStack gap="$4">
      {/* Campos do formulário */}
      <Button
        onPress={formik.handleSubmit}
        isDisabled={!formik.isValid || formik.isSubmitting}
        isLoading={formik.isSubmitting}
      >
        Criar
      </Button>
    </VStack>
  );
};
```

## Formulário de Edição com Valores Iniciais

```tsx
const EditItemForm = ({ item }: { item: Item }) => {
  const [updateItem] = useUpdateItemMutation({
    onCompleted: () => toast.success({ title: 'Salvo' }),
    onError: (error) => {
      console.error('updateItem failed:', error);
      toast.error({ title: 'Falha ao salvar' });
    },
  });

  const formik = useFormik({
    initialValues: {
      name: item.name,
      description: item.description ?? '',
    },
    enableReinitialize: true, // Atualiza quando a prop item muda
    validationSchema,
    onSubmit: async (values) => {
      await updateItem({
        variables: { id: item.id, input: values },
      });
    },
  });

  // Rastreia se o formulário tem mudanças
  const hasChanges = formik.dirty;

  return (
    <VStack gap="$4">
      {/* Campos do formulário */}
      <Button
        onPress={formik.handleSubmit}
        isDisabled={!hasChanges || !formik.isValid || formik.isSubmitting}
        isLoading={formik.isSubmitting}
      >
        Salvar Alterações
      </Button>
    </VStack>
  );
};
```

## Helpers de Estado do Formulário

```tsx
const {
  values,          // Valores atuais do formulário
  errors,          // Erros de validação
  touched,         // Campos que foram tocados
  isValid,         // Formulário passa na validação
  isSubmitting,    // Submissão em andamento
  dirty,           // Valores diferem dos iniciais
  handleSubmit,    // Handler de submissão
  handleChange,    // Handler de mudança
  handleBlur,      // Handler de blur
  setFieldValue,   // Define campo individual
  setFieldTouched, // Marca campo como tocado
  resetForm,       // Reseta para valores iniciais
  setSubmitting,   // Controla estado de submissão
} = formik;
```

## Formulários Multi-Etapas

```tsx
const MultiStepForm = () => {
  const [step, setStep] = useState(0);

  const formik = useFormik({
    initialValues: {
      // Etapa 1
      name: '',
      email: '',
      // Etapa 2
      address: '',
      city: '',
      // Etapa 3
      cardNumber: '',
    },
    validationSchema: stepSchemas[step],
    onSubmit: async (values) => {
      if (step < steps.length - 1) {
        setStep(step + 1);
      } else {
        await submitOrder(values);
      }
    },
  });

  return (
    <VStack>
      {step === 0 && <PersonalInfoStep formik={formik} />}
      {step === 1 && <AddressStep formik={formik} />}
      {step === 2 && <PaymentStep formik={formik} />}

      <HStack gap="$4">
        {step > 0 && (
          <Button variant="outline" onPress={() => setStep(step - 1)}>
            Voltar
          </Button>
        )}
        <Button
          onPress={formik.handleSubmit}
          isDisabled={!formik.isValid}
          isLoading={formik.isSubmitting}
        >
          {step < steps.length - 1 ? 'Próximo' : 'Enviar'}
        </Button>
      </HStack>
    </VStack>
  );
};
```

## Anti-Padrões

```tsx
// ERRADO - Não mostrar erros de validação
<Input
  value={formik.values.email}
  onChangeText={formik.handleChange('email')}
/>

// CORRETO - Mostrar erros quando tocado
<Input
  value={formik.values.email}
  onChangeText={formik.handleChange('email')}
  onBlur={formik.handleBlur('email')}
  error={formik.touched.email ? formik.errors.email : undefined}
/>


// ERRADO - Botão de envio sempre habilitado
<Button onPress={formik.handleSubmit}>Enviar</Button>

// CORRETO - Desabilitado quando inválido ou submetendo
<Button
  onPress={formik.handleSubmit}
  isDisabled={!formik.isValid || formik.isSubmitting}
  isLoading={formik.isSubmitting}
>
  Enviar
</Button>


// ERRADO - Sem tratamento de erro na mutation
onSubmit: async (values) => {
  await createItem({ variables: { input: values } });
}

// CORRETO - Tratar erros
onSubmit: async (values, { setSubmitting }) => {
  try {
    await createItem({ variables: { input: values } });
  } catch (error) {
    toast.error({ title: 'Falha ao salvar' });
  } finally {
    setSubmitting(false);
  }
}
```

## Integração com Outras Skills

- **graphql-schema**: Padrões de submissão via mutation
- **react-ui-patterns**: Estados de loading/erro
- **testing-patterns**: Testar validação e submissão de formulário
