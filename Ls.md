Here is the complete feature set from `00–20`, grouped thematically.  
`[FULL]` = needed for the complete Archew setup, `[LATER]` = optional/postponed; everything else is `[CORE]`. Two deliberate exclusions apply throughout (**00**): **no dock**, and **no AI assistant / dictation features** — only clean extension points for them.

---

## 1. Vision, principles & architecture — `00, 01, 20`

- **Product character:** keyboard-first, minimal, cohesive, complete daily desktop — not just a window-manager config
- **Design principles:** one sane default per task; one palette/token set; one long-lived shell process; everything the UI can do is also a command; standard protocols over app-specific hacks; event-driven, never poll; safe/idempotent updates; visible errors; fast hot paths; cohesive motion
- **Layer map:** base OS → session start (UWSM) → Hyprland compositor → Quickshell shell → first-party apps → third-party apps → CLI → support services (PipeWire, NetworkManager, BlueZ, UPower, keyring, portals) → theming → lifecycle tooling
- **Process model:** boot → splash → greeter → PAM session → UWSM → Hyprland → autostart (environment propagation, shell launch, provisioning, power/monitor/automount, post-boot hook) → shell surfaces; idle → screensaver → lock → DPMS → suspend
- **Directory/state layout:** read-only defaults in `/usr/share/archew/`, user-owned config in `~/.config/archew/` + `~/.config/hypr/`, runtime state in `~/.local/state/archew/`
- **Conventions:** single slug everywhere (`archew-cmd`, `<ns>.<name>` plugin ids, `org.archew.*` names); atomic writes; backups before tool edits; exit codes `0/1/2`; journal logging
- **Key data flows:** hot keybind → shell (no process spawn), script → shell IPC, bar click → panel, theme switch propagation, role-based app launch, portal file picker, notification delivery
- **Standards to reuse:** `wlr-layer-shell`, `ext-session-lock-v1`, `ext-idle-notify-v1`, Hyprland global shortcuts, `org.freedesktop.Notifications`, StatusNotifierItem tray, MPRIS, PipeWire, polkit, xdg-desktop-portal, `FileManager1`, `xdg-terminal-exec`, Settings portal
- **Delivery plan (20):** milestones M0–M14, 72-item feature tracker (A01–A72), risk register (API churn, portal quirks, stranded lock, NVIDIA/mixed-scale, update breakage, scope creep), and open human decisions (payload placement, Lua vs classic config, default apps, app stack, existing bootloader, display manager, raw `pacman -Syu`, update source)

## 2. Installation, setup & OS lifecycle — `02, 15`

- **Setup model:** personal setup for one machine/user — setup executables run on a newly installed Arch, extract/copy the payload (local checkout or tarball) into `/usr/share/archew/`, link/copy binaries, and write system files (skel, `/etc` drop-ins, units, sysctl, udev, polkit, fonts, splash) with backups first; every placed file recorded in `payload.manifest`
- **Third-party software:** official Arch repos via pacman package lists; an AUR helper is only a tool for packages not in the official repos `[FULL]`
- **First-party apps:** built locally with CMake (or prebuilt in the tarball), binaries copied into place by the setup executables
- **Layered package lists:** base, compositor/session, portals, shell runtime, audio, graphics/capture, fonts, Qt/GTK toolkits, terminal/CLI tools, input methods, network services, login/boot, apps
- **Staged, idempotent setup executables:** preflight → system stage (Arch keyring refresh, payload system files, security hardening, services, firewall, hardware leaves, login) → user provisioning (folders, theme, MIME defaults, migration stamps) → first-login provisioning; re-running refreshes payload files and changes nothing the user customised
- **Hardware-quirk framework:** `hw-*` predicate scripts (laptop, GPU vendor, hybrid GPU, software rendering, fingerprint, touchscreen…) plus matched idempotent hardware leaves for this machine and a health “rollcall” `[FULL]`
- **Uninstall/reset:** setup `verify`/`remove` driven by `payload.manifest` (deletes exactly the placed files, restores backed-up `/etc` files), `reinstall files|configs` (nuclear), factory reset `[FULL]`; user config is left intact
- **Update pipeline (15):** single `archew update` path — locking, sudo keepalive, cache prune, timestamped file backups of everything being replaced, Arch keyring refresh, payload refresh (re-run setup executables), pacman upgrade, migrations, orphan removal, service restarts, splash/boot rebuild, post-update hook; raw `pacman -Syu` discouraged/blocked by hook (decision)
- **Update indicator** in the bar; AUR-helper updates `[FULL]`, firmware updates `[FULL]`, kernel selection `[FULL]`
- **Migrations:** timestamped one-shot scripts, run-once markers per user, tempfail/defer semantics, critical notification to apply pending migrations
- **Backups & rollback:** timestamped backup sets of every replaced file (manifest-recorded), `backup create|list|restore`, previous payload kept locally so a bad refresh can be reverted by re-running the setup executables from it
- **Live-host test matrix:** realtime checks in the running session on this machine (`hyprctl reload`/`configerrors`, shell restart, journal) plus this machine's GPU/monitor/lid/touch paths `[FULL]`

