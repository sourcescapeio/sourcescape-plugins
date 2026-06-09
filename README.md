# sourcescape-plugins

A Claude Code plugin marketplace. Currently hosts one plugin, **`sourcescape`**,
which bundles skills for working with Sourcescape tooling.

## Plugins

| Plugin | Skills | Description |
|--------|--------|-------------|
| `sourcescape` | `external-api` | Call external service APIs (Gemini, Grafana, Axiom, Sentry, Vercel, Mabang, Zendesk, Brandfetch, Etsy, GitHub, GitLab, Atlassian, Cloudflare, DigitalOcean) through one uniform CLI. |

## Install

The `external-api` skill shells out to the `stc-ext` binary, so install the
runtime first, then the plugin:

```bash
# 1. Runtime (provides the `stc-ext` command)
npm install -g @sourcescape/external

# 2. Plugin (in Claude Code)
/plugin marketplace add <owner>/sourcescape-plugins
/plugin install sourcescape@sourcescape
```

Replace `<owner>` with wherever this repository is hosted.

## Configure

Each service reads credentials from environment variables. See the
[`@sourcescape/external` README](https://www.npmjs.com/package/@sourcescape/external)
and its `.env.example` for the full list. A command errors clearly if a required
var is missing.

## Verify

```bash
stc-ext help
```

If that prints the usage banner, the plugin's commands will work.
