# external-api plugin

A Claude Code skill for calling external service APIs (Gemini, Grafana, Axiom,
Sentry, Vercel, Mabang, Zendesk, Brandfetch, Etsy, GitHub, GitLab, Atlassian,
Cloudflare, DigitalOcean) through one uniform CLI.

## Install

The skill shells out to the `stc-ext` binary, so install the runtime first, then
the skill plugin:

```bash
# 1. Runtime (provides the `stc-ext` command)
npm install -g @sourcescape/external

# 2. Skill (in Claude Code)
/plugin marketplace add <owner>/<repo>
/plugin install external-api@sourcescape
```

Replace `<owner>/<repo>` with wherever this repository is hosted.

## Configure

Each service reads credentials from environment variables. See the
[`@sourcescape/external` README](https://www.npmjs.com/package/@sourcescape/external)
and its `.env.example` for the full list. A command errors clearly if a required
var is missing.

## Verify

```bash
stc-ext help
```

If that prints the usage banner, the skill's commands will work.
