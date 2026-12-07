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
| `version` | `""` | What the archives are named after in place of the tag. For a tag that is more than a version, such as `gateway-v1.0.0` from a second version group. Empty: the tag. |
| `dry-run` | `false` | Build every target without a release: no tag needed, nothing attached. See [Dry run](#dry-run). |

## Outputs

| Name | Description |
| --- | --- |
| `tag` | The release the archives were attached to. Empty when nothing was released, and in a dry run. |
| `version` | What the archives are named after: `version`, or the tag. Empty when nothing was built. |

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

The name carries the tag. With `version`, it carries that instead: `tag: gateway-v1.0.0` and
`version: 1.0.0` give `postgrejs-gateway-1.0.0-x86_64-unknown-linux-musl.tar.gz`.

A re-run replaces what an earlier attempt uploaded (`--clobber`).

## Rebuilding a release

A release job that fails after the tag is pushed cannot be repaired by re-running the release
workflow: the tag is already there, so the next run releases nothing. Call this workflow from a
`workflow_dispatch` workflow with the existing `tag` instead. It checks out that tag, not the tip of
the branch, so a later release on the same branch does not end up in the older release's assets.

## Dry run

`dry-run: true` builds every target exactly as a release would, on the same runners, with
`--release --locked`, and attaches nothing. It needs no tag and no GitHub Release: it builds `tag`
when one is given, otherwise the commit the run is for, and names the archives after `version`, the
tag, or the commit's short hash. The archives stay as the run's artifacts, `rust-binaries-<target>`,
for a later job to check or to build images from.

Run it on the release branch before the release pull request is merged. A target that only the
release builds fails there instead of after the packages are published.

## When it builds nothing

When there is no `v*` tag on the branch tip (nothing was released) or no GitHub Release for that tag, the workflow ends green without building anything.
