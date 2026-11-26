# Rendering architecture and design record

Read [the maintainer runbook](MAINTAINER.md) for commands. This document explains why the implementation exists and what an agent must preserve.

## 1. Material model and ownership

The intended appearance is a restrained, backdrop-colored liquid-glass edge with visible optical depth. It must remain readable on both light and dark backgrounds. Heavy external shadows, bright white outlines, doubled borders, and sharp rectangular fills are regressions.

The complete desktop has three independent responsibilities:

| Layer | Responsibility | Does not do |
| --- | --- | --- |
| Hyprland + this plugin | Sample the already-rendered backdrop; blur/refract it; shade rims and reflections; composite surfaces | Recover semantic background/text/video layers from a flattened opaque application |
| Noctalia / GTK configuration | Supply shell alpha, shape, typography, theme colors, and application background paint | Implement the custom compositor optics by themselves |
| ChatGPT / Claude integrations | Create an alpha-capable native window and paint only application backgrounds translucently | Implement compositor refraction or configure Hyprland |

Companions: [ChatGPT Liquid](https://github.com/adenanteng/chatgpt-liquid), [Claude Desktop Liquid](https://github.com/adenanteng/claude-desktop-liquid), and [dotfiles](https://github.com/adenanteng/dotfiles).

Whole-window opacity multiplies foreground alpha too. That is why it was rejected: text, controls, and playing video become transparent. A genuinely opaque client remains opaque internally; the plugin can still render its outside rim. GTK CSS and Electron patches are separate, explicit background integrations.

## 2. Source map

| File or group | Role |
| --- | --- |
| `src/main.cpp`, `Globals.hpp` | Plugin lifecycle, hooks, state, dispatch/config integration |
| `LoadGuard.*`, `HyprlandIdentity.hpp`, `Hash.hpp`, `BuildChannel.hpp` | Running/header compatibility, dependency suffixes, duplicate copies, release/development distinctions |
| `PluginConfig.*`, `BuiltInPresets.hpp` | Lua/config registration and preset resolution |
| `GlassDecoration.*` | Window eligibility, geometry, sample/cache lifecycle, focus/frost handling, rendering |
| `WindowGeometry.hpp` | Window/glass/global-damage boxes and the custom outside rim width |
| `GlassPassElement.*` | Queue window glass in the render pass; report bounding/damage/live-blur requirements |
| `GlassRenderer.*` | Background copy, blur, self-content blend, uniforms, draw and GL state handling |
| `GlassLayerSurface.*`, `LayerGeometry.hpp` | Shell sampling, masks, redirection, compositing, and bar/panel joining |
| `GlassLayerPassElement.*`, `GlassLayerCompositeElement.*` | Bracket the layer's rendering and composite it back |
| `GlassSubsurfaceState.*`, subsurface pass/composite files, `SubsurfaceGeometry.hpp` | Upstream subsurface support; not enabled in the recorded desktop profile |
| `GlassSnapshotElement.*` | Snapshot path used by upstream features such as xray |
| `BackgroundDamageObserver.*`, `WorkspaceAnimation.hpp` | Refresh samples when visible content or workspace geometry changes |
| `ShaderManager.*`, `ShaderVariants.hpp`, `Shaders.hpp` | Shader programs, uniform locations, feature combinations, embedded GLSL |
| `Contour.*`, `Frost.*`, `Diagnostics.*`, `RenderGuards.hpp` | Upstream contour/frost machinery, profiling/state checks, render-state boundaries |
| `ItemHints.*`, `src/item-helper/`, `ItemHelperBlob.S`, `protocols/` | Wayland item hints and unload-safe embedded helper |
| `patches/contour-relief.patch` | Reviewable custom source delta against the documented stable upstream base |
| `tests/` | Loader, GTK, shader compilation, and offscreen rendering regressions |

This is a guide to responsibilities, not permission to replace upstream lifetime, damage, or security logic while carrying custom styling.

## 3. Window pipeline

```mermaid
flowchart LR
    A[Window eligibility and preset] --> B[Window box plus outside rim]
    B --> C[Render-pass element]
    C --> D[Backdrop sample and blur]
    D --> E[Refraction and reflection shader]
    E --> F[Client drawn above glass]
```

`WindowGeometry::rimWidth()` returns four logical pixels for decorated, non-fullscreen windows; otherwise it returns zero. `computeGlassBox()` expands the physical render box by that width multiplied by monitor scale. Damage padding includes the rim so updates do not leave stale exterior pixels.

`GlassDecoration` uses the expanded box and increases the rounding radius consistently. The custom eligibility rule allows an opaque decorated window to retain its exterior rim when the profile disables opaque-window skipping. Fullscreen and undecorated cases must not grow the same exterior treatment.

`GlassPassElement` converts physical geometry back to monitor-local logical coordinates for its pass bounding box. Its live-blur reporting must agree with valid bounding geometry: the compositor can abort if live blur is reported without a usable box. Do not solve geometry problems by removing validation or bypassing damage accounting.

The client is still drawn above the compositor effect. Transparent client backgrounds reveal it; opaque video and controls cover it normally.

## 4. Shell pipeline

```mermaid
flowchart LR
    A[Layer namespace and preset] --> B[Backdrop sample]
    B --> C[Redirect layer into temporary framebuffer]
    C --> D[Use actual rendered alpha as mask]
    D --> E[Contour and joined-edge information]
    E --> F[Refracted glass plus original shell fill]
    F --> G[Visible rim illumination]
```

A rounded-rectangle approximation alone is insufficient for Noctalia: an attached dropdown has concave joins, padding, and edges that do not match one generic rectangle. `GlassLayerSurface` uses the rendered surface mask and upstream mask/contour machinery. The renderer temporarily uses linear filtering for mask alpha and restores the original min/mag filters afterward; nearest sampling produced stepped edges.

For a Noctalia bar and `noctalia-attached-panel` on the same monitor, the custom code finds an adjacent, horizontally overlapping partner and supplies `SMaskInfo::joinedRect`. The adjacency tolerance is scaled with monitor scale. This tells the shader that the interior seam is part of one continuous glass surface. The uniform is explicitly reset for draws without a join so stale join data cannot leak into unrelated surfaces.

The join must preserve live application windows behind the shell. `liquid-attached` uses `xray = false`; substituting a wallpaper-only snapshot was not the requested behavior.

## 5. Optical shader details

`Shaders.hpp` contains the embedded `liquidglass.frag` used by the plugin. Its synchronized test fixture is `tests/relief.frag`.

The custom treatment combines:

1. Smooth edge/contour distance and normals, including safe handling of transparent padding.
2. Refraction near edges and a common monitor-coordinate body lens for shell layers.
3. Backdrop-tinted bevel/Fresnel response, rather than an arbitrary white border.
4. A narrow exposed glass strip on masked shell surfaces, with an inner transition.
5. Rim illumination composited after shell fill, so that fill cannot hide the edge.
6. Restrained behavior on bright backgrounds to avoid clipping every highlight to white.
7. A subtle central reflection controlled by specular settings and kept behind client content.
8. No added inset dark band for the masked shell bevel.

A surface's geometry size and its visible rim width are not interchangeable. Increasing a configurable bevel shoulder alone did not make Noctalia's visible edge match the four-pixel application rim. The masked shader deliberately illuminates the corresponding four-logical-pixel strip, while the refractive shoulder can remain broader.

At monitor boundaries, the clipped edge must continue outside the visible region instead of producing a highlighted cut. A bar touching the top of the screen should not display a top glass line. Its free lower edge remains visible. Joined edges, fractional movement, and monitor clipping need separate checks; smoothing a corner in one case previously introduced a vertical spike above the dropdown.

## 6. Presets and namespaces

The exact current values are in `config/hyprglass.lua`; do not infer them from historical screenshots.

| Preset | Purpose | Important current values |
| --- | --- | --- |
| `tahoe-window` | Default application material, inherits shell defaults | Blur 1.00; edge 0.028; refraction 1.25; flow 1.0; spread 0.25; lens 0.24; Fresnel 0.45; specular 0.60; bevel strength 0.40 / size 1.5 / shadow 0 / tint 1 |
| `liquid-shell` | Floating panels, notifications, OSD, switcher | Blur 1.20 / two iterations; edge 0.055; refraction 1.35; lens 0.24; aberration 0.06; bevel size 3.5; no added bevel shadow |
| `liquid-dock` | Smaller dock geometry | Inherits shell; shoulder 2.5; refraction 1.2 |
| `liquid-attached` | Bar and attached dropdown | Inherits shell; xray false |
| `tahoe` | Retained alternative preset | Not the profile's default application or shell assignment |

Mappings: `noctalia-bar-default` and `noctalia-attached-panel` use `liquid-attached`; `noctalia-panel` uses `liquid-shell`; `noctalia-dock` uses `liquid-dock`; notifications, OSD, and window switcher use `liquid-shell`. Mask thresholds are 0.08 for bar/panels/dock and 0.10 for notifications/OSD/switcher.

The exact custom version gate controls whether native Hyprland border colors become transparent and opaque windows are retained for rim rendering. With stock fallback, normal border colors and opaque-window skipping are restored. Native border size 1 is not the same as the shader's four-pixel optical rim.

## 7. GTK and theme services

Nautilus integration is deliberately scoped to `window.nautilus-window`: a 50% base, transparent view/header paint, separate sidebar tint, and no sidebar-divider shadow. This is not a universal libadwaita theme. `gtk3-glass.css` covers the tested GTK3 file chooser and Pamac surfaces, including package cards and the outer tab button fill/image that caused an opaque rectangle.

Keep the generated `noctalia.css` import before the material override. A matching theme name alone is not enough if an application has already cached CSS. The helper/service chain is:

```mermaid
flowchart LR
    A[Noctalia palette CSS changes] --> B[systemd path unit]
    B --> C[Read resolved Noctalia mode]
    C --> D[Update GTK3 and GTK4 settings]
    D --> E[Write XSettings theme and reload service when changed]
    E --> F[Wait until GTK portal dialogs close]
    F --> G[Try-restart active GTK portal backend]
```

The helper accepts only `dark` or `light`. It selects `adw-gtk3-dark` / `adw-gtk3`, sets `gtk-application-prefer-dark-theme=0`, preserves other settings semantically through ConfigParser, and writes replacements through temporary files. It is not a formatting-preserving INI editor.

`hyprglass-xsettings.service` publishes the theme for XWayland applications with `xsettingsd`. The portal oneshot can wait indefinitely because its timeout is explicitly unlimited. Do not kill an active file chooser just to refresh its palette. The helper detects the known portal class; other backends/classes need renewed inspection.

## 8. Design decisions and regression history

| Reported problem | Cause or lesson | Preserve this solution |
| --- | --- | --- |
| Border looks flat/white | A color gradient or blur alone does not supply optical depth | Background-dependent lighting and refraction |
| Heavy, dated bevel / black corner dirt | Excess shadow and overlapping edge treatments | Zero added bevel shadow and bounded contour lighting |
| Two border lines / two different blurs | Shell border + shader edge, or native blur + plugin blur | Disable duplicate native treatments |
| Bar and dropdown look detached | Independently shaded overlapping surfaces | Joined-edge information and shared body lens |
| Windows disappear behind panels | Wallpaper-only sampling changed the requested background | Live composition with attached xray disabled |
| Noctalia edge weaker than window edge | Fill covered the light; shoulder size was not visible-rim width | Exposed strip and post-fill illumination |
| Rough left contour / spike above join | Sampling and corner/join cases differed at fractional pixels | Linear alpha sampling and explicit regression fixtures |
| Header/body colors differ in file chooser | Different painted surfaces stacked independently | Consistent scoped material and portal refresh |
| Pamac tab has a rectangular patch | Outer tab wrapper retained opaque background/image | Clear the outer wrapper; preserve the active button |
| Application content becomes washed out | Whole-window opacity reduced every pixel | Background-only client integration |

## 9. What must be tested after renderer changes

Compile all feature combinations, not just the default shader. Synchronize the shader fixture first. Check no alpha changes outside the intended glass shape, no shadow pixels, no seam inside a joined bar/panel, no upper-screen rim, no corner spike, and stable behavior under fractional movement.

Then inspect the actual desktop: dark/light palettes, bright/dark/striped wallpaper, a window moving behind the bar, attached and floating panels, dock corners, fullscreen/undecorated windows, opaque and transparent applications, video backgrounds, and each monitor's scale/orientation. An offscreen software result does not certify the live driver's state or the compositor's damage integration.
