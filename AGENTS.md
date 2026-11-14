# Agent entry point

This repository maintains a custom HyprGlass fork. Preserve the existing optical material; do not replace it with ordinary compositor blur or whole-window opacity.

## Read first

1. [README.md](README.md): installation, configuration, validation, rollback.
2. [docs/MAINTAINER.md](docs/MAINTAINER.md): operational handoff and update procedures.
3. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): renderer, source map, invariants, and regressions.
4. The implementation and tests for the specific change. This file and historical versions are not evidence of the current installed ABI.

## Working rules

- Inspect current Git changes, running Hyprland, development headers, dependency versions, plugin state, and loader log before modifying anything.
- Prefer the upstream stable branch for the installed Hyprland release line. Upstream `main` may target a different renderer.
- Keep custom window rims, Noctalia joins, smooth contours, background-colored reflections, and solid application foregrounds.
- Native Hyprland blur stays disabled in this profile. Never make opaque applications globally transparent as a substitute for background integration.
- Build with an explicit custom version. Synchronize the version gate in the Lua config, loader, loader test, active configuration, and any dotfiles copy when changing it.
- Never overwrite a loaded `.so`, load a stale ABI binary, set `HYPRGLASS_SKIP_VERSION_CHECK`, or edit only the saved ABI to force acceptance.
- Preserve active configuration and runtime metadata before replacing them. A new plugin may fail inside the compositor process; matching hashes alone do not prove safe rendering.
- Use `hyprpm update` as a regular user in an interactive terminal. Its privileged installation steps need authentication. Root ownership of its managed cache is expected in the observed 0.57 release; do not recommend recursive ownership changes as the normal fix.
- No whole-directory dotfiles installation for a small adjustment. Noctalia's app-managed settings contain private paths and preferences; merge selected visual keys with a backup.
- Run relevant checks. Shader changes require fixture synchronization, all shader variants, and the relief regression. Source-only success is not visual proof.
- Do not rebuild, reload, reinstall, or alter live desktop configuration merely to validate a documentation-only change.
- Inspect actual dark/light, bar/dropdown joins, dock corners, motion, and monitor-edge behavior when changing appearance. Keep diagnostics and private screenshots outside Git.
- Local commits are acceptable for requested maintenance. The owner performs GitHub pushes unless explicitly authorizing the agent to push. Never force-push by default.
- Do not update unrelated companion applications or the full desktop profile without the user's scope covering them.

## Completion evidence

Record source/base revisions, running/header ABI, build command, unique binary path and checksum, backup location, tests run, live status, unresolved visual cases, restart requirements, and whether anything was pushed. Keep machine-specific paths and logs in local state rather than public commits.
