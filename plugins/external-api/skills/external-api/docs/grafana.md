# Grafana

Query Fourthwall Grafana data sources and manage dashboards/folders.

**Required env vars:** `GRAFANA_API_KEY`

---

## Querying Data

```bash
stc-ext grafana query '<QUERY JSON>'
```

### Elasticsearch (Server Logs)

```bash
stc-ext grafana query '{"queries": [{"refId": "A", "datasource": {"type": "elasticsearch", "uid": "eejyi6nzi2qdcf"}, "query": "message:*Shops*", "metrics": [{"type": "raw_document", "id": "1"}], "timeField": "@timestamp"}], "bucketAggs": [], "from": "now-24h", "to": "now"}'
```

#### Lucene Query Fields

**Service filter:**
- `kubernetes.container.name`: [order, order-worker, memberships, shop-renderer]

**Shared fields:**
- `message` - Log payload (main field)
- `http.request.method`, `http.request.status`
- `url.domain`, `url.path`, `url.query`
- `tracking.request_id`

**order / order-worker:**
- `jobrunr.jobId`, `log.logger`, `x-hasura-shop-id`

**memberships:**
- `user.supporter_email`, `user.supporter_id`, `tracking.request_controller`

**shop-renderer:**
- `tracking.request_controller`, `tracking.shop_id`

### BigQuery (Analytics)

```bash
stc-ext grafana query '{"queries": [{"refId": "A", "datasource": {"type": "grafana-bigquery-datasource", "uid": "C7MfABMIk"}, "rawSql": "SELECT * FROM `popshopprod.analytics_prod.events_dataset` LIMIT 10", "format": 1, "connectionArgs": {"location": ""}, "datasourceId": 19, "intervalMs": 10800000, "maxDataPoints": 850}], "from": "now-24h", "to": "now"}'
```

Tables:
- `popshopprod.analytics_prod` - consolidated analytics table
- `popshopprod.analytics_282026762` - creator dashboard
- `popshopprod.analytics_331733266` - marketing website
- `popshopprod.analytics_373050007` - storefronts
- `popshopprod.analytics_408206194` - Legacy (dont use this)
- `popshopprod.analytics_514425850` - analytics for fw-apps

### Postgres

Databases:
- `orders` - uid = 000000009
- `shop-renderer` - uid = VdeBQAvVk
- `membership` - uid = dwBJQ4Qnz

```bash
stc-ext grafana query '{"queries": [{"refId": "A", "datasource": {"type": "grafana-postgresql-datasource", "uid": "000000009"}, "rawSql": "select * from orders limit 20", "format": "table", "datasourceId": 9, "intervalMs": 60000, "maxDataPoints": 1012}], "from": "1768416055363", "to": "1768419655363"}'
```

---

## Dashboard Management

When creating or updating dashboards, always validate queries first. Default folder: `Apps, APIs, Integrations`.

### List Dashboards

```bash
stc-ext grafana dashboards list                                    # List all
stc-ext grafana dashboards list 'logs'                             # Search by title
stc-ext grafana dashboards list '{"query": "logs", "limit": 10}'   # With options
```

**Options:**

| Field | Type | Description |
|-------|------|-------------|
| `query` | string | Search by title |
| `tag` | string[] | Filter by tags |
| `type` | string | `dash-db` or `dash-folder` |
| `folderIds` | number[] | Filter by folder IDs |
| `starred` | boolean | Only starred dashboards |
| `limit` | number | Max results |

### Get Dashboard

```bash
stc-ext grafana dashboards get <UID>
```

Returns `meta` (permissions, folder info, version) and `dashboard` (full definition with panels).

### Create Dashboard

```bash
stc-ext grafana dashboards create '<PAYLOAD JSON>'
```

**Example:**
```bash
stc-ext grafana dashboards create '{
  "dashboard": {
    "title": "My Dashboard",
    "tags": ["monitoring"],
    "panels": [{
      "id": 1,
      "title": "Sample",
      "type": "stat",
      "gridPos": {"x": 0, "y": 0, "w": 6, "h": 4}
    }],
    "time": {"from": "now-6h", "to": "now"}
  },
  "message": "Initial creation"
}'
```

**Payload Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `dashboard.title` | Yes | Dashboard title |
| `dashboard.id` | No | `null` for new, ID for existing |
| `dashboard.uid` | No | Auto-generated if not provided |
| `dashboard.panels` | No | Array of panels |
| `dashboard.tags` | No | Array of tags |
| `dashboard.time` | No | Default time range |
| `dashboard.refresh` | No | Auto-refresh (e.g., "5m") |
| `folderUid` | No | Target folder UID |
| `message` | No | Version commit message |
| `overwrite` | No | Overwrite existing |

