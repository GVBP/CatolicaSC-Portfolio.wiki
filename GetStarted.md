<details open>

<summary><h2>🚀 Getting Started</h2></summary>

Siga estas etapas para configurar e executar o projeto localmente.

## Pré-requisitos

### 1. Certifique-se de que você tenha instalado em sua máquina:

- [Node.js](https://nodejs.org/) (versão 20 ou superior)
- [npm](https://www.npmjs.com/) ou [yarn](https://yarnpkg.com/) (gerenciador de pacotes)
- [vs code](https://code.visualstudio.com/download) (editor de código)
- [PostgreSQL](https://www.postgresql.org/) (para o banco de dados)

### 2. Plugin Prettier:

```bash
$ npm install -D prettier prettier-plugin-tailwindcss
```

```bash .prettierrc.json
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

### 3. Clerk:

Criar uma conta no site: https://clerk.com/

#### 3.1. Configurar sua variável de ambiente (.env.local):

> NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
>
> CLERK_SECRET_KEY

### 4. Stripe:

Criar uma conta no site: https://stripe.com/br

#### 4.1. Configurar sua variável de ambiente (.env.local):

> crie e copie o id do produto do catálogo de produtos Stripe
>
> STRIPE_PREMIUM_PLAN_PRODUCT_ID
>
> STRIPE_PREMIUM_PLAN_PRICE_ID
>
> NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
>
> STRIPE_SECRET_KEY

#### 4.2. Web Hooks (Stripe - Eventos de destinos):

#### 4.2.1. [Baixe o Stripe CLI](https://stripe.com/docs/stripe-cli#install) e faça login com sua conta Stripe:

```bash
$ stripe login
```

#### 4.2.2. Rotear eventos para seu destino:

```bash
$ stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

> STRIPE_WEBHOOK_SECRET
>
> NEXT_PUBLIC_STRIPE_CUSTOMER_PORTAL_URL

### 5. Gemini

Criar chaves de API:

> GEMINI_API_KEY

### 6. Vercel

crie uma conta no site: https://vercel.com/

> DATABASE_URL
>
> STRIPE_WEBHOOK_SECRET (Web Hooks - Stripe - Eventos de destino)

### 7. SonarCloud

crie uma conta no site: https://sonarcloud.io/login

## Configuração do Ambiente

### 1. **Clone o repositório**

```bash
git clone https://github.com/GVBP/SmartFin.git
cd SmartFin
```

### 2. **Instale as dependências**

```bash
npm install
```

ou, se estiver usando yarn:

```bash
yarn install
```

### 3. **Configure as variáveis de ambiente**

Crie um arquivo .env.local na raiz do projeto. Atualize as variáveis com as informações do seu ambiente (e.g., configurações do banco de dados, chaves de API).

Exemplo:

```env.local
DATABASE_URL="postgres://user:password@localhost:5432/seu_banco"

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=sua-chave-publica
CLERK_SECRET_KEY=sua-chave-privada

#Stripe
STRIPE_PREMIUM_PLAN_PRODUCT_ID="seu-id-produto"
STRIPE_PREMIUM_PLAN_PRICE_ID="seu-id-preco"
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="sua-chave-publica"
STRIPE_SECRET_KEY="sua-chave-privada"
STRIPE_WEBHOOK_SECRET="seu-webhook-privado"
NEXT_PUBLIC_STRIPE_CUSTOMER_PORTAL_URL="sua-url-publica-portal"

# Gemini
GEMINI_API_KEY="sua-chave-privada"

APP_URL="sua-url-aplicacao"

#Vercel
VERCEL_TOKEN="seu-token-vercel"
VERCEL_PROJECT_ID="seu-id-project"
VERCEL_ORG_ID="seu-id-org"

#SonarQube
SONAR_TOKEN="seu-token-sonar"
SONAR_HOST_URL="sua-url-sonar"
```

## Executando o Projeto

### 1. Execute as migrações do banco de dados (opcional, se aplicável):

```bash
$ npx prisma migrate dev --name init_db
```

ou, caso utilize outro sistema:

```bash
npm run migrate
```

### 2. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

ou:

```bash
yarn dev
```

### 3. Acesse a aplicação

Abra o navegador e acesse:

```bash
http://localhost:3000
```

## Testes

Para rodar os testes automatizados (se disponíveis):

### 1. Jest:

```bash
npm run test
```

```bash
yarn test
```

### 2. Cypress:

```bash
npm run cypress:run
```

```bash
yarn run cypress:run
```

</details>
