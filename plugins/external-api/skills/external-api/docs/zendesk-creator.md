# Zendesk Creator

Query Zendesk creator support tickets by sender email or keyword search.

**Required env vars:** `ZENDESK_CREATOR_EMAIL`, `ZENDESK_CREATOR_TOKEN`, `ZENDESK_CREATOR_SUBDOMAIN`

---

## Sender Search

```bash
stc-ext zendesk-creator sender <email>
```

Searches for tickets where the given email is the requester.

Example:
```bash
stc-ext zendesk-creator sender alex@bookvault.app
```

---

## Keyword Search

```bash
stc-ext zendesk-creator search <keywords>
```

Searches tickets by keywords (uses Zendesk search syntax under the hood).

Examples:
```bash
stc-ext zendesk-creator search "Bookvault integration"
stc-ext zendesk-creator search "shipping rates API"
```

---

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
| `agent_url` | Direct link to ticket in Zendesk agent UI |

---

## Field Selection

Add `--fields` to select specific output fields (comma-separated, no spaces):

```bash
stc-ext zendesk-creator sender alex@bookvault.app --fields id,subject,status
stc-ext zendesk-creator search "Bookvault" --fields id,subject,status,description
```

Available fields: `id`, `subject`, `status`, `priority`, `created_at`, `updated_at`, `description`, `tags`, `channel`, `agent_url`

---

## CSV Export

Add `--csv` to any command to get CSV output. Newlines in fields are replaced with spaces.

```bash
stc-ext zendesk-creator sender alex@bookvault.app --csv
stc-ext zendesk-creator search "Bookvault" --csv > bookvault-tickets.csv
```

---

## Filtering

Both commands automatically exclude:
- **Spam**: tickets tagged with `spam`
- **Auto-responders**: tickets created via API by triggers/automations, or tagged with `auto_reply`, `autoresponder`, `proactive_ticket`, etc.