## 3. Compositor — Hyprland — `03`

- **Config format & layering:** native Hyprland Lua; user `hyprland.lua` only bootstraps → defaults → user files → toggles; reload-safe module clearing; `.luarc.json` for editor diagnostics; kill-switch flags before defaults load
- **Module split:** bootstrap, paths, `o.*` helpers, bindings per group, gestures, env, look-and-feel, monitors, monitor-settings/workspaces, workspace modes/layouts, input/keyboard, window rules per app, pop-out recentring, autostart, GPU variants, toggles, drop-down console
- **Helper API (`o.*`):** `bind/rebind/unbind`, `window`, `transparent_window`, workspace focus/move helpers, `launch_terminal/launch/launch_on_start`, shell-query helpers
- **Look & feel:** gaps, borders, rounding, blur/shadow defaults, group bar, misc/cursor options; theme-generated active-border colours/gradients; user commands for corners, transparency (opaque/transparent/glassy), gaps, animations, workspace layout
- **Animations:** named bezier curves for windows/borders/fades/layers; instant workspace/monitor switches; single toggle disables animations+blur+shadows
- **Layouts & workspace modes:** tiling (dwindle), scrolling, master `[FULL: floating mode with titlebars/cascade — needs titlebar plugin]`; per-workspace remembered mode; window helpers (float, maximise-in-tiling, full-width, pop-out+pin, save/restore width, square aspect, transparency toggle); grouping/tabbed windows; scratchpad; drop-down (Quake) console; keycode (`code:N`) workspace keys
- **Window rules:** generic rules plus per-family modules (browsers, terminals, password managers, remote desktop, games, editors, PiP, captive portals, own chooser/shell surfaces); tag-based rules (`terminal`, `transparent`, `pop`)
- **Monitors & displays:** preferred-mode default rule, `GDK_SCALE` handling, saved per-physical-monitor settings winning over config, hotplug recovery, clamshell/lid handling, per-monitor workspace slots, mirror/extend presets, night light, cursor zoom, HDR/VRR `[LATER]`
- **Input:** layout detection from console/chosen layouts (non-Latin prepends `us`), custom XKB symbols, touchpad options/toggles, top-row mode, Compose, NumLock memory `[FULL]`, gestures (3/4-finger)
- **Autostart & environment:** single `hyprland.start` list; systemd environment propagation; cursor/Wayland backend env vars; `TERMINAL`/`EDITOR` via session env files; GPU-specific env handling via `hw-*` scripts
- **Toggles as state:** every on/off choice is a drop-in file in state dir, loaded last; `toggle <name>` writes it and reloads
- **Reload safety:** auto-reload validation (`hyprctl configerrors`), atomic-write guard, emergency fallback config, `refresh` commands, live-host reload check after every edit

## 4. Keybindings & input — `04` (+ input parts of `03, 13`)

- **Modifier grammar:** `Super` (instant) / `Super+Shift` (apps) / `Super+Ctrl` (panels) / `Super+Alt` (variant) / `Super+Shift+Ctrl` (rare/disruptive); media keys with Alt=fine step, Shift=alternate action; layout-sensitive keys bound by **keycode**
- **Action kinds:** shell command, dispatcher, Lua function, `{launch}`, `{default role}`, `{webapp}`, `{tui}`, `{menu}`, `{panel}`, `{panel_at}`, `{ipc}`, `{audio}`, `{brightness}`
- **Complete default keymap**, grouped as:
  - *Windows:* close, focus/swap directions, resize (100/25/300px steps), drag move/resize, Alt+Tab cycling, grouping, transparency/gaps/aspect toggles
  - *Workspaces:* 1–10 switching/moving/silent-move, next/prev/former, scroll switch, scratchpad, drop-down console, layout cycling, move to monitor, scaling keys
  - *Apps:* terminal, browser (+private), file manager (+cwd variant), editor, calculator, system-monitor TUI, containers TUI, tmux, launcher
  - *Menu/appearance:* main menu, system menu, cheat sheet, bar toggle, background switcher, theme menu, toggles menu, hardware menu, fullscreen-desktop
  - *Panels:* audio, Bluetooth, display, network, power, calendar, world clock, Nth right-section widget `[FULL items included]`
  - *Capture/clipboard:* screenshot, recording, colour picker, OCR, capture menu, emoji, clipboard history, universal `Super+C/X/V/A`, share menu
  - *Notifications/reminders:* dismiss/invoke/history/silence keys, reminder set/show/clear, time/battery/weather-as-notification
  - *System:* lock, idle-lock toggle, laptop display/mirror toggles, zoom, keyboard layout cycling, webcam-resize
  - *Media/hardware keys:* volume/mute/mic, brightness + keyboard backlight, touchpad keys, playback + player switching, eject, lid switches
