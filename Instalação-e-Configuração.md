# Instalação e Configuração

Este guia cobre todos os passos necessários para configurar e executar o WebApp Saúde Sulamerica em ambiente de desenvolvimento.

---

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

| Requisito | Versão Mínima | Download |
|-----------|---------------|----------|
| Node.js | 18.x | [nodejs.org](https://nodejs.org/) |
| npm | 9.x | Incluído com Node.js |
| Git | 2.x | [git-scm.com](https://git-scm.com/) |

Verifique as versões instaladas:

```bash
node --version   # v18.x.x ou superior
npm --version    # 9.x.x ou superior
git --version    # 2.x.x ou superior
```

---

## Conta Firebase

Você precisará de uma conta Firebase gratuita:

1. Acesse [firebase.google.com](https://firebase.google.com/)
2. Clique em "Começar" e crie um projeto
3. Ative os serviços:
   - **Authentication** (modo anônimo)
   - **Firestore Database**

---

## Clonagem do Repositório

```bash
# Clone o repositório
git clone https://github.com/alexandrediamante/WebAppSaudeSulamerica.git

# Entre no diretório
cd WebAppSaudeSulamerica
```

---

## Configuração do Ambiente

### 1. Copiar arquivo de exemplo

```bash
cp .env.example .env
```

### 2. Configurar variáveis de ambiente

Edite o arquivo `.env` com suas credenciais do Firebase:

```bash
# Abra o arquivo no editor de sua preferência
nano .env
# ou
notepad .env
```

### 3. Variáveis de ambiente

| Variável | Descrição | Onde encontrar |
|----------|-----------|----------------|
| `VITE_FIREBASE_API_KEY` | Chave da API | Configurações do Projeto > Geral |
| `VITE_FIREBASE_AUTH_DOMAIN` | Domínio de auth | Configurações do Projeto > Geral |
| `VITE_FIREBASE_PROJECT_ID` | ID do projeto | Configurações do Projeto > Geral |
| `VITE_FIREBASE_STORAGE_BUCKET` | Bucket Storage | Configurações do Projeto > Geral |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Sender ID | Configurações do Projeto > Nuvem de Mensagens |
| `VITE_FIREBASE_APP_ID` | App ID | Configurações do Projeto > Geral |
| `VITE_FIREBASE_MEASUREMENT_ID` | Measurement ID | Configurações do Projeto > Geral |
| `VITE_APP_ID` | ID do app (opcional) | Pode usar "rateio-diamante-app" |

**Exemplo de arquivo `.env`:**

```env
VITE_FIREBASE_API_KEY=AIzaSyBxxxxxxxxxxxxxxxxxxxxxx
VITE_FIREBASE_AUTH_DOMAIN=meu-projeto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=meu-projeto
VITE_FIREBASE_STORAGE_BUCKET=meu-projeto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abcdef123456
VITE_FIREBASE_MEASUREMENT_ID=G-XXXXXXXXXX
VITE_APP_ID=rateio-diamante-app
```

---

## Instalação das Dependências

```bash
npm install
```

Isso instalará todas as dependências listadas no `package.json`:

- `react` e `react-dom` - Framework UI
- `firebase` - SDK do Firebase
- `lucide-react` - Ícones
- `vite` - Build tool
- `tailwindcss` - Framework CSS

---

## Executando em Desenvolvimento

```bash
npm run dev
```

O Vite iniciará o servidor de desenvolvimento:

```
  VITE v6.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: http://192.168.x.x:5173/
  ➜  press h + enter to show help
```

Acesse `http://localhost:5173` no navegador.

---

## Configuração do Firebase

### 1. Authentication (Autenticação Anônima)

1. No Console Firebase, vá em **Authentication**
2. Clique em **Começar**
3. Ative **Anônimo**
4. Clique em **Salvar**

### 2. Firestore Database

1. No Console Firebase, vá em **Firestore Database**
2. Clique em **Criar banco de dados**
3. Escolha **modo de teste** (para desenvolvimento)
4. Selecione a região mais próxima (ex: `southamerica-east1`)

### 3. Security Rules (Desenvolvimento)

Para desenvolvimento local, use regras permissivas:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

⚠️ **ATENÇÃO:** Nunca use `allow read, write: if true;` em produção!

---

## Build de Produção

Para gerar os arquivos otimizados para produção:

```bash
npm run build
```

Os arquivos serão gerados na pasta `dist/`.

Para testar o build localmente:

```bash
npm run preview
```

---

## Estrutura de Dados no Firestore

Os dados são salvos na seguinte estrutura:

```
artifacts/
└── {appId}/
    └── users/
        └── {userId}/
            └── history/
                └── {monthYear}/
                    ├── monthYear: string
                    ├── totalBoleto: number
                    ├── baseTotal: number
                    ├── diferencaTotal: number
                    ├── fator: number
                    ├── items: array
                    └── updatedAt: timestamp
```

---

## Solução de Problemas

### Erro: "Failed to load config from vite.config.js"

```bash
# Delete node_modules e reinstale
rm -rf node_modules package-lock.json
npm install
```

### Erro: "Firebase: Error (auth/invalid-api-key)"

Verifique se:
1. O arquivo `.env` existe na raiz do projeto
2. As variáveis começam com `VITE_`
3. Os valores estão corretos (sem espaços extras)

### Erro: "Missing permissions"

Verifique as regras do Firestore no Console Firebase.

### Porta 5173 em uso

```bash
# O Vite perguntará se deseja usar outra porta
# Ou especifique manualmente:
npm run dev -- --port 3000
```
