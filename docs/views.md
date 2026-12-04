# Views

*Applies to elzar `v0.5.x`.*

elzar organizes Slurm workflows into four numbered views: **1 Queue**, **2 Recent**, **3 Accounts**, and **4 Files**. On narrow terminals (`< 48` columns), the tab bar drops tab names before dropping the numbers so direct shortcuts remain clear.

---

## 1 Queue and 2 Recent

- **Queue** shows active jobs fetched via `squeue --json`.
- **Recent** shows jobs that completed within the configured recent window (default `1h`, fetched via `sacct --json` using your local timezone).

By default, both job views start in `--me` scope to keep `squeue --json` payloads small and responsive. Press `u` to toggle between your jobs and all visible users' jobs (`--all`). Fetches never overlap: if a refresh is still running when the next tick fires, the tick is skipped.

### Filtering, sorting, and columns

- **Live RE2 filter (`/`):** Uses Go's RE2 regular-expression syntax with smart case (all-lowercase patterns are case-insensitive; adding an uppercase letter makes the pattern case-sensitive). Filters match rendered values across all configured columns, including columns temporarily hidden on narrow terminals. Press `Enter` to keep the filter or `Esc` to clear it.
- **Sorting (`s`):** Sort by any visible column; selecting the currently sorted column reverses the direction.
- **Column picker (`c`):** Toggle columns with `Space`, reorder with `J`/`K`, and persist to `config.toml` with `w`.
- **Narrow-terminal overflow:** When columns exceed the terminal width, elzar hides overflow columns from the right and displays `+N cols` in the header. Queue and Recent retain `JobID` (when configured as visible); Accounts retains `Account`. Widening the terminal restores hidden columns automatically.
- **Cluster column:** Follows `squeue`'s rule—hidden by default on single-cluster queues and shown automatically when jobs span multiple clusters (or whenever you enable it via `c`).

### Job Detail (`Enter`)

Press `Enter` on a job to open Job Detail. Active jobs are queried with `scontrol show job --json`; completed jobs in Recent use `sacct`.

Sections include:

- **Summary** (Job ID, Cluster, Name, User, Account, Partition, QOS, State, Comment)
- **Resources** (requested and allocated nodes, CPUs, memory, GPUs/GRES)
- **Timing** (submit, start, end, elapsed, and limit—formatted in local time with timezone abbreviation)
- **Paths** (working directory, stdout, stderr)
- **Steps** (accounting steps when available)
- **Reason / Dependency**
- **Plugin sections** (from any enabled `exec` plugins)
- **All fields (`a`)** — toggle the raw Slurm JSON object on or off

Press `o` or `O` (built-in plugins) to open the job's standard output or standard error in `$PAGER` (default `less`). Press `Esc` to return to the list.

### State-aware job actions

Job actions adapt to the **selected job's state** (not the tab—for example, Recent can contain active jobs). Both the footer hints and the `?` help overlay display only actions valid for the selected job:

| Key | Action | Valid states | Notes |
| --- | --- | --- | --- |
| `x` | Cancel (`scancel`) | `PENDING`, `RUNNING`, `SUSPENDED`, `CONFIGURING` | Confirms before running; warns if not your job |
| `h` | Hold / Release (`scontrol hold` / `release`) | `PENDING` | Releases when held (`JobHeldUser` / `JobHeldAdmin`), otherwise holds |
| `e` | Edit (`scontrol update`) | `PENDING`, `RUNNING` | Opens form for `TimeLimit`, `Name`, and `Comment`; confirms diff before applying |
| `R` | Requeue (`scontrol requeue`) | Batch jobs in `RUNNING`, `SUSPENDED`, `COMPLETED`, `FAILED`, `CANCELLED`, `TIMEOUT`, `NODE_FAIL`, `PREEMPTED` | Intentionally hidden from the footer hint line; shown in `?` help for valid jobs. Known non-batch jobs cannot be requeued |

Pressing an action key that is invalid for the selected job makes **zero Slurm calls** and displays a clear reason on the status bar (for example, `can't cancel a COMPLETED job` or `can't requeue a non-batch job`). Slurm remains the authority for permissions and site policy.

### Message log (`Ctrl+T s`)

