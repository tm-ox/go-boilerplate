# @boilerplate/openapi

Generates the OpenAPI 3.0 specification from ts-rest contracts. Depends on `@boilerplate/zod` for shared schemas.

The generated `openapi.json` is served by the backend at `/static/openapi.json` and rendered via [Scalar](https://scalar.com) at `GET /docs`. After adding or modifying contracts, run `bun run gen` and copy `openapi.json` to `apps/backend/static/openapi.json`.

## Generate

```sh
bun run gen     # outputs openapi.json
```

## Dev

```sh
bun dev         # compile + watch (waits for zod/dist to exist first)
```

## Build

```sh
bun build
```

## Structure

```
src/
  index.ts          OpenAPI document assembly
  gen.ts            writes openapi.json to disk
  utils.ts          operationMapper and helpers
  contracts/        ts-rest contract definitions
openapi.json        generated output (committed)
```

## Exports

```ts
import { OpenAPI } from "@boilerplate/openapi/contracts"
```