- **Global-shortcut fast path:** shell-registered shortcuts so hot keys spawn no process; shared data file between compositor and shell; `archew-shell` fallback
- **Universal clipboard:** `Super+C/X/V/A` → `Ctrl+C/X/V/A`, or `Ctrl+Shift+…` for terminals; timed key-state send
- **Contextual bindings `[FULL]`:** bindings enabled only while a named layer (e.g. screenshot selection) is open, ref-counted
- **Discoverability:** searchable keybindings menu (`Super+K`, backed by `menu keybindings --print`), first-run cheat sheet, per-panel `?` help
- **Rebinding:** `o.bind/rebind/unbind` in user `bindings.lua`, conflict listing before replace, disable-defaults flags, `setup keyboard` wizard, collision/baseline tests

## 5. Shell platform — Quickshell host — `05`

- **Single long-lived process:** `ShellRoot` with no-duplicate launch; startup/restart/shutdown covers; host services injected by property (registry, bar-widget registry, app library, brightness keys, background switcher)
- **Plugin system:** `manifest.json` per plugin (id, kinds: bar/bar-widget/panel/overlay/menu/service, `keepLoaded`, entry points, widget option schemas); first-party + user discovery; scoped per-plugin APIs revoked on disable; clone-to-user-folder; `plugin list|enable|disable|add|clone|remove|update|validate|catalog`
- **IPC:** first-live-handler registry, declared-functions-only (never QObject internals); `archew-shell [-q] <target> <method>` client with `qs ipc` fallback and SSH/TTY display recovery; shell targets (`ping`, `summon`, `toggle`, `togglePanelAt`, plugin/config/bar/theme/background helpers…) plus per-plugin targets (media, notifications, lock, network, power…)
- **Settings:** versioned `shell.json` (idle, bar position/background/layout sections, plugins) + `shell.toml` (font base-size), file-watched hot reload, single validated/atomic/backed-up mutation path; no dock subtree anywhere
- **Design tokens:** `Color` singleton (per-surface roles for bar, popups, tooltips, notifications, menu, polkit, lock, image-picker, each with alpha companions) and `Style` singleton (font scale 10–28, spacing scale, control metrics, bar metrics, control-state tokens, compositor-derived radius/gaps, `reduceMotion`/`duration()`, fontconfig family resolution)
- **Shared UI kit (~43 components):** `BarWidget`, `WidgetButton`, `PopupCard`, `KeyboardPanel`, `Panel`/`PanelController`, `PanelSlider`, `PopupMenuRow`, `OverlayWindow`, `Toggle/Switch`, `Dropdown/SearchableDropdown/MultiSelect`, `FilterInput/TextField/NumberField`, `ConfirmDialog`, `SizedImage`, `BackgroundMedia`, borders over rounded surfaces, etc., plus a **dev gallery**
- **Motion system:** ease-out only, <300 ms, exits shorter than entrances, never scale from 0, heavy-use surfaces unanimated, global reduce-motion
- **Backend adapters:** Hyprland, Wayland/session-lock, Notifications, Polkit, PAM, PipeWire, UPower, MPRIS, SystemTray, Networking, Bluetooth — behind an adapter layer
- **Performance & security rules:** lazy-loaded panels, batched subprocesses, debounced watchers, budgets (panel <100 ms, shell first frame <1 s, idle CPU ≈0); plain-text rendering of all dynamic text, no untrusted shell interpolation, bounded network fetches
- **Diagnostics/dev tooling:** stable journal id, `debug`/`debug idle`, `dev link/unlink/status`, `dev ui-preview/notification-demo/theme-preview/benchmark`, and an offscreen **look/preview harness** rendering widgets/panels/themes/apps to images `[FULL: dev tools]`

## 6. Desktop interface — bar, launcher, menus, panels, overlays — `06, 07`

### Menu bar (`06`)
- One bar per monitor, layer-shell with exclusive zone; position top/bottom/left/right; background clear/glassy/opaque; 26px/28px, font-scaling size; auto-hide behind fullscreen; shared tooltip and one-popup coordinator
- **Layout model:** sections `left · centerBegin · center · centerEnd · right · tray`, centre group perfectly centred, id-based widget list in `shell.json`, injected `bar/moduleName/settings/fixedEdge` properties
- **Widget catalogue:** menu, workspaces (with layout + occupied marks), clock (multiple formats, 12/24h), indicators, keyboard-layout, media (scrolling track/cover card), microphone `[FULL]`, audio, Bluetooth, network, display, power, system-update, tray drawer, weather `[FULL]`, world clock `[FULL]`, spacer; plus indicator components (stay-awake, DND, night light, recording, reminder, passwordless warnings)
- **Direct manipulation `[FULL]`:** drag bar to another edge, double-click cycles background, drag-to-reorder/move widgets; equivalent `bar position|background|move|put|set|get|reset` commands
- **Custom widgets `[FULL]`:** command modules (text or Waybar-style JSON), QML modules, plugin bar-widgets

### App launcher (`06`)
- Standalone searchable launcher (`Super+Alt+Space`, also from menu Apps row), global-shortcut routed
- Fuzzy search over name/generic name/keywords/exec/aliases; Enter launches best match **or focuses the running app**; all-apps grid view `[FULL]`
- Warm app library watching XDG + Flatpak/Snap dirs, hidden-entries list, icon-theme resolution, <100 ms budget; recency/favourites `[LATER]`

