# gtm — Terminal Music Player

> [[Home]] · [[Architecture]] · [[TUI Guide]] · [[CLI Reference]] · [[Configuration]] · [[IPC Protocol]] · [[Development]]

**gtm** *(goto music)* is a terminal-based music player with a background daemon (`gtmd`) and optional MPRIS D-Bus integration. It supports local file playback, YouTube streaming, Spotify, and full library management.

<!-- TODO: add screenshot -->
![gtm](/images/gtm.png)

## Quick Start

```bash
# Build
cargo build --release

# Run gtm
./target/release/gtm

# CLI mode — play a track
./target/release/gtm -c play ~/Music/song.flac

# Start gtmd (usually via systemd user service)
gtmd
```

## Crate Overview

| Crate | Purpose |
|-------|---------|
| **gtm-core** | Shared types, IPC protocol, state machine, `DaemonClient` |
| **gtm-audio** | Audio playback backend (rodio + symphonia), EQ, reverb, crossfade |
| **gtmd** | Background daemon — playback, queue, library, IPC, YouTube/Spotify |
| **gtm** | Client — ratatui + clap |
| **gtm-mpris** | MPRIS D-Bus integration for desktop media keys |

## Key Features

- Full TUI with 3 tabs: Now Playing, Library, Settings
- 60+ keybindings with vim-style navigation
- Customizable themes (12 built-in + TOML user themes)
- Customizable footer presets (left/right layout)
- Command palette, search, filter mode
- Queue management with add, remove, reorder, clear
- Library scanning, playlists, favourites, recent tracks
- YouTube search and stream resolution
- Spotify integration
- Lyrics fetching via lrclib
- Cover art display (Kitty, Sixel, iTerm2, half-block)
- Parametric EQ (15 bands), reverb, crossfade, sleep timer
- Dynamic mode, loudness compensation, gapless playback
- Scrobbling
- MPRIS D-Bus media player integration

## Installation

Install from the [latest release](https://github.com/prjctimg/gtm.rs/releases/latest) with the shared installer script (it will ask which implementation you want):

```bash
curl -fsSL https://raw.githubusercontent.com/prjctimg/gtm.spec/main/install.sh | bash
```

Or pick the Rust implementation directly:

```bash
curl -fsSL https://raw.githubusercontent.com/prjctimg/gtm.spec/main/install.sh | bash -s -- --impl rust
```

Or build from source:

```bash
git clone https://github.com/prjctimg/gtm.rs
cd gtm.rs
cargo build --release

# Run gtm
./target/release/gtm
```

## Configuration

Configuration lives in `~/.config/gtm/`:

| Path | Purpose |
|------|---------|
| `~/.config/gtm/themes/` | TOML user themes |
| `~/.config/gtm/footer.toml` | TOML user footer presets |
| `$XDG_RUNTIME_DIR/gtm/gtmd.sock` | gtmd IPC socket |
| `$XDG_DATA_HOME/gtmd/library.db` | SQLite library database |

For example, drop a theme into `~/.config/gtm/themes/`:

```toml
name = "My Theme"
bg = "#1a1b26"
picker_bg = "#24283b"
fg = "#c0caf5"
accent = "#7aa2f7"
border = "#414868"
```

Or define a footer preset in `~/.config/gtm/footer.toml`:

```toml
[[presets]]
name = "My Preset"
left = ["Playback", "Volume"]
right = ["Time", "Backend"]
```

See [[Configuration]] for the full reference.

## Documentation

- [[Architecture]] — Crate breakdown and data flow
- [[TUI Guide]] — Tab navigation and keybindings
- [[CLI Reference]] — All CLI commands
- [[Configuration]] — Themes and footer presets
- [[IPC Protocol]] — gtmd communication
- [[Development]] — Building and contributing
