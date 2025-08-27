# N8N com PostgreSQL usando Docker Compose

Este projeto configura o N8N (plataforma de automação de workflows) com PostgreSQL como banco de dados usando Docker Compose.

## 📋 Pré-requisitos

- Docker instalado (versão 20.10+)
- Docker Compose instalado (versão 2.0+)
- Acesso à internet para baixar as imagens

## 🚀 Instalação e Configuração

### 1. Clone ou crie o diretório do projeto

```bash
mkdir n8n-docker
cd n8n-docker
```

### 2. Crie o arquivo de variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
# N8N Configuration
SERVICE_FQDN_N8N=http://localhost:5678
SERVICE_URL_N8N=localhost:5678
GENERIC_TIMEZONE=America/Sao_Paulo
TZ=America/Sao_Paulo

# PostgreSQL Configuration  
SERVICE_USER_POSTGRES=n8n_user
SERVICE_PASSWORD_POSTGRES=sua_senha_segura_aqui
POSTGRES_DB=n8n
```

**⚠️ IMPORTANTE**: Substitua `sua_senha_segura_aqui` por uma senha forte e segura.

### 3. Copie o docker-compose.yml

Use o arquivo `docker-compose.yml` fornecido no projeto.

### 4. Inicie os serviços

```bash
docker compose up -d
```

## 📁 Estrutura do Projeto

```
n8n-docker/
├── docker-compose.yml
├── .env
└── README.md
```

## 🔧 Detalhamento do docker-compose.yml

### Serviços Configurados

#### **N8N Service**
- **Imagem**: `docker.n8n.io/n8nio/n8n:latest`
- **Porta**: 5678 (mapeada para localhost:5678)
- **Funcionalidades**:
  - Interface web para criação de workflows
  - Webhooks para automações
  - Conexão com PostgreSQL para persistência
  - Timezone configurado para America/Sao_Paulo
  - Healthcheck para monitoramento

#### **PostgreSQL Service**
- **Imagem**: `postgres:16-alpine`
- **Funcionalidades**:
  - Banco de dados para armazenar workflows e configurações
  - Dados persistidos em volume Docker
  - Healthcheck para garantir disponibilidade
  - Configuração otimizada para N8N

### Volumes Persistentes

- **n8n-data**: Armazena configurações e dados do N8N
- **postgresql-data**: Armazena dados do banco PostgreSQL

### Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `SERVICE_FQDN_N8N` | URL completa do N8N | `http://localhost:5678` |
| `SERVICE_URL_N8N` | Host e porta do N8N | `localhost:5678` |
| `GENERIC_TIMEZONE` | Timezone do sistema | `America/Sao_Paulo` |
| `TZ` | Timezone do container | `America/Sao_Paulo` |
| `SERVICE_USER_POSTGRES` | Usuário do PostgreSQL | `n8n_user` |
| `SERVICE_PASSWORD_POSTGRES` | Senha do PostgreSQL | `senha_segura` |
| `POSTGRES_DB` | Nome do banco de dados | `n8n` |

## 🌐 Acesso ao N8N

Após iniciar os containers, acesse:

**URL**: http://localhost:5678

Na primeira execução, será necessário:
1. Criar uma conta de administrador
2. Configurar as credenciais iniciais
3. Começar a criar workflows

## 📝 Comandos Úteis

### Iniciar os serviços
```bash
docker compose up -d
```

### Parar os serviços
```bash
docker compose down
```

### Ver logs em tempo real
```bash
# Todos os serviços
docker compose logs -f

# Apenas N8N
docker compose logs -f n8n

# Apenas PostgreSQL
docker compose logs -f postgresql
```

### Verificar status dos containers
```bash
docker compose ps
```

### Reiniciar um serviço específico
```bash
docker compose restart n8n
docker compose restart postgresql
```

### Backup do banco de dados
```bash
docker compose exec postgresql pg_dump -U n8n_user n8n > backup_n8n.sql
```

### Restaurar backup
```bash
docker compose exec -i postgresql psql -U n8n_user -d n8n < backup_n8n.sql
```

## 🔧 Troubleshooting

### Container não inicia
```bash
# Verificar logs de erro
docker compose logs n8n
docker compose logs postgresql

# Verificar se as portas estão em uso
sudo netstat -tlnp | grep 5678
```

### Problemas de conexão com banco
```bash
# Testar conectividade com PostgreSQL
docker compose exec n8n ping postgresql

# Verificar variáveis de ambiente
docker compose exec n8n env | grep DB_
```

### Reset completo (⚠️ apaga todos os dados)
```bash
docker compose down -v
docker compose up -d
```

## 🔒 Configurações de Segurança

### Para ambiente de produção:

1. **Use senhas fortes** no arquivo `.env`
2. **Configure HTTPS** usando proxy reverso (Nginx/Traefik)
3. **Limite o acesso** usando firewall ou VPN
4. **Faça backups regulares** do banco de dados
5. **Use secrets** do Docker Swarm em vez de variáveis de ambiente

### Exemplo de configuração com Nginx:
```nginx
server {
    listen 80;
    server_name seu-dominio.com;
    
    location / {
        proxy_pass http://localhost:5678;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 📚 Recursos Adicionais

- [Documentação Oficial N8N](https://docs.n8n.io/)
- [N8N Community](https://community.n8n.io/)
- [Workflows Templates](https://n8n.io/workflows/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

