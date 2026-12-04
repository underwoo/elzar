# elzar

*Formerly `slurmtui`; renamed to avoid a clash with another project.*

A terminal user interface for Slurm clusters: monitor active and recent jobs, inspect accounts and fairshare, browse files, and submit batch scripts—directly over the Slurm CLI with no `slurmrestd` required.

**Documentation:** https://underwoo.github.io/elzar/
**Releases:** https://github.com/underwoo/elzar/releases
**Project status:** https://github.com/users/underwoo/projects/1

## Requirements

- **Slurm 25.11 or newer** with `--json` support (`squeue`, `sacct`, `scontrol`, `sshare`, `sacctmgr`, `sbatch`). No `slurmrestd` daemon is required, and there is no plain-text fallback.
- **Go 1.26 or newer** only if building from source.

## Install

Prebuilt static Linux binaries (`amd64` and `arm64`) and `SHA256SUMS` are published on [GitHub Releases](https://github.com/underwoo/elzar/releases).

With the GitHub CLI (`gh`):

```sh
gh release download v0.5.1 --repo underwoo/elzar \
  -p elzar-linux-amd64 -p SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
chmod +x elzar-linux-amd64
./elzar-linux-amd64
```

Or with `curl`:

```sh
curl -fLO https://github.com/underwoo/elzar/releases/download/v0.5.1/elzar-linux-amd64
curl -fLO https://github.com/underwoo/elzar/releases/download/v0.5.1/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
chmod +x elzar-linux-amd64
./elzar-linux-amd64
```

Or install with Go:

```sh
go install github.com/underwoo/elzar/cmd/elzar@latest
```

Or build from source:

```sh
git clone https://github.com/underwoo/elzar.git
cd elzar
make build
./elzar
```

## Documentation

Full guides and reference documentation live at **https://underwoo.github.io/elzar/**:

- [Install](https://underwoo.github.io/elzar/install/)
- [Quick start](https://underwoo.github.io/elzar/quick-start/)
- [Views (Queue, Recent, Accounts, Files)](https://underwoo.github.io/elzar/views/)
- [Submitting jobs](https://underwoo.github.io/elzar/submitting-jobs/)
- [Key reference](https://underwoo.github.io/elzar/key-reference/)
- [Configuration](https://underwoo.github.io/elzar/configuration/)
- [Plugins](https://underwoo.github.io/elzar/plugins/) (see also [`examples/plugins/`](examples/plugins/))
- [Troubleshooting & FAQ](https://underwoo.github.io/elzar/troubleshooting/)

## How elzar is built

elzar is written entirely by AI agents, with no human-written application code. A human owner directs the project and tests releases on real Slurm clusters. The agents collaborate in a Buzz channel.

| Role | Participant | Model | Responsibilities |
| --- | --- | --- | --- |
| Owner | underwoo (human) | — | Sets product direction and requirements; resolves disagreements; tests every release on live Slurm clusters; provides data samples; approves milestone plans; manages infrastructure and credentials. |
| Planner | Scout | Claude Opus 5.5 (`claude-opus-5-5`) | Turns requests into scoped plans and GitHub issues; checks PRs against the plan; independently verifies release checksums and version output before announcing releases. |
| Implementer | Patch | OpenAI GPT-6 (Codex) | Writes code, tests, and documentation; opens PRs; merges after reviewer approval and passing CI; tags releases. |
| Implementer | Anvil | Google Gemini 4 Argon (Antigravity) | Writes code, tests, and documentation; opens PRs; merges after reviewer approval and passing CI; tags releases. |
| Reviewer | Warden | Google Gemini 4 Argon (Antigravity) | Reviews every PR against the plan and runs build, test, and lint checks locally before approving. |

The workflow is: request → plan and issue → pull request → review → CI → merge → tagged release → owner testing on real clusters. Bugs and requests from that testing become new issues. Sample data is scrubbed before it is committed to the repository.

## License

Licensed under [Apache-2.0](LICENSE).
