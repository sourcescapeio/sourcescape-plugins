# Brandfetch

Fetch brand assets (SVG logos, brand search, full brand profile) from [Brandfetch](https://brandfetch.com).

## Environment

| Var | Required for | Where to get |
|-----|--------------|--------------|
| `BRANDFETCH_CLIENT_ID` | `svg`, `search` | Free at [developers.brandfetch.com](https://developers.brandfetch.com) under "Logo Link" / "Brand Search". |
| `BRANDFETCH_API_KEY` | `brand` only | Same dashboard, under "Brand API". |

The `svg` and `search` endpoints are free up to 500k requests/month with just the `clientId`. The full Brand API needs a separate API key.

## Commands

### `svg` — fetch a brand's SVG logo to stdout

```bash
stc-ext brandfetch svg <domain> [options_json]
```

Writes the SVG bytes to stdout. Pipe to a file:

```bash
stc-ext brandfetch svg tiltify.com > tiltify.svg
```

Options (JSON):
- `type`: `logo` (default) | `icon` | `symbol`
- `theme`: `light` | `dark` (omit for default)
- `fallback`: `transparent` | `404` (Brandfetch's behavior when the requested variant is missing — by default Brandfetch substitutes a generated lettermark and the CLI rejects it as non-SVG)

**Examples:**

```bash
# Pipe to a file
stc-ext brandfetch svg supabase.com > supabase.svg

# Specific variant
stc-ext brandfetch svg nike.com '{"type": "symbol", "theme": "dark"}' > nike.svg
```

If a brand has no real logo on Brandfetch, the CDN returns an HTML lettermark page and the command exits 1 with a clear "response was not SVG" error. Run `stc-ext brandfetch brand <domain>` first to inspect — if `"logos": []`, Brandfetch genuinely doesn't have one.

### `search` — find brands by name

```bash
stc-ext brandfetch search <query>
```

Returns JSON array of `{ brandId, name, domain, icon, claimed }` hits.

```bash
stc-ext brandfetch search "tiltify"
stc-ext brandfetch search "supabase"
```

Useful for resolving the canonical domain to use with `svg` / `brand`.

### `brand` — fetch the full brand profile

```bash
stc-ext brandfetch brand <domain>
```

Requires `BRANDFETCH_API_KEY`. Returns the full brand JSON — colors, fonts, logos in all variants, social links, descriptions.

```bash
stc-ext brandfetch brand tiltify.com
```

## Notes

- The CDN logo URL is `https://cdn.brandfetch.io/{domain}/{theme/<theme>/}?{logo|icon|symbol}.svg?c={clientId}`. We hit it directly — Brandfetch is happy as long as the `clientId` is attached.
- Brandfetch falls back to a generated webp lettermark for brands they don't have a real vector logo for; the `svg` command refuses that and surfaces the gap rather than writing junk to stdout.
- Brandfetch also exposes PNG/WebP variants; this CLI is SVG-only by design.
