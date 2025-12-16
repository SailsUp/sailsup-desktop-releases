# Sailsup Desktop Releases

This repository contains **public release artifacts** for the Sailsup Desktop application.

- **Application source (private):** `SailsUp/sailsup-desktop`
- **Releases repo (public):** `SailsUp/sailsup-desktop-releases`

This separation keeps the application source private while allowing the Desktop app to download updates via `electron-updater`.

## What you find here

Each GitHub Release contains build artifacts for supported platforms.

Typical assets:

- Windows
  - `Sailsup Setup X.Y.Z.exe`
  - `Sailsup Setup X.Y.Z.exe.blockmap`
  - `latest.yml`
- macOS
  - `Sailsup-X.Y.Z-arm64.dmg`
  - `Sailsup-X.Y.Z-arm64.zip`
  - `latest-mac.yml`

> `latest.yml` / `latest-mac.yml` are required for auto-update discovery.

## Download / Install

Go to:

- `https://github.com/SailsUp/sailsup-desktop-releases/releases`

Download the latest installer for your platform.

## Auto-updates

The Sailsup Desktop app uses `electron-updater` to check this repo for updates.

Important:

- Releases must be **Published** (not Draft), otherwise the app will show:
  - “No published versions on GitHub”

## How releases are created

Releases are usually published automatically by GitHub Actions in the private source repo when a version tag is pushed:

- Tag format: `vX.Y.Z`
- Example: `v0.1.3`

High-level process:

1. Bump `version` in `package.json`
2. Commit
3. Create and push tag `vX.Y.Z`
4. GitHub Actions builds and publishes a release to this repo

For detailed instructions see (in the source repo):

- `desktop/docs/operations/desktop-release.md`
- `desktop/docs/operations/desktop-updater-e2e.md`
- `desktop/docs/operations/github-actions-quota-limit.md`

## Notes

- Code is intentionally not stored here.
- Signing/Notarization may be added later.