### Command menu, panels, overlays, OSD (`07`)
- **Command menu:** data-driven JSONC routes (user extensions override by id, both files watched); row schema with `when/checked/disabled/alt/aliases`; batched condition evaluation; type-to-filter keyboard navigation; dynamic providers (apps, fonts, kernels, languages, backups, themes); keybindings-search, dmenu-style `select`/`input` modes; `menu toggle|summon|close|refresh|ping`
- **Menu map:** Apps · Appearance (theme/background/font/icons, bar, windows, workspace layout, animations, branding) · Trigger (toggles, emoji, clipboard, capture, share, hardware, tests, reminders) · Setup (defaults, plugins, security, config, keyboard, region, network, git) · Install · Remove · Update · Learn · System
- **Panels** (grow from bar widget, keyboard cursor, key-catcher focus, one per section): Audio, Bluetooth, Display, Network, Power, Clock/calendar, World clock `[FULL]`, Weather `[FULL]`, Emoji, Camera `[LATER]`
- **Overlays:** clipboard history, image picker (virtualized, async thumbnails, selection-file round-trip), emoji picker `[FULL]`, reminder flow `[FULL]`, keybindings cheat sheet, confirm dialog
- **OSD:** volume/brightness and state-change overlay (mute, mic, backlight, night light, stay-awake, layout) — non-stacking, suppressible, never focus-stealing
- **System menu:** lock, suspend, hibernate, logout, backup restore, reboot, firmware reboot, shutdown, About/screensaver, with confirmation for destructive rows

## 7. Theming & appearance — `08`

- **Theme format:** folder with required `colors.toml` (mode, accent/selection/muted, background/foreground groups, 16 colours), 2–4 wallpapers, optional preview/shell.toml/hardware hints; contrast validation (foreground ≥7:1, accent/colours ≥3:1)
- **Template pipeline:** `{{ token }}` templates with modifiers (`_strip`, `_rgb`, gradients) rendered atomically into `current/theme/`; user template overrides; git theme install with executable-content stripping for safety
- **Generated targets:** Hyprland borders, shell tokens, foot/Alacritty/Kitty/Ghostty, btop, Neovim/Helix/VS Code `[FULL]`, Qt KDE colour scheme, GTK gsettings, browser theme/policy, tmux/gum, fcitx5 `[FULL]`, share-picker CSS `[FULL]`, boot splash/greeter, keyboard RGB `[LATER]`, recoloured icon sets `[FULL]`
- **Per-target apply commands:** `theme set templates|terminal|qt|gtk|browser|splash|icons|…`, `theme refresh/list/current/default/available/install|update|remove|extras/color`
- **Live propagation:** file watchers (re-armed on rename), terminal reloads, regenerated configs, env, Settings-portal colour-scheme, compositor reload — theme switch <1 s without logout
- **Shell tokens (`shell.toml`):** bar, hyprland, controls (normal/hover/focus/selected…), spacing, font sizes, per-surface colours; theme may replace it, user file layers on top
- **Wallpapers/background:** shell-drawn background with cross-fade, `theme bg next|set|install`, background switcher overlay, thumbnail cache, video wallpapers via daemon `[FULL]`, intro transition `[LATER]`; ≥1 dark + ≥1 light stock theme
- **Fonts:** default Nerd Font + Noto fallback chain, `font list|current|set|cjk`, shipped fontconfig defaults, `install font`
- **Icons `[FULL]`:** separate icon sets, SVG-template sets recoloured from the palette, `icons list|set|install|update|remove|preview|switcher`
- **User look options stay out of themes:** corners, transparency, gaps, animations, bar background survive theme changes
- **Splash/greeter theming + third-party toolkits `[FULL]`:** Plymouth/greeter palette, Qt platform theme, GTK gsettings, Chromium/Firefox policies
- **Validation/preview:** `theme validate`, offscreen theme preview rendering, golden-baseline tests for generated tokens

## 8. Session services — notifications, lock, idle — `12`

- **Notification daemon:** full `org.freedesktop.Notifications` server inside the shell — Notify/Close/GetCapabilities, hints (urgency, image-data/path, progress, resident/transient…), `replaces_id` in-place updates, expiry semantics (critical never times out)
- **Notification security:** plain-text/whitelist rendering only, local/inline images size-limited, validated actions, identity from sender pid/desktop-entry, no shell execution from notifications
- **Notification UX:** stacked toasts with grouping, countdown/progress, inline actions, history file surviving restart, silencing/DND with optional durations `[FULL]`, per-app mute `[FULL]`, keyboard control (dismiss/act/history)
- **Senders/helpers:** `notification send|dismiss|wait|time|battery|weather`, info/reminder/low-battery/update notifications, **crash capture** from coredump/OOM with mute/watch controls, `dev notification demo`
- **Lock screen:** `ext-session-lock-v1` per monitor, blurred wallpaper + clock, PAM password service + fingerprint service with automatic method switching, shake-on-error, caps-lock hint `[FULL]`, `keepLoaded` so reloads cannot expose the desktop, **stranded-lock detection/recovery**
- **Idle/screensaver/DPMS:** shell idle control (`idle.screensaver`/`idle.lock` in settings), screensaver → lock → display-off → suspend sequence, stay-awake and app idle-inhibitors, battery/AC policies `[LATER]`, `debug idle` explanations, branded screensaver `[FULL]`
- **Lid/sleep/hibernation:** lock on lid close, clamshell mode, suspend/resume restore hooks (monitors, fingerprint, backlight, FUSE unmount), encrypted-swap-gated hibernation setup `[FULL]`
- **Reminders `[FULL]`:** timed persisted reminders with indicator, interactive set-overlay, overdue firing at login

