# pizza

# Pizzaria

Projeto organizado como um monorepo com aplicações independentes para a interface
web e a API:

```text
frontend/   Next.js, React e TypeScript
backend/    Express, TypeScript e Prisma
```

## Requisitos

- Node.js 20 ou superior
- npm
- PostgreSQL acessível pela API

## Configuração

Instale as dependências de cada aplicação:

```bash
npm --prefix frontend ci
npm --prefix backend ci
```

Configure as variáveis de ambiente sem versionar os arquivos `.env`:

- `frontend/.env`: `NEXT_PUBLIC_API_URL=http://localhost:3333`
- `backend/.env`: `DATABASE_URL`, `JWT_SECRET` e, para envio de imagens,
  `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` e `CLOUDINARY_API_SECRET`

Prepare o banco de dados a partir de `backend/`:

```bash
npm run db:migrate
```

## Desenvolvimento

Abra dois terminais na raiz do repositório:

```bash
npm run dev:backend
npm run dev:frontend
```

A interface estará em `http://localhost:3000` e a API em
`http://localhost:3333`.

## Build

```bash
npm run build
```

Também é possível compilar cada aplicação separadamente com `npm run
build:frontend` ou `npm run build:backend`.
