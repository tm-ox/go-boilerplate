# Go Boilerplate

> Based on the tutorial by [sriniously](https://github.com/sriniously/go-boilerplate) — [YouTube](https://youtu.be/E4CSP_KixPM?si=SnuvYACvjciMTwfk)

Full-stack monorepo — Go REST API backend with TypeScript shared packages.

## Structure

```
apps/
  backend/          Go API (Echo, PostgreSQL, Redis, New Relic)
packages/
  zod/              Shared Zod schemas and types (@boilerplate/zod)
  openapi/          OpenAPI doc generation (@boilerplate/openapi)
  emails/           React Email templates (@boilerplate/emails)
```

## Requirements

- Go 1.26+
- Bun 1.3+
- Node 22+

## Setup

```sh
bun install
```

See `apps/backend/README.md` for backend-specific setup (PostgreSQL, Valkey, migrations).

## Dev

```sh
# All packages in watch mode
bun dev

# Backend only
cd apps/backend && task run
```

## Tasks

| Command | Description |
|---|---|
| `bun install` | Install all workspace dependencies |
| `bun dev` | Run all packages in dev/watch mode |
| `bun build` | Build all packages |
| `bun lint` | Lint all packages |
| `bun typecheck` | Typecheck all packages |
| `bun clean` | Clean all build artifacts and node_modules |
