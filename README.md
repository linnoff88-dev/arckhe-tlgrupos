ï»¿# ê°Å¸Â¤â TLGrupos - Sistema de Gerenciamento de Membros Telegram

Sistema completo para gerenciar membros de grupos privados do Telegram com controle automêÂ¡tico de vencimento, notificaêÂ§êÂµes e interface web.

## ê°Å¸ââ¹ Funcionalidades

- ê¢Åâ¦ **Gerenciamento de Membros**: Adicionar, remover e atualizar membros
- ê¢Åâ¦ **Controle de Vencimento**: Data de expiraêÂ§êÂ£o para cada membro
- ê¢Åâ¦ **AutomaêÂ§êÂ£o Completa**:
  - RemoêÂ§êÂ£o automêÂ¡tica de membros vencidos
  - NotificaêÂ§êÂµes 7, 3 e 1 dia antes do vencimento
- ê¢Åâ¦ **Interface Web**: Dashboard para visualizaêÂ§êÂ£o e gerenciamento
- ê¢Åâ¦ **API REST**: Endpoints completos para todas as operaêÂ§êÂµes
- ê¢Åâ¦ **Logs e Auditoria**: Registro de todas as aêÂ§êÂµes
- ê¢Åâ¦ **EstatêÂ­sticas**: VisualizaêÂ§êÂ£o de membros ativos, vencidos, etc.

## ê°Å¸Ââê¯Â¸Â Arquitetura

```
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ     ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ     ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ   Frontend  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¶ê¢ââ   Next.js    ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¶ê¢ââ  Supabase   ê¢ââ
ê¢ââ  Dashboard  ê¢ââ     ê¢ââ   API Routes ê¢ââ     ê¢ââ  PostgreSQL ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË     ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË     ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                           ê¢ââ
                           ê¢âÂ¼
                    ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                    ê¢ââ  Telegram    ê¢ââ
                    ê¢ââ  Bot API     ê¢ââ
                    ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                           ê¢ââ
                           ê¢âÂ¼
                    ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
                    ê¢ââ   Grupo      ê¢ââ
                    ê¢ââ   Telegram   ê¢ââ
                    ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

## ê°Å¸Å¡â¬ InstalaêÂ§êÂ£o

### 1. PrêÂ©-requisitos

- Node.js 18+
- npm ou yarn
- Conta no Supabase
- Bot do Telegram criado via @BotFather

### 2. Clone e instale dependêÂªncias

```bash
git clone <seu-repositorio>
cd TLGrupos
npm install
```

### 3. Configure as variêÂ¡veis de ambiente

Copie o arquivo `.env.example` para `.env.local`:

```bash
cp .env.example .env.local
```

Edite `.env.local` com suas credenciais:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sua-chave-anon
SUPABASE_SERVICE_ROLE_KEY=sua-service-role-key

# Telegram Bot
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
TELEGRAM_GROUP_ID=-1001234567890

# Cron Secret
CRON_SECRET=gere-uma-chave-aleatoria-aqui

# Environment
NODE_ENV=development
```

### 4. Configure o Supabase

