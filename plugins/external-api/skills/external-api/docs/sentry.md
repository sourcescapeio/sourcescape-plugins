# Sentry

Inspect Sentry issues, their events, and tag distributions — read-only.

**Required env vars:** `SENTRY_API_TOKEN`
**Optional:** `SENTRY_ORG` (default `fourthwall`), `SENTRY_API_BASE` (default `https://sentry.io/api/0`; set to a region host like `https://us.sentry.io/api/0` if needed).

The token is a Sentry auth token with **read** scopes: `org:read`, `project:read`,
`event:read` (Internal Integration "Issue & Event: Read"). Create one at
`https://fourthwall.sentry.io/settings/developer-settings/` (Internal Integration)
or `…/settings/account/api/auth-tokens/` (User Auth Token). Put it in the repo
root `.env` as `SENTRY_API_TOKEN=...`.

The numeric issue ID is in the issue URL: `…/issues/<ISSUE_ID>/`.

---

## Commands

### issue — condensed summary

```bash
stc-ext sentry issue 7003390424
stc-ext sentry issue 7003390424 --json        # full API payload
```

Title, culprit, level, status, event/user counts, first/last seen, permalink.

### event — a single event's detail

```bash
stc-ext sentry event 7003390424                       # latest event
stc-ext sentry event 7003390424 --which oldest
stc-ext sentry event 7003390424 --json
```

Exception chain, stacktrace frames (most-recent first, in-app flagged),
environment, release, server, URL.

### tags — tag value distribution

```bash
stc-ext sentry tags 7003390424
```

Top values per tag (environment, release, server_name, url, …) with percentages.
Useful for correlating a Sentry spike with a Grafana/Elasticsearch slice
(release, environment, host).

### list — search issues

```bash
stc-ext sentry list --project 1495574 --query "is:unresolved" --period 24h
stc-ext sentry list --project 1495574 --sort freq --limit 25
```

Flags: `--project <id>`, `--query "<q>"` (default `is:unresolved`),
`--period <14d>`, `--sort <freq|date|new>`, `--limit <n>`, `--org <slug>`, `--json`.

---

## Aligning with Grafana

A typical correlation flow:

1. `stc-ext sentry issue <id>` — get the error signature and the first/last-seen window.
2. `stc-ext sentry tags <id>` — find the dominant `release`, `environment`, `server_name`.
3. Query Grafana for the same service/window, e.g. Elasticsearch logs:

   ```bash
   stc-ext grafana query '{"queries":[{"refId":"A","datasource":{"type":"elasticsearch","uid":"eejyi6nzi2qdcf"},"query":"kubernetes.container.name:order AND message:*<signature>*","metrics":[{"type":"raw_document","id":"1"}],"timeField":"@timestamp"}],"bucketAggs":[],"from":"now-24h","to":"now"}'
   ```

   Match the Sentry first-seen timestamp against a Grafana deploy/error-rate
   change to confirm the same incident.
