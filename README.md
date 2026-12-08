# DeaDBeeF GTK3 UI patches: media library & playlist cover art

> **Merged upstream.** Both features shipped in DeaDBeeF 1.10.4
> ([#3385](https://github.com/DeaDBeeF-Player/deadbeef/pull/3385) media library,
> [#3384](https://github.com/DeaDBeeF-Player/deadbeef/pull/3384) playlist column).
> This repository is no longer needed: install DeaDBeeF 1.10.4 or newer instead.
> The patches below target older versions and are kept for reference only.

Plug-and-play patch set for the DeaDBeeF GTK3 UI plugin. No local upstream checkout needed.

- `patches/0001-medialib-cover-art-toggles.patch`: turns upstream's media library album art checkbox into a `None / Folders / Tracks / Folders and tracks` setting (`gtkui.show_medialib_covers`, still defaults to Folders), fixes leaked refs and stale results, and shares one artwork request per album for track rows.
- `patches/0002-playlist-track-art-column.patch`: "Track Cover Art" playlist column with a self-contained 1000-entry LRU thumbnail cache (covermanager untouched).

Both patches apply independently to upstream.

## Install

```bash
./scripts/install.sh                  # both features
./scripts/install.sh --only medialib  # or: --only playlist
./scripts/install.sh --uninstall      # go back to the stock plugin
```

The script shallow-fetches the upstream commit pinned in `UPSTREAM_REF`, applies the patches, builds only `ddb_gui_GTK3.so`, installs it to `~/.local/lib/deadbeef/`, and deletes the temporary checkout. A previously installed plugin is saved once as `ddb_gui_GTK3.so.orig`.

Requirements: `git`, `clang`, `libgtk-3-dev`, `glib-compile-resources`, and DeaDBeeF in `/opt/deadbeef` (override with `DDB_PREFIX`).

## After a DeaDBeeF update

Change `UPSTREAM_REF` (or pass `--ref <commit|tag>`) to the matching upstream version and rerun. The pinned commit must not need a newer plugin API than your installed DeaDBeeF (the script checks and refuses otherwise): upstream moved to API 1.20 on 2026-10-28, so builds for DeaDBeeF 1.10.3 (API 1.19) must stay on commits before `231043c`. If a patch no longer applies, it needs a rebase.

`scripts/build_gtk3_ui.sh` is the development build against a local clone in `deadbeef-src/` (override with `SRC_DIR`).