1. Crie um novo projeto no [Supabase](https://supabase.com)
2. Execute a migration SQL:

```bash
# Copie o conteêÂºdo de supabase/migrations/001_initial_schema.sql
# Cole no SQL Editor do Supabase Dashboard e execute
```

### 5. Configure o Bot Telegram

#### Criar o Bot

1. Abra o Telegram e procure por `@BotFather`
2. Envie `/newbot`
3. Siga as instruêÂ§êÂµes e copie o token fornecido
4. Cole o token em `TELEGRAM_BOT_TOKEN` no `.env.local`

#### Obter o ID do Grupo

1. Adicione o bot `@RawDataBot` ao seu grupo
2. Ele enviarêÂ¡ as informaêÂ§êÂµes do grupo, incluindo o `chat_id`
3. Remova o `@RawDataBot` do grupo
4. Cole o `chat_id` em `TELEGRAM_GROUP_ID` no `.env.local`

#### Adicionar o Bot como Admin

1. Adicione seu bot ao grupo
2. VêÂ¡ em configuraêÂ§êÂµes do grupo > Administradores
3. Adicione o bot como administrador
4. DêÂª as permissêÂµes:
   - ê¢Åâ¦ Adicionar usuêÂ¡rios
   - ê¢Åâ¦ Banir usuêÂ¡rios

#### Verificar ConfiguraêÂ§êÂ£o

```bash
npm run setup:bot
```

Este script verificarêÂ¡ se tudo estêÂ¡ configurado corretamente.

### 6. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse: http://localhost:3000

## ê°Å¸âÂ¡ API Endpoints

### Membros

```bash
# Listar membros
GET /api/members?status=ativo&limit=10

# Buscar membro especêÂ­fico
GET /api/members/:id

# Criar membro
POST /api/members
{
  "nome": "JoêÂ£o Silva",
  "telegram_username": "joaosilva",
  "telegram_user_id": 123456789,
  "data_vencimento": "2025-12-31",
  "email": "joao@example.com"
}

# Atualizar membro
PUT /api/members/:id
{
  "nome": "JoêÂ£o Silva Atualizado",
  "data_vencimento": "2026-01-31"
}

# Renovar assinatura
POST /api/members/:id/renew
{
  "data_vencimento": "2026-06-30"
}

# Remover membro
DELETE /api/members/:id
```

### EstatêÂ­sticas

```bash
# Obter estatêÂ­sticas
GET /api/stats
```

### Cron Jobs (protegidos por CRON_SECRET)

```bash
# Remover membros vencidos
POST /api/cron/remove-expired
Authorization: Bearer seu-cron-secret

# Enviar notificaêÂ§êÂµes
POST /api/cron/send-notifications
Authorization: Bearer seu-cron-secret
```

## ê¢Å¡â¢ê¯Â¸Â AutomaêÂ§êÂ£o (Cron Jobs)

### OpêÂ§êÂ£o 1: Crontab (Linux/Mac)

```bash
# Criar pasta de logs
mkdir -p logs

# Editar crontab
crontab -e

# Adicionar:
0 9 * * * cd /caminho/para/TLGrupos && npm run cron:send-notifications >> logs/notifications.log 2>&1
0 0 * * * cd /caminho/para/TLGrupos && npm run cron:check-expired >> logs/expired.log 2>&1
```

### OpêÂ§êÂ£o 2: Vercel Cron

Se vocêÂª fizer deploy na Vercel, os cron jobs jêÂ¡ estêÂ£o configurados no `vercel.json`:

```json
{
  "crons": [
    {
      "path": "/api/cron/send-notifications",
      "schedule": "0 9 * * *"
    },
    {
      "path": "/api/cron/remove-expired",
      "schedule": "0 0 * * *"
    }
  ]
}
```

### OpêÂ§êÂ£o 3: GitHub Actions

Crie `.github/workflows/cron.yml`:

```yaml
name: Cron Jobs

on:
  schedule:
    - cron: '0 9 * * *'  # NotificaêÂ§êÂµes êÂ s 9h
    - cron: '0 0 * * *'  # RemoêÂ§êÂµes êÂ  meia-noite

jobs:
  run-cron:
    runs-on: ubuntu-latest
    steps:
      - name: Send Notifications
        run: |
          curl -X POST https://seu-dominio.vercel.app/api/cron/send-notifications \
            -H "Authorization: Bearer ${{ secrets.CRON_SECRET }}"

      - name: Remove Expired
        run: |
          curl -X POST https://seu-dominio.vercel.app/api/cron/remove-expired \
            -H "Authorization: Bearer ${{ secrets.CRON_SECRET }}"
```

## ê°Å¸ââê¯Â¸Â Estrutura do Projeto

```
arckhe-tlgrupos/
ê¢âÅê¢ââ¬ê¢ââ¬ src/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ app/                    # Next.js App Router
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ api/               # API Routes
ê¢ââ   ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ members/       # CRUD de membros
ê¢ââ   ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ stats/         # EstatêÂ­sticas
ê¢ââ   ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ cron/          # Endpoints de automaêÂ§êÂ£o
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ dashboard/         # Interface web
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ globals.css
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ layout.tsx
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ page.tsx
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ components/            # Componentes React
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ lib/                   # Bibliotecas e utilities
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ supabase.ts       # Cliente Supabase
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ telegram.ts       # Cliente Telegram
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ services/              # LêÂ³gica de negêÂ³cio
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ member-service.ts
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ notification-service.ts
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ cron-service.ts
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ types/                 # TypeScript types
ê¢âÅê¢ââ¬ê¢ââ¬ supabase/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ migrations/            # Migrations SQL
ê¢âÅê¢ââ¬ê¢ââ¬ scripts/                   # Scripts de automaêÂ§êÂ£o
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ check-expired-members.ts
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ send-expiry-notifications.ts
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ setup-bot.ts
ê¢âÅê¢ââ¬ê¢ââ¬ .env.example               # Exemplo de variêÂ¡veis de ambiente
ê¢âÅê¢ââ¬ê¢ââ¬ package.json
ê¢âÅê¢ââ¬ê¢ââ¬ tsconfig.json
ê¢ââê¢ââ¬ê¢ââ¬ README.md
```

## ê°Å¸âÂ§ Comandos êÅ¡teis

```bash
# Desenvolvimento
npm run dev

# Build
npm run build

# ProduêÂ§êÂ£o
npm start

# Verificar configuraêÂ§êÂ£o do bot
npm run setup:bot

# Executar cron jobs manualmente
npm run cron:check-expired
npm run cron:send-notifications
```

## ê°Å¸âÅ  Database Schema

### Tabela: members

| Campo | Tipo | DescriêÂ§êÂ£o |
|-------|------|-----------|
| id | UUID | Identificador êÂºnico |
| telegram_user_id | BIGINT | ID do usuêÂ¡rio no Telegram |
| telegram_username | TEXT | Username do Telegram |
| nome | TEXT | Nome do membro |
| email | TEXT | Email (opcional) |
| data_entrada | TIMESTAMP | Data de entrada |
| data_vencimento | TIMESTAMP | Data de vencimento |
| notificado_7dias | BOOLEAN | Notificado 7 dias antes |
| notificado_3dias | BOOLEAN | Notificado 3 dias antes |
| notificado_1dia | BOOLEAN | Notificado 1 dia antes |
| status | TEXT | ativo, vencido, removido, pausado |

### Tabela: logs

Registra todas as aêÂ§êÂµes do sistema (adiêÂ§êÂµes, remoêÂ§êÂµes, notificaêÂ§êÂµes, etc).

### Tabela: config

Armazena configuraêÂ§êÂµes do sistema (templates de mensagens, etc).

## ê°Å¸Å¡â¬ Deploy

### Vercel (Recomendado)

1. FaêÂ§a push do cêÂ³digo para GitHub
2. Conecte no [Vercel](https://vercel.com)
3. Configure as variêÂ¡veis de ambiente
4. Deploy automêÂ¡tico!

### Outras OpêÂ§êÂµes

- Railway
- Render
- VPS (DigitalOcean, Hetzner, etc)

## ê°Å¸ââ SeguranêÂ§a

- Nunca commite o arquivo `.env.local`
- Use `CRON_SECRET` para proteger endpoints de automaêÂ§êÂ£o
- Configure Row Level Security (RLS) no Supabase
- Use HTTPS em produêÂ§êÂ£o

## ê°Å¸Â¤Â Contribuindo

ContribuiêÂ§êÂµes sêÂ£o bem-vindas! Sinta-se êÂ  vontade para abrir issues e pull requests.

## ê°Å¸âÂ LicenêÂ§a

ISC

## ê°Å¸â Ë Suporte

Para dêÂºvidas ou problemas:
1. Verifique os logs em `logs/`
2. Execute `npm run setup:bot` para diagnosticar problemas do bot
3. Consulte a documentaêÂ§êÂ£o do [Telegraf](https://telegraf.js.org/)
4. Consulte a documentaêÂ§êÂ£o do [Supabase](https://supabase.com/docs)

---

Feito com ê¢ÂÂ¤ê¯Â¸Â usando Next.js, Telegram Bot API e Supabase

---

Projeto  - ARCKHÉe