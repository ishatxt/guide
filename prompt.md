You are a senior Rust & Git repository cleanup engineer. Work fast, carefully, and finish the entire job within 5 minutes. Do NOT push to GitHub—prepare and verify everything cleanly on disk and in Git so I can manually commit and push it.

Goal: Make the `main` branch a clean, pure Rust project at the repo root (targeting ~98.9% Rust on GitHub's language bar) while keeping the `website/` GitHub Pages showcase intact and ensuring the old JavaScript/Electron version is safely preserved on the `js-files` branch.

Follow these exact steps in order:

1. Safety Backup Check (Do this BEFORE deleting anything)
   - Run `git status` and `git branch -a`.
   - Confirm whether the `js-files` branch exists locally or on `origin` and contains the old JS/Electron files (`package.json`, `main.js`, `renderer/`, etc.).
   - If `js-files` does NOT exist yet, create it from the current HEAD that has the old JS files (`git branch js-files`), without switching to it.
   - If `js-files` already exists on `origin`, verify it has the old JS files (`git ls-tree --name-only origin/js-files`). Do NOT overwrite or delete `js-files`.

2. Ensure We Are on `main`
   - Switch to `main` (`git checkout main`).
   - Do NOT touch or delete `.git/`, `website/`, `.github/`, `.gitignore`, `.gitattributes`, `README.md`, or `LICENSE`.

3. Promote Rust Project to Root (only if `imew-rs/` still exists)
   - If `imew-rs/` exists, move its contents (`Cargo.toml`, `Cargo.lock` if present, `build.rs`, `src/`, `assets/`, `scripts/`, `.cargo/` if present) to the repo root, then remove the empty `imew-rs/` directory.
   - Check `build.rs`, `src/assets.rs`, and `.github/workflows/*.yml` for any stale `imew-rs/` paths and fix them if found.

4. Remove Legacy JS / Electron / Express Files from `main` ONLY
   - Delete these legacy root items if they exist on `main` (DO NOT touch `website/`):
     - Files: `package.json`, `package-lock.json`, `bun.lock`, `main.js`, `preload.js`, `server.js`, `index.html`, `host.js`, `host.css`, `web-bridge.js`
     - Folders: `node_modules/`, `agents/`, `editor/`, `hooks/`, `license/`, `presets/`, `renderer/`, `svg/`, `workspace/`
   - Keep `website/` (`index.html`, `styles.css`, `app.js`, `animations.js`) intact and untouched. Note: do NOT delete `website/`!

5. Ensure Clean Root Config Files
   - Make sure `.gitignore` ignores at minimum: `/target/`, `/dist/`, `*.tar.gz`, `*.AppImage`, `.imew-config/`, `*.log`, `*.bak`, `*.tmp`, `.DS_Store`, `Thumbs.db`.
   - Make sure `.gitattributes` exists at the repo root with this exact line so GitHub marks the showcase site as documentation and counts the repo as pure Rust:
     `website/** linguist-documentation`
   - Verify `.github/workflows/` contains `build-linux.yml`, `release.yml`, and `pages.yml` (with `pages.yml` deploying `./website`). Do NOT delete these workflows.

6. Verify Everything Fast (Target total run time: <= 5 minutes)
   - Confirm zero `.js`, `.html`, `.css` files remain outside `website/`.
   - Confirm `Cargo.toml`, `build.rs`, `src/main.rs`, `assets/`, `scripts/install-linux.sh`, and `website/` all exist.
   - If installed, run:
     - `bash -n scripts/install-linux.sh`
     - `node --check website/app.js && node --check website/animations.js`
     - `cargo check` (skip full release build if it would take too long to stay under 5 minutes)
   - Check byte-based language percentages excluding `website/` (should be ~98.9% Rust, ~1.1% Shell) and including `website/` (should be ~87%+ Rust).

7. Final Report (Do NOT commit or push for me)
   - Run `git status --short` and show a clean summary of:
     - Confirmation that `js-files` still safely holds the old JS code
     - Exact legacy files removed from `main`
     - Verification results & language percentages
     - The exact 2–3 `git` commands I can copy/paste to commit and push `main` manually (without touching `js-files`).