## 9. Hardware & connectivity — `13`

- **Audio:** PipeWire/WirePlumber via shell module, volume/mute/mic keys with OSD, output switching (`Shift+Mute`), audio panel (devices, per-app mixer), hotplug fallback, Bluetooth-audio autoconnect `[FULL]`, speaker-tuning/EQ `[LATER]`
- **Media playback `[FULL]`:** MPRIS service, now-playing widget with cover art, player switching, idle-inhibit respect
- **Network:** NetworkManager panel (Wi-Fi scan/connect/forget, Ethernet, airplane mode), `network wifi/ethernet/band/password/qr/captive-portal` commands, DNS picker (DHCP/Cloudflare/Google/Custom), Wi-Fi QR sharing `[FULL]`, captive-portal browser window `[FULL]`, VPN list/toggle `[FULL]`, offline first-login prompt `[FULL]`, speed test `[LATER]`
- **Bluetooth:** panel + commands (scan/pair/connect/trust/forget), privacy defaults, pairing agent `[FULL]`, Obex receive `[LATER]`
- **Power/battery:** UPower stats, per-source AC/battery power profiles, battery bar widget auto-hidden without battery, low-battery hooks/escalation, **charge limit `[FULL]`**, hybrid-GPU switching `[FULL]`
- **Displays/brightness:** display panel, shell-handled brightness + keyboard-backlight keys (Alt fine, Shift min/max), DDC/CI external brightness `[FULL]`, night-light toggle/schedule, text-size control, zoom keys
- **System tray:** StatusNotifierItem host with hover drawer, tooltips/context menus, per-item hide/show; legacy XEmbed unsupported/documented
- **Keyboard/devices:** layout widget + cycling, fcitx5 input-method status/cycle/configure + CJK wizard `[FULL]`, touchpad/touchscreen/top-row/haptics toggles
- **Camera/mic:** in-use indicators `[FULL]`, relay/effects and privacy guard `[LATER]`
- **Weather & world clock `[FULL]`:** keyless-provider weather with caching/visibility-gated refresh, city-based world clock with mini globe
- **Drives/disks:** UDisks2 automount with notifications, encrypted-drive keyfile unlock `[FULL]`, disk-password change, disk-usage viewer `[FULL]`, `hw-*` predicate library shared by config/installer/panels

## 10. Files — file manager & file picker — `09`

### File manager (C++/Qt Quick, one binary)
- **Views/navigation:** columns (Miller), tree-list, grid views (`Ctrl+1/2/3`), per-folder remembered view `[FULL]`; full keyboard model (arrows/Enter, History, `Ctrl+L` path entry with completion, type-to-filter, `/` recursive search, `?` help); sidebar (Home, pinned, Recents, Trash, drives, network `[FULL]`); hidden-file toggle, sorting
- **Operations:** single/multi select, copy/cut/paste, rename, new folder/file, duplicate, Trash/restore/empty, permanent delete, open-with, properties, “open terminal here” `[FULL]`, archives browse/extract/create `[FULL]`, drag-and-drop, split view `[FULL]`, tabs `[LATER]`
- **Previews:** Space quick-look (image, video preview `[FULL]`, audio, PDF `[FULL]`, text/Markdown, archive listing); low-priority thumbnail worker pool with disk cache
- **Safety/robustness:** confirmations with safe defaults, in-window errors, async operations with progress/cancel that survive window close, symlink-aware handling, unicode/space/newline-safe filenames, virtualized large folders
- **Integration:** default `inode/directory` handler, **`org.freedesktop.FileManager1`** service (ShowFolders/Items/Properties), `Super+Shift+F` and cwd-aware `Super+Alt+Shift+F`, command-plugin emblems/sharing `[LATER]`