**Panel Types:** `stat`, `timeseries`, `table`, `logs`, `gauge`, `bargauge`, `piechart`, `text`

**Elasticsearch Panel Example:**
```bash
stc-ext grafana dashboards create '{
  "dashboard": {
    "title": "Service Logs",
    "panels": [{
      "id": 1, "title": "Logs", "type": "logs",
      "gridPos": {"x": 0, "y": 0, "w": 24, "h": 10},
      "datasource": {"type": "elasticsearch", "uid": "eejyi6nzi2qdcf"},
      "targets": [{
        "refId": "A",
        "datasource": {"type": "elasticsearch", "uid": "eejyi6nzi2qdcf"},
        "query": "kubernetes.container.name:order",
        "metrics": [{"type": "logs", "id": "1"}],
        "timeField": "@timestamp"
      }]
    }]
  }
}'
```

**BigQuery Panel Example:**
```bash
stc-ext grafana dashboards create '{
  "dashboard": {
    "title": "Analytics",
    "panels": [{
      "id": 1, "title": "Page Views", "type": "timeseries",
      "gridPos": {"x": 0, "y": 0, "w": 12, "h": 8},
      "datasource": {"type": "grafana-bigquery-datasource", "uid": "C7MfABMIk"},
      "targets": [{
        "refId": "A",
        "datasource": {"type": "grafana-bigquery-datasource", "uid": "C7MfABMIk"},
        "rawSql": "SELECT TIMESTAMP_MICROS(event_timestamp) as time, COUNT(*) as views FROM `popshopprod.analytics_prod.events_dataset` WHERE event_name = '\''page_view'\'' GROUP BY time",
        "format": 0
      }]
    }]
  }
}'
```

### Update Dashboard

```bash
stc-ext grafana dashboards update '<PAYLOAD JSON>'
```

Requires `dashboard.uid`. Defaults `overwrite` to `true`.

```bash
stc-ext grafana dashboards update '{
  "dashboard": {
    "uid": "existing-uid",
    "title": "Updated Title",
    "panels": [...]
  },
  "message": "Updated panels"
}'
```

**Tip:** Use `get` to fetch the current definition, modify it, then pass to `update`.

### Delete Dashboard

```bash
stc-ext grafana dashboards delete <UID>
```

---

## Folder Management

Folders organize dashboards in Grafana.

### List Folders

```bash
stc-ext grafana folders list                       # List all
stc-ext grafana folders list '{"limit": 10}'       # With pagination
```

**Options:**

| Field | Type | Description |
|-------|------|-------------|
| `limit` | number | Max results |
| `page` | number | Page number |

### Get Folder

```bash
stc-ext grafana folders get <UID>
```

Returns folder metadata: `id`, `uid`, `title`, `url`, `version`, timestamps, and permission flags.

### Create Folder

```bash
stc-ext grafana folders create '{"title": "My Folder"}'
stc-ext grafana folders create "My Folder"                                    # Simple string
stc-ext grafana folders create '{"title": "Nested", "parentUid": "parent"}'   # Nested folder
```

**Payload Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `title` | Yes | Folder title |
| `uid` | No | Custom UID (auto-generated if omitted) |
| `parentUid` | No | Parent folder for nesting |

### Update Folder

```bash
stc-ext grafana folders update '{"uid": "abc123", "title": "New Title"}'
stc-ext grafana folders update '{"uid": "abc123", "title": "New Title", "overwrite": true}'
```

**Payload Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `uid` | Yes | Folder UID to update |
| `title` | Yes | New folder title |
| `version` | No | For optimistic locking |
| `overwrite` | No | Ignore version conflicts |

### Delete Folder

**WARNING:** Deleting a folder deletes all dashboards within it!

```bash
stc-ext grafana folders delete <UID>
stc-ext grafana folders delete <UID> '{"forceDeleteRules": true}'
```

---

## Alert Rule Management

Manage Grafana unified alerting rules via the provisioning API.

### List Alert Rules

```bash
stc-ext grafana alerts list                                    # List all
stc-ext grafana alerts list 'fe1u6puwb8ge8e'                   # Filter by folder UID
stc-ext grafana alerts list '{"folderUID": "XKhQnhm7z"}'       # Filter by folder
stc-ext grafana alerts list '{"ruleGroup": "webhooks"}'         # Filter by group
```

### Get Alert Rule

```bash
stc-ext grafana alerts get <UID>
```

Returns the full alert rule definition including queries, conditions, thresholds, labels, and notification settings.

### Create Alert Rule

```bash
stc-ext grafana alerts create '<PAYLOAD JSON>'
```

