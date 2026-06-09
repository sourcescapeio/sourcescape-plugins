---
name: external-api
description: This skill is used to call external services API. This includes Gemini Search, Grafana, Axiom, Sentry, Vercel, Mabang, Zendesk, Brandfetch, Github, Gitlab, Atlassian, Cloudflare, DigitalOcean
---

# External Services API

Run `stc-ext` to interact with external services.

```bash
stc-ext <service> <command> [args]
```

## Rich Services

These services have named subcommands. See linked docs for full details.

| Service | Commands | Docs |
|---------|----------|------|
| `gemini` | `search` | [docs/gemini.md](docs/gemini.md) |
| `grafana` | `query`, `dashboards`, `folders`, `alerts` | [docs/grafana.md](docs/grafana.md) |
| `axiom` | `query`, `datasets` | [docs/axiom.md](docs/axiom.md) |
| `sentry` | `issue`, `event`, `tags`, `list` | [docs/sentry.md](docs/sentry.md) |
| `vercel` | `deploy`, `deployments`, `projects` | [docs/vercel.md](docs/vercel.md) |
| `mabang` | `order`, `orders-by-status`, `raw` | [docs/mabang.md](docs/mabang.md) |
| `zendesk-customer` | `tickets`, `brand-tickets` | [docs/zendesk-customer.md](docs/zendesk-customer.md) |
| `zendesk-creator` | `sender`, `search` | [docs/zendesk-creator.md](docs/zendesk-creator.md) |
| `brandfetch` | `svg`, `search`, `brand` | [docs/brandfetch.md](docs/brandfetch.md) |
| `etsy` | `oauth`, `api`, `refresh`, `status` | [docs/etsy.md](docs/etsy.md) |

### Quick Examples

```bash
stc-ext gemini search "What is Fourthwall?"
stc-ext grafana dashboards list
stc-ext grafana query '<payload_json>'
stc-ext axiom query '["my-dataset"] | limit 10' --start now-1h
stc-ext vercel deploy ./my-page '{"name": "envy-tmp-my-page"}'
stc-ext vercel projects list
stc-ext mabang order CT-G2NQ1U7S
stc-ext zendesk-customer tickets john@example.com
stc-ext zendesk-creator search "Bookvault integration"
stc-ext zendesk-creator sender alex@bookvault.app
stc-ext brandfetch svg supabase.com > supabase.svg
stc-ext etsy oauth                                    # stand up receiver+tunnel, run PKCE flow
stc-ext etsy api GET /v3/application/users/12345678
stc-ext brandfetch search "supabase"
```

## Generic HTTP Services

These services use raw HTTP method + path. See linked docs for full examples.

```bash
stc-ext <service> <METHOD> <path> [--body <json>] [--headers <json>]
```

| Service | Base URL | Auth | Docs |
|---------|----------|------|------|
| `github` | `https://api.github.com` | Bearer token (`GITHUB_API_TOKEN`) | [docs/github.md](docs/github.md) |
| `gitlab` | `$GITLAB_BASE_URL` | Private token (`GITLAB_API_TOKEN`) | [docs/gitlab.md](docs/gitlab.md) |
| `atlassian` | `$ATLASSIAN_BASE_URL` | Basic auth (`ATLASSIAN_EMAIL` + `ATLASSIAN_API_TOKEN`) | [docs/atlassian.md](docs/atlassian.md) |
| `cloudflare` | `https://api.cloudflare.com/client/v4` | Bearer token (`CLOUDFLARE_API_TOKEN`) | [docs/cloudflare.md](docs/cloudflare.md) |
| `digitalocean` | `https://api.digitalocean.com/v2` | Bearer token (`DIGITALOCEAN_API_TOKEN`) | [docs/digitalocean.md](docs/digitalocean.md) |

### Quick Examples

```bash
stc-ext github GET /user
stc-ext github POST /repos/owner/repo/issues --body '{"title":"Bug report"}'
stc-ext gitlab GET /api/v4/user
stc-ext gitlab GET /api/v4/projects/123/merge_requests
stc-ext atlassian GET /rest/api/3/myself
stc-ext atlassian GET /rest/api/3/issue/PROJ-123
stc-ext cloudflare GET /zones
stc-ext cloudflare GET /zones/ZONE_ID/dns_records
stc-ext digitalocean GET /droplets
stc-ext digitalocean GET /account
```
