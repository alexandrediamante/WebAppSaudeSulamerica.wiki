# Deploy em Produção

Este guia cobre as opções de deploy do WebApp Saúde Sulamerica em ambiente de produção.

---

## Opção 1: Deploy Direto no Debian 13

Esta é a opção recomendada para servidores Debian/Ubuntu com acesso root.

### Pré-requisitos no Servidor

- Debian 13 (Trixie) ou Ubuntu 22.04+
- Acesso root ou sudo
- Conexão com internet

### O que o Script Faz

O script `deploy.sh` automatiza todo o processo:

| Etapa | Descrição |
|-------|-----------|
| 1 | Atualiza repositórios do sistema |
| 2 | Instala Node.js 20.x (via NodeSource) |
| 3 | Instala e configura Nginx |
| 4 | Cria diretório de deploy em `/var/www/` |
| 5 | Copia arquivos do projeto (excluindo node_modules, dist, .git) |
| 6 | Instala dependências com `npm ci` |
| 7 | Executa build de produção |
| 8 | Configura arquivo `.env` (se não existir) |
| 9 | Copia configuração do Nginx |
| 10 | Configura permissões (www-data) |
| 11 | Reinicia Nginx |
| 12 | Configura firewall UFW |

### Passo a Passo

```bash
# 1. Copie os arquivos do projeto para o servidor
scp -r ./* root@seu-servidor:/tmp/webapp/

# 2. SSH no servidor
ssh root@seu-servidor

# 3. Navegue até o diretório
cd /tmp/webapp

# 4. Execute o script de deploy
sudo ./deploy.sh
```

### Configuração do .env no Servidor

Antes ou após o deploy, edite o arquivo `.env`:

```bash
nano /var/www/webapp-saude-sulamerica/.env
```

Preencha com suas credenciais reais do Firebase.

### Comandos Úteis Após Deploy

```bash
# Verificar status do Nginx
systemctl status nginx

# Reiniciar Nginx
systemctl restart nginx

# Ver logs de erro
tail -f /var/log/nginx/webapp-saude-sulamerica-error.log

# Ver logs de acesso
tail -f /var/log/nginx/webapp-saude-sulamerica-access.log
```

---

## Opção 2: Docker

Deploy containerizado para qualquer ambiente que suporte Docker.

### Pré-requisitos

- Docker 20.10+
- Docker Compose 2.0+ (opcional)

### Usando Dockerfile Diretamente

```bash
# Build da imagem
docker build -t webapp-saude-sulamerica .

# Run do container
docker run -d \
  --name webapp-saude \
  -p 80:80 \
  --env-file .env \
  webapp-saude-sulamerica
```

### Usando Docker Compose (Recomendado)

```bash
# Primeira execução
docker-compose up -d --build

# Ver logs
docker-compose logs -f

# Parar o serviço
docker-compose down

# Atualizar após mudanças
docker-compose down
docker-compose up -d --build
```

### Configuração do docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    container_name: webapp-saude-sulamerica
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "80:80"
    restart: unless-stopped
    env_file:
      - .env
    environment:
      - NODE_ENV=production
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Comandos Docker Úteis

```bash
# Listar containers em execução
docker ps

# Ver logs do container
docker logs -f webapp-saude-sulamerica

# Reiniciar container
docker restart webapp-saude-sulamerica

# Remover container e imagem
docker-compose down --rmi all
```

---

## Configuração do Nginx

O arquivo `nginx.conf` inclui configurações otimizadas para SPA React.

### Localização

- **Deploy Debian:** `/etc/nginx/sites-available/webapp-saude-sulamerica`
- **Docker:** `/etc/nginx/conf.d/webapp.conf`

### Principais Configurações

#### 1. Compressão Gzip

```nginx
gzip on;
gzip_vary on;
gzip_comp_level 6;
gzip_types text/plain text/css application/javascript;
```

Melhora a performance reduzindo o tamanho dos arquivos transferidos.

#### 2. Headers de Segurança

