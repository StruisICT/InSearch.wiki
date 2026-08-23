# Installation

Pre-built binaries are attached to every [GitHub Release](https://github.com/StruisICT/InSearch/releases).

## Windows

**Installer (recommended)** — download `InSearch-<version>-x86_64.msi` from the releases page and run it. It installs InSearch to `C:\Program Files\InSearch`, adds a **Start-menu shortcut**, and registers a clean **Add/Remove Programs** entry. The CLI (`insearch-cli`) is added to `PATH`.

**Standalone** — prefer no installer? Download `InSearch.exe` (the GUI) and/or `insearch-cli.exe` and run them from anywhere.

> **winget** — a manifest has been submitted to the community repository (pending moderator review). Once merged: `winget install StruisICT.InSearch`.

### Enable the Explorer "Search with InSearch" entry

InSearch can add a right-click menu entry for files and folders. It's **opt-in** and per-user (no admin, `HKCU`):

1. Run InSearch → **⚙ Settings → Explorer integration → Install entry**.
2. Right-click any **file** or **folder** (on Windows 11, under **Show more options**) → **Search with InSearch**.

The selected folder opens as the search root with the cursor already in the search box — just type. Remove it any time from the same Settings panel.

## Linux

Download `InSearch-linux-x86_64.tar.gz` and extract it:

```sh
tar -xzf InSearch-linux-x86_64.tar.gz
./insearch-gui        # the GUI
./insearch-cli --help # the CLI
```

The GUI needs the usual desktop libraries (GTK, wayland/x11, OpenGL); on a headless box use `insearch-cli`.

## Updating

Replace the binaries (or re-run the MSI) with a newer release. The MSI performs an in-place major upgrade, so settings and the context-menu registration are preserved.

---
© Struis ICT — <https://struisict.com> · [Buy me a coffee ☕](https://buymeacoffee.com/struis112)
