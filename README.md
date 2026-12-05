# Dindinho

> **Repositório arquivado.** Este foi um protótipo inicial. O Dindinho evoluiu para um projeto próprio, com frontend em Angular, API em Fastify e CI, em [ForjaCorp/dindinho](https://github.com/ForjaCorp/dindinho). Esta cópia fica só como histórico.

**Finanças pessoais com contas compartilhadas**, para casais, famílias e qualquer grupo que divida despesas.

![TypeScript](https://img.shields.io/badge/TypeScript-monorepo-3178c6) ![Express](https://img.shields.io/badge/Express-4-000000) ![Prisma](https://img.shields.io/badge/Prisma-6-2d3748) ![Turso](https://img.shields.io/badge/Turso-libSQL-4ff8d2) ![Status](https://img.shields.io/badge/status-protótipo-orange)

## Estado do projeto

Protótipo. O backend tem autenticação e o CRUD de carteiras funcionando; o frontend ainda é o template do Vite. O último commit é de jul/2025 e a evolução da ideia continua no [Organizei](https://github.com/vinimvarjao/organizei). Este repositório segue aberto como referência e base de estudo.

## O que já existe

- **Autenticação:** login e logout com sessão (`express-session`), senhas com `bcryptjs` e middleware que protege as rotas.
- **Carteiras:** criar, listar, detalhar, atualizar e remover (`/api/wallets`).
- **Modelo de dados completo** no Prisma: usuários, carteiras, categorias, cartões de crédito, compras parceladas, regras de transação recorrente e transações.
- **Seed** com usuários de teste e categorias do sistema.
- **Qualidade:** ESLint, Prettier, Husky com lint-staged e orquestração de tarefas com Turborepo.

## O que o produto pretende fazer

- Registrar receitas, despesas e transferências entre carteiras.
- Controlar cartões de crédito, compras parceladas e contas recorrentes.
- Compartilhar uma conta entre duas ou mais pessoas.
- Mostrar um panorama do mês com filtros e gráficos.

O planejamento por fases está em [`docs/roadmap.md`](docs/roadmap.md).

## Stack

| Camada | Tecnologia |
| --- | --- |
| Monorepo | Yarn 4 workspaces + Turborepo |
| Backend | Node.js, Express 4, TypeScript, Prisma 6 |
| Banco | Turso (libSQL), via `@prisma/adapter-libsql` |
| Frontend | React 19, Vite (esqueleto inicial) |

## Como rodar

Requisitos: Node.js 22 e Yarn 4 (via Corepack) e uma base no [Turso](https://turso.tech).

```bash
corepack enable
yarn install
```

Crie `server/.env`:

```bash
TURSO_DB_URL=libsql://<sua-base>.turso.io
TURSO_AUTH_TOKEN=<token>
DATABASE_URL=file:./dev.db
SESSION_SECRET=<texto-aleatorio>

# Usuários criados pelo seed (repita para SEED_USER2_*)
SEED_USER1_EMAIL=
SEED_USER1_NAME=
SEED_USER1_USERNAME=
SEED_USER1_PASSWORD=
```

Aplique as migrações, rode o seed e inicie:

```bash
yarn workspace server prisma migrate deploy
yarn workspace server prisma:seed
yarn dev
```

Para testar sem o Turso, use `file:./prisma/dev.db` em `TURSO_DB_URL` e qualquer valor em `TURSO_AUTH_TOKEN`. A API sobe em `http://localhost:3000`. Rotas disponíveis: `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/status` e o CRUD em `/api/wallets`.

## Desenvolvimento

- Commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).
- Branches de feature (`feat/...`, `fix/...`, `docs/...`).
- `yarn lint` e `yarn format:check` na raiz.

## Licença

Ainda não definida.
