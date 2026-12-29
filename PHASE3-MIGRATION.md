# OSmund Phase 3 — Package, Binary & Workspace Migration Spec

One thread per pillar, zero overlap, zero breakage for existing Obuntu users.

## Pillar Ownership Map

| Thread | T3 Code Project | Git Repo | Exclusive Scope |
| :--- | :--- | :--- | :--- |
| **OSmund Core — Shared QML Shell, Theme Sync & CLI/MCP Contract** | `OSmund Core` | `osmund-os/core` | Canonical brand kit, `themes/manifest.json` + generator, shared 72 QML shell components, `mcp-spec/` (`osmund-local`, `osmund-computer`, `takeover_grace_ms: 2500`), `security/ce-plus/`, `cli-spec/`. |
| **OSmund Linux — Migrate `obuntu-*` APT Packages, CLI & Site to `osmund-*`** | `obuntu` | `osmund-os/obuntu` | Rename APT packages (`obuntu-core`, `obuntu-desktop`, `obuntu-security`, `obuntu-ai`, `obuntu-phone`, `obuntu-workstation` → `osmund-*`) using Debian transitional packages (`Depends: osmund-*`) so existing `apt upgrade` machines transition with zero breakage; install `osmund`, `osmund-mcp`, `osmund-computer`, `osmund-ai`, `osmund-theme-set` with `obuntu-*` symlinks; default theme → `osmund-admiralty` (Dark) + `osmund-dover-chalk` (White Cliffs Light); flip site canonicals & sitemap to `https://osmund.uk/`. |
| **OSmund Windows — Migrate `obuntu-win` Binary, Installer & MCP to OSmund** | `OSmund Windows` | `osmund-os/obuntu-windows` | Rename binaries/installers to `OSmund` (`osmund.exe` / `osmund-win.exe` + `obuntu-win.exe` compat shim), `osmund.ico`, Inno/WinGet IDs (`OSmund.OSmundWindows`), default theme → `osmund-admiralty` + `osmund-dover-chalk`, `mcp register` wiring `osmund-local` & `osmund-computer` (keeping `obuntu-*` aliases during transition). |
| **OSmund Headless — Minimal Agent-Only OS Layer** | `obuntu` *(future `osmund-os/headless`)* | `osmund-os/obuntu` → `osmund-os/headless` | Minimal Ubuntu 26.04 LTS server delta with zero Wayland/X11/GUI (<400 MB idle RAM), `osmund-mcp` + Bubblewrap sandbox + local LLM router + CE+ hardening + Tailscale/SSH remote management. |

## Zero-Breakage Debian APT Transition Rule (Linux)
For each package `obuntu-<pkg>` → `osmund-<pkg>`:
1. Build the real `osmund-<pkg>` package with:
   - `Replaces: obuntu-<pkg> (<< 2.0.0)`
   - `Breaks: obuntu-<pkg> (<< 2.0.0)`
   - `Provides: obuntu-<pkg>`
2. Also ship a tiny transitional `obuntu-<pkg>` dummy package (`Section: oldlibs`, `Depends: osmund-<pkg> (= ${binary:Version})`) for at least 2 release cycles so every existing Ubuntu machine automatically upgrades seamlessly via `apt upgrade` / 4-hourly `unattended-upgrades`.
3. `obuntu-core.postinst` already ships `/usr/local/lib/obuntu/sh/migrate-apt-domain.sh` (`7496b52`), which automatically moves existing `/etc/apt/sources.list.d/obuntu*.sources` from `https://obuntu.dev` → `https://osmund.uk` once reachable.
