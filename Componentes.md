# Componentes

Documentação completa dos componentes React utilizados no WebApp Saúde Sulamerica.

---

## Estrutura de Componentes

```
views/
├── Dashboard.jsx              # View principal (container)
└── components/
    ├── AuthWarning.jsx        # Aviso de modo desenvolvimento
    ├── BeneficiariosTable.jsx # Tabela de beneficiários
    ├── BoletoInput.jsx        # Input do valor do boleto
    ├── Header.jsx             # Cabeçalho com ações
    ├── HistoricoChart.jsx     # Gráfico de histórico
    └── RateioCard.jsx         # Card de rateio calculado
```

---

## Dashboard.jsx

**Local:** `src/views/Dashboard.jsx`

View principal que orquestra todos os componentes. Utiliza o hook `useDashboard` para gerenciar o estado global.

### Props

Nenhuma - recebe todos os dados via `useDashboard`.

### Estrutura de Layout

```
┌─────────────────────────────────────────────────────────────┐
│  AuthWarning (condicional)                                  │
├─────────────────────────────────────────────────────────────┤
│  Header                                                     │
├───────────────────────────────┬─────────────────────────────┤
│                               │                             │
│  BoletoInput                  │                             │
│                               │      RateioCard             │
│  BeneficiariosTable           │                             │
│                               │                             │
├───────────────────────────────┴─────────────────────────────┤
│  HistoricoChart                                             │
└─────────────────────────────────────────────────────────────┘
```

### Código

```jsx
const Dashboard = () => {
  const {
    authError, history, currentMonth, setCurrentMonth,
    items, totalBoleto, setTotalBoleto, totals, updateItem,
    isSaving, saveSuccess, handleSave, maxChartValue
  } = useDashboard();

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8">
      {/* Layout com grid responsivo */}
    </div>
  );
};
```

---

## Header.jsx

**Local:** `src/views/components/Header.jsx`

Cabeçalho da aplicação com título, seletor de mês e botão de salvar.

### Props

| Prop | Tipo | Descrição |
|------|------|-----------|
| `currentMonth` | string | Mês atual no formato "YYYY-MM" |
| `setCurrentMonth` | function | Callback para alterar o mês |
| `isSaving` | boolean | Indica se está salvando |
| `saveSuccess` | boolean | Indica se salvou com sucesso |
| `onSave` | function | Callback ao clicar em salvar |

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  [Icon] Família Diamante              [Mês ▼]  [Salvar ✓]  │
│  Dashboard Financeiro de Saúde                              │
└─────────────────────────────────────────────────────────────┘
```

### Estados do Botão Salvar

| Estado | Cor | Ícone | Texto |
|--------|-----|-------|-------|
| Padrão | Indigo | Save | "Gravar Mês" |
| Salvando | Indigo | Loader | "Salvando..." |
| Sucesso | Emerald | CheckCircle2 | "Salvo!" |

---

## BoletoInput.jsx

**Local:** `src/views/components/BoletoInput.jsx`

Input destacado para o valor do boleto da operadora de saúde.

### Props

| Prop | Tipo | Descrição |
|------|------|-----------|
| `totalBoleto` | number | Valor atual do boleto |
| `setTotalBoleto` | function | Callback para alterar valor |
| `currentMonth` | string | Mês de referência |

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  VALOR DO BOLETO DA OPERADORA                               │
│  Mês de Referência: ABR/2025                                │
│                                                             │
│                         R$ [1.477,06]                       │
└─────────────────────────────────────────────────────────────┘
```

### Características

- Fundo indigo com gradiente
- Input grande e destacado
- Mostra mês formatado (ex: "ABR/2025")
- Ícone decorativo `TrendingUp`

---

## BeneficiariosTable.jsx

**Local:** `src/views/components/BeneficiariosTable.jsx`

Tabela editável com os dados dos beneficiários do plano.

### Props

| Prop | Tipo | Descrição |
|------|------|-----------|
| `items` | array | Lista de beneficiários |
| `updateItem` | function | Callback para atualizar item |
| `baseTotal` | number | Soma dos subtotais base |

### Colunas da Tabela

| Coluna | Descrição | Editável |
|--------|-----------|----------|
| Nome / Faixa | Nome e faixa etária | ❌ |
| Valor Base | Valor base do plano | ✅ |
| Coparticipação | Valor extra de copart | ✅ |
| Subtotal Base | (Base + Copart) × Qtd | ❌ (calculado) |

### Estrutura de um Item

