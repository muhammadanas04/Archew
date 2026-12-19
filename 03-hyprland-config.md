# 03 — Hyprland configuration

Goal: an opinionated, safe, reload-friendly Hyprland configuration that gives every daily window,
workspace and monitor action a keybinding (see `04-keybindings.md`), looks exactly like the theme,
and survives updates because user overrides are separate files loaded after the defaults.

Omarchy reference: `~/.config/hypr/*.lua` loads defaults from `/usr/share/omarchy/default/hypr/`
through a bootstrap that sets `package.path`. Hyprland 0.57.2 configures itself in **Lua**.

## 1. Config format and layering `[CORE]`

- [ ] Decide the format: **native Hyprland Lua config** if the pinned Hyprland supports it
      (`hyprctl eval`, `hyprctl repl`, stubs under `/usr/share/hypr/stubs`); otherwise classic
      `hyprland.conf` with `source=` splits. Everything below is written for Lua.
- [ ] `hyprland.lua` in the user config does only: bootstrap → load defaults → load user files →
      load toggle drop-ins → personal lines. Defaults are never copied into the user's file.
- [ ] Bootstrap sets `package.path` so `require("archew.default.hypr.x")`, `require("hypr.x")`
      (user files in `~/.config/hypr`) and `require("archew.current.theme.hyprland")` (generated
      theme file in state) all resolve. On reload, previously loaded modules are cleared from
      `package.loaded` so edits apply.
- [ ] A `.luarc.json` beside the user config configures the Lua language server (stubs + the two
      globals) so users and agents get diagnostics while editing.
- [ ] Flags the user can set *before* the defaults load: disable all default bindings, disable only
      preinstalled-app bindings, disable default gestures, disable default touchpad gestures, let
      `monitors.lua` override the monitor panel's saved settings.
- [ ] User files: `bindings.lua`, `monitors.lua`, `input.lua`, `looknfeel.lua`, `autostart.lua`
      — each ships as a commented template of examples, not as a copy of the defaults.

## 2. Default module split `[CORE]`

Each is one small Lua module so it can change independently:

| Module | Responsibility |
|---|---|
| `bootstrap.lua` | `package.path`, reload-safe module clearing |
| `paths.lua` | `home`, `config_home`, `state_home`, `archew_path` (XDG-aware) |
| `helpers.lua` | the `o.*` API (bindings, window rules, launch helpers) |
| `archew.lua` (main loader) | requires everything in the right order; honors the flags above |
| `bindings/*.lua` | one file per group: windows/tiling, utilities, media keys, clipboard, input method, applications, regional variants |
| `gestures.lua` | touchpad gestures |
| `envs.lua` | session environment variables, `PATH`, xwayland, ecosystem nag off |
| `looknfeel.lua` | gaps, borders, rounding, blur/shadow defaults, animations and curves, dwindle/master/scrolling, misc, cursor |
| `monitors.lua` | the default `hl.monitor` rule (preferred mode, auto position/scale) |
| `monitor-settings.lua` | applies saved per-monitor settings from state over `monitors.lua` |
| `monitor-workspaces.lua` | gives each physical monitor its own workspace slots |
| `workspace-modes.lua` | per-workspace tiling vs floating mode, titlebars, cascade |
| `workspace-layouts.lua` | loads per-workspace default layout from state |
| `input.lua`, `keyboard.lua` | keyboard layout detection (vconsole / chosen layouts), non-Latin handling, touchpad |
| `windows.lua`, `apps/*.lua` | generic window rules and one file per app family |
| `pop.lua` | re-centres popped-out windows that change monitor |
| `autostart.lua` | the only autostart list, run on `hyprland.start` |
| `nvidia.lua`, `software-rendering.lua`, `wide-gamut.lua` | GPU-specific env and settings |
| `toggles.lua` | loads `~/.local/state/archew/toggles/hypr/*.lua` drop-ins |
| `qconsole.lua` | the drop-down (Quake) console special workspace |

## 3. API surface to build helpers on `[CORE]` — **verify** against the pinned Hyprland

