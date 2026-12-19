# Niri Rebase Changelog (`9e72e491` → `5e10102d`)

This changelog summarizes the upstream niri features, protocol additions, backend/rendering fixes, and configuration options gained by rebasing swayward from its `26.10` base (`9e72e491`, 93 commits after `v26.04`) onto upstream niri `5e10102d` (385 commits after `v26.04`, +292 upstream commits, Smithay `0c05927e` → `ac5991ed`).

---

## Wayland Protocols & Screen Capture

- **`ext-image-copy-capture-v1` (outputs, toplevel windows, and cursors):** Full protocol support for modern screen, window, and cursor capture (`wayvnc`, `wl-mirror`, `xdg-desktop-portal-wlr`, OBS), including DMABUF/SHM buffer negotiation, damage tracking, cursor hotspot/position sessions, and `is-window-cast-target` window rule matching.
- **`xx-hotkey-v1` protocol:** Client-requested global hotkey registration (including press/release delivery, modifier-only tap binds, compositor-bind shadowing checks on registration and config reload, and `xdg-activation` token minting).
- **GlobalShortcuts portal (`org.gnome.Shell` accelerator interface):** Support for XDG GlobalShortcuts portal accelerator grabbing/activation/deactivation.
- **`-restricted` Wayland socket:** Automatically creates `<wayland-socket>-restricted` alongside the primary Wayland socket for binding into sandboxes without exposing privileged protocols.
- **PipeWire screencast improvements:**
  - SHM buffer fallback negotiation (making GBM optional for PipeWire casts).
  - `PipeWireStreamAddedV2` support and preserved screencast frame cadence.
  - Retained SHM mappings for buffer lifetime and `debug { disable-pipewire-dmabuf; }` option.
- **DRM leasing (`drm-lease`):** Output config option `drm-lease` (e.g. for VR headsets) with automatic connector revocation on disconnect.
- **Smithay virtual keyboard & virtual pointer:** Migrated to Smithay's built-in `virtual_keyboard` and `virtual_pointer` implementations, adding automatic configured-keymap restore and `fcitx5`/`wtype` compatibility fixes.
- **XDG decoration v2 (`xdg-deco v2`):** Updated decoration lifecycle handling for Smithay's v2 decoration state.
- **Portal screenshots:** Multi-monitor and fractional-scale portal screenshot fixes.

---

## Backend, Rendering & Session

- **Smithay upgrade (`ac5991ed`) & MSRV 1.88:** Direct scanout for solid-color elements (`UnderlyingStorage`), cursor unbound memory write fix, layer opposite-anchor fix, dGPU context fix, no unmapped frame callbacks, and selection rebroadcast fix.
- **`libdisplay-info` 0.4 support:** Updated EDID parsing and Nix flake inputs for `libdisplay-info` 0.4.
- **TTY & VBlank robustness:**
  - CTM fallback for approximate gamma when legacy gamma LUT is unavailable.
  - Avoid redraws when the TTY is inactive.
  - Reset buffer ages on failed frame queue and drop `vblank_frame` on more render errors.
  - Don't fail session lock when a transient redraw cannot complete.
  - Clear primary scanout output when a surface is not presented; clear unmap snapshots on subsurface commits.
- **Winit nested backend:**
  - Default output scale to host window scale.
  - Hide host cursor by default (`debug { nested-show-host-cursor; }` to show it).
  - Release held keys on lost focus; simulate powering off monitors; clear with black instead of transparent; GBM device support for screencasting.
- **Session lock & IME:**
  - Show input-method layer surfaces on the lock screen and support popups on lock surfaces.
  - Allow IME popups to overflow windows, render at full opacity, and redraw when repositioned or dismissed.
- **Fullscreen & layer stacking:** Skip non-background layer surfaces and deny popup grabs for layers below a fullscreen window; compute exclusive layer-shell focus in render order.
- **Spawnserver (`async-process`):** Replaces double-forking with a dedicated `swayward-spawnserver` helper for faster, cleaner process spawning, and drops the `app-` prefix from systemd transient scope names.
- **D-Bus & portals:** Reacquire replaced D-Bus interface names; add `oo7` as a secret portal.

---

## Window Rules, Config & Input

- **`block-out-from ... kind="hide"`:** Hide blocked windows and layers from screen capture instead of replacing them with a solid rectangle (including per-window casts and window screenshots).
- **`variable-refresh-rate "fullscreen-only"` (`VrrRule`):** Window rule now supports `on`, `off`, and `fullscreen-only` (activating on-demand VRR when the window is fullscreen above the top layer).
- **Multiple `open-on-output` fallbacks** in `window-rule` and named `workspace` configs.
- **Size override rules on maximized & fullscreen windows:** `min-width`, `max-width`, `min-height`, and `max-height` window rules now apply to maximized and fullscreen windows.
- **`fullscreen-backdrop-color`:** Configurable backdrop color behind fullscreen windows in `layout { ... }` (default black).
- **`offscreen-fps` window rule:** Throttle fallback frame callbacks for offscreen windows to a configured FPS.
- **`grab-mouse-when-focused` window rule:** Confine pointer motion to the focused window's visual bounds.
- **`custom-shader` by path:** Animation custom shaders can now be specified by file path (`~` expansion supported) with hot-reload invalidation when the file disappears.
- **Configurable `pinch-sensitivity`** for touchpad pinch gestures.
- **Power-key wake suppression (`PrepareForSleep`):** Ignores power-key presses while asleep and for 3 seconds after resume so waking the system does not immediately re-suspend it.
- **Keyboard & keybinds:**
  - `toggle-touchpad` action (allowed when locked and during screenshot UI).
  - Bare modifier triggers (`Mod`, `Alt`, `Super`, `Ctrl`, `Shift`, `Mod3`, `Mod5`) for keybinds, `xx-hotkey-v1`, and `GlobalShortcuts`, with proper implied-modifier formatting in the hotkey overlay.
  - `XF86`-prefixed key name fallback in config parsing.
  - Update physical keyboard LEDs and preserve virtual-keyboard/configured keymap state across config reloads.
  - Drain and fire pending `--release` binds on VT switch, suspend, and nested focus loss.
- **Pointer & touch:**
  - Don't warp the cursor to an output it is already on.
  - Signal scroll-stop events for continuous scroll sources.
  - Accept `xdg-activation` tokens from touch input; cancel pointing grabs when locking the screen; prevent overview/swipe/Mod+MMB gestures while locked or in screenshot UI.
  - Track horizontal scroll bindings separately from vertical scroll bindings.
  - Unadjusted clock for MRU `baba-is-float` animation.

---

## Not Adopted / Not Applicable to Swayward

- **Not applicable (niri-only subsystems):**
  - Scrolling layout gestures, column-sizing tweaks, `tile_pos_in_workspace_view`, and `move-column-to-new-workspace-*` actions (swayward uses an i3/sway container tree).
  - Niri's JSON IPC client additions (`niri msg --print-request`, `raw-request`, `Event::TouchpadToggled`) — swayward exposes sway IPC (`swaywardmsg`).
  - Niri's `BoundAction` (`press`/`release` KDL blocks) — swayward keeps sway's `Bind` model (`action` + `release` flag, `input_device`, `group`, `mouse_regions`).
  - Upstream's `rs.bxt.niri.desktop` desktop entry (removed from swayward's Nix packaging).
- **Deferred (tracked in `docs/data/divergence/niri-rebase-5e10102d.toml`):**
  - `xdg_toplevel::State::Suspended` state machine for invisible windows.
  - Smithay serverside `KeyRepeat` (client-side key repeat remains unchanged from `26.10`).