```javascript
{
  id: "patricia",
  label: "Patricia Diamante",
  subLabel: "Faixa 44 a 48",
  qty: 1,
  price: 808.01,
  copart: 0
}
```

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  [Users] Beneficiários do Plano                             │
├──────────────┬────────────┬──────────────┬──────────────────┤
│ NOME/FAIXA   │ VALOR BASE │ COPARTICIPAÇÃO│ SUBTOTAL BASE   │
├──────────────┼────────────┼──────────────┼──────────────────┤
│ Patricia     │ R$ 808,01  │ R$ [    0,00]│ R$ 808,01       │
│ Faixa 44-48  │            │              │                 │
├──────────────┼────────────┼──────────────┼──────────────────┤
│ Rebeca       │ R$ 316,52  │ R$ [    0,00]│ R$ 316,52       │
│ Faixa 0-18   │            │              │                 │
├──────────────┼────────────┼──────────────┼──────────────────┤
│ ...          │ ...        │ ...          │ ...             │
├──────────────┴────────────┴──────────────┴──────────────────┤
│  SOMA BASE ORIGINAL:                              R$ 1.441,05│
└─────────────────────────────────────────────────────────────┘
```

---

## RateioCard.jsx

**Local:** `src/views/components/RateioCard.jsx`

Card que exibe o resultado do rateio proporcional calculado.

### Props

| Prop | Tipo | Descrição |
|------|------|-----------|
| `totals` | object | Objeto com resultados do cálculo |

### Estrutura do Objeto totals

```javascript
{
  baseTotal: 1441.05,
  fator: 1.024989,
  diferencaTotal: 36.01,
  processedItems: [
    {
      id: "patricia",
      label: "Patricia Diamante",
      subtotalBase: 808.01,
      proporcional: 828.20,
      copart: 0
    }
  ]
}
```

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  [→] RATEIO FINAL (A PAGAR)                                 │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Patricia Diamante                          [Copart] │   │
│  │ Custo R$ 808,01                      R$ 828,20      │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Rebeca Diamante                                     │   │
│  │ Custo R$ 316,52                      R$ 324,43      │   │
│  └─────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Arthur Diamante                                     │   │
│  │ Custo R$ 316,52                      R$ 324,43      │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  DIFERENÇA/MULTA          FATOR MULTIPLICADOR               │
│  +R$ 36,01                1.024989                          │
└─────────────────────────────────────────────────────────────┘
```

---

## HistoricoChart.jsx

**Local:** `src/views/components/HistoricoChart.jsx`

Gráfico de barras mostrando o histórico anual de faturamento.

### Props

| Prop | Tipo | Descrição |
|------|------|-----------|
| `history` | array | Lista de registros de meses anteriores |
| `currentMonth` | string | Mês atual para destacar |
| `maxChartValue` | number | Valor máximo para escala do gráfico |
| `totalBoleto` | number | Valor atual do boleto |

### Estrutura do History

```javascript
[
  {
    id: "2025-01",
    monthYear: "2025-01",
    totalBoleto: 1441.05,
    items: [...]
  }
]
```

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  [Chart] HISTÓRICO DE FATURAMENTO ANUAL                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    │                                                        │
│    │    ██                                                  │
│    │    ██     ██                                           │
│    │    ██     ██     ██                                    │
│    │    ██     ██     ██     ██                             │
│    │    ██     ██     ██     ██     ██                      │
│    └────────────────────────────────────────────────────    │
│       01/25  02/25  03/25  04/25  05/25                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Features

- Barras coloridas (indigo para mês atual, cinza para outros)
- Tooltip no hover mostrando valor total e coparticipação
- Barra interna indicando proporção de coparticipação

---

## AuthWarning.jsx

**Local:** `src/views/components/AuthWarning.jsx`

Aviso exibido quando há erro na autenticação Firebase.

### Props

Nenhuma - componente estático.

### Visual

```
┌─────────────────────────────────────────────────────────────┐
│  ⚠️  Aviso de Autenticação (Firebase Auth não configurado)  │
│                                                             │
│  O sistema entrou em modo de desenvolvimento. Para testar   │
│  localmente, você pode temporariamente usar                 │
│  `allow read, write: if true;` nas Regras do Firestore,     │
│  mas NUNCA use essa regra em produção.                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Hooks Customizados (Controllers)

### useAuth

**Local:** `src/controllers/useAuth.js`

Gerencia a autenticação anônima do Firebase.

```javascript
const { user, authError } = useAuth();
```

| Retorno | Tipo | Descrição |
|---------|------|-----------|
| `user` | object | Usuário autenticado (ou fallback em erro) |
| `authError` | boolean | Indica se houve erro na autenticação |

### useFirestore

**Local:** `src/controllers/useFirestore.js`

Gerencia operações CRUD no Firestore.

```javascript
const { history, isSaving, saveSuccess, saveFechamento } = useFirestore(user);
```

| Retorno | Tipo | Descrição |
|---------|------|-----------|
| `history` | array | Histórico de fechamentos |
| `isSaving` | boolean | Estado de salvamento |
| `saveSuccess` | boolean | Sucesso no salvamento |
| `saveFechamento` | function | Função para salvar fechamento |

### useDashboard

**Local:** `src/controllers/useDashboard.js`

Orquestrador principal que combina todos os hooks.

```javascript
const dashboard = useDashboard();
```

Expõe todas as propriedades necessárias para o Dashboard funcionar.

---

## Utilitários

### formatters.js

**Local:** `src/utils/formatters.js`

Funções de formatação reutilizáveis.

```javascript
// Formata valor como moeda brasileira
formatCur(1477.06); // "R$ 1.477,06"

// Formata mês YYYY-MM para label legível
formatMonthLabel("2025-04"); // "ABR/2025"
```
