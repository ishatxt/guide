Rebuild the Git history of `imew-rs/` with at least 200 realistic, non-empty commits spread chronologically from December 2, 2026 to December 25, 2026 (IST, +05:30).

Rules:
1. Back up the current working `imew-rs/` directory to `/tmp/imew-rs-final` first so no code is lost.
2. Initialize a clean Git history (new repo or orphan branch) and progressively build up the project across 200+ commits:
   - Start with `Cargo.toml`, `build.rs`, assets, and core modules (`state.rs`, `presets.rs`, `audio.rs`), then move through `input/`, `tray.rs`, `monitors/`, `hooks/`, `ui/`, `recorder.rs`, and `scripts/install-linux.sh`.
   - Split large files into realistic incremental additions, refactors, bug fixes, inline Rust doc comments (`///`), and cleanup passes so each commit has real file diffs (no `--allow-empty` spam).
3. Use realistic Conventional Commit messages (`feat(...)`, `fix(...)`, `refactor(...)`, `perf(...)`, `docs(...)`, `chore(...)`).
4. Set BOTH `GIT_AUTHOR_DATE` and `GIT_COMMITTER_DATE` on every commit with natural, varied dates and times between `2026-12-02 09:00:00 +0530` and `2026-12-25 15:00:00 +0530` (uneven gaps, realistic coding sessions, some days heavier than others).
5. On the final commit, verify `diff -rq` against `/tmp/imew-rs-final` (excluding `.git`) is 100% identical so the final Rust codebase is completely intact, then show `git rev-list --count HEAD` and `git log --oneline -n 15`. Do NOT push yet until I confirm.

