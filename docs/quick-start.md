# Quick start

*Applies to elzar `v0.5.x`.*

## Launch elzar

Run `elzar` from any Slurm login node:

```sh
elzar
```

By default, elzar starts on **1 Queue**, showing **your jobs only** (`--me`), refreshing every `15s`, and looking back `1h` for **2 Recent** completed jobs.

### Command-line options

| Option / Subcommand | Description | Default |
| --- | --- | --- |
| `--refresh <duration>` | Queue refresh interval (overrides config) | `15s` |
| `--window <duration>` | How far back Recent includes completed jobs (overrides config) | `1h` |
| `--all` | Start showing all visible users' jobs instead of only yours | Your jobs (`me`) |
| `--version` | Print the build version and exit | — |
| `plugins` | List discovered plugins and their validation status; exits non-zero on any error | — |

Durations use Go syntax (for example `30s`, `5m`, `2h`):

```sh
elzar --refresh 30s --window 12h
elzar --all
elzar plugins
```

## Move between views

The top bar displays four numbered tabs:

```text
[1 Queue] │ 2 Recent │ 3 Accounts │ 4 Files
```

- Press `Tab` / `Shift+Tab` to cycle forward or backward through views.
- Press `Ctrl+T` followed by `1`, `2`, `3`, or `4` to jump directly to a view (`Ctrl+T` is configurable via `[keys] tab_prefix` in [`config.toml`](configuration.md)).

## Core workflows

### 1. Inspect and manage jobs

1. Move through the queue with `j`/`k` or `↑`/`↓` (or count-prefixed motions like `5j`, `gg`, `G`, `Space`/`b`).
2. Press `u` to toggle between your jobs (`me`) and all visible users' jobs (`all`).
3. Press `/` to filter rows live using Go RE2 regular expressions (`Enter` keeps the filter; `Esc` clears it).
4. Press `Enter` to open Job Detail; press `a` inside detail to show or hide the raw **All fields** section, or `o` / `O` to open the job's stdout/stderr in `$PAGER`.
5. Run state-aware job actions directly from the list or detail view: `x` (cancel), `h` (hold/release), `e` (edit time limit, name, or comment), or `R` (requeue valid batch jobs). Every destructive action prompts for confirmation (`y`).

### 2. Customize columns and sorting

- Press `s` to sort by any visible column; picking the current column reverses sort direction.
- Press `c` to open the column picker: `Space` toggles visibility, `J`/`K` reorders columns, and `w` saves your choices to `~/.config/elzar/config.toml` without disturbing the rest of the file.

### 3. Check accounts, shares, and partitions

- Press `Ctrl+T 3` to open **Accounts**.
- Filter to your own accounts with `/member|default`, or press `M` to choose specific clusters.
- Press `Enter` on an account to view its lineage, FairShare, allowed QOS limits, and matching partitions.

### 4. Browse files and submit a batch script

- Press `Ctrl+T 4` to open **Files** (starting in the directory where you launched elzar).
- Navigate directories with `Enter` (enter directory as root), `l`/`→` (expand/collapse in place), `h`/`←`, and `Backspace` (parent directory).
- Press `v` to view a file in `$PAGER` or `e` to edit it in `$EDITOR`.
- Select a batch script (`#!` + `#SBATCH`) and press `S` to open the [submit form](submitting-jobs.md). Press `Ctrl+P` on **Account**, **Partition**, **QOS**, or **Clusters** for pickers, `t` / `Ctrl+T` for a `--test-only` dry run, and `Enter` on the submit row to review and confirm.

### 5. Help and diagnostics

- Press `?` anywhere to open the context-sensitive key help overlay.
- Press `Ctrl+T s` to open the status and error message log (last 200 messages, newest first).
- Press `q` or `Ctrl+C` to quit.
