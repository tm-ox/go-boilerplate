# @boilerplate/zod

Shared Zod schemas and types used across the monorepo. Extended with `@anatine/zod-openapi` for OpenAPI metadata.

## Usage

```ts
import { ... } from "@boilerplate/zod"
```

## Dev

```sh
bun dev   # compile + watch
```

## Build

```sh
bun build
```

## Structure

```
src/
  index.ts      re-exports all schemas
  health.ts     health check schemas
  utils.ts      shared utility schemas
```
