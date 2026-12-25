# CLAUDE.md

Rust workspace for shoreline-recon. Design source of truth: `docs/kickoff.md`.

- TDD: add or update unit tests with every change; keep tests next to code (`#[cfg(test)]`).
- Integration tests needing external tools or a GPU go in modules named `integration` so the default nextest profile excludes them.
- Before committing: `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo nextest run` (or `cargo test`).
- Shared dependencies are declared in `[workspace.dependencies]`; crates use `dep.workspace = true`. Every version there is an exact pin (`=1.2.3`), so `cargo update -p <crate>` alone changes nothing: move the pin, then re-lock.
- External tools run only through the `ToolRunner` in `core` (`shoreline_core::tools`, ADR-0003); stages do not spawn processes directly.
- Backend and format decisions get an ADR in `docs/adr/`.
- Requirements have codes in `docs/prds/project-overview.md`, with status in `docs/blueprint/feature-tracker.json`. Update the entry in the commit that changes its status.
