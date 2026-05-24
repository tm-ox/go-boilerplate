# Go Boilerplate Backend

Go REST API using Echo, PostgreSQL, Redis, and New Relic.

## Requirements

- Go 1.26+
- PostgreSQL 18 (via `postgresql` package)
- Valkey 9+ (Redis-compatible, via `valkey` package)
- [Task](https://taskfile.dev) — `go install github.com/go-task/task/v3/cmd/task@latest`
- [tern](https://github.com/jackc/tern) — `go install github.com/jackc/tern/v2/cmd/tern@latest`

## Setup

### 1. Services

**PostgreSQL**

```sh
# First-time init (one-off)
sudo -u postgres initdb -D /var/lib/postgres/data

# Start / stop
sudo systemctl start postgresql
sudo systemctl stop postgresql

# Enable on boot
sudo systemctl enable postgresql
```

**Valkey (Redis-compatible)**

```sh
# Start / stop
sudo systemctl start valkey
sudo systemctl stop valkey

# Enable on boot
sudo systemctl enable valkey
```

### 2. Database

```sh
# Create the database (one-off)
sudo -u postgres createdb boilerplate

# Connect
pgcli -U postgres -d boilerplate
```

### 3. Environment

```sh
cp .env.sample .env
```

Edit `.env` as needed. Key defaults:

| Variable | Default |
|---|---|
| `BOILERPLATE_DATABASE.NAME` | `boilerplate` |
| `BOILERPLATE_DATABASE.USER` | `postgres` |
| `BOILERPLATE_SERVER.PORT` | `8080` |
| `BOILERPLATE_REDIS.ADDRESS` | `localhost:6379` |

### 4. Migrations

```sh
# Create a new migration
task migrations:new name=create_users

# Apply all migrations
task migrations:up
```

## Development

```sh
task run
```

## Endpoints

| Route | Description |
|---|---|
| `GET /status` | Health check |
| `GET /docs` | [Scalar](https://scalar.com) API reference UI — served from `static/openapi.html`, reads `static/openapi.json` |
| `GET /static/*` | Static assets (includes `openapi.json`) |
| `* /api/v1/*` | Versioned API routes |

## Tasks

| Task | Description |
|---|---|
| `task run` | Run the application |
| `task migrations:new name=<name>` | Create a new migration file |
| `task migrations:up` | Apply all pending migrations |
| `task tidy` | Format, tidy, and verify dependencies |

## Project Structure

```
cmd/              entry point
internal/
  config/         env + validation
  database/       pgx pool + migrations
  handler/        HTTP handlers
  middleware/      Echo middleware
  model/          domain types
  repository/     data access layer
  router/         route registration
  server/         Echo server setup
  service/        business logic
  testing/        test helpers + containers
```
