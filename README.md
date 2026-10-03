# ORGANIZA.AI 🚀

Plataforma SaaS completa para gerenciamento de empresas, equipes e rotinas com foco em produtividade, organização e marketing.

## 🎯 Características

- ✅ Autenticação completa (Supabase Auth)
- ✅ Sistema Multi-tenant (múltiplas empresas)
- ✅ Dashboard interativo com métricas
- ✅ Gestão de Metas com progresso visual
- ✅ Rotinas diárias/semanais com checklist
- ✅ Planejamento de Posts para redes sociais
- ✅ Geração de conteúdo com IA (OpenAI/Claude via n8n)
- ✅ Planos pagos com Stripe
- ✅ UI moderna e responsiva (Dark Mode)

## 🛠️ Stack Tecnológica

### Frontend
- **Next.js 14** (App Router)
- **React 18**
- **Tailwind CSS**
- **Framer Motion** (animações)
- **Lucide React** (ícones)

### Backend
- **Supabase** (Auth + Database)
- **n8n** (Automações e IA)
- **Stripe** (Pagamentos)
- **Next.js API Routes**

### Deploy
- **Vercel** (Frontend)
- **Railway** (n8n)

## 📦 Instalação

### 1. Clone o repositório

```bash
git clone <seu-repositorio>
cd organiza-ai
```

### 2. Configure o Supabase

1. Crie um projeto no [Supabase](https://supabase.com)
2. Execute o schema SQL em `database/schema.sql` no SQL Editor do Supabase
3. Copie as credenciais (URL e anon key)

### 3. Configure o Frontend

```bash
cd frontend
npm install
```

Crie um arquivo `.env.local`:

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
STRIPE_PRICE_ID_PRO=price_xxxxx
STRIPE_PRICE_ID_BUSINESS=price_xxxxx

# N8N
N8N_WEBHOOK_URL=https://your-n8n-instance.app/webhook

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 4. Configure o n8n

1. Deploy do n8n no Railway (ou outro serviço)
2. Importe os workflows de `backend/n8n/` no n8n
3. Configure as credenciais do OpenAI no n8n
4. Ative os workflows
5. Copie a URL do webhook (ex: `https://your-n8n.app/webhook`)

### 5. Configure o Stripe

1. Crie produtos e preços no Stripe Dashboard
2. Copie os IDs dos preços para o `.env.local`
3. Configure o webhook no Stripe apontando para:
   - URL: `https://your-app.vercel.app/api/stripe/webhook`
   - Eventos: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`

### 6. Execute o projeto

```bash
cd frontend
npm run dev
```

Acesse: http://localhost:3000

## 📁 Estrutura do Projeto

```
organiza-ai/
├── frontend/
│   ├── app/                 # Next.js App Router
│   │   ├── api/            # API Routes
│   │   ├── dashboard/      # Dashboard e páginas protegidas
│   │   ├── login/          # Autenticação
│   │   ├── register/       # Registro
│   │   ├── metas/          # Gestão de metas
│   │   ├── rotinas/        # Gestão de rotinas
│   │   ├── posts/          # Gestão de posts
│   │   └── configuracoes/  # Configurações
│   ├── components/         # Componentes React
│   │   ├── ui/            # Componentes UI (Button, Card, etc)
│   │   ├── Sidebar.jsx    # Sidebar de navegação
│   │   └── Header.jsx     # Header com perfil
│   ├── lib/               # Utilitários e configurações
│   │   ├── supabase/      # Clientes Supabase
│   │   └── utils.js       # Funções utilitárias
│   └── middleware.js      # Middleware de autenticação
│
├── backend/
│   └── n8n/               # Workflows n8n
│       ├── generate-routine.json
│       ├── generate-goals.json
│       └── generate-posts.json
│
├── database/
│   └── schema.sql         # Schema do banco de dados
│
└── README.md
```

## 🚀 Deploy

### Frontend (Vercel)

1. Conecte seu repositório ao Vercel
2. Configure as variáveis de ambiente
3. Deploy automático a cada push

### n8n (Railway)

1. Crie um novo projeto no Railway
2. Adicione o serviço n8n
3. Configure as variáveis de ambiente
4. Importe os workflows

### Banco de Dados (Supabase)

- Já está na nuvem
- Execute o schema SQL no SQL Editor

## 🔐 Autenticação

O sistema usa Supabase Auth com:
- Login/Registro
- Recuperação de senha
- Proteção de rotas via middleware
- Sessões persistentes

## 💳 Planos e Pagamentos

### Planos Disponíveis

- **Free**: Funcionalidades básicas
- **Pro**: R$ 49/mês - Funcionalidades avançadas
- **Business**: R$ 99/mês - Funcionalidades empresariais

### Integração Stripe

- Checkout sessions
- Webhooks para atualização de planos
- Controle de acesso por plano

## 🤖 Integração com IA

O sistema usa n8n + OpenAI para:
- Gerar rotinas personalizadas
- Gerar metas SMART
- Gerar ideias de posts para redes sociais

Para usar:
1. Configure a API Key do OpenAI no n8n
2. Os workflows estão prontos em `backend/n8n/`
3. As chamadas são feitas via API routes do Next.js

## 📊 Funcionalidades Principais

### Dashboard
- Visão geral de metas, rotinas e posts
- Métricas em tempo real
- Cards animados

### Metas
- Criar, editar e excluir metas
- Progresso visual
- Status automático
- Geração com IA

### Rotinas
- Rotinas diárias, semanais e mensais
- Checklist interativo
- Marcação de conclusão
- Geração com IA

### Posts
- Planejamento de conteúdo
- Múltiplas plataformas (Instagram, LinkedIn, Twitter, etc)
- Agendamento
- Geração com IA

## 🔧 Desenvolvimento

### Adicionar novos recursos

1. Crie os componentes necessários em `components/`
2. Adicione as rotas em `app/`
3. Atualize o schema SQL se necessário
4. Crie API routes em `app/api/` se necessário

### Estrutura de Dados

Veja `database/schema.sql` para entender a estrutura completa do banco de dados.

## 📝 Licença

Este projeto é privado e proprietário.

## 🤝 Contribuindo

Este é um projeto interno. Para sugestões, abra uma issue.

## 📧 Suporte

Para suporte, entre em contato através do email: suporte@organiza.ai

---

Desenvolvido com ❤️ para aumentar a produtividade e organização das empresas.

