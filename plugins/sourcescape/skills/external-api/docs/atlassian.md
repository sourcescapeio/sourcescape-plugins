# Atlassian (Jira / Confluence)

Generic HTTP client for the Atlassian REST APIs.

**Required env vars:** `ATLASSIAN_EMAIL`, `ATLASSIAN_API_TOKEN`, `ATLASSIAN_BASE_URL`

**Base URL:** From `$ATLASSIAN_BASE_URL` env var

**Auth:** Basic auth (email + API token)

**API docs:**
- Jira: https://developer.atlassian.com/cloud/jira/platform/rest/v3/
- Confluence: https://developer.atlassian.com/cloud/confluence/rest/v2/

---

## Usage

```bash
stc-ext atlassian <METHOD> <path> [--body <json>] [--headers <json>]
```

## Jira Examples

### Users

```bash
# Get current user
stc-ext atlassian GET /rest/api/3/myself

# Search users
stc-ext atlassian GET '/rest/api/3/user/search?query=john'
```

### Issues

```bash
# Get an issue
stc-ext atlassian GET /rest/api/3/issue/PROJ-123

# Get issue with specific fields
stc-ext atlassian GET '/rest/api/3/issue/PROJ-123?fields=summary,status,assignee'

# Create an issue
stc-ext atlassian POST /rest/api/3/issue --body '{
  "fields": {
    "project": {"key": "PROJ"},
    "summary": "New task",
    "description": {"type": "doc", "version": 1, "content": [{"type": "paragraph", "content": [{"type": "text", "text": "Description here"}]}]},
    "issuetype": {"name": "Task"}
  }
}'

# Update an issue
stc-ext atlassian PUT /rest/api/3/issue/PROJ-123 --body '{
  "fields": {"summary": "Updated summary"}
}'

# Add a comment
stc-ext atlassian POST /rest/api/3/issue/PROJ-123/comment --body '{
  "body": {"type": "doc", "version": 1, "content": [{"type": "paragraph", "content": [{"type": "text", "text": "Comment text"}]}]}
}'

# Transition an issue (change status)
stc-ext atlassian POST /rest/api/3/issue/PROJ-123/transitions --body '{"transition": {"id": "31"}}'

# List available transitions for an issue
stc-ext atlassian GET /rest/api/3/issue/PROJ-123/transitions

# Assign an issue
stc-ext atlassian PUT /rest/api/3/issue/PROJ-123/assignee --body '{"accountId": "abc123"}'
```

### Search (JQL)

```bash
# Search with JQL
stc-ext atlassian GET '/rest/api/3/search?jql=project%3DPROJ%20AND%20status%3DOpen&maxResults=20'

# POST search (for complex JQL)
stc-ext atlassian POST /rest/api/3/search --body '{
  "jql": "project = PROJ AND status = Open ORDER BY created DESC",
  "maxResults": 20,
  "fields": ["summary", "status", "assignee", "created"]
}'
```

### Projects

```bash
# List projects
stc-ext atlassian GET /rest/api/3/project

# Get a project
stc-ext atlassian GET /rest/api/3/project/PROJ

# List project statuses
stc-ext atlassian GET /rest/api/3/project/PROJ/statuses
```

### Boards & Sprints

```bash
# List boards
stc-ext atlassian GET /rest/agile/1.0/board

# Get board sprints
stc-ext atlassian GET /rest/agile/1.0/board/123/sprint

# Get sprint issues
stc-ext atlassian GET /rest/agile/1.0/sprint/456/issue
```

## Confluence Examples

### Pages

```bash
# List pages in a space
stc-ext atlassian GET '/wiki/api/v2/pages?space-id=12345'

# Get a page
stc-ext atlassian GET /wiki/api/v2/pages/67890

# Get page body
stc-ext atlassian GET '/wiki/api/v2/pages/67890?body-format=storage'

# Search content
stc-ext atlassian GET '/wiki/rest/api/content/search?cql=type%3Dpage%20AND%20space%3DDEV'
```

### Spaces

```bash
# List spaces
stc-ext atlassian GET /wiki/api/v2/spaces

# Get a space
stc-ext atlassian GET /wiki/api/v2/spaces/12345
```
