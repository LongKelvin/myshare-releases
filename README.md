# My Share — release artifacts

Prebuilt desktop app installers (Windows/macOS/Linux) for **My Share**, published here
automatically by CI (`.github/workflows/release-desktop.yml` in the source repo).

This repo exists only so the desktop app's auto-updater
([`electron-updater`](https://www.electron.build/auto-update)) can check for and download
new versions without needing a GitHub credential embedded in the shipped app — the source
repo is private, and `electron-updater`'s GitHub provider requires a public repo (or an
embedded token, which isn't safe to ship in a distributed app) to check anonymously.

There's no source code here — just release assets. Nothing to see, move along.
