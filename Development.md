# Development

> [[Home]] · [[Architecture]] · [[TUI Guide]] · [[CLI Reference]] · [[Configuration]] · [[IPC Protocol]]

## Building

```bash
# Build all crates
cargo build

# Build release binary
cargo build --release

# Build with PulseAudio support
cargo build --features pulseaudio
```

## Testing

```bash
# Run all tests
cargo test

# Run tests for a specific crate
cargo test -p gtm
cargo test -p gtmd
cargo test -p gtm-core

# Run inline tests only (no integration tests)
cargo test --lib -p gtm
```

## Linting & Formatting

```bash
# Clippy lints
cargo clippy

# Format check
cargo fmt --check

# Auto-format
cargo fmt
```

## Project Structure

```
gtm.rs/
├── gtm-core/      Shared types, IPC protocol, state machine, DaemonClient
├── gtm-audio/     Audio playback backend (rodio + symphonia), EQ, reverb
├── gtmd/          Background daemon — playback, queue, library, IPC
├── gtm/           Client (ratatui + clap)
├── gtm-mpris/     MPRIS D-Bus integration
├── release-gen/   Build-time tool for shell completions
├── docs/          Documentation (manpages)
├── wiki/          GitHub wiki (own git repository, gitignored)
├── scripts/       Build scripts (manpage generation)
```

## Key Source Files

| File | Purpose |
|------|---------|
| `gtm/src/ui.rs` | TUI rendering (ratatui) |
| `gtm/src/app.rs` | Application state and event handling |
| `gtm/src/keymap.rs` | Context-aware keybinding dispatch |
| `gtm/src/theme.rs` | Color theme system |
| `gtm/src/footer.rs` | Footer bar rendering |
| `gtm/src/cli.rs` | CLI command definitions |
| `gtm/src/picker.rs` | Picker overlay system |
| `gtmd/src/daemon.rs` | Main daemon logic and event loop |
| `gtmd/src/library.rs` | SQLite-backed music library |
| `gtm-core/src/ipc.rs` | IPC protocol implementation |
| `gtm-core/src/state.rs` | gtmd state and playback status |

## Manpage Generation

Manpages are generated from Markdown source in `docs/man/`:

```bash
# Generate manpages
make man

# Install manpages
make install

# Build .deb package (includes manpages)
make deb
```

The generation script (`scripts/gen-manpages.sh`) prefers `gtm.spec/man/` over `docs/man/` if the external spec repo is cloned alongside this repository.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Run `cargo clippy`, `cargo fmt`, `cargo test`
5. Submit a pull request

## Release Process & the Approval Gate

Releases are built and packed by the GitHub Actions pipeline in
[`.github/workflows/release.yml`](/.github/workflows/release.yml). Before a
release is cut, a **release-notes draft is generated for maintainer review** —
the release is gated on approving that draft so no binaries ship without an
accepted changelog.

```bash
# Locally, preview the notes that CI will generate for the next version:
bash scripts/build/release-notes.sh v0.2.7 v0.2.71 0.2.71 /tmp/release-notes.md
```

What the generator produces:

- **Every commit** in the range as a GitHub link, one `<LI>`/list item each
  (see `scripts/build/release-notes.sh`).
- A **"New Contributors"** list. An author is only marked *new* if their commit
  is their **first ever** — i.e. they have no prior commit before the "from"
  ref. Repeat contributors are not listed as new.
- A stable→stable diff: the release job derives the previous `v*` tag to diff
  against, so every release's notes read as a clean delta from the last one.

Gate flow:

1. Maintainer runs the release workflow (tag push / `workflow_dispatch`).
2. CI builds all targets, uploads assets, and writes `release-notes.md`.
3. The release **draft** with `release-notes.md` is created; a maintainer opens
   and approves it (editing the generated notes is encouraged).
4. Only after approval is the draft published as a release.

## Benchmarks

Memory/playback benchmarks against cliamp live in [`BENCHMARK.md`](/BENCHMARK.md)
at the repo root, with mermaid charts comparing each release against the previous
one. The harness and approved design are documented in
[`docs/benchmarks/design.md`](/docs/benchmarks/design.md).
