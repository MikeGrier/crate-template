# crate-template

A template repository for building a Rust workspace, and for publishing a crate
to crates.io once the placeholder is replaced.

## What this template includes

- A Cargo workspace with one placeholder library crate at
  `crates/do-not-release-crate-name`. It is `publish = false`.
- A toolchain pinned to Rust 1.98 by [rust-toolchain.toml](rust-toolchain.toml).
- GitHub Actions for an encoding check, formatting, clippy, tests, an MSRV
  check, and CodeQL.
- `release-please` for version bumps, tags, and release pull requests, and a
  publish workflow that runs on `v*` tags.
- Copilot instructions. The TLA+/TLC rules load only when a repository created
  from this template has that workflow in process.

## Specialize this template

Before the first real release, replace the placeholder values:

1. Rename `crates/do-not-release-crate-name` to the real crate.
2. Replace `do-not-release-crate-name` and `do-not-release-repo-name` in
   `Cargo.toml`, the crate manifest, `release-please-config.json`, and any
   copied examples in `.github/copilot-instructions.md`.
3. Replace the repository and homepage URLs, and the author, in `Cargo.toml`.
4. Set `publish` on the real crate when it should go to crates.io.
5. Create the repository secrets required for releases:
   - `RELEASE_PLEASE_TOKEN`
   - `CARGO_REGISTRY_TOKEN`

## Build

`rustup` installs the pinned toolchain on first use. From the workspace root:

```sh
cargo fmt --all --check
cargo build --workspace --all-targets --locked
cargo test --workspace --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
```

## Release

Merging conventional commits to `main` allows `release-please` to open or update
release pull requests. Merging a release pull request creates a `v<version>` tag,
which triggers the crates.io publish workflow. The placeholder crate is not
published.
