# Worktrunk hooks and config

This page covers Worktrunk's configuration files, hooks, and templates. Start with [Worktrunk](Worktrunk) for setup and
everyday commands.

## Configuration files

| File                              | Scope   | Purpose                                     |
| --------------------------------- | ------- | ------------------------------------------- |
| `~/.config/worktrunk/config.toml` | You     | Worktree paths, LLM settings, personal hooks |
| `.config/wt.toml`                 | Project | Shared hooks, which need approval on first run |

```bash
wt config shell install      # Set up shell integration
wt config create             # Create your user config from a template
wt config create --project   # Create a project config
wt config show               # Show every config file and its status
```

### Where worktrees go

`worktree-path` sets the location of new worktrees. Relative paths resolve from the repository root.

```toml
# ~/.config/worktrunk/config.toml

# Default: siblings of the repository, such as ~/code/affirm.feature-auth
worktree-path = "../{{ repo }}.{{ branch | sanitize }}"

# Inside the repository
worktree-path = ".worktrees/{{ branch | sanitize }}"

# Anywhere you like
worktree-path = "/Users/you/worktrees/{{ repo }}.{{ branch | sanitize }}"
```

If you keep worktrees inside the repository, add `.worktrees/` to your global Git ignore file so they don't show up as
untracked files.

## Hooks

Hooks are shell commands that Worktrunk runs at set points in a worktree's life. A `pre-*` hook blocks, and if it fails,
Worktrunk aborts the operation. A `post-*` hook runs in the background.

| Hook          | When                                     | Blocks | Typical use                    |
| ------------- | ---------------------------------------- | ------ | ------------------------------ |
| `pre-switch`  | Before every switch                      | Yes    | Fetch the latest remote        |
| `post-switch` | After every switch                       | No     | Rename a tmux window, notify   |
| `pre-start`   | When a worktree is created               | Yes    | Install dependencies           |
| `post-start`  | When a worktree is created               | No     | Start a dev server, copy files |
| `pre-commit`  | Before any Worktrunk commit              | Yes    | Lint, format                   |
| `post-commit` | After any Worktrunk commit               | No     | Notify                         |
| `pre-merge`   | After rebasing, before merging           | Yes    | Tests, build                   |
| `post-merge`  | After a merge                            | No     | Deploy, install binaries       |
| `pre-remove`  | Before a worktree is deleted             | Yes    | Archive artefacts              |
| `post-remove` | After a worktree is removed              | No     | Stop servers and containers    |

Affirm doesn't use `wt merge`, so the merge hooks never fire here.

### A project config for Affirm

Affirm doesn't ship a `.config/wt.toml`. If you add one, something like this fits the repository's scripts:

```toml
# Install dependencies when creating a worktree
[pre-start]
install = "pnpm install"

# Copy .env and build caches in the background
[post-start]
copy = "wt step copy-ignored"

# Lint and type-check before Worktrunk commits
[pre-commit]
lint = "pnpm run lint:fix"
typecheck = "pnpm run lint:types"
```

Trunk's own Git hooks still run on every commit, so the `pre-commit` hook here mainly adds the type check.

## Template variables

Hook commands and `worktree-path` can use these variables:

| Variable               | Value                                        |
| ---------------------- | -------------------------------------------- |
| `{{ branch }}`         | Branch name                                  |
| `{{ repo }}`           | Repository directory name                    |
| `{{ worktree_path }}`  | Absolute worktree path                       |
| `{{ default_branch }}` | Default branch name                          |
| `{{ target }}`         | Merge target, in merge hooks only            |
| `{{ base }}`           | Base branch, in switch and create hooks only |

Filters change a value before Worktrunk substitutes it:

| Filter        | Effect                                  |
| ------------- | --------------------------------------- |
| `sanitize`    | Replaces `/` and `\` with `-`           |
| `sanitize_db` | Makes a database-safe identifier        |
| `hash_port`   | Turns the value into a stable port from 10000 to 19999 |

### Give each worktree its own port

`hash_port` gives each branch a stable port, so dev servers in different worktrees don't collide on port 3000:

```toml
[post-start]
server = "pnpm run dev --port {{ branch | hash_port }}"

[post-remove]
kill = "lsof -ti :{{ branch | hash_port }} -sTCP:LISTEN | xargs kill 2>/dev/null || true"
```

The Playwright suite always uses port 3010, and outside CI it reuses any server already listening there. If you run
`pnpm run test:e2e` in two worktrees at once, the second run tests the first worktree's code. Run them one at a time.

## Inspecting hooks

```bash
wt hook show        # List the configured hooks
wt hook pre-merge   # Run one hook type by hand
```
