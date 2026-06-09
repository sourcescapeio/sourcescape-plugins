# Zendesk Customer

Query Zendesk customer support tickets by customer email or brand.

**Required env vars:** `ZENDESK_EMAIL`, `ZENDESK_CUSTOMER_TOKEN`

---

## Ticket Search

```bash
stc-ext zendesk-customer tickets <customer_email>
```

Searches for tickets from the last 4 months where the customer is the requester. Automatically filters out spam and auto-responder tickets (Fourthwall triggers, automations, etc.).

Example:
```bash
stc-ext zendesk-customer tickets john@example.com
```

### Output Fields

| Field | Description |
|-------|-------------|
| `id` | Zendesk ticket ID |
| `subject` | Ticket subject |
| `status` | Ticket status (new, open, pending, hold, solved, closed) |
| `priority` | Ticket priority (low, normal, high, urgent) |
| `created_at` | Ticket creation timestamp |
| `updated_at` | Last update timestamp |
| `description` | First comment / ticket body (truncated to 500 chars) |
| `tags` | Array of ticket tags |
| `channel` | How the ticket was created (email, web, api, etc.) |
| `ai_categories` | Custom field: AI Categories (field 38083432822420) |
| `cx_triage` | Custom field: CX Triage (field 41782333453076) |
| `agent_url` | Direct link to ticket in Zendesk agent UI |

---

## Brand Tickets

```bash
stc-ext zendesk-customer brand-tickets <brand_id>
```

Searches for all tickets belonging to a brand from the last 4 months. Same filtering and output format as ticket search.

Example:
```bash
stc-ext zendesk-customer brand-tickets 360004309791
```

---

## Field Selection

Add `--fields` to select specific output fields (comma-separated, no spaces):

```bash
stc-ext zendesk-customer tickets john@example.com --fields id,subject,status
stc-ext zendesk-customer brand-tickets 360004309791 --fields id,subject,status,ai_categories
```

Available fields: `id`, `subject`, `status`, `priority`, `created_at`, `updated_at`, `description`, `tags`, `channel`, `ai_categories`, `cx_triage`, `agent_url`

Works with `--csv`:
```bash
stc-ext zendesk-customer tickets john@example.com --csv --fields id,subject,status
```

---

## CSV Export

Add `--csv` to any command to get CSV output. Newlines in fields are replaced with spaces.

```bash
stc-ext zendesk-customer tickets john@example.com --csv
stc-ext zendesk-customer brand-tickets 360004309791 --csv
```

Pipe to a file for spreadsheet use:
```bash
stc-ext zendesk-customer brand-tickets 360004309791 --csv > tickets.csv
```

---

## Filtering

Both commands automatically exclude:
- **Spam**: tickets tagged with `spam`
- **Auto-responders**: tickets created via API by triggers/automations, or tagged with `auto_reply`, `autoresponder`, `proactive_ticket`, etc.
