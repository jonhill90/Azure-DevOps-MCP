# Azure-DevOps-MCP: agent orientation

*(`CLAUDE.md` is a symlink to this file; edit `AGENTS.md` only.)*

**What this is:** Docker HTTP/SSE and stdio wrapper around Microsoft's official `@azure-devops/mcp` server (`central-hub STD-0009`, `app` archetype).

## Hard Rules

1. **Zero secrets or org values in git (`central-hub D-0013`).** Never commit `.env`, Azure DevOps PATs, personal workstation paths, or real organization names. Keep `.env.example` strictly placeholder-only.
2. **Auth mode invariant.** Docker Compose defaults PAT authentication to `ADO_AUTH_TYPE=envvar` (while `start.sh` accepts `env` or `envvar`). Keep `.env.example`, `docker-compose.yml`, and [docs/runbooks/setup-and-run.md](docs/runbooks/setup-and-run.md) aligned.
3. **One home per fact.** Keep `README.md` slim and put setup, client configuration, and troubleshooting steps in [docs/runbooks/setup-and-run.md](docs/runbooks/setup-and-run.md).
4. **Branch + PR discipline.** Work on a short-lived branch, keep commits SSH-signed with zero `Co-authored-by` trailers, and run syntax checks before merging.

## Where to Look

| Need | Location |
|---|---|
| Human overview and quickstart | [README.md](README.md) |
| Setup, client config, and troubleshooting runbook | [docs/runbooks/setup-and-run.md](docs/runbooks/setup-and-run.md) |
| Node HTTP/SSE wrapper source | `src/` |
| Node package metadata | `package.json` |
| Container and entrypoint files | `Dockerfile`, `docker-compose.yml`, `start.sh`, `.env.example` |

## Validation

```bash
bash -n start.sh
node --check src/*.js
```