```nginx
# Previne clickjacking
add_header X-Frame-Options "SAMEORIGIN" always;

# Previne MIME type sniffing
add_header X-Content-Type-Options "nosniff" always;

# Proteção XSS
add_header X-XSS-Protection "1; mode=block" always;

# Política de Referrer
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

#### 3. Cache de Assets

```nginx
# Arquivos com hash (gerados pelo Vite) - cache 1 ano
location ~* \.[a-f0-9]{8,}\.(js|css)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# HTML principal - sem cache
location / {
    try_files $uri $uri/ /index.html;
    expires -1;
    add_header Cache-Control "no-cache";
}
```

#### 4. SPA Fallback

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Redireciona todas as rotas para `index.html` (necessário para React Router).

---

## SSL/HTTPS com Let's Encrypt

### Instalação do Certbot

```bash
# Debian/Ubuntu
apt-get install -y certbot python3-certbot-nginx
```

### Obter Certificado

```bash
certbot --nginx -d seu-dominio.com
```

O Certbot irá:
1. Verificar propriedade do domínio
2. Gerar certificados SSL
3. Configurar automaticamente o Nginx
4. Configurar redirecionamento HTTP → HTTPS

### Testar Renovação

```bash
certbot renew --dry-run
```

Certificados são renovados automaticamente via cron.

### Configuração HTTPS Manual (nginx.conf)

```nginx
server {
    listen 443 ssl http2;
    server_name seu-dominio.com;
    
    ssl_certificate /etc/letsencrypt/live/seu-dominio.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seu-dominio.com/privkey.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000" always;
    
    # ... resto da configuração
}

# Redirecionamento HTTP para HTTPS
server {
    listen 80;
    server_name seu-dominio.com;
    return 301 https://$server_name$request_uri;
}
```

---

## Opção 3: PM2 (Alternativa ao Nginx)

Para ambientes onde Nginx não está disponível.

### Instalação do PM2

```bash
npm install -g pm2
```

### Configuração

Arquivo: `ecosystem.config.cjs`

```javascript
module.exports = {
  apps: [{
    name: "webapp-saude-sulamerica",
    script: "npx",
    args: "serve dist -s -l 3000",
    cwd: "/var/www/webapp-saude-sulamerica",
    instances: 1,
    autorestart: true,
    max_memory_restart: "256M",
    env: {
      NODE_ENV: "production"
    }
  }]
};
```

### Comandos PM2

```bash
# Iniciar aplicação
pm2 start ecosystem.config.cjs

# Salvar configuração
pm2 save

# Configurar startup automático
pm2 startup

# Ver status
pm2 status

# Ver logs
pm2 logs webapp-saude-sulamerica

# Reiniciar
pm2 restart webapp-saude-sulamerica
```

---

## Checklist de Deploy

- [ ] Arquivo `.env` configurado com credenciais reais
- [ ] Build executado com sucesso (`npm run build`)
- [ ] Variáveis de ambiente `VITE_*` presentes durante o build
- [ ] Nginx/PM2 configurado e rodando
- [ ] Firewall liberando porta 80 (e 443 para HTTPS)
- [ ] SSL configurado (Let's Encrypt)
- [ ] Regras do Firestore configuradas para produção
- [ ] Autenticação Firebase habilitada
- [ ] Teste de funcionalidade realizado
- [ ] Backup configurado (se necessário)

---

## Solução de Problemas

### Erro: "Cannot find module"

```bash
# Reinstalar dependências
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Erro: "Permission denied"

```bash
# Corrigir permissões
chown -R www-data:www-data /var/www/webapp-saude-sulamerica
chmod -R 755 /var/www/webapp-saude-sulamerica/dist
```

### Erro: "502 Bad Gateway"

Verifique se o Nginx está rodando:
```bash
systemctl status nginx
nginx -t  # Testar configuração
```

### Erro: "Blank page" ou "404"

Verifique se o arquivo `index.html` existe em `dist/` e se as permissões estão corretas.
