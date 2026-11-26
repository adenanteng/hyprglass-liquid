# Maintainer handoff: Hyprglass Liquid

**Reference date: 2026-11-15.** Versions below are a verified historical baseline, not a promise about a future machine. Start with inspection every time.

## Contents

1. [System contract](#1-system-contract)
2. [First-session inventory](#2-first-session-inventory)
3. [Build and checks](#3-build-and-checks)
4. [Safe runtime installation](#4-safe-runtime-installation)
5. [Configuration and apply rules](#5-configuration-and-apply-rules)
6. [Update and port workflow](#6-update-and-port-workflow)
7. [hyprpm repair](#7-hyprpm-repair)
8. [GTK operations](#8-gtk-operations)
9. [Recovery](#9-recovery)
10. [Evidence, repository boundaries, and handoff](#10-evidence-repository-boundaries-and-handoff)

## 1. System contract

| Item | Baseline |
| --- | --- |
| Fork / working branch | `adenanteng/hyprglass-liquid`, `liquid-glass` |
| Upstream | `https://github.com/hyprnux/hyprglass.git` |
| Stable upstream branch/base | `hyprland-0.57`, `dc00c628623e5e504b363e26dd489ee766d2fa12`, v1.1.1 |
| Running/header Hyprland | 0.57.2, commit `11cbc6c577b84ffb1edf4df3fc5b6128c3ae6947` |
| Dependencies observed | Aquamarine 0.16.0, Hyprgraphics 0.6.0, Hyprutils 0.14.3, Hyprlang 0.6.8 |
| Custom plugin label | `1.1.1-optical-rim` |
| Appearance | Application blur 1.00; shell blur 1.20 (two iterations); foreground opacity unchanged |
| Native Hyprland blur | Disabled globally and for the relevant Noctalia layers |
| Desktop configuration | Lua; full daily profile is maintained separately in `adenanteng/dotfiles` |

The fork contains upstream history plus custom rendering and desktop integration. It is not merely a config preset and is not a Noctalia fork. [ARCHITECTURE.md](ARCHITECTURE.md) maps the source and visual decisions.

### Local state versus repository

| Location | Meaning |
| --- | --- |
| Repository `src/`, `config/`, `scripts/`, `tests/` | Versioned source and examples |
| `~/.config/hypr/hyprland.lua` | Actual desktop entry configuration on the original machine |
| `~/.local/bin/hyprglass-local-load` | Installed copy of `scripts/load-local.sh` |
| `${XDG_DATA_HOME:-$HOME/.local/share}/hyprglass-local/abi` | Recorded running ABI for the installed build |
| Same data directory, `plugin-path` | Absolute path to uniquely named installed binary |
| Same data directory, `hyprglass-<checksum-prefix>.so` | Actual native runtime; intentionally untracked |
| Same data directory, `build-info.json` | Optional maintenance provenance: checksum, version, source commit, running version, backup location |
| `${XDG_STATE_HOME:-$HOME/.local/state}/hyprglass-local/startup.log` | Loader diagnostics |
| Same state directory, `backups/` | Config/loader/metadata recovery snapshots |
| Companion dotfiles checkout | An exported profile, copied during installation, not automatically live-linked |

`build-info.json` is diagnostic provenance; the loader reads `abi` and `plugin-path`, not that JSON. Startup has to call the installed loader. Editing repository snippets alone does not change a running desktop.

## 2. First-session inventory

From the checkout:

```bash
git status --short --branch
git remote -v
git log -5 --oneline
hyprctl -j version
pkg-config --modversion hyprland
hyprctl -j plugin list
hyprctl hyprglass status
hyprctl configerrors
hyprctl getoption decoration:blur:enabled
tail -80 "${XDG_STATE_HOME:-$HOME/.local/state}/hyprglass-local/startup.log"
```

If `hyprctl` cannot connect, first establish the correct graphical session and IPC environment. An IPC failure does not prove the plugin is broken. Some automation environments see a different process namespace; inspect desktop processes in the actual execution context.

Compare the running hash with `/usr/include/hyprland/src/version.h` on the tested package layout. Compare dependency versions, not just the Hyprland marketing version. An update within 0.57 can still change ABI, as happened with Aquamarine/Hyprgraphics on 2026-11-15.

Inspect active Lua includes and startup hooks before writing. A duplicate loader or a theme-generated border assignment applied last can override the desired material. Preserve unrelated user edits and avoid printing full client titles, environment variables, or account logs.

## 3. Build and checks

Prerequisites are listed in [README requirements](../README.md#requirements): matching development headers, C++23 compiler, make/pkg-config, graphics and Wayland development tools. Test-specific tools include `glslangValidator`, EGL/GLES development files and Mesa software rendering; GTK checks also need PyGObject, GTK3/libhandy, themes, and a display.

```bash
make clean
make -j2 HYPRGLASS_VERSION=1.1.1-optical-rim
python3 tests/test-loader.py
python3 tests/check-shaders.py
python3 tests/test-gtk-portal.py
bash -n scripts/load-local.sh
luac -p config/hyprglass.lua
luac -p config/native-blur.lua
git diff --check
```

For shader/contour changes and renderer ports:

```bash
g++ -std=c++17 tests/check-relief.cpp -o tests/check-relief \
  $(pkg-config --cflags --libs egl glesv2)
LIBGL_ALWAYS_SOFTWARE=1 tests/check-relief \
  tests/original.frag tests/relief.frag tests/contour-test
```

For GTK changes:

```bash
python3 tests/check-gtk3.py
python3 tests/test-gtk-portal.py
```

### What those checks establish

| Check | Establishes | Does not establish |
| --- | --- | --- |
| C++ build | Current source compiles/links against selected headers | Safe ABI if the wrong headers were selected; correct live GL state |
| Loader tests | Mocked successful load, ABI fallback, failed-load recovery | Real plugin lifetime or reboot success |
| Shader test | 16 feature combinations + five auxiliary shaders compile; fixture matches embedded GLSL | Every GPU driver's output |
| Relief fixture | Edge, alpha, join, clipping, motion, refraction, reflection regressions on software EGL | Live compositor damage/lifetime safety |
| GTK fixture | Tested selectors/widgets and alpha behavior | All GTK applications or toolkit versions |
| Portal tests | Theme sync and deferred restart logic with mocks | A different portal backend's runtime behavior |
| Live `status` / `configerrors` | Current session loaded and initialized correctly | Every visual case or future login |

The recorded relief output retained 1,482 lit pixels and zero shadow pixels for the reference fixture. Do not turn a different count into a new expected value before understanding why it changed.

## 4. Safe runtime installation

Use the same shell for the variables in this section. First finish the build and confirm the headers match the running compositor. Never overwrite a library already mapped by Hyprland.

Create a selected-file backup:

```bash
glass_data_dir="${XDG_DATA_HOME:-$HOME/.local/share}/hyprglass-local"
glass_state_dir="${XDG_STATE_HOME:-$HOME/.local/state}/hyprglass-local"
glass_config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/hypr"
glass_backup_dir="$glass_state_dir/backups/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$glass_backup_dir"
for glass_file in abi plugin-path build-info.json; do
  if test -f "$glass_data_dir/$glass_file"; then
    cp -a "$glass_data_dir/$glass_file" "$glass_backup_dir/"
  fi
done
if test -f "$glass_config_dir/hyprland.lua"; then
  cp -a "$glass_config_dir/hyprland.lua" "$glass_backup_dir/"
fi
if test -f "$HOME/.local/bin/hyprglass-local-load"; then
  cp -a "$HOME/.local/bin/hyprglass-local-load" "$glass_backup_dir/"
fi
printf 'Backup: %s\n' "$glass_backup_dir"
```

Capture the previous binary path before updating the pointer if a trial is loaded. When replacing an active trial with the same version label, unload its exact path first; inspect `hyprctl -j plugin list` and the old pointer. The loader's existing-version shortcut cannot distinguish two binaries with the same label and will not replace the already-loaded one by itself. If an unload fails, investigate before loading a duplicate.

Install the new binary and loader:

```bash
glass_checksum="$(sha256sum hyprglass.so | cut -d ' ' -f 1)"
glass_binary="$glass_data_dir/hyprglass-${glass_checksum:0:16}.so"
mkdir -p "$glass_data_dir" "$HOME/.local/bin"
if ! test -e "$glass_binary"; then
  install -m 755 hyprglass.so "$glass_binary"
fi
install -m 755 scripts/load-local.sh "$HOME/.local/bin/hyprglass-local-load"
printf '%s\n' "$glass_binary" > "$glass_data_dir/plugin-path"
hyprctl -j version | jq -er '.abiHash' > "$glass_data_dir/abi"
```

Writing `abi` is the last assertion of a correctly built installation, not a compatibility fix. The loader does not inspect which headers created the binary. Keep provenance locally, including source commit and full binary checksum.

After merging the appropriate Lua configuration:

```bash
"$HOME/.local/bin/hyprglass-local-load"
hyprctl hyprglass status
hyprctl configerrors
```

Expect custom version active, version check match, shaders ready, windows/layers on, and no config errors. Shaders can be pending immediately after load until a render frame occurs; distinguish that from a persistent initialization failure.

### Loader state machine

1. Acquire a nonblocking lock; append diagnostics to the startup log.
2. Read the current ABI; missing/mismatched metadata routes to hyprpm fallback.
3. Missing local binary also routes to fallback.
4. An already-loaded matching custom version causes a config reload and exit.
5. Otherwise ask hyprpm to restore managed state, unload a known managed HyprGlass path if present, and load the local binary.
6. Reload config; poll ten times at 0.1-second intervals for active/ready status.
7. On failure, unload that local path, attempt managed fallback, and return failure.

Fallback requires healthy hyprpm headers and a compatible enabled managed plugin. It is an attempt, not a universal recovery guarantee. The two managed-cache locations in the script are known installation layouts, not a search for arbitrary loaded libraries.

## 5. Configuration and apply rules

- Apply generated Noctalia colors first, native-blur disable rules and custom optical configuration afterward. Keep one effective definition rather than stacking old fragments.
- `config/hyprglass.lua` is a snippet. The original desktop embeds these settings directly in its main Lua file; do not install a second duplicate without inspecting includes.
- `config/noctalia-visual.toml` is a partial example, not a full export. It contains historical radius/spacing defaults that can differ from the current personal dotfiles profile. Merge only intended keys; never replace the complete Noctalia state with it.
- The deployed full profile also contains cursor startup, monitor layout, floating defaults, width/height keybinds, and generated theme modules. These belong to dotfiles, not a renderer patch.
- Do not globally lower opaque application opacity. Preserve the separate GTK and Electron integrations.

| Change | Activation |
| --- | --- |
| Active Lua preset/rules | `hyprctl reload` and live status/config check |
| Repository Lua only | Copy/merge the selected settings into the actual config, then reload |
| C++/GLSL embedded source | Rebuild, install unique binary, unload/load deliberately, then reload |
| Installed loader | Copy script into `~/.local/bin`; invoke it or use next login |
| GTK CSS | Copy selected stylesheet; relaunch affected applications; refresh portal when idle |
| systemd user unit | `systemctl --user daemon-reload`, then enable/restart the intended unit |
| Noctalia visual preferences | Use its settings UI or a backed-up settings merge; preserve other state |

`hyprctl reload` does not compile source or replace a loaded library. Git push does not deploy anything locally.

## 6. Update and port workflow

1. Inventory current versions, hashes, changes, and backups.
2. `git fetch upstream`; compare against the stable branch matching the running minor release.
3. If source is unchanged and APIs still compile, rebuild the existing custom source against current headers. Do not manufacture an unrelated source update.
4. For a new API, use an isolated branch/worktree, preserve user changes, and merge/port the custom source delta. Do not blindly replace custom files with upstream versions.
5. Resolve C++ APIs and rendering contracts before altering visuals. Retain CI deletions/custom fork scope intentionally; do not accidentally enable inherited release publishing.
6. Run checks, install a uniquely named binary, inspect live rendering, and only then make the persistent loader/config select it.
7. Update documentation, version gates, fixtures, metadata, and any selected dotfiles copies; local commits and owner-controlled push follow verification.

### Lessons from the 0.56 → 0.57 port

- `Window.hpp` moved under `desktop/view/window/`; rounding/opacity access moved to window presentation APIs.
- Render elements now receive an explicit `Render::CRenderContext&`; use its monitor, framebuffer, damage, and scissor context instead of the old global render data.
- Preserve the expanded glass box while adapting upstream's ordinary window-box calls.
- Adapt bar/panel join offsets to the new box coordinate convention; do not mix old transformed boxes with new render-space boxes.
- Texture activation must stay consistent with Hyprland's GL state tracking; restore mask filters after compositing.
- Keep both shader uniform declarations/locations and draw-time uploads; reset per-draw joined state.

Regenerate the review patch against the documented stable base after changing the custom source delta:

```bash
git diff upstream/hyprland-0.57 -- src > patches/contour-relief.patch
```

Review the result. If choosing a different stable base, update the command and documentation together.

## 7. hyprpm repair

In the observed Hyprland 0.57 release, hyprpm deliberately uses privileged installation helpers. The managed cache under `/var/cache/hyprpm/<username>/` is normally root-owned. Its old version remaining on disk after a clone/configure step means installation did not necessarily finish.

Run from an interactive terminal as the regular desktop user:

```bash
hyprpm update
```

Authenticate when requested. Do not run the whole manager as root. Do not casually use `purge-cache`: it removes more than the headers. Do not manually change the stored ABI to make an old plugin appear current.

On 2026-11-15, the first diagnosis incorrectly blamed root ownership. Changing cache ownership to the user did not fix installation because hyprpm still invoked sudo. Restoring its original ownership and running the update interactively installed the actual 0.57.2 headers and rebuilt managed plugins. If that specific ownership change must be reversed on the same distro layout, the scoped repair is:

```bash
sudo chown -R root:root "/var/cache/hyprpm/$(id -un)"
hyprpm update
```

This is a recovery for an altered cache, not a normal installation step. See [the upstream privilege helpers](https://github.com/hyprwm/Hyprland/blob/v0.57.2/hyprpm/src/helpers/Sys.cpp).

After the terminal command finishes:

```bash
hyprpm list
hyprpm reload
hyprctl hyprglass status
hyprctl configerrors
```

Verify the cached header commit and manager ABI state against the running compositor. `HEADERS_ABI_MISMATCH` also requires managed plugin rebuild; matching only a version label is insufficient. Do not spawn another concurrent update while one is compiling.

## 8. GTK operations

See [README GTK integration](../README.md) for file installation. Required import order is palette first, material second. Install `scripts/refresh-gtk-portal.py` as `~/.local/bin/hyprglass-refresh-gtk-portal`; the systemd unit invokes it with `/usr/bin/python3`, so it does not need a shebang/executable flag.

The user units are `hyprglass-gtk-portal.path`, `hyprglass-gtk-portal.service`, and `hyprglass-xsettings.service`. The latter requires `xsettingsd` in the configured PATH. A development build of that dependency was used locally when package installation was blocked; its binary is not distributed by this repository.

After installing units, starting Noctalia, and closing file dialogs:

```bash
systemctl --user daemon-reload
python3 "$HOME/.local/bin/hyprglass-refresh-gtk-portal"
systemctl --user enable --now hyprglass-xsettings.service hyprglass-gtk-portal.path
```

Diagnose with `systemctl --user status` and `journalctl --user -u hyprglass-gtk-portal.service`. Preserve prior service enablement when rolling back. A pending portal service can simply be waiting for an open dialog; do not treat that as a hang without inspecting clients.

The tested portal preference selects `gtk` for `org.freedesktop.impl.portal.FileChooser` and `hyprland;gtk` as the default backend order. Do not point to an uninstalled KDE backend. These appearance helpers assume conventional `~/.config` paths; a custom XDG layout needs adaptation beyond the loader's XDG-aware paths.

## 9. Recovery

- **Before loading:** a build/test failure leaves the old system package and old uniquely named binary available. Keep fallback until the new runtime is proven.
- **Bad appearance:** unload the exact custom runtime, reload configuration so the noncustom border gate takes effect, and use a compatible managed fallback. Restore the selected config backup if the presets were changed.
- **After an ABI-changing update:** never restore an old binary merely because it was once good. Use stock/fallback matching the current ABI or rebuild the custom source.
- **Compositor crash:** enter a TTY/recovery session, back up the main Lua file, disable only the custom loader startup invocation, and start a clean session. Fix/rebuild from there. Do not remove the whole user configuration.
- **GTK regression:** stop the watcher if necessary, restore the selected CSS/INI/portal/unit backups, daemon-reload, restore former service enablement, and relaunch affected applications. Preserve user settings changed after the backup.

The loader redirects output to its log; silence in the terminal is not evidence it did nothing. The emergency baseline must remain usable without loading a custom native library.

## 10. Evidence, repository boundaries, and handoff

### Recorded verification on 2026-11-15

Build, all shader variants, loader tests, relief regression, GTK theme-related fixtures, and live plugin status passed. hyprpm's interactive update completed, all managed plugin failure flags were false, its ABI matched the running compositor, and `hyprpm reload` succeeded without outdated-header warnings. Native blur remained disabled. Reboot and a full visual comparison on every display were not performed.

### Publishing and local artifacts

Do not commit binaries, generated object/protocol-helper artifacts, runtime ABI/pointer files, private Noctalia state, clipboard/notification histories, account profiles, or unsanitized screenshots. Check the staged diff before committing. The owner normally pushes:

```bash
git push origin liquid-glass
```

The public companion dotfiles repo holds a selected daily profile. Original development workspaces also contained temporary `work/hyprglass-v011-update` and `work/hyprglass-v057` checkouts/builds. They are not dependencies of this repository and need not exist for an agent to continue. Runtime metadata should point to the maintained checkout and record the actual build commit; do not depend on an old scratch path.

### Next-agent completion report

Include exact installed/source/header versions, upstream base, what changed, unchanged material constraints, tests and their limits, backup location, active runtime checksum/path, whether startup was changed, whether the app/compositor was actually restarted, and local versus pushed commits. Report an unverified visual case honestly. Do not call a successful build a successful desktop recovery.
