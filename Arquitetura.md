# Arquitetura do Projeto

O WebApp Saúde Sulamerica segue o padrão de arquitetura **MVC (Model-View-Controller)** adaptado para aplicações React modernas, utilizando hooks customizados como controllers.

---

## Padrão MVC no React

```
┌─────────────────────────────────────────────────────────────┐
│                      ARQUITETURA MVC                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────┐     ┌──────────────┐     ┌──────────┐       │
│   │  Models  │────▶│  Controllers │────▶│  Views   │       │
│   │          │     │   (Hooks)    │     │          │       │
│   └──────────┘     └──────────────┘     └──────────┘       │
│        │                  │                  │              │
│        │                  ▼                  │              │
│        │           ┌──────────────┐          │              │
│        │           │  Firebase    │          │              │
│        │           │   Config     │          │              │
│        │           └──────────────┘          │              │
│        │                                     │              │
│        └─────────────────────────────────────┘              │
│                      (Dados/Estado)                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Estrutura de Diretórios

```
src/
├── config/
│   └── firebase.js          # Configuração e inicialização do Firebase
├── controllers/             # Hooks customizados (Controllers)
│   ├── useAuth.js          # Autenticação Firebase (anônima)
│   ├── useDashboard.js     # Orquestração do estado do dashboard
│   └── useFirestore.js     # CRUD de dados no Firestore
├── models/                  # Lógica de negócio e dados
│   ├── beneficiarios.js    # Dados iniciais dos beneficiários
│   └── rateio.js           # Função de cálculo de rateio
├── utils/                   # Utilitários
│   └── formatters.js       # Formatação de moeda e datas
├── views/                   # Componentes React (Views)
│   ├── Dashboard.jsx       # View principal
│   └── components/         # Componentes reutilizáveis
│       ├── AuthWarning.jsx
│       ├── BeneficiariosTable.jsx
│       ├── BoletoInput.jsx
│       ├── Header.jsx
│       ├── HistoricoChart.jsx
│       └── RateioCard.jsx
├── App.jsx                  # Componente raiz
├── index.css               # Estilos globais (Tailwind)
└── main.jsx                # Entry point
```

---

## Fluxo de Dados

### 1. Models (Camada de Dados)

Responsáveis por definir a estrutura de dados e a lógica de negócio pura.

**Arquivos:**
- `models/beneficiarios.js` - Dados iniciais dos beneficiários
- `models/rateio.js` - Função pura de cálculo de rateio

**Princípio:** Sem side effects, funções puras que recebem dados e retornam resultados.

### 2. Controllers (Hooks Customizados)

Responsáveis por orquestrar o estado, efeitos colaterais e comunicação com serviços externos.

**Arquivos:**

| Hook | Responsabilidade |
|------|------------------|
| `useAuth` | Autenticação anônima no Firebase |
| `useFirestore` | CRUD de histórico no Firestore |
| `useDashboard` | Orquestra estado entre todos os componentes |

**Princípio:** Centralizam lógica de estado e efeitos, expondo APIs simples para as Views.

### 3. Views (Componentes React)

Responsáveis apenas pela renderização e interação do usuário.

**Arquivos:**

| Componente | Responsabilidade |
|------------|------------------|
| `Dashboard.jsx` | Layout principal, composição dos componentes |
| `Header.jsx` | Cabeçalho com seletor de mês e botão salvar |
| `BoletoInput.jsx` | Input do valor do boleto da operadora |
| `BeneficiariosTable.jsx` | Tabela editável de beneficiários |
| `RateioCard.jsx` | Exibição do rateio final calculado |
| `HistoricoChart.jsx` | Gráfico de barras do histórico |
| `AuthWarning.jsx` | Aviso de modo desenvolvimento |

**Princípio:** Componentes "burros" que recebem props e renderizam UI.

---

## Diagrama de Fluxo de Dados

```
┌──────────────────────────────────────────────────────────────────────┐
│                         FLUXO DE DADOS                               │
└──────────────────────────────────────────────────────────────────────┘

  Usuário
     │
     │ Edita valor
     ▼
┌─────────────────┐
│ Beneficiarios   │
│    Table        │
└────────┬────────┘
         │ updateItem()
         ▼
┌─────────────────┐     ┌─────────────────┐
│  useDashboard   │────▶│  calcularRateio │ (models/rateio.js)
│   (Controller)  │     │    (Model)      │
└────────┬────────┘     └─────────────────┘
         │
         │ totals
         ▼
┌─────────────────┐     ┌─────────────────┐
│   RateioCard    │     │  useFirestore   │
│     (View)      │     │   (Controller)  │
└─────────────────┘     └────────┬────────┘
                                 │
                                 │ Salvar no Firestore
                                 ▼
                          ┌─────────────────┐
                          │    Firebase     │
                          │    Firestore    │
                          └─────────────────┘
```

---

## Responsabilidades por Camada

### Models
- ✅ Definir estrutura de dados
- ✅ Implementar lógica de negócio pura
- ✅ Cálculos matemáticos
- ❌ Não acessar APIs externas
- ❌ Não ter estado React

### Controllers (Hooks)
- ✅ Gerenciar estado com `useState`
- ✅ Efeitos colaterais com `useEffect`
- ✅ Comunicação com Firebase
- ✅ Orquestrar múltiplos models/views
- ❌ Não conter lógica de negócio complexa
- ❌ Não renderizar UI

### Views (Componentes)
- ✅ Renderizar UI
- ✅ Receber props e disparar callbacks
- ✅ Estilização com Tailwind
- ❌ Não gerenciar estado global
- ❌ Não acessar Firebase diretamente

---

## Configuração (Firebase)

O arquivo `config/firebase.js` é responsável por:

1. Inicializar o app Firebase com variáveis de ambiente
2. Exportar instâncias de `auth` e `db` (Firestore)
3. Centralizar a configuração do app ID

```javascript
// Variáveis de ambiente necessárias:
VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
VITE_FIREBASE_MEASUREMENT_ID
```
