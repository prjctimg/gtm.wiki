# IPC Protocol

> [[Home]] · [[Architecture]] · [[TUI Guide]] · [[CLI Reference]] · [[Configuration]] · [[Development]]

gtm communicates with `gtmd` over a Unix domain socket.

## Transport

- **Command socket**: `$XDG_RUNTIME_DIR/gtm/gtmd.sock` (default; falls back to
  `/tmp/gtm-$USER/gtm/gtmd.sock`, `$TMPDIR/gtm/gtmd.sock`, and on Termux
  `$PREFIX/tmp/gtm/gtmd.sock`)
- **Pulse socket**: `$XDG_RUNTIME_DIR/gtm/gtmd.pulse` (when the pulseaudio
  backend is active)

## Framing

- **Commands / responses**: JSON objects, one per line.
- **Events**: streamed by the daemon as MessagePack-framed frames (see
  `gtm-core/src/wire.rs`), not JSON.
- **Cover art**: returned as base64 inside a JSON `{ "data": ... }` response.

## Handshake

On connect, the client sends the mandatory `Handshake` as its first message
(id 0) with its protocol version. The daemon replies with its version and
either accepts the connection or rejects it as incompatible.

## Command Flow

```mermaid
sequenceDiagram
    participant C as gtm
    participant D as gtmd
    participant A as gtm-audio

    C->>D: { "command": "play", "path": "/path/to/track.flac" }
    D->>D: Validate & enqueue
    D->>A: Start playback pipeline
    A-->>D: Playback started event
    D->>C: { "status": "ok" }
    D->>C: { "event": "playback_started", ... }
```

## Response Format

```json
{ "status": "ok" }
```

```json
{ "error": "Track not found" }
```

## Event Types

The daemon pushes events asynchronously. The main ones:

| Event | Description |
|-------|-------------|
| `playback_started` | Track began playing |
| `playback_paused` | Playback paused |
| `playback_stopped` | Playback stopped |
| `track_ended` | Current track ended |
| `position_changed` | Playback position updated |
| `duration_changed` | Track duration updated |
| `volume_changed` | Volume updated |
| `queue_changed` | Queue was modified |
| `queue_index_changed` | Queue cursor moved |
| `repeat_mode_changed` | Repeat mode changed |
| `shuffle_changed` | Shuffle toggled |
| `crossfade_changed` | Crossfade enabled/disabled |
| `crossfade_countdown` | Next track about to crossfade in |
| `metadata_changed` | Track metadata updated |
| `library_updated` | Library scan completed |
| `eq_preset_changed` | Equalizer preset changed |
| `sleep_timer_tick` | Sleep timer countdown |
| `sleep_timer_expired` | Sleep timer reached zero |
| `spotify_status_changed` | Spotify link state changed |
| `heartbeat` | Periodic daemon liveness signal |
