# Azure DevOps MCP Server (Docker Wrapper)

Docker wrapper around the official [Microsoft Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp) exposing both HTTP/SSE and stdio transports for MCP clients (`central-hub STD-0009`, `app` archetype).

## Quick Start

```bash
git clone https://github.com/jonhill90/Azure-DevOps-MCP.git
cd Azure-DevOps-MCP
cp .env.example .env
# Set ADO_ORGANIZATION, ADO_PAT, and ADO_AUTH_TYPE=envvar in .env
docker network create vibes-network  # required once (external network in docker-compose.yml)
docker compose up -d
curl http://localhost:8055/health
```

## Architecture

- Wraps `@azure-devops/mcp` inside a Docker container built from `Dockerfile`.
- `src/http-wrapper.js` bridges HTTP/SSE (`/mcp`, `/health`) to the underlying MCP process.
- `start.sh` starts the server using environment variables from `.env` (never committed).

## Where to Look

| Need | Location |
|---|---|
| Step-by-step setup, client configuration, testing, and troubleshooting | [docs/runbooks/setup-and-run.md](docs/runbooks/setup-and-run.md) |
| Runbooks index | [docs/runbooks/README.md](docs/runbooks/README.md) |
| Agent rules and validation commands | [AGENTS.md](AGENTS.md) |
| HTTP/SSE wrapper implementation | `src/` |
| Container build and Compose config | `Dockerfile`, `docker-compose.yml`, `start.sh` |
| Environment variable template | `.env.example` |
