# Setup and Run

Step-by-step guide to configure, launch, verify, and troubleshoot the Azure DevOps MCP Docker wrapper.

## Prerequisites

- Docker and Docker Compose
- An Azure DevOps organization and a Personal Access Token (PAT) with scopes:
  - **Code:** Read
  - **Work Items:** Read & Write
  - **Build:** Read
  - **Release:** Read
  - **Graph:** Read
  - **Wiki:** Read & Write (optional, for wiki operations)

Create a PAT at `https://dev.azure.com/YOUR_ORG/_usersSettings/tokens`.

## Steps

### 1. Create `.env`

```bash
cp .env.example .env
```

Set your placeholder values in `.env`:

```bash
ADO_ORGANIZATION=your-org-name
ADO_PAT=your-personal-access-token
ADO_AUTH_TYPE=envvar
ADO_MCP_PORT=8055
LOG_LEVEL=info
```

Use `ADO_AUTH_TYPE=envvar` for PAT-based authentication.

### 2. Create the external Docker network and start

```bash
docker network create vibes-network
docker compose up -d
```

### 3. Verify health and SSE transport

```bash
curl http://localhost:8055/health
```

Expected response: `{"status":"healthy","organization":"your-org","authType":"envvar"}`.

Test the HTTP/SSE JSON-RPC initialize call:

```bash
curl -N -X POST http://localhost:8055/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

### 4. Configure an MCP client

**HTTP/SSE transport:**

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:8055/mcp"]
    }
  }
}
```

**Direct stdio transport (local development):**

```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "docker",
      "args": ["exec", "-i", "azure-devops-mcp", "node", "/app/azure-devops-mcp/dist/index.js", "YOUR_ORG_NAME", "-a", "envvar"]
    }
  }
}
```

## If It Fails

- **`ChainedTokenCredential authentication failed`:** confirm `ADO_AUTH_TYPE=envvar` in `.env`, then restart with `docker compose down && docker compose up -d`.
- **`Environment variable 'ADO_MCP_AUTH_TOKEN' is not set`:** verify `ADO_PAT` is set in `.env` and restart the container.
- **Container will not start:** inspect `docker compose config` and `docker logs azure-devops-mcp --tail 50`, or rebuild with `docker compose build --no-cache`.
- **Reverse-proxy deployment:** terminate TLS in front of `localhost:8055`, disable proxy buffering for SSE (`proxy_buffering off`), keep secrets out of git, and set `LOG_LEVEL=info` or `warn`.

## Cleanup

```bash
docker compose down
```
