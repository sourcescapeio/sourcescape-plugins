# Cloudflare

Generic HTTP client for the Cloudflare API.

**Required env vars:** `CLOUDFLARE_API_TOKEN`

**Base URL:** `https://api.cloudflare.com/client/v4`

**Auth:** Bearer token

**API docs:** https://developers.cloudflare.com/api

---

## Usage

```bash
stc-ext cloudflare <METHOD> <path> [--body <json>] [--headers <json>]
```

## Examples

### Zones

```bash
# List zones
stc-ext cloudflare GET /zones

# Get a specific zone
stc-ext cloudflare GET /zones/ZONE_ID

# List zones by name
stc-ext cloudflare GET '/zones?name=lychee.ai'
```

### DNS Records

```bash
# List DNS records for a zone
stc-ext cloudflare GET /zones/ZONE_ID/dns_records

# Get a specific DNS record
stc-ext cloudflare GET /zones/ZONE_ID/dns_records/RECORD_ID

# Create a DNS record
stc-ext cloudflare POST /zones/ZONE_ID/dns_records --body '{"type":"A","name":"tunnel","content":"104.236.124.156","proxied":false}'

# Create a wildcard DNS record
stc-ext cloudflare POST /zones/ZONE_ID/dns_records --body '{"type":"A","name":"*.tunnel","content":"104.236.124.156","proxied":false}'

# Update a DNS record
stc-ext cloudflare PATCH /zones/ZONE_ID/dns_records/RECORD_ID --body '{"content":"1.2.3.4"}'

# Delete a DNS record
stc-ext cloudflare DELETE /zones/ZONE_ID/dns_records/RECORD_ID
```

### SSL/TLS

```bash
# Get SSL setting
stc-ext cloudflare GET /zones/ZONE_ID/settings/ssl

# Set SSL mode (off, flexible, full, strict)
stc-ext cloudflare PATCH /zones/ZONE_ID/settings/ssl --body '{"value":"full"}'
```

### Firewall / WAF

```bash
# List firewall rules
stc-ext cloudflare GET /zones/ZONE_ID/firewall/rules

# List WAF packages
stc-ext cloudflare GET /zones/ZONE_ID/firewall/waf/packages
```

### Account

```bash
# Verify token
stc-ext cloudflare GET /user/tokens/verify

# List accounts
stc-ext cloudflare GET /accounts
```
