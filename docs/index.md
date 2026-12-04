# elzar

*Applies to elzar `v0.5.x`.*

**elzar** (formerly `slurmtui`) is a terminal user interface for Slurm clusters. It runs directly over the Slurm command-line tools—no `slurmrestd` daemon or web service required—so you can monitor queues, inspect completed jobs, explore accounts and fairshare, browse files, and submit batch scripts from any SSH session.

## What elzar does

- **Queue & Recent views:** Live-updating job tables with smart-case RE2 regex filtering, sorting, configurable columns, detailed job inspection (`scontrol` and `sacct`), and state-aware job actions (cancel, hold/release, edit, requeue).
- **Accounts & fairshare:** Inspect allocation targets (`RawShares`), decayed `sshare` usage, FairShare factors, allowed QOS limits, and matching partitions across clusters.
- **Files & batch submission:** Browse directories safely with a live preview pane and submit `#SBATCH` scripts using a form that shows every option's source (`form`, `env`, `script:<line>`, or `default`), supports `--test-only` dry runs, and **never modifies your script file**.
- **Plugins:** Extend elzar with declarative YAML `command` shortcuts and JSON-over-stdio `exec` plugins that add custom table columns and Job Detail sections.

## Requirements

- **Slurm 25.11 or newer**, with JSON output (`--json`, `data_parser` v0.0.44 and v0.0.45 supported).
- **CLI-only (no `slurmrestd`):** These Slurm commands must be on your `PATH` and configured to access the cluster:
  - `squeue --json`
  - `sacct --json`
  - `scontrol show job --json` (plus `scontrol hold`, `release`, `requeue`, `update` and `scancel` for job actions)
  - `sshare --json -l -U -M all`
  - `sacctmgr --json show assoc user=<your-user>` and `sacctmgr --json show qos`
  - `sbatch --parsable` (for submitting batch scripts from the Files view)
- **No plain-text fallback:** elzar relies on Slurm's `--json` interfaces and does not parse plain-text command output.
- **Go 1.26 or newer** only if building from source (prebuilt static Linux binaries have no runtime Go dependency).

## Where to go next

- [Install](install.md) — download a static Linux binary, verify `SHA256SUMS`, or install with Go.
- [Quick start](quick-start.md) — launch elzar and walk through the core workflows in a few minutes.
- [Views](views.md) — deep dive into Queue, Recent, Accounts, and Files.
- [Submitting jobs](submitting-jobs.md) — `#SBATCH` precedence, cluster selection (`-M`), pickers, warnings, and dry runs.
- [Key reference](key-reference.md) — complete keyboard shortcut tables across every view and mode.
- [Configuration](configuration.md) — customize refresh intervals, tab prefix, columns, accounts, and plugins in `config.toml`.
- [Plugins](plugins.md) — write `command` and `exec` plugins and check them with `elzar plugins`.
- [Troubleshooting & FAQ](troubleshooting.md) — message log (`Ctrl+T s`), legacy config migration, permissions, and common questions.
- [Release notes](https://github.com/underwoo/elzar/releases) — full changelog and downloadable binaries on GitHub Releases.

## License

elzar is licensed under the [Apache-2.0 License](https://github.com/underwoo/elzar/blob/main/LICENSE).