### File chooser (same binary, portal backend)
- **Portal backend:** `org.freedesktop.impl.portal.FileChooser` registration (`.portal` file, D-Bus service, separate chooser desktop entry/app-id), preferred-backend config with GTK fallback retained
- **D-Bus contract:** OpenFile/SaveFile/SaveFiles with async request objects; honours filters, multiple, directory mode, current folder/name (including secret-variant unwrapping), choices `[LATER]`
- **“Small window” behaviour:** floating ~820×560 centred on focused monitor (parent-window positioning `[FULL]`), slim chrome, remembered size `[FULL]`, <300 ms startup, compositor float/center rule, focus return
- **Dialog behaviour:** start-folder resolution, filter dropdown, Open/Open-multi/Open-folder/Save/Save-files `[FULL]` modes, extension completion, overwrite confirmation, inline errors, Esc-cancel — all keyboard-identical to the file manager
- **Coverage `[FULL]`:** Flatpak/Snap, GTK (`GTK_USE_PORTAL=1`), first-party Qt (portal directly, never `QFileDialog`), Chromium/Electron, Firefox policy, LibreOffice; plus `archew file select` CLI for terminal scripts

## 11. Built-in utility apps — calculator, capture, clipboard — `10, 14`

### Calculator (`10`, C++/Qt Quick)
- Immediate-execution evaluator with standard precedence, chained operations after `=`, context-aware `%`, `±`, backspace, double-AC clear, division-by-zero/overflow “Error” state, locale decimal/thousands formatting, exponent notation, `-0`/precision guards (`0.1+0.2 = 0.3`)
- Full keyboard + numpad parity, floating centred single conditional-instance window, <200 ms startup, live theming/text-scaling/i18n/RTL
- Extras: history list, copy/paste results, headless `eval` CLI, inline menu calculator `[FULL]`; units/currency (libqalculate), programmer mode, memory keys `[LATER]`

### Capture & clipboard (`14`)
- **Screenshots:** one tool, modes smart/region/window/fullscreen/scroll `[LATER]`; selection as layer surface with contextual keys; save+copy by default with thumbnail notification (Open/Edit); correct mixed-scale/multi-monitor/rotated output; <150 ms overlay. Minimal path via `grim+slurp+swappy`, or own tool
- **Annotation `[FULL]`:** on-screen editor (arrow/rect/ellipse/freehand/highlight/text/blur/steps, undo/redo)
- **Screen recording:** region/fullscreen with desktop/mic/webcam audio options, `gpu-screen-recorder` with `wf-recorder` fallback, always-visible recording indicator, webcam PiP overlay with resize keys `[FULL]`, themed screencast share picker `[FULL]`
- **Colour picker, OCR, QR `[FULL]`:** magnifier colour copy, region OCR (tesseract), region QR decode (zbar)
- **Clipboard manager:** `wl-paste --watch` capture to bounded history (text JSON + image files, sweep, password-hint filtering), searchable overlay with paste/copy/delete/clear, incognito pause `[FULL]`
- **Sharing `[FULL]`:** LocalSend file/folder/clipboard/receive, transcode-for-sharing `[LATER]`
- **Emoji picker `[FULL]`:** searchable, copies **and types** into the focused app

## 12. Default apps & application ecosystem — `11`

- **Role-based defaults mechanism:** bindings/scripts name roles (`browser`, `editor`, `terminal`, `files`…); `default <role> [<choice>]` installs if needed and updates the single authoritative place (mimeapps layers, terminal list, editor state); session env via session-manager files; deliberately no session-wide `BROWSER`
- **Terminal:** foot default (Alacritty/Kitty/Ghostty supported), theme-include stubs, cwd-aware launch, restart-after-theme, tmux session launcher `[FULL]`, drop-down console
- **Editor:** `archew-launch-editor` (GUI + `--inline` terminal mode), role switching repoints all text/code MIME types, themed Neovim/Helix/VS Code configs
- **Browser:** launch-or-focus wrapper with `--private`, Chromium flags file + theme managed policy, per-browser window rules, prewarm `[LATER]`
- **Web apps `[FULL]`:** install/remove desktop entries from URL+icon, computed `StartupWMClass` for focus-reuse bindings, URL-scheme handlers
- **TUI launchers `[FULL]`:** terminal-program desktop entries (float/tile), shipped Activity Monitor/disk/containers TUIs, launch-or-focus TUIs
- **Viewers/office `[FULL]`:** image viewer, media player, PDF viewer, optional office/image-editor curated installs
- **App discovery:** desktop-file scanning/parsing, fuzzy index, hidden-entries list, directory watching, region app sets `[LATER]`, preinstalls bundle
- **Curated installers `[FULL]`:** paired `install/remove <category> <name>` for browsers, terminals, editors, fonts, themes/icons, password managers, sync, messaging, VPN, dev envs, gaming launchers — each doing package+config+theme+rules+launcher entry; passwordless installs via polkit `[FULL]`
- **Package management:** `pkg add|drop|install|remove` (fuzzy pickers), `pkg aur add` `[FULL]`, presence guards for scripts
- **CLI environment `[FULL]`:** non-overwritten user `rc` (prompt/starship, fzf, zoxide, modern ls/cat/grep aliases), tmux/lazygit/btop configs, git identity setup, standard user folders/bookmarks
- **Integrated services `[FULL]`:** password managers, cloud sync, messaging, mesh VPN with tray/file-manager emblems; remote-desktop/gaming helpers `[LATER]`

## 13. Security, diagnostics & system administration — `15`

