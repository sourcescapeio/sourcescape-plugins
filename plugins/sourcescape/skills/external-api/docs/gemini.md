# Gemini Search

Search the web using Gemini with Google Search grounding. Ask any question and get an answer backed by real search results.

**Required env vars:** `GEMINI_API_KEY`

---

## Search

```bash
stc-ext gemini search <query> [options_json]
```

**Examples:**
```bash
stc-ext gemini search "What is Fourthwall's employee count and revenue?"
stc-ext gemini search "latest React 19 features"
stc-ext gemini search "Stripe vs Shopify comparison"
stc-ext gemini search "TypeScript 5.5 release notes" '{"format": "json"}'
stc-ext gemini search "React hooks best practices" '{"systemInstruction": "Be concise, bullet points only"}'
```

**Options (JSON):**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | `"text"` \| `"json"` | `"text"` | Output format. `text` returns prose, `json` asks Gemini to structure the response as JSON |
| `systemInstruction` | string | none | Optional system instruction to guide the response |

---

## Response Format

All output goes to stdout. Status/errors go to stderr.

**Text mode (default):** Returns Gemini's answer as plain text, followed by source URLs on stderr.

**JSON mode:** Returns Gemini's answer parsed as JSON (if parseable), otherwise raw text.
