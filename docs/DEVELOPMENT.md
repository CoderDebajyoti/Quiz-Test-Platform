# Local Development

## Requirements

- Node.js 22+
- pnpm 9+
- Python 3.11+
- Docker Desktop with Compose

## Bootstrap

```powershell
corepack enable
pnpm install
Copy-Item .env.example .env

docker compose up -d
docker compose ps
```

The Compose file starts local PostgreSQL on port 5432 and Redis on port 6379. The credentials in Compose are local-development-only defaults. Do not use them in production.

App-specific run commands will be added as each workspace package is scaffolded.
