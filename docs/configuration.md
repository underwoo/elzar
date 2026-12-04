# Configuration

*Applies to elzar `v0.5.x`.*

## Config file location

elzar reads its TOML configuration file from:

```text
$XDG_CONFIG_HOME/elzar/config.toml
```

If `XDG_CONFIG_HOME` is unset, elzar uses your platform's user config directory—on Linux, `~/.config/elzar/config.toml`.

If the file does not exist, built-in defaults apply. Invalid values produce a clear startup error with the file path and line number. Command-line flags (`--refresh`, `--window`, `--all`) override values in `config.toml`.

### Legacy `slurmtui` fallback

If `elzar/config.toml` does not exist but `$XDG_CONFIG_HOME/slurmtui/config.toml` (or `~/.config/slurmtui/config.toml`) does, elzar loads the legacy file and displays a notice in the status bar and `Ctrl+T s`. Saving columns with `w` copies the legacy file to the `elzar` path before updating `[columns]`.

## Complete example

```toml
refresh_interval = "15s"
recent_window = "1h"
default_scope = "me"

[keys]
tab_prefix = "ctrl+t"

[columns]
queue = [
  "job_id",
  "name",
  "user",
  "account",
  "partition",
  "qos",
  "state",
  "elapsed_limit",
  "nodes",
  "node_reason",
]
recent = [
  "job_id",
  "name",
  "user",
  "account",
  "partition",
  "qos",
  "state",
  "elapsed_limit",
  "nodes",
  "node_reason",
  "end",
]
accounts = [
  "cluster",
  "account",
  "parent",
  "you",
  "raw_shares",
  "norm_shares",
  "raw_usage",
  "effective_usage",
  "fairshare",
  "level",
  "qos",
]

[accounts]
refresh_interval = "5m"
clusters = "all" # or a comma-separated list, e.g. "c5,c6"

[plugins]
enabled = true
site_dir = "/etc/elzar/plugins"
disabled = []
timeout = "5s"
```

## Top-level options

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `refresh_interval` | Go duration | `"15s"` | Polling interval for Queue and Recent (must be positive) |
| `recent_window` | Go duration | `"1h"` | Lookback window for completed jobs in Recent (must be positive) |
| `default_scope` | `"me"` or `"all"` | `"me"` | Initial job scope (`--all` overrides this to `"all"`) |

## `[keys]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `tab_prefix` | Bubble Tea key string | `"ctrl+t"` | Prefix key used before `1`/`2`/`3`/`4` (tabs) and `s` (message log). Examples: `"ctrl+t"`, `"ctrl+y"`, `"alt+x"`, `"space"`. If the prefix shadows a built-in binding, elzar logs a warning on first use and sends the prefix through when pressed twice. |

## `[columns]`

Stores visible column IDs in display order for `queue`, `recent`, and `accounts`. Pressing `w` inside the column picker (`c`) atomically updates **only** the `[columns]` table and preserves all comments and other tables in `config.toml`. Unknown column IDs are skipped with a status-line warning.

### Built-in Queue and Recent column IDs

| Column ID | Header | Default | Notes |
| --- | --- | --- | --- |
| `job_id` | `JobID` | Yes | Retained on narrow terminals when visible |
| `cluster` | `Cluster` | Auto | Shown automatically when jobs span multiple clusters |
| `name` | `Name` | Yes | |
| `user` | `User` | Yes | |
| `account` | `Account` | Yes | |
| `partition` | `Partition` | Yes | |
| `qos` | `QOS` | Yes | |
| `state` | `State` | Yes | |
| `elapsed_limit` | `Elapsed/Limit` | Yes | |
| `nodes` | `Nodes` | Yes | |
| `node_reason` | `NodeList(Reason)` | Yes | |
| `end` | `End` | Recent only | Formatted in local timezone |

Columns contributed by `exec` plugins use IDs of the form `plugin.<plugin-name>.<column-id>` and are hidden by default until enabled in `c` or listed here.

### Built-in Accounts column IDs

`cluster`, `account`, `parent`, `you`, `raw_shares`, `norm_shares`, `raw_usage`, `effective_usage`, `fairshare`, `level`, `qos`.

## `[accounts]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `refresh_interval` | Go duration | `"5m"` | Independent refresh interval for the Accounts view |
| `clusters` | string | `"all"` | Initial cluster filter: `"all"` (or empty) for all clusters, or a comma-separated list such as `"c5,c6"` |

## `[plugins]`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | Set to `false` to disable all plugins |
| `site_dir` | string | `"/etc/elzar/plugins"` | Site-wide plugin directory |
| `disabled` | list of strings | `[]` | Plugin names to disable (can disable built-ins such as `"stdout"` or `"stderr"`) |
| `timeout` | Go duration | `"5s"` | Per-call timeout for `exec` plugins |

See [Plugins](plugins.md) for manifest formats, protocol v1, and diagnostics.