Observed primitives: `hl.config(table)`, `hl.env(K, V)`, `hl.monitor({...})`,
`hl.on("event", fn)` (`hyprland.start`, `layer.opened`, `layer.closed`, `window.move_to_workspace`,
`workspace.created`, `configreloaded`), `hl.exec_cmd(cmd, opts)`, `hl.dispatch(hl.dsp.…)` with
`hl.dsp.window.{close,float,fullscreen,move,resize,drag,swap,cycle_next,bring_to_top,alter_zorder,center,tag}`,
`hl.dsp.focus({direction|workspace|monitor})`, `hl.dsp.layout("togglesplit")`,
`hl.dsp.workspace.toggle_special`, `hl.dsp.group.{toggle,next,prev,active}`, `hl.dsp.global`,
`hl.dsp.send_key_state`, `hl.curve(name, {type, points})`, `hl.animation({leaf, enabled, speed, bezier, style})`,
`hl.gesture({fingers, direction, action})`, `hl.bind(keys, …)` returning a keybind with
`:set_enabled(bool)`, `hl.timer(fn, {timeout, type})`, `hl.workspace_rule`,
`hl.get_config(path)`, `hl.get_monitors()`, `hl.get_active_window()`, `hl.get_workspace_windows()`.

Helper API (`o.*`) to provide:

- `o.bind(keys, description, action, flags?)`, `o.rebind(...)` (remove existing binding for the
  same keys, then bind), `o.unbind(keys)`, `bind_toggle(keys, description, name)`.
  Flags seen: `{ locked = true }` (works on the lock screen), `{ repeating = true }`,
  `{ mouse = true }`, `{ non_consuming = true }`.
- `o.window(match, rules)`, `o.transparent_window(match)` (uses a window tag such as `transparent`).
- `o.workspaces.focus(n)`, `move_window(n, follow?)`, `move_to_monitor(dir)`,
  `move_window_to_monitor(dir)`.
- `o.launch_terminal()`, `o.launch(app)` (wraps with the session app launcher, `uwsm-app`),
  `o.launch_on_start(app)`.
- `o.cmd_present`, `o.region()`, `o.shell_succeeds`, `o.shell_quote`, `o.software_rendering_defaults()`.
- `require_all.files(dir, modulePrefix, opts)` to load every `*.lua` in a directory (used for
  bindings, toggles, workspace layouts), skipping broken symlinks.

Binding action kinds (documented in `04-keybindings.md` §3): command string, dispatcher, Lua
function, `{ launch = , focus = }`, `{ default = "<role>" }`, `{ webapp = , focus = }`,
`{ tui = , focus = }`, `{ menu = }`, `{ panel = }`, `{ panel_at = "right:N" }`, `{ ipc = }`,
`{ audio = }`, `{ brightness = }`.

## 4. Look and feel `[CORE]`

- [ ] Defaults: `gaps_in 5`, `gaps_out 10`, `border_size 2`, `rounding 0`, no shadow, blur off
      (blur is a user toggle), `resize_on_border`, `extend_border_grab_area`, hover icon on
      borders, tearing off.
- [ ] Active border colour comes from the theme (generated `hyprland.lua` sets
      `general.col.active_border` and the group colours, including the gradient angle). Inactive
      border is a neutral translucent grey.
- [ ] Group bar: font family/size/weight, indicator height, gradients, auto-hide when only one
      window in the group.
- [ ] `misc`: no Hyprland logo, no splash rendering, black background, no scale notification,
      focus on activate, `on_focus_under_fullscreen`, VRR off by default, bell sound off,
      `hide_special_on_workspace_change`, `allow_session_lock_restore`, startup hold layer
      (`overlay:archew-background`) and cursor hidden at startup when the shell supports it.
- [ ] `cursor`: hide on key press, warp on workspace change, zoom factor (used by the zoom keys).
- [ ] `xwayland.force_zero_scaling`; `ecosystem` nags disabled; `dwindle.preserve_split`,
      `dwindle.force_split`, `master.new_status`, `scrolling.column_width`.
- [ ] User-facing commands rather than config edits for the common choices:
      `hyprland corners [theme|sharp|rounded]`, `hyprland window transparency [opaque|transparent|glassy]`,
      `hyprland window gaps toggle`, `toggle animations` (turns animations, blur and shadows off
      for slow GPUs), `toggle fullscreen-desktop` (bar + gaps together),
      `hyprland workspace layout default [tiling|floating|scrolling]`.
- [ ] "Glass" preset = blur with vibrancy and brightness, applied to the bar and transparent
      windows only; disabled automatically on software rendering.

## 5. Animations `[CORE]`

- [ ] Named curves (`easeOutQuint`, `easeInOutCubic`, `almostLinear`, `quick`, `linear`) and
      per-bezier settings: windows in/out (`popin 87%`), border, fade in/out, layers in/out.
      Workspace-switch and monitor-added animations **off** (instant, like a tiling WM should feel).
