# Vercel

Deploy static HTML pages and manage Vercel projects/deployments.

**Required env vars:** `VERCEL_TOKEN`

---

## Deploy

```bash
stc-ext vercel deploy <DIRECTORY_PATH> [OPTIONS_JSON]
stc-ext vercel deploy '<OPTIONS_JSON_WITH_PAGES>'
```

### Options (JSON)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | directory name | Project name on Vercel (required for multi-page) |
| `production` | boolean | true | Deploy to production (gets permanent URL) |
| `pages` | PageMapping[] | - | Array of pages for multi-page sites |
| `cleanUrls` | boolean | true | Enable clean URLs (auto-generates vercel.json) |

### PageMapping

| Field | Type | Description |
|-------|------|-------------|
| `source` | string | Source directory path |
| `path` | string | Target URL path (e.g., "/", "/about", "/reports/q1") |

### Examples

**Simple deploy:**
```bash
stc-ext vercel deploy /path/to/my-page
```

**With custom project name:**
```bash
stc-ext vercel deploy /path/to/my-page '{"name": "my-custom-name"}'
```

**Deploy a deletable project (can be deleted via CLI):**
```bash
stc-ext vercel deploy /path/to/temp-page '{"name": "envy-tmp-my-test"}'
```

**Preview deploy (not production):**
```bash
stc-ext vercel deploy /path/to/my-page '{"production": false}'
```

**Multi-page deployment:**
```bash
stc-ext vercel deploy '{"name": "envy-tmp-docs", "pages": [
  {"source": "/tmp/home", "path": "/"},
  {"source": "/tmp/getting-started", "path": "/getting-started"},
  {"source": "/tmp/api-reference", "path": "/api"}
]}'
```

This creates a single Vercel project with:
- `https://envy-tmp-docs.vercel.app/` -> home page
- `https://envy-tmp-docs.vercel.app/getting-started` -> getting started
- `https://envy-tmp-docs.vercel.app/api` -> api reference

### Directory Structure

The deploy script will recursively include all files in the directory:

```
my-page/
  index.html          # Entry point
  styles.css          # Optional CSS
  fonts/
    custom.woff2      # Optional fonts
  images/
    logo.png          # Optional images
  js/
    app.js            # Optional JS
```

### Multi-Page Details

- **Clean URLs:** Auto-generated `vercel.json` with `cleanUrls: true, trailingSlash: false`
- **Auto-generated index:** When no root page (`path: "/"`) is provided, an index page listing all pages is auto-generated
- **File conflicts:** If two pages produce the same file path, deployment fails with an error
- **Content-hash idempotency:** Unchanged content is detected and deployment is skipped

### Supported File Types

`.html`, `.css`, `.js`, `.json`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.woff`, `.woff2`, `.ttf`, `.otf`, `.eot`, `.ico`, `.txt`, `.xml`, `.md`, `.map`

---

## Projects

### List Projects

```bash
stc-ext vercel projects list                      # List all projects
stc-ext vercel projects list 'envy-tmp-*'         # Filter by prefix
stc-ext vercel projects list 'my-app-*' 'test-*'  # Multiple patterns
```

Shows `[PROTECTED]` or `[DELETABLE]` status for each project.

### Delete Project

```bash
stc-ext vercel projects delete <PROJECT_NAME_OR_ID>
```

Only projects with names starting with `envy-tmp-` can be deleted via CLI. Protected projects must be deleted via the Vercel dashboard.

---

## Deployments

### List Deployments

```bash
stc-ext vercel deployments list                    # List all recent
stc-ext vercel deployments list my-project         # Filter by project
```

### Delete Deployment

```bash
stc-ext vercel deployments delete dpl_abc123xyz
stc-ext vercel deployments delete https://envy-tmp-my-test-abc123.vercel.app
```

Only deployments from `envy-tmp-` projects can be deleted via CLI.

---

## Project Protection

- **Protected:** All projects by default. Must be deleted via Vercel dashboard.
- **Deletable:** Projects with names starting with `envy-tmp-` can be deleted via CLI.