The status and error message log keeps the latest **200** messages, newest first, timestamped in local time. Consecutive identical messages are grouped with a `×N` count. Scroll with standard navigation keys (`j`/`k`, `PgUp`/`PgDn`); close with `Esc`, `q`, or `Ctrl+T s`.

---

## 3 Accounts

Press `Ctrl+T 3` (or `Tab`) to open **Accounts**.

- Shows one row per cluster/account pair across all clusters returned by `sshare --json -l -U -M all` and `sacctmgr`.
- The `You` column marks accounts you belong to as `default` or `member`; filter with `/member|default` to focus on your own accounts.
- `RawShares` displays the account's allocation target; `RawUsage` and `EffectvUsage` show current decayed `sshare` usage (not usage over a billing window). `FairShare` shows your user factor for accounts you belong to and is blank for other accounts.
- **Cluster selector (`M`):** Toggle `All` or individual clusters with `Space`, apply with `Enter`, or cancel with `Esc`. An empty selection means `All`. The selector applies to the current session; set `[accounts] clusters` in [`config.toml`](configuration.md) for a persistent default.
- **Independent refresh:** Refreshes every 5 minutes (configurable via `[accounts] refresh_interval`) or on demand with `r`. If a cluster query fails, the error is logged to `Ctrl+T s` while previous rows for that cluster remain visible.
- Filtering (`/`), sorting (`s`), column selection (`c`, `w`), and navigation motions work just as in Queue and Recent. Job actions do not apply in Accounts.

### Account Detail (`Enter`)

Press `Enter` on an account row to inspect:

- Account lineage, shares, decayed usage, your FairShare and Level
- Allowed QOS limits (`MaxWall` in minutes; `—` means unset and `∞` means unlimited)
- Matching partitions for your association's account and QOS, with `MaxTime`, `DefaultTime` (minutes), `MaxNodes`, and partition state

Non-member accounts display their lineage without claiming user-specific QOS access. Partition access is evaluated from account/QOS allow/deny rules (including account descendants, with allow lists taking precedence over deny lists per `slurm.conf`), and is an informational check rather than a scheduling guarantee.

---

## 4 Files

Press `Ctrl+T 4` (or `Tab`) to open **Files**. Files starts in the directory from which you launched elzar and can navigate up to any parent directory.

### Layout and navigation

- **Left pane:** Collapsible directory tree with the full root path in the header. Directories sort first, followed by alphabetical entries. Symlinks show their targets; symlinked directories expand only when you open them explicitly, avoiding symlink loops. Directory listings are capped at **5,000 entries** (with an `"N more not shown"` marker).
- **Right pane:** Live preview of the selected entry with a `size · mtime` header, debounced while scrolling. On narrow terminals (`< 100` columns), the preview stacks below or hides.
- **Directory entry vs. expansion:**
  - `Enter` on a directory makes it the new tree root.
  - `l` or `→` expands or collapses a directory in place.
  - `h` or `←` collapses an expanded directory, moves to its parent entry, or goes up to the parent directory.
  - `Backspace` changes the root to the parent directory and reselects the directory you came from.
- **Viewing and editing:**
  - `v` opens the selected file in `$PAGER` (default `less`).
  - `e` opens the selected file in `$EDITOR` (default `vi`).
  - When `$PAGER` or `$EDITOR` exits, Files re-reads and preserves your expansion state, scroll position, and selected path (or selects the nearest surviving sibling if the file was deleted).
- **Filtering and dotfiles:** Press `.` to toggle hidden dotfiles, `/` to filter entries in the current directory (`Enter` keeps, `Esc` clears), and `r` to re-read.

### Safety guarantees

- All directory reads and previews run asynchronously so slow shared filesystems (Lustre, GPFS, NFS) never freeze the UI.
- Previews read **regular files only**—FIFOs, sockets, and device nodes are never opened.
- Preview reads at most **64 KiB**; a NUL byte in the first 8 KiB is shown as `"binary file, N bytes"`.
- Batch script detection (`#!` on line 1 plus at least one `#SBATCH` directive before the first command) scans up to 500 regular files asynchronously per directory (≤ 8 KiB each), cancelling immediately on directory change.
- Select a batch script and press `S` to open the [submit form](submitting-jobs.md).
- Files uses its own keymap and does not reserve keys against global plugin scopes (plugins have no `files` scope in `v0.5.x`).
