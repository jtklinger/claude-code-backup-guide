# Claude Code Backup & Restore Guide

**Current release: v2.6.0** (see [changelog](#changelog))

A config-driven system for backing up and restoring your complete Claude Code environment — settings, memory, skills, plugins, user-content directories (plans, commands, agents, output-styles, rules, hooks, scheduled-tasks), sessions, subagent transcripts, tool-result payloads, and more.

## Table of Contents

- [Overview](#overview)
- [What to Backup](#what-to-backup)
- [What NOT to Backup](#what-not-to-backup)
- [Quick Start](#quick-start)
- [Detailed Instructions](#detailed-instructions)
- [Scheduling Automatic Backups](#scheduling-automatic-backups)
- [Sanitized Export for Sharing](#sanitized-export-for-sharing)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Restoring to a Different Machine](#restoring-to-a-different-machine)
- [Keeping Machines in Sync](#keeping-machines-in-sync)
- [FAQ](#faq)
- [Changelog](#changelog)
- [Upgrading](#upgrading)
- [Versioning](#versioning)

## Overview

Claude Code stores a rich set of data across your machine: global instructions, per-project memory, installed skills, plugins, saved plans, custom commands, subagents, output styles, rules, hooks, scheduled tasks, session transcripts, subagent transcripts, tool-result payloads, and MCP server configurations. Losing any of these means rebuilding your environment from scratch.

This guide provides three scripts that back up the full Claude Code data model to a private Git repository:

- **`init.sh`** — First-time setup. Scans your projects, generates `backup-config.json`.
- **`backup.sh`** — Config-driven, modular backup with auto-commit and optional auto-push. Fully non-interactive (safe for cron).
- **`restore.sh`** — Interactive restore with per-category prompts (`--yes` for unattended; `--dry-run` to preview without writing).

Separately, `scripts/sync/` keeps several machines' settings alike from one shared folder; see [Keeping Machines in Sync](#keeping-machines-in-sync).

**Requirements:** bash 4+, git, [jq](https://jqlang.github.io/jq/); optionally [gitleaks](https://github.com/gitleaks/gitleaks) for the [secret scan](#secret-scan-of-transcripts). The scripts use associative arrays, so bash 4 or newer is required — stock macOS ships bash 3.2, so on macOS run `brew install bash` and invoke with the newer bash (e.g. `/opt/homebrew/bin/bash`). Windows Git Bash and modern Linux already ship bash 4+.

## What to Backup

The v2 system backs up every category of Claude Code data that matters for portability:

| Category | Source Location | Backup Directory | Description |
|----------|----------------|------------------|-------------|
| Global instructions | `~/.claude/CLAUDE.md` | `global/` | Custom instructions for all sessions |
| Extra context files | `~/.claude/*.md` | `global/` | Additional markdown context files |
| Root scripts | `~/.claude/*.{cmd,ps1,js,sh,py}` | `global/` | Custom scripts (MCP helpers, unlock scripts, etc.) — v2.2+ |
| Settings | `~/.claude/settings.json` | `global/` | Basic settings (e.g., alwaysThinkingEnabled) |
| Local settings | `~/.claude/settings.local.json` | `global/` | Permission rules and advanced settings |
| Keybindings | `~/.claude/keybindings.json` | `global/` | Custom key bindings |
| MCP config | `~/.claude.json` | `global/claude.json` | MCP server definitions, OAuth tokens, app state |
| Skills | `~/.claude/skills/` | `skills/` | User-installed skill packages |
| Plugins | `~/.claude/plugins/` | `plugins/` | Plugin registry (installed_plugins.json, blocklist.json, known_marketplaces.json) |
| Plugin data | `~/.claude/plugins/data/` | `plugins/data/` | Persistent plugin state (pdf-viewer, superpowers, etc.) — v2.2+ |
| Plans | `~/.claude/plans/` | `plans/` | Saved implementation plans |
| Custom commands | `~/.claude/commands/` | `commands/` | User-defined slash commands |
| Subagents | `~/.claude/agents/` | `agents/` | Custom subagent definitions (v2.1+) |
| Output styles | `~/.claude/output-styles/` | `output-styles/` | Custom output style definitions (v2.1+) |
| Rules | `~/.claude/rules/` | `rules/` | Topic-scoped instruction files (v2.1+) |
| Hooks | `~/.claude/hooks/` | `hooks/` | Hook scripts referenced by `settings.json` (v2.1+) |
| Scheduled tasks | `~/.claude/scheduled-tasks/` | `scheduled-tasks/` | User-defined scheduled task skills (v2.1+) |
| Todos | `~/.claude/todos/` | `todos/` | Per-session task state |
| Project memory | `~/.claude/projects/<name>/memory/` | `projects/<name>/memory/` | Auto memory files (MEMORY.md, topic files) |
| Session transcripts | `~/.claude/projects/<name>/*.jsonl` | `projects/<name>/sessions/` | Session data for `/resume` support |
| Subagent transcripts | `~/.claude/projects/<name>/<session-uuid>/subagents/` | `projects/<name>/subagents/<session-uuid>/` | Transcripts for subagents spawned by each session (v2.1+) |
| Tool-result payloads | `~/.claude/projects/<name>/<session-uuid>/tool-results/` | `projects/<name>/tool-results/<session-uuid>/` | Large tool-call results referenced by the session transcript (v2.1+) |

The user-content categories marked **v2.1+** (plans, commands, agents, output-styles, rules, hooks, scheduled-tasks) are driven by a shared `USER_CONTENT_DIRS` array in `backup.sh` and `restore.sh`. Adding a new category when Claude Code ships one takes a single-line edit per script.

## What NOT to Backup

These are excluded because they are sensitive, machine-specific, or regenerated automatically:

| File / Directory | Reason to Exclude |
|------------------|-------------------|
| `.credentials.json` | Authentication tokens (regenerated on login) |
| `history.jsonl` | Global prompt history — potentially huge and duplicated by session transcripts |
| `file-history/` | File operation history (machine-specific) |
| `debug/` | Debug logs and temporary data |
| `statsig/`, `telemetry/`, `cache/` | Analytics and cache data |
| `plugins/cache/`, `plugins/marketplaces/` | Re-downloaded on next launch |
| `tasks/` | Runtime state (lock files, high-watermarks) for in-flight background agents |
| `backups/` | Claude Code's own internal session auto-backups |
| `ide/`, `session-env/`, `shell-snapshots/`, `paste-cache/` | Per-session ephemeral state |

## Quick Start

### 1. Clone this guide repository

```bash
git clone https://github.com/jtklinger/claude-code-backup-guide.git
cd claude-code-backup-guide
```

### 2. Create your private backup repository

```bash
# Create a new directory for your backups (separate from this guide repo)
mkdir ~/claude-code-backup
cd ~/claude-code-backup
```

### 3. Run init.sh

The init script scans your `~/.claude/projects/` directory, lets you select which projects to include, and generates `backup-config.json`:

```bash
bash /path/to/claude-code-backup-guide/scripts/init.sh ~/claude-code-backup
```

You will see a numbered list of discovered projects. Type `all`, `none`, or specific numbers separated by spaces.

### 4. Run your first backup

```bash
bash /path/to/claude-code-backup-guide/scripts/backup.sh ~/claude-code-backup
```

The script copies all configured data categories, stages changes, and commits automatically.

### 5. Add a remote and push

```bash
cd ~/claude-code-backup
git remote add origin git@github.com:YOUR_USER/claude-code-backup.git
git push -u origin main
```

### 6. Restore on a new machine

#### Before you start

A fresh machine usually fails at `git clone` or the first commit, not at the restore.
Check these first:

- [ ] **GitHub login:** `gh auth login`, then `gh auth setup-git` so HTTPS clones and
      pushes work. Or set up an SSH key (see [SSH keys for Git access](#ssh-keys-for-git-access)).
- [ ] **Git identity:** `git config --global user.name "..."` and `user.email "..."`.
      Without them the first commit fails with "empty ident name".
- [ ] **Tools:** `jq` (see [jq not found](#jq-not-found)) and bash 4 or newer
      (`bash --version`; on macOS, `brew install bash`).
- [ ] **What your `CLAUDE.md` imports:** if it `@`-imports a file outside `~/.claude`,
      such as a shared-config repo, clone that first. The restore brings back the
      import line, not the file it points to.
- [ ] **The backup repo's exact name:** `gh repo list <user> | grep backup`. A wrong
      name gives a confusing "not found".

#### Restore

```bash
git clone git@github.com:YOUR_USER/claude-code-backup.git
cd claude-code-backup

# Preview what would change without writing anything (recommended first run
# on a laptop that already has a Claude Code install):
bash /path/to/claude-code-backup-guide/scripts/restore.sh . --dry-run

# Interactive restore (prompts for each category)
bash /path/to/claude-code-backup-guide/scripts/restore.sh .

# Or non-interactive (restore everything)
bash /path/to/claude-code-backup-guide/scripts/restore.sh . --yes
```

`--dry-run` scans every file the restore would touch and classifies it as
**NEW** (destination doesn't exist), **CHANGED** (destination differs), or
**SAME** (identical to backup). Nothing is written. Run this before a real
restore to see exactly which existing files would be overwritten.

## Detailed Instructions

### backup-config.json

The config file lives in the root of your backup repository. It controls what gets backed up:

```json
{
  "version": 1,
  "claude_dir": "~/.claude",
  "include_sessions": true,
  "include_todos": true,
  "projects": ["*"],
  "git_auto_push": false,
  "git_remote": "origin",
  "git_branch": "main"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `version` | number | Config format version (must be `1`) |
| `host` | string | Optional. The short hostname this backup repo belongs to; `backup.sh` refuses to run anywhere else unless `--force` is passed. `init.sh` sets it to the current machine |
| `claude_dir` | string | Path to Claude Code data directory (`~` is expanded) |
| `include_sessions` | boolean | Whether to back up session data per project: `.jsonl` transcripts, subagent transcripts, and tool results. Turning it off stops new copies but leaves anything already in the backup |
| `include_todos` | boolean | Whether to back up per-session todo state |
| `session_max_mb` | number | Optional, default `90`. Session `.jsonl` files larger than this many megabytes are skipped with a warning, because GitHub rejects pushes containing a file over 100 MB. `0` means no limit. A skipped file that is already in the backup is left as it was |
| `projects` | string[] | Patterns matched against directory names in `~/.claude/projects/` (see below) |
| `git_auto_push` | boolean | Push to remote after each backup commit |
| `git_remote` | string | Git remote name for auto-push |
| `git_branch` | string | Git branch name for auto-push |

**Project directory names** use Claude Code's encoding scheme where path separators become dashes (e.g., `C--Users-me-projects-myproject` represents `C:/Users/me/projects/myproject`). The `init.sh` script handles this mapping for you.

**The `projects` field is pattern-based, not a fixed list:**

- `["*"]` (the default, recommended) — discover every directory under `~/.claude/projects/` at backup time. This automatically picks up new projects **and** git worktree sessions (Claude Code creates a new project slug like `C--Users-me-projects-myproject--claude-worktrees-<name>-<hash>` for every worktree you open), which a fixed list can never keep up with since worktree names are randomly generated per-worktree.
- Exact slugs (e.g. `"C--Users-me-projects-my-app"`) — back up only that one project, no worktrees, no future additions. Use this to intentionally scope down (e.g. exclude a project with sensitive session content).
- Prefix globs (e.g. `"C--Users-me-projects-myproject*"`) — back up a project **and** all of its worktree sessions, without picking up unrelated projects. Bash glob syntax (`*`, `?`, `[...]`).
- `[]` (empty) — back up no project/session data at all. This is a deliberate opt-out, not the same as "not configured."

Mixing is fine — e.g. `["*"]` for everything, or `["C--Users-me-projects-myproject*", "C--Users-me-projects-my-app"]` to scope to two specific things.

### Backup repository layout

After running a backup, your repository will look like this:

```
claude-code-backup/
├── backup-config.json
├── .gitignore
├── global/
│   ├── CLAUDE.md
│   ├── settings.json
│   ├── settings.local.json
│   ├── keybindings.json
│   ├── claude.json              # ~/.claude.json (MCP config + OAuth)
│   ├── unlock-secrets.ps1            # v2.2+: custom root scripts (*.cmd/*.ps1/*.js/*.sh/*.py)
│   └── PROJECT-CONTEXT.md       # any extra *.md files
├── skills/
│   └── <skill-packages>/
├── plugins/
│   ├── installed_plugins.json
│   ├── blocklist.json
│   ├── known_marketplaces.json
│   └── data/                    # v2.2+: persistent plugin state
│       └── <plugin-name>/
├── plans/
│   └── <plan>.md
├── commands/
│   └── <command>.md
├── agents/                      # v2.1+: custom subagent definitions
├── output-styles/               # v2.1+: custom output style definitions
├── rules/                       # v2.1+: topic-scoped instructions
├── hooks/                       # v2.1+: hook scripts referenced by settings.json
├── scheduled-tasks/             # v2.1+: user-defined scheduled task skills
│   └── <task-name>/
│       └── SKILL.md
├── todos/
│   └── <session-id>.json
└── projects/
    └── C--Users-me-projects-myproject/
        ├── memory/
        │   ├── MEMORY.md
        │   └── <topic>.md
        ├── sessions/
        │   ├── <session-id>.jsonl
        │   └── <session-id>.meta.json
        ├── subagents/                # v2.1+: subagent transcripts, one dir per parent session
        │   └── <session-id>/
        │       ├── agent-<id>.jsonl
        │       └── agent-<id>.meta.json
        └── tool-results/             # v2.1+: large tool-call payloads
            └── <session-id>/
                └── toolu_<id>.txt
```

On restore, the backup's `subagents/<session-id>/` and `tool-results/<session-id>/` directories are replayed back to `~/.claude/projects/<name>/<session-id>/{subagents,tool-results}/` to match Claude Code's on-disk layout.

### Script reference

#### init.sh

```
Usage: bash init.sh [backup-directory]
```

- Creates the backup directory if it does not exist
- Initializes a Git repository
- Copies the `.gitignore` template
- Scans `~/.claude/projects/` and presents an interactive project selector
- Generates `backup-config.json`
- Only needs to be run once (re-run to add new projects)

#### backup.sh

```
Usage: bash backup.sh [backup-directory] [--fast] [--status] [--force] [--sanitize <output-directory>]
```

- Reads `backup-config.json` from the backup directory
- Copies all data categories (global settings, MCP config, skills, plugins, user-content dirs, todos, project data including subagent transcripts and tool-result payloads)
- Only copies files that have changed — byte-exact (`cmp`) by default, or size + mtime with `--fast`
- Removes stale files from the backup that no longer exist in the source
- Stages, commits, and optionally pushes
- Fully non-interactive — safe for cron or Task Scheduler
- If no backup-directory argument is provided, assumes the script's parent directory is the backup repo
- `--sanitize <output-directory>` produces a credential-free export in the given directory (see [Sanitized Export](#sanitized-export-for-sharing))
- `--fast` detects changes by **size + modified-time** instead of reading every byte — much faster over a large, mostly-unchanged corpus (session transcripts). Opt-in; the default stays byte-exact. Trade-off: a content change that preserves *both* size and mtime isn't detected (safe for Claude's append-only session/todo files). The first `--fast` run re-copies once to stamp preserved mtimes, then subsequent runs are fast.
- `--status` prints a health readout (last commit, total commits, remote sync, working-tree + `.git` size) for the backup directory and exits without backing up
- `--force` runs even when the config's `host` names a different machine
- Writes `backup-manifest.json` (hostname, OS, Claude Code version, script version, timestamp) to the repo root. `restore.sh` prints it and warns when the backup came from a different machine

#### restore.sh

```
Usage: bash restore.sh [backup-directory] [--yes] [--dry-run] [--skip <list> | --only <list>] [--remap <from>=<to>]...
```

- Reads `backup-config.json` from the backup directory
- Prompts interactively for each category (global settings, MCP config, skills, plugins, user-content dirs, todos, projects); only prompts for user-content categories that actually have files in the backup
- Creates timestamped backups of existing files before overwriting (e.g. `settings.json.backup.20260421_142301`). Files already identical to the backup are left alone, with no copy
- `--skip <list>` leaves out comma-separated categories; `--only <list>` restores just those. For example, `--yes --skip mcp` on a machine that already has a login. Categories: `global`, `mcp`, `skills`, `plugins`, `plans`, `commands`, `agents`, `output-styles`, `rules`, `hooks`, `scheduled-tasks`, `todos`, `projects`
- `--remap <from>=<to>` renames project folders whose name starts with `<from>` so it starts with `<to>` instead, for restoring onto another OS or home path. Repeatable; the first matching rule wins, and folders that match no rule keep their name. `--dry-run` shows each rename as `<old> -> <new>`. See [Cross-OS restores](#cross-os-restores)
- Warns when a restored `CLAUDE.md` or other global `*.md` file `@`-imports a file that doesn't exist on this machine
- `--yes` flag skips all prompts and restores everything
- **MCP config is merged, not replaced.** The backup's MCP servers are added to this machine's `~/.claude.json`; a server on both sides takes the backup's definition but keeps this machine's `env` and `headers`, where tokens live. The login, project trust, and everything else in the file stay as they are. On a machine with no `~/.claude.json`, the new file holds only the servers. `--mcp-replace` takes the backup's whole file instead, login included: for rebuilding the same machine
- **`settings.json` is merged, not replaced.** Lists such as `permissions.allow` are joined, other settings take the backup's value key by key, and this machine keeps its own `hooks`, `statusLine`, and `model`. When the backup came from another OS, entries that only work there are dropped first and each one is listed (see [Cross-OS restores](#cross-os-restores)). `--settings-replace` copies the backup's file as it is
- `--dry-run` (aliased `-n`) scans every file and classifies it as **NEW**, **CHANGED**, or **SAME** without writing anything. Implies `--yes`. Use this before a real restore to see exactly which existing files would be overwritten.
- Session files are restored from `sessions/` subdirectory back to the project root (where Claude Code expects them)
- Subagent transcripts and tool-result payloads are restored to `projects/<name>/<session-id>/{subagents,tool-results}/` to match Claude Code's on-disk layout
- Prints a verification summary with file counts and sizes (or a NEW/CHANGED/SAME summary in dry-run mode)

## Scheduling Automatic Backups

Since `backup.sh` is fully non-interactive and auto-commits, it works well as a scheduled task.

### Linux / macOS (cron)

```bash
# Run backup daily at 2:00 AM
crontab -e
# Add this line:
0 2 * * * /path/to/scripts/backup.sh /path/to/claude-code-backup >> /tmp/claude-backup.log 2>&1
```

### Windows (Task Scheduler)

1. Open Task Scheduler
2. Create a new task:
   - **Trigger:** Daily (or at logon, or whatever frequency you prefer)
   - **Action:** Start a program
   - **Program:** `C:\Program Files\Git\bin\bash.exe`
   - **Arguments:** `/path/to/scripts/backup.sh /path/to/claude-code-backup`

### Enabling auto-push

To push to your remote after every backup, edit `backup-config.json`:

```json
{
  "git_auto_push": true,
  "git_remote": "origin",
  "git_branch": "main"
}
```

The backup script attempts to push after committing. The local commit always succeeds first; if the push then fails **and `git_auto_push` is enabled**, the script logs the error and exits non-zero (so a scheduled run reports failure and the Windows watchdog notices, rather than toasting success while the off-machine copy silently ages out of sync). The commit is preserved and the next run retries the push. If `git_auto_push` is `false`, no push is attempted and the run exits 0 after committing locally.

## Sanitized Export for Sharing

The `--sanitize` flag produces a credential-free copy of your settings, safe for sharing publicly or with teammates.

### Usage

```bash
# Run backup and export sanitized copy
bash scripts/backup.sh ~/claude-code-backup --sanitize ~/claude-export

# Share the export directory
cd ~/claude-export
git init && git add -A && git commit -m "Claude Code settings template"
git remote add origin git@github.com:YOUR_USER/claude-code-template.git
git push -u origin main
```

### What gets redacted

| Data | Action |
|------|--------|
| MCP server hostnames, including standalone arguments such as `db.example.lan` (names ending in `.com`, `.net`, `.org`, `.io`, `.local`, `.lan`, `.internal`, `.home.arpa`, or `.corp`) | Replaced with `<HOSTNAME>` |
| IP addresses in MCP args | Replaced with `<HOSTNAME>` |
| MCP usernames | Replaced with `<USERNAME>` |
| SSH key paths | Replaced with `<SSH_KEY_PATH>` |
| Auth tokens / Bearer tokens | Replaced with `<AUTH_TOKEN>` |
| URLs in MCP args | Replaced with `<URL>` |
| Environment variable values | Replaced with `<REDACTED>` |
| File paths in MCP args | Replaced with `<PATH>` |
| MCP permission names | Server names replaced with `<server>` |
| OAuth account data | Removed entirely |
| App state (counters, caches) | Removed entirely |
| Sessions and todos | Excluded from export |

### What's preserved

- CLAUDE.md and extra context files (as-is)
- Settings structure (plugins, keybindings, preferences)
- MCP server names and types (structure without credentials)
- Skills, plugin registry (as-is)
- User-content directories (plans, commands, agents, output-styles, rules, hooks, scheduled-tasks) — copied as-is. **Review before sharing:** these files may reference your infrastructure, names, or internal systems. The generated `README.md` in the export flags this.
- Per-project memory (interactive selection)

Sessions, todos, subagent transcripts, and tool-result payloads are excluded from the sanitized export (they are conversation-specific and contain content that cannot be safely auto-redacted).

### Using an export on a new machine

1. Copy the export files into `~/.claude/`
2. Edit `global/claude.json` — replace `<PLACEHOLDER>` values with your server details
3. Edit `global/settings.json` — update `mcp__<server>__*` permission entries
4. Restart Claude Code

## Security

### Your backup repository MUST be private

The backup includes `~/.claude.json`, which contains:

- **MCP server configurations** with connection details
- **OAuth tokens** for authenticated MCP servers
- **App state** and other runtime data

It also includes `settings.local.json`, which may contain:

- Approved command patterns that reveal your infrastructure
- File paths and directory structures

**Never use a public repository for your backup.**

### Credential handling

Unlike v1, v2 backs up `~/.claude.json` and `settings.local.json` as-is (no sanitization). This is intentional -- sanitized files lose MCP server definitions and cannot be restored without manual reconfiguration.

The trade-off is clear: **your backup repo is sensitive and must be private.** Treat it like you would a `.env` file or SSH private key.

### Secret scan of transcripts

Session transcripts keep whatever a session printed, so a token a command echoed ends up in the backup. When [gitleaks](https://github.com/gitleaks/gitleaks) is on `PATH`, `backup.sh` scans the staged changes before each commit, using `scripts/gitleaks.toml` (gitleaks' built-in rules, minus the false positives transcripts produce):

- Every secret found is replaced with `REDACTED-BY-BACKUP-SCAN` in the **backup copy** only. `~/.claude` is never changed.
- A secret from a specific rule (a GitHub token, a private key, ...) that this machine has not redacted before makes the run exit non-zero, so a scheduler's failure alert fires. A session saw that secret, so rotate it. Hashes of redacted secrets are kept in `~/.local/state/claude-backup/redacted-secrets`, so each one alerts once.
- `generic-api-key` matches are mostly ordinary words, so they are redacted without an alert.
- `global/claude.json` and `global/settings.local.json` are not scanned: they are backed up as-is by design (above).
- If gitleaks errors, nothing is committed. Without gitleaks the scan is skipped with a warning.

Only new changes are scanned. Secrets already in the repo's history stay there; rotate them rather than rewriting history.

### If credentials are exposed

If you accidentally push to a public repo or your backup repo is compromised:

1. **Immediately** rotate all OAuth tokens and passwords in your MCP server configurations
2. Re-authenticate with Claude Code
3. Remove the repository from public access
4. Consider using `git filter-branch` or [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/) to purge history

### SSH keys for Git access

Use SSH keys (not HTTPS with tokens) for your backup repository remote. This avoids storing additional credentials in your Git config:

```bash
git remote add origin git@github.com:YOUR_USER/claude-code-backup.git
```

## Troubleshooting

### jq not found

**Problem:** `backup.sh` or `restore.sh` exits with "jq is required but not installed"

**Solution:** Install jq for your platform:

```bash
# macOS
brew install jq

# Debian/Ubuntu
sudo apt install jq

# RHEL/Rocky/Fedora
sudo dnf install jq

# Windows (winget)
winget install jqlang.jq

# Windows (scoop)
scoop install jq
```

### Push fails with "this exceeds GitHub's file size limit"

**Problem:** The backup commits locally but the push is rejected (`GH001: Large files detected`, or a file "larger than 100.00 MB"). A single session transcript has grown past GitHub's 100 MB per-file limit.

**Solution:** `backup.sh` skips session files over `session_max_mb` (default 90) and warns by name, so this should not start happening. If a file that size was committed before you had this limit, the push keeps failing until it is out of your unpushed commits. Run `git reset --soft origin/main`, then put the file back to its last pushed version with `git restore --staged --worktree <file>` (or drop it with `git rm -f <file>` if it was never pushed), and commit again. To change the limit, set `"session_max_mb"` in `backup-config.json`.

### Session files are very large

**Problem:** Backup repository grows quickly due to `.jsonl` session transcripts

**Solution:** Disable session backup if you do not need `/resume` support across machines:

```json
{
  "include_sessions": false
}
```

Or periodically clean old sessions from the backup:

```bash
# Remove session files older than 30 days from the backup
find ~/claude-code-backup/projects/*/sessions/ -name "*.jsonl" -mtime +30 -delete
```

### Memory files not restoring

**Problem:** Per-project memory (MEMORY.md, topic files) not appearing after restore

**Solutions:**

1. Verify the project would be captured by `backup-config.json`'s `projects` patterns — the default `["*"]` backs up every project, so no edit is needed unless you've scoped it down to specific slugs/globs
2. Check that the project directory name matches exactly (case-sensitive)
3. Restart Claude Code after restoring -- memory files are read on startup
4. Verify the files exist: `ls ~/.claude/projects/<project-name>/memory/`

### Clone, push, or first commit fails on a new machine

**Problem:** `git clone` reports "not found" or asks for a password, a push is refused, or
the first commit fails with "empty ident name"

**Solution:** Work through the [new-machine checklist](#before-you-start) before restoring.

### Settings not applying after restore

**Problem:** Settings do not take effect after running restore.sh

**Solution:**

1. Restart Claude Code completely (quit and relaunch)
2. Check file permissions: `ls -la ~/.claude/`
3. Verify file contents: `cat ~/.claude/settings.json`
4. Check for `.backup.*` files that may indicate the restore created backups of conflicting files
5. `settings.json` is merged, not replaced: this machine keeps its own `hooks`, `statusLine`, and `model`, and on a backup from another OS the restore drops entries that only work there and lists each one. To take the backup's file exactly as it is, run the restore again with `--settings-replace`

### MCP servers not connecting after restore

**Problem:** MCP servers show as disconnected after restoring `~/.claude.json`

**Solutions:**

1. The restore merges the backup's servers into this machine's `~/.claude.json` and keeps this machine's login and each server's local `env` and `headers`. A server that was new to this machine arrives with the backup's credentials, which may have expired -- re-authenticate with the affected services. (With `--mcp-replace`, the whole file, login included, came from the backup.)
2. Verify network connectivity to the MCP server endpoints
3. Check that any local dependencies (npm packages, binaries) are installed on the new machine
4. Run `claude mcp list` to see the current status

### Backup script reports no changes

**Problem:** `backup.sh` says "No changes detected" even though you changed settings

**Solution:** The script compares files byte-for-byte using `cmp`. If the files are identical, no commit is created. Verify the source files actually changed:

```bash
diff ~/.claude/settings.json ~/claude-code-backup/global/settings.json
```

## Restoring to a Different Machine

Field notes from a real restore (2026-11-03): one machine's backup restored onto a freshly
installed laptop, which then became a backup member in its own right. The scripts did what
they say; everything that bit was *around* them. Recorded here so the next restore goes
faster.

### The sequence that worked

1. **Pre-flight on the new machine.** `gh auth login`, then `gh auth setup-git` so HTTPS
   pushes work; `git config --global user.name` / `user.email` (a fresh box has none —
   the first commit fails with "empty ident name"); confirm `jq` and bash 4+. If you are
   not sure of the backup repo's exact name, `gh repo list <user> | grep backup` — a
   transposed word costs a confusing "not found".
2. **Clone the guide and the backup repo side by side.**
3. **Clone whatever your global `CLAUDE.md` imports first.** If it `@`-imports a file
   outside `~/.claude` (a shared-config repo, say), `restore.sh` restores the import
   *line*, not its target. Put the target in place before the restore so the first
   session after it loads correctly.
4. **`restore.sh <backup> --dry-run`** and read the CHANGED list. Note whether
   `~/.claude.json` is in it.
5. **Interactive restore.** *MCP config* merges the backup's servers into the new
   machine's `~/.claude.json` and leaves its login alone. Only `--mcp-replace` overwrites
   the whole file.
6. **Rewrite the machine-specific parts of the restored `CLAUDE.md`** — host facts,
   installed tooling, SSH fleet. They describe the *source* machine and every future
   session on the new one will read them as true.
7. **Create a new private backup repo for this machine before enabling any schedule.**
   Point `backup-config.json`, and any timer or task that wraps `backup.sh`, at it. See
   the first lesson below for why this is step 7 and not step 12.
8. **First backup by hand**, confirm the push landed, then enable the schedule.
9. **Delete the `.backup.<timestamp>` copies** the restore left behind (see lesson 4).
   Since v2.6.0 only files that actually changed get one.

### Lessons learned

1. **A restored machine inherits the source machine's backup target.** The restored
   settings, and any runner script or timer unit you reinstall, still point at the
   *source* machine's backup repo. `backup.sh` never pulls before pushing, and its
   top-level directories (`global/`, `skills/`, `plugins/`, `todos/`) are not namespaced
   per machine, so the new machine's first scheduled run would overwrite the source
   machine's disaster-recovery copy. This was caught 26 minutes before the first run.
   One backup repo per machine, created *before* the timer goes live.
   *Since v2.6.0:* `backup-config.json` can name its machine (`host`), and `backup.sh`
   refuses to run anywhere else.
2. **A restore copies the machine layer too.** Host facts in `CLAUDE.md`, per-project
   memory, session history — all of it describes the source machine. The scripts cannot
   tell the two layers apart; you have to.
3. **Auth is the first blocker, not the scripts.** An expired `gh` keyring token and no
   SSH keys stopped the clone before anything else ran. Nothing in the restore path
   checks for this up front. *Since then:* the [new-machine checklist](#before-you-start)
   covers it.
4. **SAME files still get `.backup.*` copies.** `restore.sh` backs up every existing
   destination file before writing, even when `cmp` already proved it identical. One
   restore left 230 such copies under `~/.claude/skills/`, and the next scheduled backup
   swept them all into the repo. *Fixed in v2.6.0:* identical files are left alone, with
   no copy.
5. **The dry run earned its keep.** It was the only thing that made the
   `~/.claude.json` overwrite visible before it happened. Always run it first on a
   machine that already has a Claude Code login. *Since v2.6.0:* the restore merges MCP
   servers into `~/.claude.json` and keeps the login; only `--mcp-replace` overwrites it.
6. **The restore is not self-contained when `CLAUDE.md` imports from outside
   `~/.claude`.** The import line comes back; the file it points to does not. A missing
   import target fails silently at load time. *Since v2.6.0:* the restore warns about
   each missing import target, in real and dry runs.
7. **The restore summary over-reports.** The verification block lists every `*.md` and
   `*.json` in the `~/.claude` root — including files the restore never touched — so it
   is not a record of what was written. *Fixed in v2.6.0:* the summary lists only what
   the restore wrote, grouped by category.
8. **The toolchain is not in the backup.** Node version, `rg`, `gcloud`, SSH config and
   keys: none of it comes back, but the restored `CLAUDE.md` and `settings.json` assume
   it is there.
9. **MCP servers resolved by bare package name can rot.** One `npx -y <name>` server
   resolved to a release that no longer ships a Linux binary. Pin versions in anything
   you intend to restore.

### Cross-OS restores

Everything above assumed the same OS on both ends. A Windows backup restored onto Linux
or macOS (or the reverse) adds a second class of problem: the scripts copy bytes
faithfully, and the bytes encode the source OS. From a real Windows-made backup:

| What | In the backup | On the other OS |
|------|---------------|-----------------|
| Project slugs | `C--Users-me-projects-foo` | Restored under the same name unless you pass `--remap`. Claude Code on Linux looks for `-home-me-projects-foo`, so without it memory and sessions are on disk but never loaded. `backup-config.json`'s `projects` list does **not** help — restore ignores it. `restore.sh` warns when it sees this. |
| `~/.claude.json` | `projects` map keyed by `C:/Users/...`; `mcpServers` wrapped in `cmd /c npx` | Per-project trust for directories that do not exist; MCP definitions that cannot start. A whole-file MCP restore is wrong on arrival, which is why the default is a merge of `mcpServers` only. Servers are not filtered by OS: check `cmd /c` wrappers and Windows paths by hand. |
| `settings.json` | `Bash(powershell.exe:*)`, `Bash(ipconfig:*)`, `env.CLAUDE_CODE_PLUGIN_DIRS` with `C:\...` and `;` separators, hooks that call Windows tools | Dead permission entries, a broken plugin-dir path, hooks that fail on every tool call. **Not** platform-agnostic, whatever the FAQ used to say. `restore.sh` drops entries naming `.exe`, `.cmd`, `.ps1`, a drive letter, or a `;`-separated path list (or a `/home`, `/Users` path going to Windows) and lists each one. A command without one of those, such as `Bash(ipconfig:*)`, gets through. |
| `plugins/installed_plugins.json` | `installPath` of `C:\Users\me\.claude\plugins\cache\...` | Plugins re-download their cache, but the registry still points at the old path. |
| Root scripts | `*.cmd`, `*.ps1` (and `*.sh` the other way) | Restored, inert. |
| Shell scripts under `skills/` | Git on Windows does not track the execute bit | `restore.sh` sets `+x` on `*.sh`, `*.py`, and `#!` files in `skills/`, `hooks/`, and directly in `~/.claude`. |
| Line endings | Depends on the Windows side's `core.autocrlf` (this backup: none) | Check with `file`; CRLF in a shell script breaks it. |
| Long paths (Linux → Windows) | Slugs that embed two UUIDs | v2.5.1 fixed `MAX_PATH` for the backup *repo*; the restore *destination* under `~/.claude` can still exceed it. `restore.sh` tries the copy; if Windows refuses, it warns, counts that file, and carries on. `--dry-run` reports the count first. |
| Session transcripts | `"cwd":"C:\\Users\\..."` inside the `.jsonl` | Harmless — informational once the slug directory is remapped. |

What *is* portable: memory contents, session content (once the slug is renamed), skills,
plans, commands, agents, output-styles, rules, the preferences half of `CLAUDE.md`, and
the OS-neutral parts of `settings.json` (deny list, `autoMode` policy, `modelSettings`,
`enabledPlugins`). That split — portable layer versus machine layer — is what makes
cross-OS restores tractable; keep the two in separate files if you run more than one OS
(see [Keeping Machines in Sync](#keeping-machines-in-sync)).

Sequence that works today:

1. Restore **only** skills, the user-content directories, and projects, renaming the
   project slugs you want Claude Code to find. For the workspace root only:

   ```bash
   bash restore.sh <backup> --only skills,plans,commands,agents,output-styles,rules,hooks,scheduled-tasks,projects \
     --remap C--Users-me-projects=-home-me-projects
   ```

   A slug is the project's full path with `:`, `\`, `/`, and `.` each replaced by `-`.
   Slugs with no counterpart on the new OS (`AppData`, scratch workspaces) stay as they
   are; they are inert. If two projects would end up with the same name, the restore
   stops before writing anything.
2. Restore `global` and `mcp`. `settings.json` is merged with the Windows-only (or
   Linux-only) entries dropped; read the `Dropped` lines, since a command that names
   no `.exe` or path, such as `Bash(ipconfig:*)`, gets through. MCP servers are merged
   as they are: fix any `cmd /c npx` wrapper to plain `npx`, or the reverse.
3. Let plugins reinstall: `claude plugin install <name> --scope user` per enabled plugin.
4. Check restored shell scripts with `file` for CRLF line endings.

## Keeping Machines in Sync

A backup is for restoring the machine it came from. To keep several machines alike, keep
the part of your config that is true everywhere (preferences, cross-platform permissions,
MCP server definitions, shared skills) in a small private repo of its own, and merge it
into each machine's `~/.claude` with `scripts/sync/sync-claude-config.sh`. Each machine
keeps its own host facts, hooks, tokens, and OS-specific settings, and keeps its own
backup repo.

```bash
cp -r templates/claude-shared ~/claude-shared     # start your shared layer
bash scripts/sync/sync-claude-config.sh --dry-run ~/claude-shared
bash scripts/sync/sync-claude-config.sh ~/claude-shared
```

`--check` reports drift and exits 1, and `scripts/sync/` includes a daily check for
systemd and for Windows Task Scheduler. The full guide, including what each file merges
and the Windows notes, is [`scripts/sync/README.md`](scripts/sync/README.md).

## FAQ

### Q: How is v2 different from v1? What's new in v2.1?

**A:** v1 backed up only CLAUDE.md, settings.json, settings.local.json, and a text dump of MCP servers. v2 is a config-driven system that backs up the complete Claude Code data model: memory, skills, plugins, plans, commands, keybindings, the full `~/.claude.json`, session transcripts, and todos. It uses three purpose-built scripts (init, backup, restore) instead of manual copy commands.

v2.1 adds scheduled-tasks, subagent transcripts, tool-result payloads, and future-proofs for new user-content categories (agents, output-styles, rules, hooks). It also adds a `--dry-run` flag to `restore.sh` for safely previewing a restore on a machine with an existing Claude Code install. See the [Changelog](#changelog) for the full list.

### Q: Do I need to back up chat history?

**A:** No. Chat history (`history.jsonl`) is excluded intentionally -- it can be hundreds of megabytes and contains the full text of every conversation. If you need to preserve specific conversations, export them individually. Session transcripts (`.jsonl` in project directories) are a different thing and are backed up for `/resume` support.

### Q: Can I share my backup repo publicly?

**A:** No. v2 backs up `~/.claude.json` which contains OAuth tokens and MCP server credentials. Your backup repository must be private. If you want to share your CLAUDE.md or settings as a template, copy those specific files into a separate public repository.

### Q: How often should I back up?

**A:** Set up a cron job or Task Scheduler task to run `backup.sh` daily. The script is idempotent -- if nothing changed, no commit is created. For critical changes (new MCP servers, major CLAUDE.md updates), run a manual backup immediately.

### Q: Can I use this for team settings?

**A:** Partially. You can share CLAUDE.md, plans, commands, and skills through a shared private repository. However, `~/.claude.json` and `settings.local.json` contain per-user credentials and should not be shared. Consider maintaining a team template repo alongside individual backup repos.

### Q: What about project-specific CLAUDE.md files?

**A:** Project-specific `CLAUDE.md` files live in the project's own repository root and should be committed there, not in your settings backup. This guide backs up per-project *memory* (auto-generated context) and *sessions* (for `/resume`), which live under `~/.claude/projects/`.

### Q: Will this work across different OS platforms?

**A:** Partly. Skills, user-content directories, memory and session *content* are portable. Project directory names encode the full source path (e.g., `C--Users-me-projects-myproject`) so on another OS they must be renamed with `restore.sh --remap` before Claude Code will load them — editing `backup-config.json`'s `projects` list does not help, restore ignores it. `settings.json`, `~/.claude.json` and the plugin registry carry OS-specific commands and absolute paths. `restore.sh` merges the first two instead of replacing them and drops `settings.json` entries that only work on the other OS; check the MCP servers and plugin registry by hand. See [Cross-OS restores](#cross-os-restores).

### Q: Can I add new projects after initial setup?

**A:** With the default `projects: ["*"]` config (what `init.sh`'s "all" selection now writes), **no action is needed** — new projects and worktree sessions are discovered automatically on the next backup. You only need to edit `backup-config.json` if you've deliberately scoped `projects` down to specific slugs or prefix globs; in that case add another pattern to the `projects` array (find directory names with `ls ~/.claude/projects/`), or re-run `init.sh` (it will ask before overwriting the config).

### Q: What happens to existing files during restore?

**A:** Files already identical to the backup are left alone. Any other existing file is copied to a timestamped backup before it is overwritten (e.g., `settings.json.backup.20260305_140000`), so you can roll back by copying the `.backup.*` file over the restored version. Two files are merged rather than overwritten: `settings.json` and `~/.claude.json` (MCP servers); `--settings-replace` and `--mcp-replace` overwrite them instead. See [restore.sh](#restoresh).

## Changelog

### Unreleased

- **New: `session_max_mb` limit on session transcripts.** `backup.sh` now skips any session `.jsonl` larger than `session_max_mb` (default 90 MB; `0` turns the limit off) and logs a warning that names the file. GitHub refuses a push that contains a file over 100 MB, and a single long-running session can grow past that. When it did, the commit succeeded locally but every push after it failed, so the off-machine copy went stale until someone noticed. A skipped session is not removed from the backup: a copy that is already there stays as it was. Existing configs need no change.

### v2.6.0 (2026-11-10)

- **Changed: restore merges MCP servers and `settings.json` instead of replacing them.** The backup's MCP servers are added to this machine's `~/.claude.json`; a server on both sides takes the backup's definition but keeps this machine's `env` and `headers`, and the login, project trust and everything else in the file stay as they are. `settings.json` lists such as `permissions.allow` are joined, other settings take the backup's value key by key, and this machine keeps its own `hooks`, `statusLine`, and `model`. `--mcp-replace` and `--settings-replace` bring back the old whole-file behavior; use `--mcp-replace` when rebuilding the same machine from nothing.
- **New: cross-OS restores.** `restore.sh` warns when a backup came from another kind of OS, `--remap <from>=<to>` renames project folders on the way in, and `settings.json` entries that only work on the other OS (Windows programs, drive letters, `;` path lists, or `/home` and `/Users` paths going the other way) are dropped and listed. See [Cross-OS restores](#cross-os-restores).
- **New: host guard and backup manifest.** An optional `host` in `backup-config.json` makes `backup.sh` refuse to run on any other machine unless `--force` is passed; `init.sh` sets it for new setups. `backup.sh` commits `backup-manifest.json` (hostname, OS, Claude Code version, script version), and `restore.sh` prints it and warns when the backup came from a different machine.
- **New: `restore.sh --skip <list>` and `--only <list>`** choose categories by name.
- **Improved restores.** Files already identical to the backup are left alone, with no `.backup.*` copy. The summary lists only what the restore wrote. A global `*.md` that `@`-imports a missing file gets a warning. On Linux and macOS, scripts in `skills/`, `hooks/`, and `~/.claude` get their execute bit back. On Windows, a path too long to write is warned about and counted instead of stopping the restore.
- **New: shared-config sync (`scripts/sync/`).** Keeps several machines' settings alike from one shared folder, with a daily drift check for systemd and Windows Task Scheduler. See [Keeping Machines in Sync](#keeping-machines-in-sync).
- **Fixed: `include_sessions: false` and `include_todos: false` were ignored** by both `backup.sh` and `restore.sh`. Turning sessions off now also skips subagent transcripts and tool results.
- **Fixed: `--sanitize` missed standalone hostnames and IP addresses** in MCP server arguments, and now also redacts names ending in `.lan`, `.internal`, `.home.arpa`, or `.corp`.
- **Docs:** new [Restoring to a Different Machine](#restoring-to-a-different-machine) section with field notes from a real restore, a [Cross-OS restores](#cross-os-restores) subsection, and a [new-machine checklist](#before-you-start).
- **Tests:** `tests/run.sh` (plain bash, throwaway `HOME`) now runs in CI; CI dependencies are pinned and kept current by Dependabot.
- **No config schema changes** — existing `backup-config.json` (version `1`) works without edits; `host` is optional.

### v2.5.1 (2026-09-22)

- **Fixed: Windows backups failed outright once any project path exceeded `MAX_PATH` (260).** Claude Code's auto-generated project slugs (a scratch-workspace slug embeds two UUIDs) can push `projects/<slug>/sessions/<uuid>.jsonl` past the limit, and without `core.longpaths` git aborts the whole `git add` with `Filename too long` — every run, until the repo is configured by hand. Became reachable in v2.5.0 once `["*"]` started discovering every project directory. `init.sh` now sets `core.longpaths true` on new Windows backup repos, and `backup.sh` sets it on existing ones the next time it runs (repo-scoped, idempotent, logged when it fires). macOS and Linux are untouched.
- **Fixed: the Windows scheduled backup could silently never run on a laptop.** `install.ps1` set the tasks' *actions* but never their *conditions*, so both tasks inherited Task Scheduler's defaults: `DisallowStartIfOnBatteries` and `StopIfGoingOnBatteries` on (a run starting on battery is refused — surfacing only as `LastTaskResult` `0x800710E0`, with no log file written — and unplugging mid-run kills it) and `StartWhenAvailable` off (a slot missed while the machine was off or asleep is never retried). These compound: the machine sleeps through a scheduled slot, nothing catches up, and the next attempt after resume is refused for being on battery — so backups can stop for days while each individual run still looks fine. `install.ps1` now clears all three on both the backup and watchdog tasks (no-ops on a desktop), and `scripts/windows/README.md` documents them with a copy-paste fix for hand-created tasks.
- **Fixed: the watchdog could report a permanent false alarm.** `install.ps1` did not pass `-BackupDir` to the watchdog task, leaving it on its own default. If that default did not match the wrapper's `-BackupDir`, the watchdog read a `last-run.json` that does not exist and warned *"no successful backup since never"* on every 4-hourly check — regardless of whether backups were succeeding — burying genuine alerts in constant noise. `install.ps1` now passes `-BackupDir` explicitly.
- **Cleanup:** removed a dead unused-count capture in `backup_todos()` (mirrors the `mem_count` cleanup done in v2.5.0; no behavior change).
- **Portable default:** the Windows scripts' `BackupDir` default is now `$env:USERPROFILE\claude-code-backup` instead of a hardcoded user path — works for any user out of the box. The scheduled task still passes `-BackupDir` explicitly, so existing installs are unaffected.

### v2.5.0 (2026-07-07)

- **Changed: `projects` is now pattern-based, with dynamic discovery.** Previously `backup-config.json`'s `projects` array was a fixed allowlist of exact directory names under `~/.claude/projects/` — anything not literally listed was silently skipped. This missed every git worktree session (Claude Code creates a new, randomly-named project slug per worktree, e.g. `C--Users-me-projects-myproject--claude-worktrees-<name>-<hash>`), since a static list can never keep up with names generated after the config was written. `projects` entries are now matched as bash glob patterns against `~/.claude/projects/` at backup time: `["*"]` (the new recommended default) discovers everything, including future projects and worktrees; a prefix glob like `"C--Users-me-projects-myproject*"` scopes to one project plus all its worktrees; exact slugs still work unchanged for users who deliberately scope down; `[]` still means "back up no project/session data" (unchanged opt-out).
- **`init.sh`'s "all" selection** now writes `["*"]` instead of a point-in-time snapshot list, so a fresh setup stays complete as new projects and worktrees appear.
- **Pre-release hardening pass** (same release, no schema change):
  - **`--sanitize` credential redaction hardened.** `Authorization: Bearer` tokens are now redacted in both `--header <value>` and `--header=<value>` forms and case-insensitively (previously the common `Authorization:` capitalization leaked through in cleartext). `settings.json`'s top-level `env` values are now redacted, arbitrary `plugins/data/` state is excluded from exports, and the export README flags non-MCP `Bash(...)` allow-rules (e.g. `Bash(ssh <host>:*)`) for manual review since only `mcp__…` permission names are auto-redacted.
  - **No more silent backups.** A failed `git add` (e.g. a stale `.git/index.lock`) now aborts loudly with a non-zero exit instead of being swallowed and reported as "No changes detected."
  - **Backups are now self-sufficient.** `backup.sh` stages `backup-config.json` and `.gitignore`, so a fresh clone is a valid, restorable backup repo (previously a disaster-recovery clone hard-failed with "Config file not found").
  - **Restore fidelity.** `restore.sh` now restores custom root scripts (`*.cmd/*.ps1/*.js/*.sh/*.py`) and `plugins/data/`, both of which were backed up but never written back. `restore.sh --dry-run` no longer creates empty directories — it truly writes nothing.
  - **Config edge cases.** An absent `projects` key now defaults to `["*"]` (back up everything) like every other field's default, rather than backing up nothing; patterns containing spaces are handled as single literal tokens.
  - **Push failures surface.** When `git_auto_push` is enabled, a push failure now exits non-zero (the local commit is preserved) so scheduled-run status and the Windows watchdog reflect that the off-machine copy is out of sync.
  - **Requires bash 4+** explicitly, with a clear up-front error. Stock macOS bash 3.2 was never actually supported (associative arrays); on macOS run `brew install bash`.
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits; a config with an explicit list of exact slugs behaves exactly as before.

### v2.4.0 (2026-06-28)

- **New: `--fast` change detection on `backup.sh`.** Detects changes by size + mtime (one `stat` per file, no byte read) instead of a full byte-compare. Far less I/O over a large, mostly-unchanged corpus — on the maintainer's session-heavy repo a no-op run is ~2× faster. Opt-in; the default stays byte-exact (`cmp`). Trade-off: a content change that preserves *both* size and mtime is not detected, which is safe for Claude's append-only session/todo files. The first `--fast` run after upgrading re-copies once to stamp preserved mtimes, then settles into fast no-ops.
- **New: `-Fast` / `-Silent` switches on the Windows layer.** `install.ps1 -Fast` bakes `--fast` into the scheduled backup task; `install.ps1 -Silent` runs the backup + watchdog with a hidden window (no console pop-up during the multi-minute run) while toasts still appear. `backup-wrapper.ps1` and `backup-watchdog.ps1` gained matching `-Fast`/`-Silent` parameters.
- **New: `backup.sh --status`.** Prints a health readout — last commit, total commits, remote-sync state, and working-tree + `.git` sizes — then exits without backing up. A quick "is my backup healthy?" check.
- **Improved: failure toasts name the cause.** A failed run's toast now includes the last error line from the backup output (ANSI-stripped), so you see *why* it failed at a glance instead of just an exit code.
- **New: CI lint guard.** A GitHub Actions workflow (`.github/workflows/lint.yml`) runs `bash -n` on every script on push/PR — the hard gate that would have caught the v2.2.0 truncation — plus ShellCheck and PSScriptAnalyzer as advisory linters.
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits.

### v2.3.0 (2026-06-23)

- **New: Windows logging & alerts.** Adds an optional Windows-only observability layer under `scripts/windows/` (`backup-wrapper.ps1`, `backup-watchdog.ps1`, `install.ps1`, `toast.ps1`). The scheduled backup now logs every run to a daily log file **and** the Windows Event Log (source `ClaudeCodeBackup`; IDs 1000 success / 1001 failure / 2000 watchdog), shows a toast on success and failure, and a watchdog warns if no successful backup happens within ~13h. Directly addresses the silent-failure class of bug behind v2.2.0. Setup + details: `scripts/windows/README.md`.
- **Portable `backup.sh` is unchanged** — the Windows layer wraps it; macOS/Linux are unaffected.
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits.

### v2.2.1 (2026-06-23)

- **Critical fix: v2.2.0 shipped a broken `backup.sh`.** The v2.2.0 commit truncated `backup.sh` partway through `main()` — the entire backup body (every `backup_*` call, change detection, commit, and push) was missing — and flipped every script to CRLF line endings. `bash` could not parse the file, so it exited with status 2 and the scheduled backup silently did nothing: no error surfaced, no commit, no push. **Anyone on v2.2.0 should upgrade immediately.**
- **Restored the complete `main()`** — all backup steps (including the new `backup_plugin_data`), the summary, change detection, commit, and push now run as intended.
- **Normalized line endings to LF** across all three scripts and added a `.gitattributes` rule (`*.sh text eol=lf`) so a CRLF flip cannot recur.
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits.

### v2.2.0 (2026-06-23)

- **New: root script backup.** `backup_global_settings()` now captures `~/.claude/*.{cmd,ps1,js,sh,py}` in addition to `*.md` files. Covers MCP helper scripts, unlock scripts, and migration tools users drop in the Claude root.
- **New: plugin data backup.** `backup_plugin_data()` copies `~/.claude/plugins/data/` to `plugins/data/` with a 50 MB size-guard warning. Covers persistent plugin state (pdf-viewer annotations, superpowers preferences, etc.).
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits.

### v2.1.0 (2026-04-21)

- **New backed-up categories:** `~/.claude/scheduled-tasks/` (user-defined scheduled task skills) and per-session nested data — `<session-uuid>/subagents/` (subagent transcripts) and `<session-uuid>/tool-results/` (large tool-call payloads).
- **Future-proofed categories:** `agents/`, `output-styles/`, `rules/`, `hooks/` — covered automatically if/when they appear under `~/.claude/`.
- **New `--dry-run` flag on `restore.sh`:** classifies every file the restore would touch as NEW, CHANGED, or SAME, and writes nothing. Implies `--yes` so the full picture is shown in one pass. Useful before a real restore on a laptop that already has a Claude Code install.
- **Refactor:** user-content directories (plans, commands, agents, output-styles, rules, hooks, scheduled-tasks) are now driven by a shared `USER_CONTENT_DIRS` array in `backup.sh` and `restore.sh`. Adding a new category takes one line per script.
- **Sanitized export:** the generated README now flags user-content directories for review before sharing (they may reference personal infrastructure).
- **No config schema changes** — existing `backup-config.json` (version `1`) continues to work without edits.

### v2.0

- Initial config-driven rewrite: three scripts (`init.sh`, `backup.sh`, `restore.sh`) with `backup-config.json`, covering global settings, MCP config, skills, plugins, plans, commands, todos, per-project memory, and session transcripts.
- Added `--sanitize` flag on `backup.sh` to produce credential-free exports.

### v1

- Manual copy-based backup covering only CLAUDE.md, settings.json, settings.local.json, and a text dump of MCP servers.

## Upgrading

Upgrades within v2.x are **additive and backward-compatible** — no `backup-config.json` changes, and a backup made with an older v2.x restores fine with a newer script (and vice-versa).

### Typical upgrade flow

**1. Pull the new scripts.** The scripts run directly out of the guide repo — your scheduled task, cron job, or manual command points at `/path/to/claude-code-backup-guide/scripts/backup.sh`, which is read fresh on each run, so jobs pick up the new version automatically:

```bash
cd /path/to/claude-code-backup-guide
git pull
```

**2. (Windows only) Re-run the installer to adopt new task options.** If you use the Windows observability layer and want new switches baked into the scheduled task (e.g. `-Fast` / `-Silent`), re-run the **elevated** installer — it's idempotent and updates the existing tasks in place (triggers and principal preserved):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "...\scripts\windows\install.ps1" -Fast -Silent
```

Skip this if your upgrade only changed `backup.sh` behavior, not the task wiring.

**3. Verify.** Every script prints its version in its first line; `--status` shows it without running a backup:

```bash
bash scripts/backup.sh /path/to/your-backup --status    # version, last commit, sync state, sizes
```

```
Claude Code Backup — Status (v2.6.0)
==============================================
  Backup dir:    /path/to/your-backup
  Last commit:   4f10455  2026-11-11 09:05:09 -0500
  ...
```

A real backup run starts with `Claude Code Backup Script v2.6.0` instead. Compare the version against the [Changelog](#changelog) to confirm you picked up the expected release. On Windows, also confirm the next scheduled run writes a `1000` event: `Get-EventLog -LogName Application -Source ClaudeCodeBackup -Newest 1`.

> **First `--fast` run after upgrading:** if your backup repo was last written by byte-exact runs, the first `--fast` run re-stamps every file's mtime once (so it isn't faster *that* run); subsequent runs get the speedup.

### What happens to your existing backup repo

Backups are **additive across releases**. When a release adds new categories, the first backup run after upgrade creates the new directories (only if you have matching source data under `~/.claude/`) and commits them with the usual `Backup Claude Code settings -- <timestamp>` message. Existing directories are untouched — no data is moved or renamed, no config edits required. Run the backup twice after upgrade: the first run catches up new categories, the second should report "No changes detected", confirming idempotency.

### Version-skew safety

Within the v2.x line, a backup produced by one script version restores with any other v2.x script in both directions — a newer restore skips categories a newer backup would have added but an older one didn't, and an older restore ignores directories it doesn't recognize (they stay in the backup unused until you upgrade). This is safe because v2.x additions are purely additive. **Future major version bumps may break this** — the changelog entry for any such release will flag the incompatibility explicitly.

### Pinning to a specific version

Releases are tagged, so you can pin a machine to a known-good version:

```bash
cd /path/to/claude-code-backup-guide
git checkout v2.6.0   # stay on the exact release
# ... later, when you want to upgrade:
git checkout main && git pull
```

Pin if you're rolling out upgrades deliberately across multiple machines, or want to roll back a release that caused issues. Otherwise tracking `main` is fine — the scripts are small and breaking changes are rare and well-documented.

### What to watch for after a major upgrade

A major version bump (v2.x → v3.x) *may* require config migration. The Changelog entry for any such release will spell out:

- Whether `backup-config.json` needs field additions or renames (and provide a migration snippet)
- Whether existing backup directory layouts need to be reorganized (and provide a migration script)
- Whether old backups become unreadable (and how to archive them)

Until then, upgrades within the v2.x line are safe to do automatically — for example, a cron job that runs `git -C /path/to/claude-code-backup-guide pull` once a week before the backup.

## Versioning

This tool uses two distinct version numbers, which move independently:

| Version | Where it lives | Bumped when |
|---------|---------------|-------------|
| **Script version** (`SCRIPT_VERSION="2.6.0"` in each script, printed in the banner) | `scripts/*.sh` | Every release. Follows [SemVer](https://semver.org): major for breaking changes to invocation or output layout, minor for new features, patch for bug fixes. |
| **Config schema version** (`"version": 1` in `backup-config.json`) | `backup-config.json`, enforced at parse time | Only when the config file format changes in a backwards-incompatible way. Currently `1`. |

If you're reporting an issue, include the script ve