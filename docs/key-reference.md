# Key reference

*Applies to elzar `v0.5.x`.*

Press `?` anywhere inside elzar to view the context-sensitive key bindings for your current view and mode.

## Global and view switching

| Key | Action |
| --- | --- |
| `Tab` | Next view (Queue → Recent → Accounts → Files) |
| `Shift+Tab` | Previous view |
| `Ctrl+T` then `1` / `2` / `3` / `4` | Jump directly to Queue, Recent, Accounts, or Files (`Ctrl+T` is configurable via `[keys] tab_prefix`) |
| `Ctrl+T` then `s` | Open or close the status and error message log |
| `?` | Show or hide the key help overlay (`↑`/`↓` or `j`/`k` to scroll, `?` or `Esc` to close) |
| `q`, `Ctrl+C` | Quit elzar |

## Navigation and scrolling

Used in Queue, Recent, Accounts, Files, Detail views, and the message log:

| Key | Action |
| --- | --- |
| `↑`/`↓`, `k`/`j` | Select previous / next row, or scroll up / down in detail views |
| `Space`, `Ctrl+V`, `Ctrl+F`, `PgDn` | Page down |
| `b`, `Ctrl+B`, `Alt+V`, `PgUp` | Page up |
| `0`–`9` (`N` then motion) | Motion count prefix (for example `5j`, `3 Space`, `10G`) |
| `gg`, `1G`, `Home`, `<`, `Alt+<` | Jump to top (or line `N` with `Ngg` / `NG`) |
| `G`, `End`, `>`, `Alt+>` | Jump to bottom |
| `Esc` | Return from detail/overlay, clear an active filter, or cancel a count prefix |

## Queue and Recent views

### List and detail

| Key | Action |
| --- | --- |
| `Enter` | Open Job Detail for the selected job |
| `/` | Open live RE2 regular-expression filter (`Enter` keeps, `Esc` clears) |
| `s` | Sort by a visible column (selecting the active sort column flips direction) |
| `c` | Open the column picker |
| `r` | Refresh jobs immediately |
| `u` | Toggle scope between your jobs (`me`) and all visible users' jobs (`all`) |
| `a` | Show or hide the raw **All fields** section (in Job Detail) |
| `o`, `O` | Open the selected job's standard output (`o`) or standard error (`O`) in `$PAGER` (built-in plugins) |

### State-aware job actions

Available in Queue, Recent, and Job Detail when valid for the selected job's state:

| Key | Action | Valid job states |
| --- | --- | --- |
| `x` | Cancel job (`scancel`, with confirmation) | `PENDING`, `RUNNING`, `SUSPENDED`, `CONFIGURING` |
| `h` | Hold pending job or release held job (`scontrol hold` / `release`, with confirmation) | `PENDING` |
| `e` | Edit job `TimeLimit`, `Name`, and `Comment` (`scontrol update`, with diff confirmation) | `PENDING`, `RUNNING` |
| `R` | Requeue batch job (`scontrol requeue`, with confirmation; hidden from footer, shown in `?` help when valid) | Batch jobs in `RUNNING`, `SUSPENDED`, `COMPLETED`, `FAILED`, `CANCELLED`, `TIMEOUT`, `NODE_FAIL`, `PREEMPTED` |

### Edit job form (`e`)

| Key | Action |
| --- | --- |
| `↑`/`↓`, `k`/`j` | Move between `TimeLimit`, `Name`, and `Comment` fields |
| `Enter` | Review changes in the confirmation dialog (`y` to apply) |
| `Esc` | Cancel editing and return |

### Column picker (`c`) and sort picker (`s`)

| Key | Action |
| --- | --- |
| `↑`/`↓`, `k`/`j`, `PgUp`/`PgDn` | Move selection |
| `Space` | Toggle column visibility (column picker) |
| `K` / `J` | Move selected column up / down (column picker) |
| `w` | Save column visibility and order to `config.toml` (column picker) |
| `Enter` | Apply sort column (sort picker) |
| `Esc` | Close picker |

## Accounts view

| Key | Action |
| --- | --- |
| `Enter` | Open Account Detail (lineage, QOS limits, matching partitions) |
| `M` | Open the cluster selector (`Space` toggles All/clusters, `Enter` applies, `Esc` cancels) |
| `/` | Live RE2 filter (for example `/member|default`) |
| `s` | Sort by a visible column |
| `c` | Open column picker (`Space` toggle, `K`/`J` reorder, `w` save) |
| `r` | Refresh Accounts immediately |
| `Esc` | Return from Account Detail or clear filter |

## Files view

Files keys live in their own keymap and do not collide with job/account plugins:

| Key | Action |
| --- | --- |
| `Enter` | Enter the selected directory as the tree root |
| `l`, `→` | Expand or collapse a directory in place |
| `h`, `←` | Collapse the current directory, move to its parent entry, or go up to the parent directory |
| `Backspace` | Go up to the parent directory and reselect the directory you left |
| `.` | Toggle hidden (dotfile) entries |
| `/` | Filter entries in the current directory (`Enter` keeps, `Esc` clears) |
| `r` | Refresh / re-read the current directory |
| `v` | View the selected file in `$PAGER` (default `less`) |
| `e` | Edit the selected file in `$EDITOR` (default `vi`), preserving tree state and selection |
| `S` | Open the `sbatch` submit form for the selected batch script |
| `Esc` | Clear the active directory filter |

## Submit form (`S`)

| Key | Action |
| --- | --- |
| `↑`/`↓`, `Tab`/`Shift+Tab` | Move between form fields |
| `Ctrl+P` | Open the list picker on **Account**, **Partition**, **QOS**, or **Clusters** (`↑`/`↓`, `j`/`k`, `PgUp`/`PgDn`, `Enter` choose, `Esc` cancel) |
| `Ctrl+R` | Reset the focused field to its script, environment, or default value |
| `t`, `Ctrl+T` | Run a `--test-only` dry run (`Ctrl+T` from any field, or `t` on the submit/dry-run action row) |
| `Enter` | Move to the next field, or on the action row open the confirmation dialog (`y` submits, any other key aborts) |
| `Esc` | Cancel and return to Files |
