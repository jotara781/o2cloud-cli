# Repository Guidelines

## Project Structure & Module Organization

This is a Rust 2021 command-line application. The binary starts in `src/main.rs`; command operations and their submodules live in `src/ops/`, while API, authentication, configuration, reporting, and UI concerns have focused modules directly under `src/`. Unit tests are colocated in Rust modules. Static branding is in `assets/` and `docs/`; user and migration documentation is in `README.md`, `README.es.md`, and `MIGRATING*.md`. CI and release automation live in `.github/workflows/`.

## Build, Test, and Development Commands

- `cargo build` compiles a debug binary; `cargo build --release` builds the optimized CLI.
- `cargo run -- --help` runs the CLI and displays available commands.
- `cargo test` runs the unit and async tests, including platform-sensitive path cases.
- `cargo fmt --all -- --check` checks Rust formatting; run `cargo fmt --all` to apply it.
- `cargo clippy --all-targets -- -D warnings` runs the CI lint checks.

Linux builds require WebKitGTK 4.1 and GTK 3 development libraries; see the Linux details in `README.md`.

## Coding Style & Naming Conventions

Use standard `rustfmt` formatting (four-space indentation) and keep code idiomatic Rust. Name modules and functions in `snake_case`, types and traits in `UpperCamelCase`, and constants in `SCREAMING_SNAKE_CASE`. Keep command behavior in the relevant operation module and add focused tests alongside the code they cover. Avoid introducing dependencies unless the existing crates cannot reasonably support the need.

## Testing Guidelines

Add unit tests with `#[test]` or `#[tokio::test]` in the module under test; name them for the behavior or edge case they verify. Run `cargo test` and formatting checks before submitting. CI also runs Clippy with warnings denied and `cargo audit`; keep platform-specific behavior in mind, since Windows tests run separately.

## Commit & Pull Request Guidelines

Recent history uses short, imperative Conventional Commit subjects such as `feat: ...`, `fix: ...`, and `test: ...`; follow that pattern and describe one focused change. Pull requests should explain the user-visible behavior and motivation, link related issues when applicable, and include relevant command examples or screenshots for visible UI changes. Mention tests and checks run, plus any platform-specific impact.

## Security & Configuration Tips

Never commit credentials, session data, or personal account information. Keep authentication and configuration changes aligned with the existing storage and redaction behavior, and avoid including secrets in logs, tests, or issue reports.