- **Privilege & authentication:** themed in-shell polkit agent with pre-registered human-readable reasons, `sudo`-in-terminal vs `pkexec`-from-GUI rule, narrowly-scoped passwordless polkit actions (curated installs, fingerprint enrolment), gnome-keyring PAM unlock + **Secret portal** routing, ssh-agent, browser keyring binding
- **Sudo conveniences:** no-lecture/timeout/keepalive, temporary passwordless sudo with bar warning indicators and auto-revocation `[FULL]`, wheel-group setup
- **Fingerprint/FIDO2/SSH/firewall:** enrolment wizard (panel + privileged helper), PAM ordering for sudo/polkit/lock, removal flow; hardened SSH server wizard; firewall (ufw) deny-incoming policy `[FULL]`; sudoless containers `[FULL]`; passwordless login `[LATER]`
- **Reset & recovery:** `refresh <component>|config <path>` with backup+diff, `restart <component>` for ~15 stuck-able components, `reinstall configs|pkgs` (confirm-first), guided **factory reset**, emergency compositor config, login-recovery service, TTY instructions, stranded-lock handling
- **Diagnostics:** single `debug [--print]` report (versions, packages, units, config errors, journal, hardware), `debug idle`, crash notifications/log opening, hardware rollcall `[FULL]`, debug report saved to a file `[FULL]`
- **System-integration inventory:** payload placement by the setup executables (manifest-recorded) + Arch keyring refresh, systemd user units (sleep-lock, monitor recovery, migrate/boot notify, crash-watch, clock-resync, fcitx5, pairing agent, wallpaper daemon…), system units/drop-ins, pacman hooks (update guard, reload pause, splash/initramfs rebuild), polkit actions, udev rules, tmpfiles.d, sysctl.d, `/etc` overrides (`os-release`, nsswitch, faillock, Plymouth…), fontconfig, XKB fragments, NetworkManager/PipeWire configs, bootloader + mkinitcpio hooks, display manager, enabled-services list, printing (CUPS) `[FULL]`
- **Boot & login `[FULL]`:** seamless Plymouth splash-hold → themed greeter (user list, password, layout/session choice, power actions) on its own minimal compositor → UWSM session, using the Arch install's existing bootloader; autologin `[LATER]`
- **Environment/identity `[FULL]`:** branded `os-release`, sourced shell bootstrap in `.bashrc`/`profile.d`/`environment.d` (never overwritten), per-user display language/region separate from system locale

## 14. Customisation, extensions & CLI automation — `16, 18`

### Extension points (`16`) — every surface has a sample, validator, and reset command
- **Hooks:** `~/.config/archew/hooks/<event>.d/` plus optional flat file; events `post-boot`, `post-update`, `theme-set`, `font-set`, `battery-low`, `pre-refresh-pacman` `[FULL]`; `hook install` and manual run-for-testing; failures non-fatal, timeouts `[FULL]`
- **Compositor:** user Lua files (`bindings` with `o.bind/rebind/unbind`, monitors, input, looknfeel, autostart), disable-defaults kill switches, validation + reset commands
- **Shell:** `shell.json/shell.toml`, user plugins (hot-reloaded, add-by-git, clone-first-party, validate), command/QML bar widgets, menu JSONC extensions (add/override rows)
- **Look:** theme overlays/forks/git installs, per-theme user wallpapers, template overrides, icon-set and font installs, about/screensaver branding overrides
- **Apps/environment/language `[FULL]`:** web apps/TUIs, default-role changes, MIME associations, session `env.d`, `.bashrc`, Compose/layouts/input methods, language/region/timezone/weather location
- **Compatibility promises:** manifest `schemaVersion`, additive-only changes, namespaced stable IPC/menu/toggle/hook identifiers, updates never delete user extension folders

### CLI (`18`)
- **Router:** discovers executable `archew-*` files; metadata headers (`group`, `summary`, `args`, `subcommand`, `examples`, `aliases`, `requires-sudo`, `hidden`) generate help; filename-implied + primary routes; longest-prefix dispatch, `--help/--json` interception, group help, “Did you mean…” suggestions (`127`), lazy header scanning, sudo re-exec, Bash completion, `commands [--all|--json|--markdown|--check]`
- **Conventions:** idempotent, `--help` never executes, `-q`/`--json` modes, exit codes `0/1/2/75/127`, `shellcheck`-clean Bash, stdlib Python helpers
- **CORE command groups:** `commands`, `version`, `theme`, `font`, `icons`, `toggle` (+15 named toggles), `hyprland` (windows/workspaces/monitors/toggles/session), `shell`, `menu`, `bar`, `launcher`, `plugin`, `system`, `notification`, `osd`, `reminder`, `capture`, `clipboard`, `file`, `audio`, `network`, `dns`, `bluetooth`, `powerprofiles`, `battery`, `brightness`, `display`, `device`, `input`, `language`, `locale`, `region`, `monitor`, `weather`, `tray`, `hook`, `refresh`, `restart`, `migrate`, `update` (+ subcommands), `backup`, `pkg`, `kernel`, `setup` (keyboard/git/hostname/security…), `sudo`, `debug`, `default`, `launch`, `cmd`, `hw-*` predicates
- **`[FULL]` additions:** `install/remove` curated catalogue, `webapp`, `tui`, `hibernation`, `share`, `drive`, `provision`, `done`, `state`, `apply`, `boot`, `branding`, `reinstall`/factory-reset, `crash`, `upload log`, speed tests/transcode `[LATER]`
- **Developer tools `[FULL]`:** `dev link|status|ui-preview|notification-demo|theme-preview|benchmark cli/theme-switcher|font|setup test|add-migration`, and the `look` offscreen-render harness
- **Menu ↔ CLI consistency:** every menu action/`when:`/`checked:` command must exist (`commands --check` in the local test script); every CORE command reachable from menu or keybinding

