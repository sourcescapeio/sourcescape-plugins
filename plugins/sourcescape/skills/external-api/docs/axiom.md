# Axiom

Run APL queries against Axiom datasets via the [Axiom REST API](https://axiom.co/docs/restapi/introduction).

**Required env vars:** `AXIOM_API_TOKEN`
**Optional:** `AXIOM_ORG_ID` — only needed when using a Personal Access Token (PAT) instead of an API token. When set, it is sent as the `x-axiom-org-id` header.

> The API token must have the `CanQuery` permission to query, and dataset-management/read permission to list datasets.

---

## Listing Datasets

Underlying call: `GET https://api.axiom.co/v1/datasets`

```bash
stc-ext axiom datasets
```

Takes no arguments. Prints the raw Axiom JSON array of datasets (each with `id`, `name`, `description`, `kind`, etc.) to stdout.

---

## Querying Data

Underlying call: `POST https://api.axiom.co/v1/datasets/_apl?format=tabular`

### Simple form (APL string)

```bash
stc-ext axiom query '["my-dataset"] | limit 10'
stc-ext axiom query '["my-dataset"] | where status == 500 | summarize count() by bin_auto(_time)' --start now-6h --end now
```

Options:
- `--start <time>` — RFC3339 (`2026-05-19T00:00:00Z`) or relative (`now-1h`). Optional.
- `--end <time>` — same formats. Optional.
- `--format tabular|legacy` — output shape. Defaults to `tabular`.

### Raw form (full JSON payload)

For fields beyond `apl`/`startTime`/`endTime` (e.g. `cursor`, `variables`, `queryOptions`):

```bash
stc-ext axiom query --raw '{"apl": "[\"my-dataset\"] | limit 10", "startTime": "now-1h", "endTime": "now"}'
```

The `--raw` payload is sent as-is and must contain an `apl` string.

---

## Notes

- The dataset name goes inside the APL query itself (`["dataset-name"] | ...`), not in the path.
- Failed auth returns HTTP `403`.
- Output is the raw Axiom JSON response printed to stdout; progress/errors go to stderr.
