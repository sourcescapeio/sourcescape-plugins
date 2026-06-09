# Etsy

Etsy Open API v3 — OAuth 2.0 (PKCE) onboarding plus an authenticated REST passthrough.

```bash
stc-ext etsy oauth [--scopes "a b c"] [--subdomain <name>]
stc-ext etsy api <METHOD> <path> [--body <json>]
stc-ext etsy refresh
stc-ext etsy status
```

## Why a tunnel

Etsy bans `localhost`/`127.0.0.1` redirect URIs. The `oauth` command stands up a
local HTTP receiver and an frpc tunnel (the same self-hosted relay as `bun envy ngrok`),
giving a public HTTPS callback:

```
https://<subdomain>.tunnel.jurchen.xyz/callback   (default subdomain: etsy-oauth)
```

## One-time setup

1. Create an app at <https://www.etsy.com/developers/your-apps> and copy its **keystring**.
2. Put it in `.env`:
   ```
   ETSY_KEYSTRING=<your keystring>
   ```
3. In the app settings, add this exact **Callback URL**:
   ```
   https://etsy-oauth.tunnel.jurchen.xyz/callback
   ```
   (Or whatever `--subdomain` you intend to use, suffixed with `/callback`. It must match exactly.)

## OAuth flow

```bash
stc-ext etsy oauth
```

This will:
1. Generate a PKCE verifier/challenge (`S256`) and a `state`.
2. Start a local receiver and expose it via the tunnel.
3. Print the Etsy consent URL — open it in a browser and authorize.
4. Catch the redirect, validate `state`, exchange the code for tokens (PKCE — no client secret).
5. Save `access_token` + `refresh_token` to `packages/external/.etsy-tokens.json` (gitignored).

Flags:
- `--scopes "email_r shops_r transactions_r listings_r"` — space-separated Etsy scopes (this is the default set).
- `--subdomain <name>` — tunnel subdomain (default `etsy-oauth`); must match the registered callback URL.

## Making API calls

The access token lasts 1h and is auto-refreshed (refresh token lasts 90 days), so just call:

```bash
# user id is the prefix of the access token (printed after oauth / by `status`)
stc-ext etsy api GET /v3/application/users/12345678
stc-ext etsy api GET /v3/application/shops/SHOP_ID/listings/active
stc-ext etsy api POST /v3/application/shops/SHOP_ID/listings --body '{"quantity":1, ...}'
```

`path` is appended to `https://api.etsy.com` (leading slash optional). The command injects:
- `x-api-key: <ETSY_KEYSTRING>`
- `Authorization: Bearer <access_token>`

## Token management

```bash
stc-ext etsy status     # user id, scope, expiry
stc-ext etsy refresh    # force a refresh
```

## Notes

- Scopes are fixed at authorization time. To change them, re-run `oauth` with new `--scopes`.
- `frpc` must be installed on the host (`brew install frpc`).
- Relay infra: `infra_tunnel_relay` (DigitalOcean frps + Caddy wildcard TLS for `*.tunnel.jurchen.xyz`).