## 15. Language, accessibility, onboarding, branding & docs — `17`

- **i18n framework:** no hard-coded strings (`qsTr()`/`tr()`, whole-string `%1` formatting, CLDR plurals); flat JSON catalogs with language→base→English fallback; shell `Translations`/`I18n` APIs and shared `Translator` for first-party apps; **live language switching** without restart; locale-correct numbers/dates; region formats separate from language; full **RTL mirroring**; extraction/sync pipeline with local test-script checks (missing/extra keys, placeholder and plural validation); English-only first setup, translations `[FULL]`
- **Accessibility:** unified text-size 9–20 across shell/apps/terminals/GTK/Qt without clipping, reduce-motion toggle, complete keyboard operability with visible cursors, contrast rules and non-colour-only state cues, visual equivalents for audio alerts `[FULL]`, screen-reader support explicitly deferred `[LATER]`, input-comfort toggles
- **Onboarding:** welcome notifications, first-login cheat-sheet overlay, interactive setup wizards (keyboard, IME `[FULL]`, language, region, timezone, git, hostname, security `[FULL]`), one-time-step markers (`done check|mark|ensure`), Learn menu, contextual tips `[LATER]`
- **Branding:** name/slug, SVG+PNG+ASCII logo, icon-font glyph, About screen with hardware summary, replaceable about/screensaver imagery, splash colours, `os-release` identity, terminal banner `[FULL]`
- **Documentation:** user docs (README/screenshots, install guide, generated keybinding reference, theming/plugin/hooks guides, troubleshooting, in-desktop manual, self-documenting CLI help, man pages/website `[LATER]`) and contributor docs (`AGENTS.md`, shell/theming/menu/plugin/app-building/migration guides), with freshness checks

## 16. Quality engineering & versioning — `19`

- **Test pyramid:** unit (QML JS models, Lua helpers vs stub API, scripts, C++ backends, calculator evaluator, portal parsing) → config validity (Hyprland loads clean, no binding collisions, manifests valid, every menu command exists, shortcuts match IPC, themes/templates render, migrations idempotent) → offscreen UI tests with fake backends failing on any QML warning → visual golden-image comparison `[FULL]` → live-session integration on the host (drive menu/panels/notifications/lock/portal via IPC/`hyprctl`, watch the journal) → setup re-run on the host (`setup verify`)
- **Lint/format:** `qmllint`/`qmlformat`, `shellcheck`/`shfmt`, `luacheck` + Lua LS, JSON/JSONC schema validation, `editorconfig`, spell-check, license headers; pre-commit hooks
- **Local test runs:** fast pass (lint → unit + config validity → offscreen UI) before every reload → apply pass (build apps, refresh payload with the setup executables, `hyprctl reload`, shell restart, journal check) → live-session pass before calling a change done; nothing is uploaded anywhere
- **Performance budgets:** keybind→panel <100 ms (menu ≈30 ms), shell first frame <1 s, CLI help <100 ms, calculator <200 ms, chooser <300 ms, theme switch <1 s, idle CPU ≈0; benchmarks with regression thresholds `[FULL]`
- **Developer environment:** `dev link/unlink` against a checkout (setup symlink), live reload workflow (edit → reload → `configerrors`/journal check, TTY recovery), UI gallery, notification demo, theme preview, `look` harness
- **Manual QA passes:** fresh install, every-theme (dark/light), scale 9/12/20 + mixed-DPI, language/RTL/long-word, full keyboard pass on US/non-QWERTY/non-Latin layouts, robustness (suspend ×20, lock stress, 100 notifications, hotplug, shell kill, offline, low battery), update-from-previous-version
- **Versioning:** semver in the `version` file, CHANGELOG entry per version in the checkout, versioned payload tarball when one is made, migration-per-breaking-change discipline, deprecation policy; updating = re-run the setup executables from the new payload + migrations

---

**In one sentence:** it is a complete keyboard-first Arch desktop — Hyprland + a Quickshell shell (bar/launcher/menu/panels/notifications/lock) + live theming + native file manager/portal picker + calculator/capture/clipboard tools + curated default apps — wrapped in setup executables that place it all on a newly installed Arch, an updater with file backups and migrations, a security layer, a self-documenting CLI, plugin/hook extension system, i18n/accessibility support, and a local test + live-host QA pipeline.