# GitLab

Generic HTTP client for the GitLab REST API.

**Required env vars:** `GITLAB_API_TOKEN`, `GITLAB_BASE_URL`

**Base URL:** From `$GITLAB_BASE_URL` env var

**Auth:** Private token header

**API docs:** https://docs.gitlab.com/api/

---

## Usage

```bash
stc-ext gitlab <METHOD> <path> [--body <json>] [--headers <json>]
```

## Examples

### Users

```bash
# Get authenticated user
stc-ext gitlab GET /api/v4/user

# List users
stc-ext gitlab GET /api/v4/users
```

### Projects

```bash
# List your projects
stc-ext gitlab GET /api/v4/projects?membership=true

# Get a project (by ID)
stc-ext gitlab GET /api/v4/projects/123

# Get a project (by path, URL-encoded)
stc-ext gitlab GET /api/v4/projects/group%2Fproject

# List project branches
stc-ext gitlab GET /api/v4/projects/123/repository/branches

# Get a file's contents
stc-ext gitlab GET '/api/v4/projects/123/repository/files/path%2Fto%2Ffile/raw?ref=main'

# List commits
stc-ext gitlab GET /api/v4/projects/123/repository/commits
```

### Merge Requests

```bash
# List MRs for a project
stc-ext gitlab GET /api/v4/projects/123/merge_requests

# List open MRs
stc-ext gitlab GET '/api/v4/projects/123/merge_requests?state=opened'

# Get a specific MR
stc-ext gitlab GET /api/v4/projects/123/merge_requests/1

# Get MR changes (diff)
stc-ext gitlab GET /api/v4/projects/123/merge_requests/1/changes

# Create a MR
stc-ext gitlab POST /api/v4/projects/123/merge_requests --body '{"source_branch":"feature","target_branch":"main","title":"Feature"}'

# Update a MR
stc-ext gitlab PUT /api/v4/projects/123/merge_requests/1 --body '{"title":"Updated title"}'

# Merge a MR
stc-ext gitlab PUT /api/v4/projects/123/merge_requests/1/merge --body '{"squash":true}'

# Add a MR note/comment
stc-ext gitlab POST /api/v4/projects/123/merge_requests/1/notes --body '{"body":"LGTM"}'

# List MR discussions
stc-ext gitlab GET /api/v4/projects/123/merge_requests/1/discussions
```

### Issues

```bash
# List issues
stc-ext gitlab GET /api/v4/projects/123/issues

# Get a specific issue
stc-ext gitlab GET /api/v4/projects/123/issues/1

# Create an issue
stc-ext gitlab POST /api/v4/projects/123/issues --body '{"title":"Bug","description":"Details","labels":"bug"}'

# Close an issue
stc-ext gitlab PUT /api/v4/projects/123/issues/1 --body '{"state_event":"close"}'
```

### Pipelines

```bash
# List pipelines
stc-ext gitlab GET /api/v4/projects/123/pipelines

# Get a pipeline
stc-ext gitlab GET /api/v4/projects/123/pipelines/456

# List pipeline jobs
stc-ext gitlab GET /api/v4/projects/123/pipelines/456/jobs

# Get job log
stc-ext gitlab GET /api/v4/projects/123/jobs/789/trace

# Retry a pipeline
stc-ext gitlab POST /api/v4/projects/123/pipelines/456/retry

# Cancel a pipeline
stc-ext gitlab POST /api/v4/projects/123/pipelines/456/cancel
```

### Groups

```bash
# List groups
stc-ext gitlab GET /api/v4/groups

# Get a group
stc-ext gitlab GET /api/v4/groups/123

# List group projects
stc-ext gitlab GET /api/v4/groups/123/projects
```

### Search

```bash
# Search within a project
stc-ext gitlab GET '/api/v4/projects/123/search?scope=blobs&search=TODO'

# Global search
stc-ext gitlab GET '/api/v4/search?scope=projects&search=my-project'
```
