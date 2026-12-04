# Troubleshooting & FAQ

*Applies to elzar `v0.5.x`.*

## Checking the message log (`Ctrl+T s`)

Whenever something fails or behaves unexpectedly—a Slurm command error, a failed cluster during Accounts refresh, a disabled plugin, or a non-local job submission—open the in-app message log:

- Press **`Ctrl+T`** followed by **`s`** (or your configured `[keys] tab_prefix` followed by `s`).
- The log stores the last **200** `INFO` and `ERROR` entries, newest first, timestamped in your local timezone.
- Repeated consecutive messages are collapsed with a `×N` count.
- Scroll with `j`/`k` or `PgUp`/`PgDn`; close with `Esc`, `q`, or `Ctrl+T s`.

## Legacy `slurmtui` configuration notice

If you previously ran `slurmtui` (before the rename to `elzar`), you may see:

```text
using legacy config ~/.config/slurmtui/config.toml; move it to ~/.config/elzar/
```

To migrate cleanly:

```sh
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/elzar"
mv "${XDG_CONFIG_HOME:-$HOME/.config}/slurmtui/config.toml" \
   "${XDG_CONFIG_HOME:-$HOME/.config}/elzar/config.toml"
```

If you have plugins under the legacy directory, move those into `${XDG_CONFIG_HOME:-$HOME/.config}/elzar/plugins/` as well. Note that saving column preferences (`c` → `w`) automatically copies the legacy `config.toml` to the new `elzar` path before updating `[columns]`.

## Plugin permission errors

elzar refuses to load any plugin manifest (`*.yaml`/`*.yml`) or executable that is **writable by group or others** (permission bits `0022` must be clear). This prevents shared-filesystem tampering on HPC clusters.

Fix permissions on your manifests and plugin scripts, then verify with `elzar plugins`:

```sh
chmod 0600 ~/.config/elzar/plugins/*.yaml
chmod 0700 ~/.config/elzar/plugins/*.sh
elzar plugins
```

For site-wide plugins in `/etc/elzar/plugins`, use `0644` for manifests and `0755` for executables (owned by root/admin, not group- or world-writable).

## Plugin disabled due to key collision or circuit breaker

- **Key collision:** Built-in keys always take precedence over `command` plugins. If two plugins bind the same key in overlapping scopes, the higher-precedence one wins and the other is disabled. Run `elzar plugins` to see the exact collision reason.
- **Tab prefix shadowing:** If `[keys] tab_prefix` in `config.toml` matches a built-in key (for example `M`), elzar logs a warning and forwards the key if you press the prefix twice.
- **Exec circuit breaker:** An `exec` plugin that fails **3 consecutive calls** (non-zero exit, timeout beyond `[plugins] timeout`, invalid JSON, or stdout over `1 MiB`) is disabled for the rest of the session. Check `Ctrl+T s` for the error output and test the executable directly with `<plugin> describe`.

## Slurm version and `--json` errors

**Does elzar work with Slurm older than 25.11, or require `slurmrestd`?**

- **No `slurmrestd` is required.** elzar invokes Slurm's CLI commands directly (`squeue`, `sacct`, `scontrol`, `sshare`, `sacctmgr`, `sbatch`).
- **Slurm 25.11 or newer is required** (`data_parser` v0.0.44 and v0.0.45 are tested). Older Slurm releases either lack `--json` on some subcommands or emit incompatible schemas, and elzar has no plain-text parsing fallback.

Verify JSON support on your login node:

```sh
squeue --me --json | head -c 200
sacctmgr --json show qos | head -c 200
```

## Multi-cluster and submit FAQ

**Why did submitting with `-M <other-cluster>` stay in the Files view?**

By default, Queue mirrors plain `squeue` (your local cluster / federation defaults). When you submit a job via `-M`/`--clusters` to a non-local cluster, Queue won't display that cluster's jobs—so elzar stays in Files and logs `Submitted job <id> on <cluster>. Queue shows <local> only (see #34)` instead of jumping to an empty selection.

**Why can't I clear a `#SBATCH` field to blank in the submit form?**

Because `sbatch` always reads `#SBATCH` directives and `SBATCH_*` environment variables itself, passing no CLI flag cannot unset a value already defined in the script or environment. Clearing a field in the form resets it back to its `script:<line>` or `env` value and displays `"can't unset from the form; edit the script"`. Press `e` in the Files view to edit the script directly.

**Why do submit warnings appear in yellow without blocking submission?**

Warnings are checked against your loaded Accounts, partition, and QOS snapshots, which may be stale or incomplete relative to site-specific Slurm Lua/submit plugins. `sbatch` is always the final authority, so warnings are informational and never block `--test-only` dry runs or real submissions.

**Why was my batch script refused with "heterogeneous job scripts aren't supported yet"?**

Scripts containing `#SBATCH hetjob` or `#SBATCH packjob` separators have per-component options that cannot be represented by a single set of form overrides. Submit heterogeneous job scripts directly with `sbatch` from the shell.

## Still stuck?

Check the [GitHub Releases](https://github.com/underwoo/elzar/releases) page to verify you are running the latest `v0.5.x` build, or open an issue at [github.com/underwoo/elzar/issues](https://github.com/underwoo/elzar/issues) with the output of `elzar --version`, `squeue --version`, and the relevant lines from `Ctrl+T s`.
