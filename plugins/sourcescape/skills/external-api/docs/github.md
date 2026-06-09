# GitHub

Generic HTTP client for the GitHub REST API.

**Required env vars:** `GITHUB_API_TOKEN`

**Base URL:** `https://api.github.com`

**Auth:** Bearer token

**API docs:** https://docs.github.com/en/rest

---

## Usage

```bash
stc-ext github <METHOD> <path> [--body <json>] [--headers <json>]
```

## Examples

### Users

```bash
# Get authenticated user
stc-ext github GET /user

# Get a specific user
stc-ext github GET /users/octocat

# List repos for a user
stc-ext github GET /users/octocat/repos
```

### Repositories

```bash
# Get a repo
stc-ext github GET /repos/owner/repo

# List branches
stc-ext github GET /repos/owner/repo/branches

# Get a file's contents
stc-ext github GET /repos/owner/repo/contents/path/to/file

# List commits
stc-ext github GET /repos/owner/repo/commits

# Compare two refs
stc-ext github GET /repos/owner/repo/compare/base...head
```

### Issues

```bash
# List issues
stc-ext github GET /repos/owner/repo/issues

# Get a specific issue
stc-ext github GET /repos/owner/repo/issues/123

# Create an issue
stc-ext github POST /repos/owner/repo/issues --body '{"title":"Bug report","body":"Description","labels":["bug"]}'

# Add a comment
stc-ext github POST /repos/owner/repo/issues/123/comments --body '{"body":"Looks good!"}'

# Close an issue
stc-ext github PATCH /repos/owner/repo/issues/123 --body '{"state":"closed"}'
```

### Pull Requests

```bash
# List PRs
stc-ext github GET /repos/owner/repo/pulls

# Get a specific PR
stc-ext github GET /repos/owner/repo/pulls/123

# List PR files
stc-ext github GET /repos/owner/repo/pulls/123/files

# List PR reviews
stc-ext github GET /repos/owner/repo/pulls/123/reviews

# Create a PR
stc-ext github POST /repos/owner/repo/pulls --body '{"title":"Feature","head":"feature-branch","base":"main","body":"Description"}'

# Update a PR
stc-ext github PATCH /repos/owner/repo/pulls/123 --body '{"title":"Updated title"}'

# Merge a PR
stc-ext github PUT /repos/owner/repo/pulls/123/merge --body '{"merge_method":"squash"}'
```

### Actions / Workflows

```bash
# List workflow runs
stc-ext github GET /repos/owner/repo/actions/runs

# Get a specific run
stc-ext github GET /repos/owner/repo/actions/runs/123456

# List workflows
stc-ext github GET /repos/owner/repo/actions/workflows

# Trigger a workflow
stc-ext github POST /repos/owner/repo/actions/workflows/ci.yml/dispatches --body '{"ref":"main"}'
```

### Search

```bash
# Search repos
stc-ext github GET '/search/repositories?q=language:typescript+stars:>1000'

# Search issues
stc-ext github GET '/search/issues?q=repo:owner/repo+is:open+label:bug'

# Search code
stc-ext github GET '/search/code?q=repo:owner/repo+filename:package.json'
```

### Releases

```bash
# List releases
stc-ext github GET /repos/owner/repo/releases

# Get latest release
stc-ext github GET /repos/owner/repo/releases/latest

# Create a release
stc-ext github POST /repos/owner/repo/releases --body '{"tag_name":"v1.0.0","name":"v1.0.0","body":"Release notes","draft":false}'
```