**Required Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Alert rule title |
| `folderUID` | string | Folder to contain the alert |
| `ruleGroup` | string | Rule group name (rules in the same group are evaluated together) |
| `condition` | string | RefID of the query/expression used as the alert condition |
| `data` | array | Array of queries and expressions |

**Optional Fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `for` | string | `"5m"` | Duration the condition must be true before firing |
| `noDataState` | string | `"OK"` | State when no data: `OK`, `NoData`, `Alerting` |
| `execErrState` | string | `"Error"` | State on eval error: `OK`, `Error`, `Alerting` |
| `labels` | object | | Labels for routing (e.g., `{"recipient": "backend_team"}`) |
| `annotations` | object | | Annotations (e.g., `{"summary": "..."}`) |
| `isPaused` | boolean | `false` | Whether the alert is paused |
| `notification_settings` | object | | Direct notification routing (e.g., `{"receiver": "Slack #backend-alerts"}`) |

**Example: Elasticsearch log-based alert**
```bash
stc-ext grafana alerts create '{
  "title": "High webhook failure rate",
  "folderUID": "fe1u6puwb8ge8e",
  "ruleGroup": "webhooks",
  "condition": "C",
  "for": "5m",
  "data": [
    {
      "refId": "A",
      "datasourceUid": "eejyi6nzi2qdcf",
      "relativeTimeRange": {"from": 3600, "to": 0},
      "model": {
        "datasource": {"type": "elasticsearch", "uid": "eejyi6nzi2qdcf"},
        "query": "log.logger:*WebhookSendEvent* AND log.level:WARN AND kubernetes.container.name:order-worker AND NOT message:*200* AND NOT message:*201* AND NOT message:*204*",
        "metrics": [{"type": "count", "id": "1"}],
        "timeField": "@timestamp",
        "refId": "A"
      }
    },
    {
      "refId": "B",
      "datasourceUid": "__expr__",
      "relativeTimeRange": {"from": 0, "to": 0},
      "model": {"type": "reduce", "expression": "A", "reducer": "last", "refId": "B"}
    },
    {
      "refId": "C",
      "datasourceUid": "__expr__",
      "relativeTimeRange": {"from": 0, "to": 0},
      "model": {
        "type": "threshold",
        "expression": "B",
        "refId": "C",
        "conditions": [{"evaluator": {"type": "gt", "params": [100]}}]
      }
    }
  ],
  "labels": {"recipient": "backend_team"},
  "annotations": {"summary": "Webhook failure count exceeded 100 in the last hour"},
  "notification_settings": {"receiver": "Slack #backend-alerts"}
}'
```

**Example: Postgres query-based alert**
```bash
stc-ext grafana alerts create '{
  "title": "Webhook processing delay",
  "folderUID": "fe1u6puwb8ge8e",
  "ruleGroup": "webhooks",
  "condition": "C",
  "for": "5m",
  "data": [
    {
      "refId": "A",
      "datasourceUid": "000000009",
      "relativeTimeRange": {"from": 600, "to": 0},
      "model": {
        "rawQuery": true,
        "rawSql": "SELECT count(*) FROM webhook_event WHERE state = '\''FAILED'\'' AND created_at > NOW() - INTERVAL '\''1 hour'\''",
        "format": "table",
        "refId": "A"
      }
    },
    {
      "refId": "B",
      "datasourceUid": "__expr__",
      "relativeTimeRange": {"from": 0, "to": 0},
      "model": {"type": "reduce", "expression": "A", "reducer": "last", "refId": "B"}
    },
    {
      "refId": "C",
      "datasourceUid": "__expr__",
      "relativeTimeRange": {"from": 0, "to": 0},
      "model": {
        "type": "threshold",
        "expression": "B",
        "refId": "C",
        "conditions": [{"evaluator": {"type": "gt", "params": [50]}}]
      }
    }
  ],
  "notification_settings": {"receiver": "Slack #backend-alerts"}
}'
```

### Update Alert Rule

```bash
stc-ext grafana alerts update '<PAYLOAD JSON>'
```

Requires `uid`. Fetch with `get` first, modify, then pass to `update`.

```bash
stc-ext grafana alerts update '{"uid": "existing-uid", "title": "Updated Title", ...}'
```

### Delete Alert Rule

```bash
stc-ext grafana alerts delete <UID>
```

### List Contact Points

```bash
stc-ext grafana alerts contact-points
```

Returns available notification receivers (Slack channels, email, etc.) that alerts can route to.

### Show Notification Policies

```bash
stc-ext grafana alerts policies
```

Shows the notification routing tree — how alerts are matched to contact points based on labels.
