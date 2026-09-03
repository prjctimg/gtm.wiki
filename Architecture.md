# Architecture

> [[Home]] · [[TUI Guide]] · [[CLI Reference]] · [[Configuration]] · [[IPC Protocol]] · [[Development]]

## Crate Dependency Graph

```mermaid
flowchart TB
    gtm["gtm"]
    gtmd["gtmd"]
    core["gtm-core"]
    audio["gtm-audio"]
    mpris["gtm-mpris"]

    gtm --> core
    gtm --> audio
    gtmd --> core
    gtmd --> audio
    gtmd --> mpris
    audio --> core
```

## Component Diagram

```mermaid
flowchart TB
    subgraph Client ["gtm"]
        TUI["TUI (ratatui)"]
        CLI["CLI (clap)"]
        Keymap["Keymap"]
        Picker["Picker"]
        Theme["Theme"]
        Footer["Footer"]
    end

    subgraph Daemon ["gtmd"]
        IPC["IPC Listener"]
        Router["Command Router"]
        Player["Audio Player"]
        Queue["Queue Manager"]
        Library["Library (SQLite)"]
        YT["YouTube Resolver"]
        SP["Spotify Resolver"]
        Lyrics["Lyrics Fetcher"]
        Cover["Cover Art Extractor"]
    end

    TUI -->|"JSON over Unix socket"| IPC
    CLI -->|"JSON over Unix socket"| IPC
    Keymap --> TUI
    Picker --> TUI
    Theme --> TUI
    Footer --> TUI
    Router --> Player
    Router --> Queue
    Router --> Library
    Router --> YT
    Router --> SP
    Router --> Lyrics
    Router --> Cover
    Player --> audio["gtm-audio"]
```

## IPC Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant C as gtm
    participant D as gtmd
    participant A as gtm-audio

    User->>C: Press Space (Play/Pause)
    C->>D: JSON command over Unix socket
    D->>D: Dispatch to command handler
    alt Playback command
        D->>A: Start/stop audio pipeline
        A-->>D: Status update
    end
    D->>C: JSON response/event
    C->>User: Update display
```

## Playback State Machine

```mermaid
stateDiagram-v2
    [*] --> Stopped
    Stopped --> Playing : play(path)
    Playing --> Paused : pause / play_pause
    Paused --> Playing : play / play_pause
    Playing --> Stopped : stop / end of track
```

## Theme System

The theme is a flat `AppTheme` of colors plus a `light` flag. Footer presets are
a named set of `FooterModule`s split into left/right, not a middle column.

```mermaid
flowchart TB
    Entry["ThemeEntry: name, light, theme"]
    Theme["AppTheme: bg, fg, accent, border, ..."]
    Preset["FooterPreset: name, left[], right[]"]
    Module["FooterModule enum: Playback, Title, Volume, Repeat, Shuffle, Progress, Queue, KeyAction, Backend, System, Device, EqPreset, SleepTimer, Notification, Time"]

    Entry --> Theme
    Preset --> Module
```