- [ ] One toggle disables all of them (plus blur and shadows).
- [ ] Match the shell's motion tokens (same curves; see `05-shell-core.md`).

## 6. Layouts and workspace modes `[CORE]` (floating/scrolling modes `[FULL]`)

- [ ] Tiling layouts available per workspace: **tiling** (dwindle), **scrolling**, **master**;
      cycle with `Super+L`, backwards with `Super+Alt+L`; the bar's workspace widget shows the
      focused workspace's layout; the choice is remembered per workspace in state.
- [ ] **Floating workspace mode**: every new window floats with a slim titlebar (Omarchy uses a
      Hyprland titlebar plugin), cascading placement, and a maximum share of the screen for a lone
      window. There is **no dock** in Archew: nothing minimises to a dock, and floating
      workspaces launch apps from the launcher, the menu or keybindings.
      Needs: titlebar plugin or an alternative (verify what the pinned Hyprland offers), window
      tags to track mode, and open rules that size new floats.
- [ ] Window helpers: toggle floating, tiled full-screen (maximise), full width, pop-out
      (float + pin), save/restore width, single-window square aspect, toggle per-window
      transparency, toggle gaps, close all windows. There is **no minimise**: tuck a window away
      with the scratchpad (`Super+Alt+S` hides it, `Super+S` shows hidden windows).
- [ ] Grouping (tabbed/grouped windows): toggle, move in/out/between groups, cycle, select by
      index, groupbar display.
