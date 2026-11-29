# Rust Binaries Workflow

Builds a Rust workspace's binaries for each target and attaches them to the GitHub Release that the release job just created.

It runs **after** the release, because a binary reads its version from the `Cargo.toml` that rman bumped (`env!("CARGO_PKG_VERSION")`). It has to be built from the release commit, and five targets need five runners, which one release job cannot provide.

## Usage

```yaml
jobs:
  release:
    uses: panates/github-actions/.github/workflows/node-release.yaml@v3
    permissions:
      id-token: write
      contents: write

  binaries:
    needs: release
    if: needs.release.outputs.released == 'true'
    uses: panates/github-actions/.github/workflows/rust-binaries.yaml@v3
    permissions:
      contents: write
    with:
      workspace: gateway
      binaries: postgrejs-gateway postgrejs-agent
```

The repository must commit `Cargo.lock` (the build runs with `--locked`). rman's `rman:cargo` preset keeps the lockfile in step with the version.

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `workspace` | `.` | The Cargo workspace's directory, relative to the repository root. |
| `binaries` | required | The binaries to build, separated by spaces or new lines - `[[bin]]` names, as `cargo build --bin` takes them. |
| `targets` | the five below | JSON array of `{"target","os"}`: the Rust target triple and the runner it builds on. |
| `tag` | `""` | The release to build and attach to. Empty: the `v*` tag on the tip of the branch being built. |

Default targets, each built natively on a runner of its own kind (no cross-compiling tool):

| Target | Runner |
| --- | --- |
| `x86_64-unknown-linux-musl` | `ubuntu-latest`, with `musl-tools` |
| `aarch64-unknown-linux-musl` | `ubuntu-24.04-arm`, with `musl-tools` |
| `x86_64-apple-darwin` | `macos-latest` |
| `aarch64-apple-darwin` | `macos-latest` |
| `x86_64-pc-windows-msvc` | `windows-latest` |

Arm64 Linux runners are free for public repositories only. A private repository passes `targets` without that row, or with a runner it has.

## What it attaches

One archive per binary per target, plus one `SHA256SUMS` listing them all:

- `postgrejs-gateway-v3.16.0-x86_64-unknown-linux-musl.tar.gz` (the binary alone)
- `postgrejs-gateway-v3.16.0-x86_64-pc-windows-msvc.zip` (the `.exe` alone)

A re-run replaces what an earlier attempt uploaded (`--clobber`).

## When it builds nothing

When there is no `v*` tag on the branch tip (nothing was released) or no GitHub Release for that tag, the workflow ends green without building anything.
