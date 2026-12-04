# Submitting jobs

*Applies to elzar `v0.5.x`.*

From the **Files** view (`Ctrl+T 4`), select a batch script and press `S` to open the `sbatch` submit form.

!!! info "Never modifies your script"
    **elzar never opens a script for writing and never modifies your script file.** To make permanent changes to `#SBATCH` directives, edit the script with `e` (`$EDITOR`) or outside elzar.

Heterogeneous job scripts (`#SBATCH hetjob` or `#SBATCH packjob`) are refused with `"heterogeneous job scripts aren't supported yet"`.

---

## Fields, precedence, and source labels

elzar parses `#SBATCH` directives up to the first non-comment, non-blank line (matching Slurm 25.11 `sbatch` rules) and checks Slurm's documented `sbatch` input environment variables. Each field shows its effective value alongside a dim source label:

1. **`form`** — edited in the submit form (highest precedence; passed on the `sbatch` command line).
2. **`env <VAR>`** — set in the environment (overrides `#SBATCH` directives in the script).
3. **`script:<line>`** — set by a `#SBATCH` directive on line `<line>` of the script.
4. **`default`** — unset in the form, environment, and script (Slurm or association defaults apply).

### Fixed form fields and environment variables

Only the input environment variables documented in Slurm 25.11 `man sbatch` (`src/sbatch/opt.c`) apply:

| Field | `sbatch` flags | Input environment variable(s) | Picker (`Ctrl+P`) |
| --- | --- | --- | --- |
| **Job name** | `-J`, `--job-name` | `SBATCH_JOB_NAME` | — |
| **Account** | `-A`, `--account` | `SBATCH_ACCOUNT` | Yes |
| **Partition** | `-p`, `--partition` | `SBATCH_PARTITION` | Yes |
| **QOS** | `-q`, `--qos` | `SBATCH_QOS` | Yes |
| **Time** | `-t`, `--time` | `SBATCH_TIMELIMIT` | — |
| **Nodes** | `-N`, `--nodes` | *(none)* | — |
| **NTasks** | `-n`, `--ntasks` | *(none)* | — |
| **CPUs/task** | `-c`, `--cpus-per-task` | *(none)* | — |
| **Mem** | `--mem` | `SBATCH_MEM_PER_NODE` | — |
| **GRES/GPUs** | `--gres`, `-G`, `--gpus` | `SBATCH_GRES`, `SBATCH_GPUS` | — |
| **Array** | `-a`, `--array` | `SBATCH_ARRAY_INX` | — |
| **Output** | `-o`, `--output` | `SBATCH_OUTPUT` | — |
| **Error** | `-e`, `--error` | `SBATCH_ERROR` | — |
| **Chdir** | `-D`, `--chdir` | *(none)* | — |
| **Clusters** | `-M`, `--clusters`, `--cluster` | `SBATCH_CLUSTERS`, `SLURM_CLUSTERS` | Yes |

Two free-text rows follow the fixed fields:

- **Extra sbatch options:** additional flags tokenized with `sbatch` quoting rules and placed before the script path.
- **Script arguments:** positional arguments passed after the script path.

Any `#SBATCH` directives outside the fixed field set appear read-only under **Passed through by sbatch**.

---

## Edited-only `argv` and resetting fields

Because `sbatch` reads `#SBATCH` lines and `SBATCH_*` environment variables itself, **elzar passes only the fields you edit in the form**:

```text
sbatch --parsable [--test-only] <only edited form fields> [extra sbatch options] <abs-script-path> [script arguments]
```

If you submit without editing any fields, elzar runs `sbatch --parsable /abs/path/to/script.sh`. That guarantees `CLI > SBATCH_* env > #SBATCH` precedence by construction.

Because the `sbatch` command line cannot unset an option already defined in `#SBATCH` or an input environment variable:

- **Clearing a field to empty** resets it to its underlying `script:<line>`, `env <VAR>`, or `default` value and source. When a non-empty script or environment value remains active, the form shows `"can't unset from the form; edit the script"`.
- Pressing **`Ctrl+R`** on any field resets it to its unedited script, environment, or default value.

---

## Working directory

`sbatch` executes with its working directory set to **the script's directory** (equivalent to `cd <script-dir> && sbatch ...`), unless `--chdir` (`-D`) is set in the script or form (relative `--chdir` paths resolve relative to the script's directory). The effective working directory and a live `argv` preview are displayed at the bottom of the form.

---

## Pickers, cluster scoping, and non-blocking warnings

- **Pickers (`Ctrl+P`):** Available on **Account**, **Partition**, **QOS**, and **Clusters**.
  - **Clusters** lists all clusters known from loaded Accounts/partition data.
  - **Account**, **Partition**, and **QOS** pickers are **scoped to the effective cluster** (the **Clusters** field when set, or the detected local cluster when unset), with your default account/QOS listed first.
- **Non-blocking warnings (yellow):** Appear under the relevant field and in the confirmation dialog when an option conflicts with your loaded association, partition, or QOS limits for the effective cluster—for example:
  - account not in your associations
  - partition or QOS not allowed for that account
  - time limit exceeding QOS `MaxWall` or partition `MaxTime`
  - node count exceeding partition `MaxNodes` or QOS `MaxTRESPerJob`

Warnings never block dry runs or submission; `sbatch` is always the final authority.

---

## Dry run and submission

| Key | Action |
| --- | --- |
| `↑`/`↓`, `Tab`/`Shift+Tab` | Move between fields |
| `Ctrl+P` | Open the list picker on **Account**, **Partition**, **QOS**, or **Clusters** |
| `Ctrl+R` | Reset the focused field to its script, environment, or default value |
| `t`, `Ctrl+T` | Run a `--test-only` dry run (`Ctrl+T` from any field, or `t` on the action row) and show `sbatch`'s start estimate or error inline |
| `Enter` | Advance to the next field, or on the submit action row open the confirmation dialog with the full `argv` (`y` confirms) |
| `Esc` | Cancel and return to Files |

### What happens after `sbatch` succeeds

- **Local cluster (or unset cluster):** elzar records `Submitted job <id>` (or `Submitted job <id> on <cluster>`) on the status bar and in `Ctrl+T s`, switches to **Queue**, refreshes, and selects the newly submitted job.
- **Non-local cluster (`-M` targeting another cluster):** elzar stays in **Files** and logs `Submitted job <id> on <cluster>. Queue shows <local> only (see #34)` on the status bar and in `Ctrl+T s`.
- **Submission error:** the form stays open with `sbatch`'s error message so you can adjust options without losing your edits.
