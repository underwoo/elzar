# Install

*Applies to elzar `v0.5.x`.*

Tagged releases publish static Linux binaries (`CGO_ENABLED=0`) for `amd64` and `arm64`, along with a `SHA256SUMS` file, on [GitHub Releases](https://github.com/underwoo/elzar/releases). No Go toolchain is needed on the cluster login node when using a prebuilt binary.

## Prebuilt Linux binaries

Replace `v0.5.1` below with the tag you want from [GitHub Releases](https://github.com/underwoo/elzar/releases).

### Download with GitHub CLI (`gh`)

Download the binary for your architecture and `SHA256SUMS`, verify the checksum, and make it executable:

```sh
gh release download v0.5.1 --repo underwoo/elzar \
  -p elzar-linux-amd64 -p SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
chmod +x elzar-linux-amd64
```

For `arm64`, replace `elzar-linux-amd64` with `elzar-linux-arm64` (or omit `-p` to download all release assets and run `sha256sum -c SHA256SUMS`).

### Download with `curl`

```sh
curl -fLO https://github.com/underwoo/elzar/releases/download/v0.5.1/elzar-linux-amd64
curl -fLO https://github.com/underwoo/elzar/releases/download/v0.5.1/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS
chmod +x elzar-linux-amd64
```

Move the binary onto your `PATH` (for example `~/.local/bin/elzar`) or run it directly:

```sh
./elzar-linux-amd64 --version
./elzar-linux-amd64
```

## Install with `go install`

Requires **Go 1.26 or newer**:

```sh
go install github.com/underwoo/elzar/cmd/elzar@latest
```

To pin a specific release tag:

```sh
go install github.com/underwoo/elzar/cmd/elzar@v0.5.1
```

## Build from source

```sh
git clone https://github.com/underwoo/elzar.git
cd elzar
make build
./elzar --version
```

`make build` writes the binary to `./elzar`.

If Go is not installed on your Slurm login node, cross-compile a static binary on another machine and copy it over:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 make build
```

(Set `GOARCH=arm64` for ARM64 login nodes.)

## Verify runtime prerequisites

On the machine where you run `elzar`, verify that Slurm 25.11+ is on `PATH` and supports `--json`:

```sh
squeue --version
squeue --me --json | head -c 200
```

elzar runs Slurm CLI commands directly and does not require `slurmrestd`. See [Home](index.md#requirements) for the full list of commands used.
