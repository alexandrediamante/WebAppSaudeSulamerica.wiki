# Lógica de Negócio

Esta página explica em detalhes como funciona o cálculo de rateio proporcional implementado no WebApp Saúde Sulamerica.

---

## Conceito do Rateio Proporcional

O rateio proporcional distribui o valor total do boleto entre os beneficiários baseado no custo individual de cada um. Isso garante que quem tem um plano mais caro pague proporcionalmente mais do boleto total.

---

## Fórmulas Matemáticas

### 1. Subtotal Base de cada Beneficiário

```
Subtotal_Base = (Quantidade × Valor_Base) + Coparticipação
```

### 2. Total Base (soma de todos os subtotais)

```
Total_Base = Σ(Subtotal_Base de cada beneficiário)
```

### 3. Fator de Rateio

```
Fator = Total_Boleto / Total_Base
```

> O fator representa o multiplicador que ajusta os valores base para igualar o total do boleto.

### 4. Valor Final Proporcional

```
Valor_Final = Subtotal_Base × Fator
```

### 5. Diferença Total

```
Diferença = Total_Boleto - Total_Base
```

> Representa o acréscimo (multa/juros) ou desconto presente no boleto.

---

## Exemplo Prático

Vamos usar os dados reais dos beneficiários:

### Dados dos Beneficiários

| Beneficiário | Valor Base | Coparticipação | Subtotal Base |
|--------------|------------|----------------|---------------|
| Patricia Diamante | R$ 808,01 | R$ 0,00 | R$ 808,01 |
| Rebeca Diamante | R$ 316,52 | R$ 0,00 | R$ 316,52 |
| Arthur Diamante | R$ 316,52 | R$ 0,00 | R$ 316,52 |
| **Total Base** | | | **R$ 1.441,05** |

### Cenário: Boleto de R$ 1.477,06

**Cálculo do Fator:**
```
Fator = 1.477,06 / 1.441,05
Fator = 1,024989
```

**Rateio Final:**

| Beneficiário | Subtotal Base | Fator | Valor Final |
|--------------|---------------|-------|-------------|
| Patricia | R$ 808,01 | × 1,024989 | **R$ 828,20** |
| Rebeca | R$ 316,52 | × 1,024989 | **R$ 324,43** |
| Arthur | R$ 316,52 | × 1,024989 | **R$ 324,43** |
| **Total** | | | **R$ 1.477,06** |

**Diferença:**
```
Diferença = 1.477,06 - 1.441,05 = +R$ 36,01 (acréscimo)
```

---

## Implementação no Código

### Arquivo: `src/models/rateio.js`

```javascript
export function calcularRateio(items, totalBoleto) {
  // Calcula o total base somando todos os subtotais
  const baseTotal = items.reduce(
    (acc, item) => acc + item.qty * item.price + (item.copart || 0),
    0,
  );
  
  // Calcula o fator multiplicador
  const fator = baseTotal > 0 ? totalBoleto / baseTotal : 1;
  
  // Calcula a diferença entre boleto e base
  const diferencaTotal = totalBoleto - baseTotal;

  // Processa cada item calculando o proporcional
  const processedItems = items.map((item) => {
    const subtotalBase = item.qty * item.price + (item.copart || 0);
    const proporcional = subtotalBase * fator;
    return { ...item, subtotalBase, proporcional };
  });

  return { baseTotal, fator, diferencaTotal, processedItems };
}
```

---

## Coparticipação

A coparticipação é um valor adicional que pode ser incluído para cada beneficiário, representando gastos extras como consultas, exames ou procedimentos não cobertos pelo plano.

### Como Funciona

1. A coparticipação é **somada ao subtotal base** do beneficiário
2. Isso aumenta a proporção que esse beneficiário paga do boleto total
3. O beneficiário "assume" parte proporcional da diferença/multa

### Exemplo com Coparticipação

| Beneficiário | Valor Base | Coparticipação | Subtotal Base |
|--------------|------------|----------------|---------------|
| Patricia | R$ 808,01 | R$ 150,00 | R$ 958,01 |
| Rebeca | R$ 316,52 | R$ 0,00 | R$ 316,52 |
| Arthur | R$ 316,52 | R$ 0,00 | R$ 316,52 |
| **Total Base** | | | **R$ 1.591,05** |

Com boleto de R$ 1.477,06:
```
Fator = 1.477,06 / 1.591,05 = 0,928352
```

Patricia pagaria: R$ 958,01 × 0,928352 = **R$ 889,37**

> Neste caso, como a coparticipação aumentou muito o subtotal base, o fator ficou menor que 1, resultando em desconto proporcional.

---

## Beneficiários Padrão

Os beneficiários pré-configurados no sistema:

### Arquivo: `src/models/beneficiarios.js`

```javascript
export const initialBeneficiarios = [
  {
    id: "patricia",
    label: "Patricia Diamante",
    subLabel: "Faixa 44 a 48",
    qty: 1,
    price: 808.01,
    copart: 0,
  },
  {
    id: "rebeca",
    label: "Rebeca Diamante",
    subLabel: "Faixa 0 a 18",
    qty: 1,
    price: 316.52,
    copart: 0,
  },
  {
    id: "arthur",
    label: "Arthur Diamante",
    subLabel: "Faixa 0 a 18",
    qty: 1,
    price: 316.52,
    copart: 0,
  },
];

export const DEFAULT_TOTAL_BOLETO = 1441.05;
```

### Faixas Etárias

| Beneficiário | Faixa Etária | Valor Base |
|--------------|--------------|------------|
| Patricia Diamante | 44 a 48 anos | R$ 808,01 |
| Rebeca Diamante | 0 a 18 anos | R$ 316,52 |
| Arthur Diamante | 0 a 18 anos | R$ 316,52 |

---

## Casos Especiais

### Boleto Igual ao Total Base

```
Fator = 1.441,05 / 1.441,05 = 1.0
```
Cada beneficiário paga exatamente seu subtotal base.

### Boleto Menor que Total Base (Desconto)

```
Fator = 1.300,00 / 1.441,05 = 0.902
```
Todos os beneficiários recebem desconto proporcional.

### Total Base Zero

Se por algum motivo todos os valores base forem zero:
```javascript
const fator = baseTotal > 0 ? totalBoleto / baseTotal : 1;
```
O fator padrão é 1 para evitar divisão por zero.

---

## Visualização no Dashboard

O componente `RateioCard` exibe:

1. **Custo Base** - Subtotal base de cada beneficiário
2. **Badge de Copart** - Indica se há coparticipação
3. **Valor Final** - Valor proporcional calculado (em verde/destaque)
4. **Diferença/Multa** - Valor positivo (acréscimo) ou negativo (desconto)
5. **Fator Multiplicador** - O fator usado no cálculo (6 casas decimais)
