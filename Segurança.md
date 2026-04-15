# Segurança

Este documento cobre as práticas de segurança implementadas no WebApp Saúde Sulamerica e recomendações para produção.

---

## Proteção de Credenciais

### Variáveis de Ambiente

Todas as credenciais sensíveis são armazenadas em variáveis de ambiente, nunca no código-fonte.

```javascript
// ✅ CORRETO: Usando variável de ambiente
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  // ...
};

// ❌ ERRADO: Hardcoded no código
const firebaseConfig = {
  apiKey: "AIzaSyBxxxxxxxxxxxxxxxx",
  // ...
};
```

### Arquivo .env

O arquivo `.env` contém todas as credenciais e está **excluído do Git**:

```gitignore
# .gitignore
.env
.env.local
.env.*.local
```

### Variáveis VITE_*

No Vite, apenas variáveis prefixadas com `VITE_` são expostas ao cliente:

```env
# ✅ Expostas ao cliente (usar para Firebase)
VITE_FIREBASE_API_KEY=xxx
VITE_FIREBASE_PROJECT_ID=xxx

# ❌ Não expostas (não funcionariam no código)
FIREBASE_API_KEY=xxx
```

⚠️ **Nota:** Mesmo com prefixo `VITE_`, as credenciais Firebase são seguras pois as regras de segurança do Firestore controlam o acesso aos dados.

---

## Headers de Segurança (Nginx)

O arquivo `nginx.conf` inclui headers de segurança importantes:

```nginx
# Previne clickjacking - impede que o site seja embedado em iframes
add_header X-Frame-Options "SAMEORIGIN" always;

# Previne MIME type sniffing
add_header X-Content-Type-Options "nosniff" always;

# Habilita proteção XSS do navegador
add_header X-XSS-Protection "1; mode=block" always;

# Controla informações de referrer
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

### Header HSTS (HTTPS)

Quando SSL está configurado:

```nginx
# Força HTTPS por 1 ano
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

---

## Regras do Firestore

### ❌ NUNCA use em Produção

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;  // ⚠️ PERIGO!
    }
  }
}
```

Esta regra permite qualquer pessoa ler e escrever no seu banco de dados!

### ✅ Recomendado para Produção

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Apenas usuários autenticados podem acessar
    match /artifacts/{appId}/users/{userId}/{document=**} {
      allow read, write: if request.auth != null 
                          && request.auth.uid == userId;
    }
  }
}
```

### Regras por Coleção

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Coleção pública (se necessário)
    match /public/{doc} {
      allow read: if true;
      allow write: if false;  // Apenas via Admin SDK
    }
    
    // Dados do usuário - apenas o próprio usuário
    match /artifacts/{appId}/users/{userId}/history/{doc} {
      allow read, write: if request.auth != null 
                          && request.auth.uid == userId;
    }
    
    // Validação de dados
    match /artifacts/{appId}/users/{userId}/history/{monthYear} {
      allow read: if request.auth != null 
                   && request.auth.uid == userId;
      allow write: if request.auth != null 
                   && request.auth.uid == userId
                   && request.resource.data.monthYear == monthYear;
    }
  }
}
```

---

## Autenticação Firebase

### Modo Anônimo

O app usa autenticação anônima do Firebase:

```javascript
// useAuth.js
await signInAnonymously(auth);
```

Isso gera um UID único para cada sessão/navegador, permitindo identificar o usuário nas regras de segurança.

### Fallback de Desenvolvimento

```javascript
try {
  await signInAnonymously(auth);
} catch (error) {
  // Fallback para desenvolvimento
  setUser({ uid: "familia-diamante-dev" });
}
```

Em caso de erro, o app continua funcionando com um UID fixo (apenas para desenvolvimento).

---

## Boas Práticas para Produção

### 1. Restrições de API Firebase

No Console Firebase:
1. Vá em **Configurações do Projeto** > **Seu aplicativo**
2. Adicione restrições de domínio:
   - `localhost` (desenvolvimento)
   - `seudominio.com` (produção)

### 2. Cotas e Limites

Monitore o uso no Console Firebase:
- **Firestore:** Limite de 50.000 leituras/dia no plano Spark
- **Auth:** 50.000 usuários/mês no plano Spark

### 3. Backup de Dados

Considere exportar dados periodicamente:
```bash
# Exportar coleção do Firestore
firebase firestore:export ./backups
```

### 4. Logs e Monitoramento

Habilite o Firebase Analytics para monitorar:
- Erros de autenticação
- Falhas de escrita no Firestore
- Performance da aplicação

### 5. Atualizações de Segurança

Mantenha as dependências atualizadas:
```bash
npm audit  # Verifica vulnerabilidades
npm update  # Atualiza pacotes
```

---

## Checklist de Segurança para Produção

- [ ] Arquivo `.env` não está no repositório Git
- [ ] `.gitignore` inclui `.env` e `.env.*`
- [ ] Regras do Firestore restringem acesso por usuário autenticado
- [ ] Não há `allow read, write: if true;` nas regras
- [ ] Headers de segurança configurados no Nginx
- [ ] SSL/HTTPS habilitado com certificado válido
- [ ] Domínios restritos nas configurações do Firebase
- [ ] Autenticação anônima habilitada no Console Firebase
- [ ] Firestore Database criado e configurado
- [ ] Dependências verificadas com `npm audit`

---

## Reportando Problemas de Segurança

Se encontrar alguma vulnerabilidade de segurança:

1. Não abra uma issue pública no GitHub
2. Entre em contato diretamente com o mantenedor
3. Aguarde a correção antes de divulgar publicamente

---

## Recursos Adicionais

- [Documentação de Segurança do Firebase](https://firebase.google.com/docs/rules)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Mozilla Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)
