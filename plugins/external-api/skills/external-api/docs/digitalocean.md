# DigitalOcean

Generic HTTP client for the DigitalOcean API.

**Required env vars:** `DIGITALOCEAN_API_TOKEN`

**Base URL:** `https://api.digitalocean.com/v2`

**Auth:** Bearer token

**API docs:** https://docs.digitalocean.com/reference/api/api-reference

---

## Usage

```bash
stc-ext digitalocean <METHOD> <path> [--body <json>] [--headers <json>]
```

## Examples

### Droplets

```bash
# List all droplets
stc-ext digitalocean GET /droplets

# Get a specific droplet
stc-ext digitalocean GET /droplets/DROPLET_ID

# Create a droplet
stc-ext digitalocean POST /droplets --body '{"name":"tunnel-relay","region":"nyc1","size":"s-1vcpu-512mb-10gb","image":"ubuntu-24-04-x64","ssh_keys":["fingerprint"]}'

# Delete a droplet
stc-ext digitalocean DELETE /droplets/DROPLET_ID

# List droplet actions (reboots, snapshots, etc.)
stc-ext digitalocean GET /droplets/DROPLET_ID/actions

# Reboot a droplet
stc-ext digitalocean POST /droplets/DROPLET_ID/actions --body '{"type":"reboot"}'

# Power off
stc-ext digitalocean POST /droplets/DROPLET_ID/actions --body '{"type":"power_off"}'

# Power on
stc-ext digitalocean POST /droplets/DROPLET_ID/actions --body '{"type":"power_on"}'
```

### SSH Keys

```bash
# List SSH keys
stc-ext digitalocean GET /account/keys

# Add an SSH key
stc-ext digitalocean POST /account/keys --body '{"name":"my-key","public_key":"ssh-ed25519 AAAA..."}'
```

### Domains / DNS

```bash
# List domains
stc-ext digitalocean GET /domains

# List domain records
stc-ext digitalocean GET /domains/lychee.ai/records

# Create a domain record
stc-ext digitalocean POST /domains/lychee.ai/records --body '{"type":"A","name":"tunnel","data":"104.236.124.156"}'
```

### Firewalls

```bash
# List firewalls
stc-ext digitalocean GET /firewalls

# Get a firewall
stc-ext digitalocean GET /firewalls/FIREWALL_ID
```

### Account

```bash
# Get account info
stc-ext digitalocean GET /account

# List regions
stc-ext digitalocean GET /regions

# List available sizes
stc-ext digitalocean GET /sizes

# List available images
stc-ext digitalocean GET /images?type=distribution
```
