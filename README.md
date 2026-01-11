# sqsrat

A simple Rust TUI (Terminal User Interface) application that displays a progress bar with keyboard controls.

## Features

- Real-time progress bar with automatic background updates
- Keyboard controls for interaction
- Color changing progress bar
- Clean, centered UI layout

## Controls

| Key | Action |
|-----|--------|
| `Q` | Quit the application |
| `C` | Change progress bar color |

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Main Thread                       │
│  ┌──────────────────────────────────────────────┐   │
│  │              Event Loop                       │   │
│  │   while !exit {                               │   │
│  │     rx.recv() → Handle Event → Draw Frame     │   │
│  │   }                                           │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
           ▲                        │
           │                        │
    ┌──────┴──────┐                 │
    │             │                 │
┌───┴───┐    ┌────┴────┐            │
│Input  │    │Progress │            │
│Thread │    │ Thread  │────────────┘
│       │    │         │
│read() │    │sleep()  │
│   ↓   │    │   ↓     │
│ send  │    │ increment│
│Event::│    │   send   │
│Input  │    │Event::   │
└───────┘    │Progress  │
             └──────────┘

Event Types:
- Event::Input(KeyEvent)    → From input thread
- Event::Progress(f64)      → From background thread
```

## Event Flow

1. **Input Thread** continuously reads keyboard events via `crossterm::event::read()`
2. **Background Thread** increments progress by 0.01 every 100ms
3. **Main Loop** receives events via `mpsc::channel` and:
   - `Event::Input` → calls `handle_key_event()` to process Q/C keys
   - `Event::Progress` → updates `background_progress` field
4. **Render** → `terminal.draw()` calls `App::draw()` which renders:
   - Title area with instructions
   - Gauge widget showing current progress
   - Block with border and centered help text

## Building

```bash
cargo build          # Debug build
cargo build --release # Release build
```

## Running

```bash
cargo run            # Debug build
cargo run --release  # Release build
```

## Requirements

- Rust 2024 edition
- ratatui (TUI library)
- crossterm (terminal input handling)

## License

MIT
