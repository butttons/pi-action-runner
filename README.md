# pi-action-runner

GitHub Action that runs AI-powered automation using [pi](https://github.com/badlogic/pi-mono) and optionally [dora](https://github.com/butttons/dora) for code intelligence.

Mention `@pi` anywhere on GitHub to trigger a response:

| Where | Trigger | What happens |
|---|---|---|
| PR comment | `@pi review` | Structured code review posted on the PR |
| PR file comment | `@pi <question>` | Reads the file in context, replies in the thread |
| Issue | `@pi <question>` | Explores the codebase, replies in the issue |
| Discussion | `@pi <question>` | Explores the codebase, replies in the discussion |

Only repository owners, members, and collaborators can trigger the action.

## Setup

### 1. Add a secret

**Option A: API key (recommended)** -- static, never expires.

Add your provider API key as a repository secret (Settings > Secrets and variables > Actions). For example, `ANTHROPIC_KEY` or `OPENAI_KEY`.

**Option B: pi auth.json** -- uses your local pi OAuth session. May need periodic rotation.

```bash
base64 -i ~/.pi/agent/auth.json | pbcopy
```

Add as `PI_AUTH` secret.

### 2. Add the workflow

```yaml
# .github/workflows/pi.yml
name: Pi
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, edited]
  discussion:
    types: [created, edited]
  discussion_comment:
    types: [created]

jobs:
  pi:
    if: |
      contains(github.event.comment.body, '@pi') ||
      contains(github.event.issue.body, '@pi') ||
      contains(github.event.discussion.body, '@pi')
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      issues: write
      discussions: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
          ref: >-
            ${{
              github.event.pull_request.head.sha ||
              (github.event.issue.pull_request && format('refs/pull/{0}/merge', github.event.issue.number)) ||
              github.sha
            }}

      - uses: butttons/pi-action-runner@main
        with:
          pi_auth: ${{ secrets.PI_AUTH }}
          # api_key: ${{ secrets.OPENCODE_API_KEY }}
          # pi_model: 'opencode-go/muse-spark-1.3-contributor'
```

## Usage

### Reliability

Every trigger ends with a visible comment — no more silent runs:

- The agent run is retried up to 3 times on transient failures or empty responses.
- Any `@pi` mention on a PR that isn't a review request is answered in PR context (previously these were silently skipped).
- If the run still fails, an error comment is posted with the failure reason instead of nothing.
- Comment `@pi retry` on any thread to re-run the last task.

### PR review

Comment on any PR:

```
@pi review
```

With additional context:

```
@pi review focus on error handling and edge cases
```

### Inline file comment

On the Files Changed tab of a PR, leave a comment on any line:

```
@pi is this safe to call concurrently?
```

```
@pi what happens if this returns null?
```

The agent reads the full file for context before responding.

### Issue

Mention `@pi` anywhere in an issue body when opening it, or in a follow-up comment:

```
We need to migrate the storage layer to D1.

@pi can you map out what currently exists and what would need to change?
```

The agent explores the codebase and posts a grounded reply.

### Discussion

Mention `@pi` in a discussion body or reply:

```
Thinking about moving all rendering to the edge.

@pi what parts of the codebase would be hardest to migrate and why?
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `api_key` | -- | API key for the model provider. Preferred over `pi_auth`. |
| `pi_auth` | -- | Base64-encoded pi `auth.json`. Fallback when `api_key` is not set. |
| `pi_model` | `opencode-go/muse-spark-1.3-contributor` | Model in `provider/model-id` format. |
| `use_dora` | `true` | Enable dora v3 code intelligence. |
| `use_github_cache` | `true` | Use GitHub Actions cache (set `false` on self-hosted runners with persistent disks). |
| `dora_version` | `latest` | Dora CLI release tag (`latest` or specific tag like `v3.0.0`). |
| `scip_install` | -- | Deprecated (unused in dora v3). |
| `dora_pre_index` | -- | Deprecated (unused in dora v3). |
| `dora_index_command` | -- | Deprecated (unused in dora v3). |
| `project_lockfile` | -- | Deprecated (unused in dora v3). |
| `system_prompt` | -- | Path to a custom system prompt for PR reviews (relative to repo root). |
| `review_template` | -- | Path to a custom review output template (relative to repo root). |
| `extra_prompt` | -- | Additional instructions appended to every review prompt. |
| `obsidian_vault_repo` | -- | GitHub repo containing an Obsidian vault (e.g., `owner/repo`). |
| `obsidian_vault_name` | -- | Vault name for `obi --vault` flag (defaults to repo name). |
| `obsidian_token` | -- | GitHub token for private vault repos (defaults to `GITHUB_TOKEN`). |
| `obsidian_prompt` | -- | Additional instructions for using the obsidian vault via `obi` CLI. |
| `exa_api_key` | -- | Exa AI API key for web search via the `exa_search` tool. |

Either `api_key` or `pi_auth` must be provided. When both are set, `api_key` takes precedence.

## Examples

### Polyglot repo / monorepo (zero-config dora v3)

Dora v3 supports TypeScript, JavaScript, Rust, Go, Python, Swift, Kotlin, Blood, Astro, SQL, and Markdown out of the box with no `pnpm install`, SCIP indexer, or pre-index setup:

```yaml
- uses: butttons/pi-action-runner@main
  with:
    pi_auth: ${{ secrets.PI_AUTH }}
    dora_version: 'latest'
```

### Without dora

Uses `git diff`, `grep`, `find`, and direct file reading only.

```yaml
- uses: butttons/pi-action-runner@main
  with:
    api_key: ${{ secrets.API_KEY }}
    use_dora: 'false'
```

### With Obsidian vault

Connect an Obsidian vault from another repo to give the agent access to documentation and architecture notes.

**Setup:**
1. Create a GitHub Personal Access Token with `contents:read` scope for your vault repo
2. Add it as a repository secret (e.g., `OBSIDIAN_TOKEN`) in the repo where the action runs

**Usage:**
```yaml
- uses: butttons/pi-action-runner@main
  with:
    api_key: ${{ secrets.API_KEY }}
    obsidian_vault_repo: 'myorg/documentation'
    obsidian_vault_name: 'Docs'  # optional, defaults to repo name
    obsidian_token: ${{ secrets.OBSIDIAN_TOKEN }}  # required for private vaults
    obsidian_prompt: |
      Before making architectural decisions, check the vault for documented patterns.
      Search for relevant docs using `obi search` and read the full notes.
```

The agent can use the `obi` CLI to query the vault:
- `obi map --vault "VaultName"` - see vault structure
- `obi read "path/to/note.md" --vault "VaultName"` - read specific notes
- `obi search "term" --vault "VaultName"` - search content
- `obi query --type worker --vault "VaultName"` - filter by frontmatter type

### With extensions (exa-search, etc.)

Extensions add custom tools to the agent. The action supports any pi-compatible extension.

**Available extensions from [pi-kit](https://github.com/butttons/pi-kit):**

| Extension | Tool | Description | Required Secret |
|-----------|------|-------------|-----------------|
| `exa-search` | `exa_search` | Web search via Exa AI | `EXA_API_KEY` |

**Setup:**

1. Add the extension's API key as a GitHub secret (e.g., `EXA_API_KEY` for exa-search)
2. Configure your workflow to clone the extensions and create a pi settings file:

```yaml
- name: Setup pi extensions
  shell: bash
  run: |
    mkdir -p "$HOME/.pi/agent/git/github.com/butttons"
    git clone --depth 1 "https://github.com/butttons/pi-kit.git" "$HOME/.pi/agent/git/github.com/butttons/pi-kit"
    cat > "$HOME/.pi/agent/settings.json" << 'EOF'
    {
      "packages": [
        {
          "source": "git:github.com/butttons/pi-kit"
        }
      ]
    }
    EOF

- uses: butttons/pi-action-runner@main
  with:
    api_key: ${{ secrets.ANTHROPIC_KEY }}
    exa_api_key: ${{ secrets.EXA_API_KEY }}
```

**Usage in prompts:**

Once configured, the agent can use extension tools:

```
@pi search for the latest React best practices and compare them to our codebase
```

```
@pi use exa_search to find documentation for the error handling pattern we're using
```

**Caching:** Extensions are cached by commit SHA for fast warm runs.

### Different model

```yaml
- uses: butttons/pi-action-runner@main
  with:
    api_key: ${{ secrets.ANTHROPIC_KEY }}
    pi_model: 'anthropic/claude-sonnet-4'
```

## Customizing prompts

### PR review

The system prompt and output template for PR reviews are fully replaceable. Defaults are in [`prompts/`](./prompts/):

- [`prompts/system-dora.md`](./prompts/system-dora.md) -- used when dora is enabled
- [`prompts/system-git.md`](./prompts/system-git.md) -- used when dora is disabled
- [`prompts/review-template.md`](./prompts/review-template.md) -- output structure

Point the inputs to your own files:

```yaml
- uses: butttons/pi-action-runner@main
  with:
    api_key: ${{ secrets.API_KEY }}
    system_prompt: '.github/review-prompt.md'
    review_template: '.github/review-template.md'
```

Use `{base_branch}` in your system prompt -- it gets replaced with the PR's target branch (e.g. `main`).

### Inline comments, issues, discussions

Drop a markdown file in `.pi/prompts/` in your repo to override the default system prompt for each handler:

| File | Overrides |
|---|---|
| `.pi/prompts/inline-comment.md` | Inline PR file comment handler |
| `.pi/prompts/issue.md` | Issue handler |
| `.pi/prompts/discussion.md` | Discussion handler |

## Caching

The action caches the following automatically:

| What | Cache key |
|---|---|
| Bun binary | Managed by `setup-bun` |
| Action `node_modules` | Hash of `bun.lock` |
| Obsidian vault (`/home/runner/obi-vaults/{vault-name}/`) | Vault repo + commit SHA |
| pi-kit extensions (`~/.pi/agent/git/github.com/butttons/pi-kit`) | pi-kit commit SHA |

Dora v3 installs as a ~2 MB native binary to `~/.local/bin/dora` (skipped on self-hosted runners when the pinned version is already installed) and maintains its own incremental cache in `~/.cache/dora/`.

## How it works

1. Validates the commenter is a repo owner, member, or collaborator.
2. Routes based on the GitHub event:
   - `issue_comment` on a PR → `@pi review` triggers a full review
   - `pull_request_review_comment` → reads the file, replies to the thread
   - `issues` / `issue_comment` on a plain issue → explores codebase, replies in the issue
   - `discussion` / `discussion_comment` → explores codebase, replies in the discussion
3. If dora is enabled: downloads the native `dora` v3 binary from GitHub Releases and verifies it with `dora status`.
4. Loads extensions from `~/.pi/agent/settings.json` if configured (cached by commit SHA).
5. Runs the pi agent with bash, read, bundled `dora` / `obi` skills, and any extension tools. The agent uses dora commands, extension tools (like `exa_search`), `git diff`, `grep`, `find`, and direct file reading to gather context.
6. Posts the response via the appropriate GitHub API (REST for PRs/issues, GraphQL for discussions).

## Requirements

- GitHub Actions runner: `ubuntu-latest`
- One of: a provider API key or a base64-encoded pi `auth.json`

## License

MIT