- [ ] Special workspaces: **scratchpad** (`Super+S`), **drop-down console** bound to the top half
      of the screen, dimmed background, no border, auto-resizes when other windows share the
      workspace (Omarchy's console hosts its AI agent — here it is a plain dropdown terminal).
- [ ] Workspaces bound by **keycode** (`code:N`), so digits and symbols stay put on non-US layouts.

## 7. Window rules `[CORE]`

- [ ] Generic: ignore the `maximize` event; never focus empty xwayland windows; transparency sets
      by class or by tag (`terminal`, `transparent`).
- [ ] Per-app rule modules (one file each): browsers, each supported terminal, password managers,
      remote desktop/streaming, game launchers and games, image/video editors, screenshot selection
      overlays, picture-in-picture players (float + pin + no dim), captive-portal windows, file
      chooser window of the own file manager (small floating window — see
      `09-file-manager-and-picker.md`), own shell surfaces (no focus, no blur as needed).
- [ ] Use tags rather than classes where an app can be told apart only at runtime (`terminal`,
      `pop`, `transparent`).
- [ ] **Always look up current window-rule syntax in the Hyprland wiki before writing rules** — it
      changes between releases. Validate with `hyprctl reload` and `hyprctl configerrors`.

## 8. Monitors and displays `[CORE]`

- [ ] Default rule: every monitor preferred mode, automatic position and scale; `GDK_SCALE`
      derived from the largest scale so GTK apps are not blurry.
- [ ] The monitor panel and commands write a **per-physical-monitor settings file** in state
      (mode, position, scale, transform, keyed by monitor identity: description/serial), which
      wins over `monitors.lua`. `monitors.lua` is for what the panel cannot express: disabled
      outputs, unlisted modes, 10-bit, VRR, default scale, `GDK_SCALE`.
- [ ] Commands: `monitor scaling|resolution|rotate --monitor X …`, `monitor-layout
      eDP-1=0x0 DP-1=1280x0`, `monitor internal [on|off|toggle]`, `monitor internal mirror
      [on|off|toggle]`, `display text size [9–20]` (shell base size + GTK text scaling together).
- [ ] Hotplug: a watcher applies saved settings when a monitor is plugged; a "recover internal
      monitor" path for laptops whose panel is disabled with the lid open.
- [ ] Clamshell/lid-closed: external monitors only; lid re-open restores the panel.
- [ ] Per-monitor workspace slots (10 per physical monitor) so workspaces do not jump between
      screens; move workspace / move window to another monitor by direction.
- [ ] Mirror, extend-left/right/above/below, "only 1"/"only 2" layout presets in the monitor panel.
- [ ] Night light toggle and schedule (hyprsunset config or a shell service), zoom keys
      (`cursor.zoom_factor`), HDR / wide gamut / VRR options `[LATER]`.

## 9. Input `[CORE]` (IME `[FULL]`)

- [ ] Keyboard layout from the system console layout (`/etc/vconsole.conf`) or the layouts the user
      picked in setup; if the first layout is non-Latin, prepend `us` so keybindings keep working.
- [ ] Custom XKB options (e.g. Caps = Shift with Compose, layer switch keys) — ship the xkb symbols
      fragment and install it to the xkb symbols dir.
- [ ] Touchpad: natural scroll, tap-to-click, pointer speed, click method, haptics level on
      hardware that supports it, disable-while-typing; toggle touchpad/touchscreen on/off with
      functions keys and commands (state kept as toggles + per-device rules).
- [ ] Keyboard top-row mode (media keys vs function keys) per hardware; Compose sequences
      (`~/.XCompose`); NumLock remembered across reboots `[FULL]`; per-device sensitivity.
- [ ] Keyboard layout switch keys (`Super+I`), layout indicator in the bar, input-method framework
      (fcitx5) for CJK with a setup wizard and its own indicator `[FULL]`.
- [ ] Gestures: 3-finger left/right switch workspace, 3-finger up opens the drop-down console,
      3-finger down opens the menu, 4-finger left/right moves the window, 4-finger down toggles
      fullscreen. Users can replace the whole set.
- [ ] Regional binding variants (e.g. extra keys for specific keyboard standards) `[LATER]`.

## 10. Autostart and environment `[CORE]`

- [ ] On compositor start, in order: push environment to the systemd user session
      (`dbus-update-activation-environment --systemd --all`), launch the shell, run first-run
      provisioning, run next-boot tasks, init power profiles, start the monitor watcher, automount
      drives, run the `post-boot` hook.
- [ ] User `autostart.lua` provides `o.launch_on_start("app")` so users add apps without touching
      the default list.
- [ ] Environment: cursor theme/size, Wayland backends for GTK/Qt/Mozilla/Electron, `XDG_SESSION_*`,
      `XCOMPOSEFILE`, `ARCHEW_PATH`, installed `bin/` first on `PATH`, session `TERMINAL` and `EDITOR`
      set through the session manager env files, shader-cache sizes `[LATER]`.
- [ ] GPU handling in config: NVIDIA env vars (renderer, GSP modes), hybrid-GPU switching,
      software-rendering detection (llvmpipe fallback) → animations off and no blur, AMD/Mesa
      workarounds. Keep these as small `hw-*` commands the config calls, so hardware quirks
      live outside Lua.

## 11. Toggles as state `[CORE]`

- [ ] Every on/off choice (animations, bar visibility, gaps, no-blur, touchpad, fullscreen-desktop,
      screensaver, night light…) is a small file in `~/.local/state/archew/toggles/hypr/` loaded at
      the end of the config. The `toggle <name> [on|off|status]` command writes/removes the file,
      the compositor reloads itself, and `toggle-enabled <name>` / `toggle-disabled <name>` let
      `when:` expressions in the menu show check marks.
- [ ] Toggles survive updates and can be inspected with one command.

## 12. Reload safety and recovery `[CORE]`

- [ ] Hyprland auto-reloads on save; after any scripted edit run `hyprctl reload` then
      `hyprctl configerrors` and surface errors in a notification.
- [ ] A reload guard avoids reloading with a half-written file (write temp + rename).
- [ ] Ship an **emergency/fallback config** reachable from the login screen or a TTY key, so a
      broken config cannot lock the user out.
- [ ] `refresh hyprland` / `refresh config hypr/<file>` resets the user files to the shipped
      templates, backing up first.
- [ ] Test on the host: `hyprctl reload` + `hyprctl configerrors` must be clean after every
      edit; the fast validity checks run in the local test script
      (see `19-testing.md`).

## 13. Pitfalls

- Window-rule and Lua syntax are version-specific: pin the Hyprland version in the setup
  package lists and re-run the config test on every bump.
- Bindings that use key *names* break on non-QWERTY layouts — use `code:N` for digits, minus/equal,
  brackets, comma, period, slash, backtick, and the pause key.
- Bindings that spawn a process per keypress feel slow on the hot path — route menus, panels, media
  keys and IPC actions to the shell as global shortcuts.
- `special:` workspaces need `hide_special_on_workspace_change` or they stick around.
- Monitor scale changes require re-launching or reconfiguring apps that cache scale (bar, tray,
  Xwayland apps): notify them.
- Never edit defaults in place when the user asks for a change — use the command that persists the
  choice, or the user override file.

## 14. Acceptance criteria

- Fresh login shows no config errors; every binding in `04-keybindings.md` works.
- Changing theme updates border colours without relogin; toggling animations/gaps/bar takes effect
  immediately and survives reboot.
- Two different external monitors keep their own scale/resolution/position after replug.
- A deliberately broken user file produces a visible error and a working fallback session.
