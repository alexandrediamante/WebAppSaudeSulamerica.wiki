# Dashboard Financeiro de Saúde - Família Diamante

Bem-vindo à wiki do **WebApp Saúde Sulamerica**! Este é um aplicativo web para gerenciamento e rateio proporcional de custos de plano de saúde familiar.

---

## Visão Geral

O WebApp Saúde Sulamerica é uma aplicação React moderna que permite:

- Calcular rateio proporcional de valores de boletos de plano de saúde
- Gerenciar coparticipações por beneficiário
- Visualizar histórico anual de faturamento
- Persistir dados no Firebase Firestore

---

## Funcionalidades Principais

| Funcionalidade | Descrição |
|----------------|-----------|
| **Rateio Proporcional** | Calcula automaticamente o valor final de cada beneficiário baseado no subtotal proporcional |
| **Coparticipação** | Permite adicionar valores extras de coparticipação por beneficiário |
| **Histórico Mensal** | Salva e recupera dados de meses anteriores |
| **Gráfico Anual** | Visualização em barras do histórico de faturamento |
| **Persistência Firebase** | Dados salvos em tempo real no Firestore |

---

## Tecnologias Utilizadas

- **React 18** - Biblioteca UI com hooks modernos
- **Vite 6** - Build tool rápido e moderno
- **Firebase** - Backend como serviço (Auth + Firestore)
- **Tailwind CSS 3** - Framework CSS utilitário
- **Lucide React** - Ícones modernos e consistentes

---

## Navegação da Wiki

- [Arquitetura](Arquitetura) - Estrutura MVC e fluxo de dados
- [Instalação e Configuração](Instalação-e-Configuração) - Como configurar o projeto
- [Lógica de Negócio](Lógica-de-Negócio) - Como funciona o cálculo de rateio
- [Componentes](Componentes) - Documentação dos componentes React
- [Deploy em Produção](Deploy-Produção) - Opções de deploy (Debian/Docker)
- [Segurança](Segurança) - Boas práticas de segurança

---

## Repositório

- **GitHub:** [alexandrediamante/WebAppSaudeSulamerica](https://github.com/alexandrediamante/WebAppSaudeSulamerica)

---

## Licença

Projeto privado - Família Diamante
