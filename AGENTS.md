# AGENTS.md - sqsrat Development Guide

This document provides guidelines and instructions for AI agents working on the sqsrat codebase.

## Project Overview

sqsrat is a Rust TUI (Terminal User Interface) application built with ratatui and crossterm. It displays a progress bar with keyboard controls.

## Build Commands

```bash
cargo build          # Debug build
cargo build --release # Release build
cargo run            # Run debug build
cargo run --release  # Run release build
```

## Testing

```bash
cargo test           # Run all tests
cargo test <name>    # Run single test by name
cargo test --lib     # Run library tests only
cargo test --bins    # Run binary tests only
```

## Linting and Formatting

```bash
cargo fmt            # Format code (check with cargo fmt --check)
cargo clippy         # Run linter (strict: cargo clippy -- -D warnings)
cargo clippy --fix   # Auto-fix linting issues
```

## Code Style Guidelines

### Imports and Modules

- Group imports by crate: std, external crates, local modules
- Use single-line imports, not glob imports (`use foo::bar::*` is forbidden)
- Prefer explicit paths over module aliases unless necessary

```rust
// Correct
use std::sync::mpsc;
use std::thread;
use ratatui::{
    Frame,
    layout::{Constraint, Layout},
    widgets::{Block, Gauge, Widget},
};

// Avoid
use std::{sync::mpsc, thread};
use ratatui::prelude::*;
```

### Naming Conventions

- **Types (structs, enums, traits)**: PascalCase (`App`, `Event`)
- **Functions and variables**: snake_case (`handle_input_events`, `background_progress`)
- **Constants**: SCREAMING_SNAKE_CASE
- **Type parameters**: Single uppercase letter or camelCase (`T`, `Item`)
- **Booleans**: Prefix with `is_`, `has_`, `should_` (`is_exit`, `has_progress`)

### Formatting

- Use 4 spaces for indentation (not tabs)
- Maximum line length: 120 characters
- Use blank lines to separate logical code blocks
- No trailing whitespace
- Place opening braces on same line as control flow:

```rust
if condition {
    // ...
} else {
    // ...
}
```

### Error Handling

- Use `io::Result<T>` or `Result<T, E>` for fallible operations
- Use `?` operator for propagating errors
- Avoid `unwrap()` and `expect()` in production code; handle errors explicitly
- For unrecoverable errors (programming bugs), use `unwrap()` or `panic!()`
- Create specific error types when appropriate for user-facing errors

```rust
// Correct
fn read_config() -> io::Result<Config> {
    let file = File::open("config.json")?;
    let config = serde_json::from_reader(file)?;
    Ok(config)
}

// Avoid
let config = File::open("config.json").unwrap();
```

### Types and Generics

- Prefer explicit types over `impl Trait` except in function return positions
- Use `&str` instead of `&String` for string slices
- Use `&[T]` instead of `&Vec<T>` for slices
- Use `Cow<str>` or `Arc<str>` for owned/shared strings when appropriate
- Annotate struct fields with types explicitly

### Concurrency

- Use `mpsc` channels for thread communication
- Clone channels before passing to threads
- Always join spawned threads before exiting
- Use `move` closures when capturing environment in threads
- Handle channel receive errors explicitly (`recv()` returns `Result`)

### TUI-Specific Patterns

- Always call `ratatui::init()` at start and `ratatui::restore()` at end
- Use `?` on `terminal.draw()` calls to propagate render errors
- Handle all input events explicitly, ignore unknown events gracefully
- Use `KeyEventKind::Press` to check for actual key presses

### Code Organization

- Keep `main.rs` minimal; extract logic to modules
- Define types near where they are used
- Use `impl` blocks to group related methods
- Private fields by default; make public with `pub` intentionally
- Split large modules into files when exceeding 300 lines

### Testing

- Write tests in `tests/` directory for integration tests
- Write unit tests in `tests` modules within source files
- Test behavior, not implementation details
- Use `#[test]` attribute for test functions
- Group related tests in `mod tests` blocks

### Documentation

- Document public APIs with `///` doc comments
- Include examples in doc comments when helpful
- Document `unsafe` blocks with explanations
- Use `TODO:` comments for known technical debt
- Use `FIXME:` comments for known bugs
- Log significant operations with context (use `tracing` or `log`)

### Comments

- No comments on obvious code; add comments for complex logic
- Explain *why*, not *what*
- Keep comments up to date with code changes
- Use `//` for single-line, `/* */` for inline comments
- Never leave commented-out code in the codebase

### Pull Request Guidelines

- Create feature branches for changes
- Run `cargo fmt`, `cargo clippy`, and `cargo test` before submitting
- Write meaningful commit messages (see existing commits for style)
- Keep PRs focused on single concerns
- Include tests for new functionality
