# 21 — Implementation approach: shallow to deep, every feature by stage

Build in stage order. Each stage ends installed on the live host and verified there; do not
start a stage until the previous stage's exit check passes. Every stage is a complete build —
stopping after any stage leaves a usable setup, and later stages only deepen it.

Tracker IDs (`20` §2, A01–A72) are cited per feature group so coverage can be checked. A
feature split across stages is listed at every stage that builds a part of it; the stage that
completes it says so. Detailed requirements stay in `02`–`19`.

## Standing rules for every stage

- Place files with the setup executables; back up anything overwritten; keep the previous
  payload so the stage can be reverted by re-running the setup from it (`02` §3, `15` §4).
- Test live on the host after each change (`19` §3): local test script green, then
  `hyprctl reload` + `hyprctl configerrors` clean, shell restart clean, journal clean.
  Broken config is recovered from TTY/emergency config, then fixed.
- Keep the working fallback until its replacement passes its exit check.
- No hard-coded user-visible strings, colours, spacing or radii anywhere — tokens and
  translation calls from the start, even though the framework lands in Stage 7 (`17`).
- Mark finished tracker rows `[x]` in `20` as each stage lands.

---

## Stage 1 — A bootable desktop (surface)

*Skeleton, setup spine, session, compositor basics. Until now: nothing graphical at all.*

### Build

- **Decisions & skeleton:** name Archew, slug `archew`, used everywhere; source layout (`01` §4); pinned
  versions (Hyprland Lua, Quickshell, Qt); payload layout (checkout/tarball); `AGENTS.md`;
  `dev link` stub [A70, A71]
- **Setup spine:** `archew` router (`commands`, `version`, `--help`, completion, header
  metadata, exit codes); setup executables `setup install|verify|remove` placing a stub
  payload (`/usr/share/archew/`, `/usr/bin` links, `payload.manifest`); core package lists
  (base, compositor/session, portals, foot) installed via pacman; every file written outside
  the checkout backed up first; lint + one local test entry point (`bin/test`) [A70, A71, A72]
- **Session:** `wayland-sessions/archew.desktop`; UWSM session start with environment
  propagation; session env files (`TERMINAL`/`EDITOR` roles); existing bootloader and display
  manager from the Arch install left in place [A01, A63]
- **Hyprland skeleton:** Lua bootstrap (`package.path`, reload-safe module clearing, `.luarc.json`,
  kill-switch flags); `o.*` helpers (`bind/rebind/unbind`, `window`, launch helpers);
  module split (bootstrap, paths, helpers, looknfeel, monitors, input, autostart, env);
  user files in `~/.config/hypr/` loaded last [A02, A65]
- **Look & feel defaults:** gaps, borders, rounding, blur/shadow defaults, group bar,
  cursor/misc options; named animation curves and their durations [A04, A05]
- **Monitors (basic):** preferred-mode default rule, `GDK_SCALE` handling, one monitor
  assumed; night-light-ready env hooks noted, not built [A09]
- **Input (basic):** keyboard layout detection (console/chosen layouts, non-Latin prepends
  `us`), touchpad defaults, Compose key, NumLock memory, top-row mode default, output/Env for GTK/Qt/Electron;
  `hw-*` predicate framework with the first predicates (laptop, GPU vendor, software-rendering
  fallback) [A10, A72]
- **Keymap (minimal):** modifier grammar (`Super` / `Super+Shift` / `Super+Ctrl` / `Super+Alt`);
  terminal, close window, focus/swap directions, workspaces 1–10, floating toggle, logout;
  keycode-bound digit keys [A06]
- **Default apps (basic):** `foot` terminal via `xdg-terminal-exec`; editor role stub
  (Neovim in terminal); role names used by bindings, resolved by a launcher command [A37, A38]
- **Window rules (generic):** float/centre rules for dialogs, PiP, and own surfaces; titlebar
  none; scratchpad and drop-down console window rules reserved [A08]
- **Toggle-state mechanism:** drop-in files under `~/.local/state/archew/toggles/hypr/` loaded
  last; `toggle <name>` writes the file and reloads; animations toggle wired through it [A05, A11]
- **Reload safety:** auto-reload validation (`hyprctl configerrors` after every scripted
  edit), atomic-write guard, emergency/fallback config reachable from login screen/TTY,
  `refresh hyprland` resetting user files with backup [A03, A60]
- **System files placed this stage:** session desktop entry, UWSM env files, `/etc/archew/`
  choice records [A62, A63]

### Done when

Login → `Super+Enter` opens foot; windows tile, workspaces switch, close/float work; zero
config errors; a deliberately broken user config is recovered from TTY without losing the
session; `setup verify` passes and `setup remove` undoes the stub install.

**Stop here:** a working tiling desktop driven from the terminal.

---

## Stage 2 — The shell face

*One long-lived Quickshell process: bar, launcher, menus. The desktop becomes navigable.*

### Build

- **Shell host:** `ShellRoot` single instance (re-launch focuses the running one); startup,
  restart and shutdown covers; host services injected by property; crash → automatic restart
  under cover; shell finds its Wayland display from TTY/SSH [A15]
- **Plugin system:** `manifest.json` per plugin (id, kinds bar/bar-widget/panel/overlay/menu/
  service, `keepLoaded`, entry points, widget option schemas); first-party + user discovery;
  scoped per-plugin APIs revoked on disable; enable/disable live; clone-to-user-folder [A15]
- **IPC:** first-live-handler registry, declared-functions-only; `archew-shell [-q] <target><method>` client with `qs ipc` fallback; shell targets (`ping`, `summon`, `toggle`,
  `togglePanelAt`, config/bar/theme/background helpers) [A15, A70]
- **Settings:** versioned `shell.json` (idle, bar position/background/layout, plugins) +
  `shell.toml` (font base-size); file-watched hot reload; single validated, atomic,
  backed-up mutation path; **no dock subtree anywhere** [A16, A22]
- **Tokens & UI kit:** `Color` singleton (per-surface roles + alpha companions for bar,
  popups, tooltips, notifications, menu, polkit, lock, image-picker); `Style` singleton
  (font scale, spacing scale, control metrics, bar metrics, compositor-derived radius/gaps,
  `reduceMotion`/`duration()`); shared components (`BarWidget`, `WidgetButton`, `PopupCard`,
  `KeyboardPanel`, `Panel`/`PanelController`, `PanelSlider`, `PopupMenuRow`, `OverlayWindow`,
  `Toggle/Switch`, dropdowns, filter/text/number fields, `ConfirmDialog`, `SizedImage`,
  `BackgroundMedia`, borders); dev gallery; `look` offscreen render harness [A17, A71]
- **Motion:** ease-out only, <300 ms, exits shorter than entrances, heavy-use surfaces
  unanimated, global reduce-motion switch [A17]
- **Bar:** one per monitor, layer-shell exclusive zone; position top/bottom/left/right;
  background clear/glassy/opaque; sections `left · centerBegin · center · centerEnd · right ·
  tray`; widgets: menu button, workspaces (layout + occupied marks), clock (12/24h, seconds
  variants), keyboard-layout, media, indicators, system-update placeholder, tray drawer
  skeleton, spacers; shared tooltip + one-popup coordinator; auto-hide behind fullscreen;
  bar commands (`position|background|move|put|set|get|reset|use`); direct manipulation
  (drag bar to another edge, double-click cycles background, drag-to-reorder/move widgets)
  `[FULL]` [A18, A19]
- **Indicators (framework):** stay-awake, do-not-disturb, night-light, recording, reminder,
  passwordless-sudo states render in the bar; each lights up when its feature lands [A19]
- **App launcher:** standalone searchable launcher + menu entry; fuzzy search (name, generic
  name, keywords, exec, aliases); Enter launches best match or focuses the running app;
  app library watching XDG dirs, hidden-entries list, icon-theme resolution; all-apps grid
  view [A21]
- **Command menu:** JSONC route engine (user extensions override by id, both files watched);
  row schema `when/checked/disabled/alt/aliases`; batched condition evaluation; type-to-filter
  keyboard navigation; dynamic providers (apps, fonts, kernels, languages, themes);
  `select`/`input` dmenu modes; root routes: Apps, Appearance, Trigger, Setup, Learn, System
  (full map completed in Stage 6) [A20]
- **System menu & confirm dialog:** lock, suspend, hibernate (if available), logout, reboot,
  reboot-to-firmware, shutdown, About, screensaver; destructive rows confirm first [A26]
- **Keybindings (full):** complete default keymap — windows (focus/swap/resize steps, drag
  move/resize, Alt+Tab cycling, transparency/gaps/aspect toggles), workspaces 1–10 + next/prev/
  former + silent move, scratchpad, drop-down console, grouping/tabbed windows, pop-out+pin,
  save/restore width, square aspect, single-square; apps group (terminal, browser placeholder
  role, editor, files role); menu/appearance group; media/hardware key bindings reserved for
  Stage 3 actions; binding action kinds (`{launch}`, `{default role}`, `{menu}`, `{panel}`,
  `{panel_at}`, `{ipc}`, `{audio}`, `{brightness}`); contextual bindings for named layers [A06]
- **Global-shortcut fast path:** shell-registered shortcuts so hot keys spawn no process;
  shared shortcut data file between compositor and shell; `archew-shell` fallback [A06]
- **Universal clipboard keys:** `Super+C/X/V/A` → `Ctrl+C/X/V/A` (or `Ctrl+Shift+…` in
  terminals), timed key-state send [A07]
- **Cheat sheet & keybindings menu:** searchable keybindings (`Super+K`,
  `menu keybindings --print`), first-run cheat-sheet overlay; per-panel `?` help reserved [A68]
- **Look-and-feel user commands:** corners (`theme|sharp|rounded`), transparency
  (`opaque|transparent|glassy`), gaps toggle, animations toggle, workspace layout
  (`tiling|floating|scrolling` reserved→tiling), exposed in menu + toggles [A04, A11]
- **Shell user overrides:** user `shell.json`/`shell.toml` layering, user menu JSONC
  extensions, user bar modules/scripts directories watched live [A65]
- **Keyboard-only foundation:** every surface keyboard-navigable with visible cursor focus;
  reduce-motion token honoured; no surface requires the mouse [A67]
- **Dev/benchmark tooling:** `dev link|unlink|status`, `dev ui-preview`, `dev theme-preview`
  stub, `dev benchmark cli|theme-switcher`, offscreen UI tests failing on any QML warning [A71]

### Done when

Every navigation/menu/launcher key in `04` works; launcher finds and focuses apps; bar widget
and panel open from a keybinding in < 100 ms with no process spawned; plugin enable/disable
works live; killing and restarting the shell returns to a clean bar under the restart cover.

**Stop here:** a navigable desktop — bar, launcher, menus, cheat sheet — without a terminal.

---

## Stage 3 — Daily essentials

*Theme engine reaches every app; notifications, lock, hardware control, capture.*

### Build

- **Theme system v1:** theme folder = `colors.toml` (mode, accent/selection/muted,
  background/foreground groups, 16 colours) + 2–4 wallpapers + optional `shell.toml`;
  contrast validation (foreground ≥7:1, accent/colours ≥3:1); `{{ token }}` templates with
  modifiers (`_strip`, `_rgb`, gradients) rendered atomically into `current/theme/`;
  staged apply pipeline; `theme set|list|current|default|available|refresh|bg next|bg set|
  bg install|color` commands; ≥1 dark + ≥1 light stock theme [A27]
- **Live propagation:** shell `Color`/`Style` singletons from tokens; Hyprland borders +
  generated `hyprland.lua`; terminal config includes (foot, Alacritty, Kitty, Ghostty);
  btop; Neovim (+ Helix/VS Code `FULL`); Qt colour scheme + platform theme; GTK gsettings;
  Settings-portal `color-scheme` + `text-scaling-factor`; tmux/gum; browser theme/policy;
  fcitx5 theme; themed screencast share-picker CSS;
  theme switch end-to-end < 1 s without logout [A28, A04]
- **Wallpapers/background:** shell-drawn background with cross-fade, background switcher
  overlay, thumbnail cache, per-user wallpapers per theme [A29]
- **Fonts:** default Nerd Font + Noto fallback chain (Sans/Serif/emoji/CJK), shipped
  fontconfig defaults, `font list|current|set|cjk` [A30]
- **Defaults mechanism (complete):** role resolution (`terminal`, `browser`, `editor`,
  `files`, viewers) to a single authoritative place (mimeapps layers incl. `archew-mimeapps.list`,
  terminal list, editor state, session env); `default <role> [<choice>]` installs if needed;
  launch-or-focus wrappers (`launch terminal|browser|editor|files|tui|or-focus…`) [A37]
- **App support sets:** terminals (foot default; Alacritty/Kitty/Ghostty themed, cwd-aware
  launch, restart-after-theme), editors (`archew-launch-editor` GUI + `--inline`, themed
  Neovim/Helix/VS Code configs, role switch repoints text/code MIME), browser (launch-or-focus
  with `--private`, Chromium flags file + managed theme policy, per-browser window rules),
  viewers (image, media, PDF) [A38, A40]
- **Window rules (per family):** browsers, terminals, password managers, remote desktop,
  games, editors, PiP, captive portals, own chooser/shell surfaces; tag-based rules
  (`terminal`, `transparent`, `pop`) [A08]
- **Notifications:** `org.freedesktop.Notifications` server in the shell (hint semantics,
  `replaces_id`, critical never times out); stacked toasts with grouping, countdown/progress,
  inline actions; history file surviving restart; silencing/DND with durations, per-app mute;
  keyboard dismiss/act/history; crash-capture notifications (full diagnostics in Stage 5);
  `notification send|dismiss|wait|time|battery|weather`;
  plain-text/whitelist rendering, size-limited local images, validated actions [A43]
- **Lock & idle:** `ext-session-lock-v1` per monitor (blurred wallpaper + clock),
  PAM password service, `keepLoaded` so reloads cannot expose the desktop, stranded-lock
  detection/recovery; idle chain screensaver → lock → DPMS → suspend with stay-awake and
  app inhibitor (`ext-idle-notify-v1`) support; `debug idle` explanation; lock on lid close,
  clamshell mode; suspend/resume restore hooks (monitors; fingerprint/backlight/FUSE in
  Stage 5); encrypted-swap-gated hibernation check [A44, A45, A46]
- **Hardware panels:** Audio (PipeWire/WirePlumber devices, per-app mixer, output switching,
  `Shift+Mute`, mic mute, hotplug fallback), Media (MPRIS now-playing widget + cover art,
  player switching, idle-inhibit respect), Network (Wi-Fi scan/connect/forget/password,
  Ethernet, airplane mode, band, captive-portal browser, QR sharing, VPN list/toggle, DNS
  picker DHCP/Cloudflare/Google/Custom), Bluetooth (scan/pair/connect/trust/forget, privacy
  defaults, pairing agent), Power (UPower stats, per-source power profiles, battery widget
  auto-hide, low-battery hooks/escalation), Display (brightness via shell keys fast path,
  DDC/CI external displays, keyboard backlight, night-light toggle/schedule, text-size
  control, zoom keys), Tray (StatusNotifierItem host, hover drawer, tooltips/context menus,
  per-item hide/show); Drives (UDisks2 automount with notifications, encrypted-drive keyfile
  unlock, disk-password change, disk-usage viewer); camera/mic in-use indicators, relay/
  effects privacy guard `[LATER]`; `hw-*` predicates extended (vendor/model, hybrid GPU,
  touchpad, touchscreen, fingerprint, webcam) [A23, A48, A49, A50]
- **Monitors (complete):** saved per-physical-monitor settings winning over config, hotplug
  recovery, mirror/extend presets, internal-display on/off/mirror, clamshell, per-monitor
  workspace slots, monitor panel (`scaling|resolution|rotate`, identity/focused/clamshell/
  persist commands) [A09]
- **Input (complete):** layout widget + cycling, touchpad/touchscreen/top-row (`mediakeys|
  fnkeys`)/haptics toggles, fcitx5 status/cycle/configure, custom XKB symbols, gestures (3/4-finger)
  wired to Stage 2 actions [A10, A14]
- **OSD:** volume/brightness + state-change overlay (mute, mic, backlight, night light,
  stay-awake, layout); non-stacking, suppressible, never focus-stealing, never on lock
  screen unless action was `locked` [A26]
- **Capture & clipboard (core):** one screenshot tool — smart/region/window/fullscreen,
  layer-surface selection with contextual keys, save+copy with thumbnail notification
  (Open/Edit), correct mixed-scale/multi-monitor/rotated output, <150 ms overlay;
  clipboard manager (`wl-paste --watch`, bounded text+image history, sweep, password-hint
  filtering, searchable overlay paste/copy/delete/clear, incognito pause) [A51, A54]
- **Privilege & secrets (basic):** themed in-shell polkit agent with pre-registered reasons
  (`pkexec` from GUI, `sudo` in terminal rule); gnome-keyring PAM unlock + Secret-portal
  routing + default keyring at first login; `ssh-agent` via keyring or dedicated agent;
  browser keyring binding [A56]
- **Package guards:** `pkg present|missing` for scripts; pacman lists for the Stage 3 layers
  (portals incl. share picker, PipeWire stack, NetworkManager/BlueZ/UPower, capture tools,
  fonts, toolkits) [A41, A62]

### Done when

`theme set` recolours bar, panels, terminal, editor and borders live; notifications arrive,
group, silence and are keyboard-controlled; lock/unlock, idle→lock→DPMS and lid-close work;
every panel key works by keyboard; screenshots and clipboard history work; a full day is
doable keyboard-only (system file picker/calculator still in use).

**Stop here:** a complete daily desktop.

---

## Stage 4 — Own apps and the full setup path

*Reproducible install from a fresh Arch; native file manager/picker and calculator.*

### Build

- **Setup executables (complete):** preflight (Arch/root/network/disk/display-manager/secure-boot
  checks, choices recorded in `/etc/archew/`); Stage 1 system — Arch keyring refresh, payload
  system files (below) backed up first, browser preferences/policy, lockout limits, lock PAM
  service, SSH hardening bits, locale/language/region, services enabled (NetworkManager,
  resolved, power-profiles-daemon, Bluetooth, printing, OOM, display manager, firewall),
  `NetworkManager-wait-online` masked; hardware stage (leaves below); login stage (display
  manager/greeter configured + enabled); post-install (udev rules, permissions); Stage 2 user
  provisioning (folders/bookmarks, default theme, browser setup, Compose, language/region,
  input method, keyring, launcher entries, MIME defaults, migrations stamped, marker);
  Stage 3 first-login (user units started, splash colours, welcome notifications, offline
  Wi-Fi prompt, one-time markers); optional user creation `useradd -m -G wheel` [A72, A58, A62, A63]
- **Payload placement (all of it):** `/usr/share/archew/` tree, `/usr/bin` commands + app
  binaries, `wayland-sessions` + application entries, systemd user/system units and drop-ins,
  polkit actions, udev rules, tmpfiles.d, sysctl.d, `/etc` overrides (branded `os-release`,
  `nsswitch`, faillock, CUPS config, default `.bashrc`), fontconfig, XKB fragments,
  NetworkManager/PipeWire configs, kernel-cmdline/mkinitcpio pieces into the existing
  bootloader setup, CUPS printing; `payload.manifest` records every placed file; full pacman
  lists per layer incl. optional/hardware list [A62, A63, A69]
- **Hardware leaves (this machine):** predicate-matched idempotent leaves — NVIDIA
  (proprietary/open, GSP), hybrid GPU laptops, AMD, Intel, software-rendering fallback,
  lid + internal-display recovery, Bluetooth/wireless chip quirks, speaker tuning/EQ hooks,
  firmware packages; leaf manifest; `hw match` / health rollcall lister [A72, A09, A10]
- **File manager:** C++/Qt Quick single binary; columns/tree/grid views (`Ctrl+1/2/3`),
  per-folder remembered view, full keyboard model (arrows/Enter, History, `Ctrl+L` with
  completion, type-to-filter, `/` recursive search, `?` help); sidebar (Home, pinned,
  Recents, Trash, drives, network places); hidden-file toggle, sorting; single/multi select,
  copy/cut/paste, rename, new folder/file, duplicate, Trash/restore/empty, permanent delete,
  open-with, properties, open-terminal-here, archives browse/extract/create, drag-and-drop;
  Space quick-look (image, text/Markdown, audio, video/PDF previews); async operations with
  progress/cancel surviving window close, symlink-aware, unicode/space/newline-safe names,
  virtualized large folders, thumbnail worker pool + disk cache; confirmations with safe
  defaults, in-window errors; default `inode/directory` handler; `org.freedesktop.FileManager1`
  (ShowFolders/Items/Properties); `Super+Shift+F` + cwd variant; `archew file select` CLI [A32]
- **File chooser (portal):** same binary in chooser mode registering
  `org.freedesktop.impl.portal.FileChooser`; OpenFile/SaveFile/SaveFiles with async request
  objects, filters, multiple, directory mode, current folder/name (secret-variant unwrapping),
  `choices`; preferred-backend config in portals conf with GTK fallback retained; small
  floating window (~820×560, centred on focused monitor, parent positioning, slim chrome,
  remembered size, <300 ms, focus return); start-folder resolution, filter dropdown,
  Open/Open-multi/Open-folder/Save/Save-files modes, extension completion, overwrite
  confirmation, inline errors, Esc-cancel; coverage: Flatpak/Snap, GTK portal, own Qt (portal
  directly, never `QFileDialog`), Chromium/Electron, Firefox policy, LibreOffice [A33]
- **Calculator:** C++/Qt Quick single binary; immediate-execution evaluator with precedence,
  chained ops after `=`, context `%`, `±`, backspace, double-AC, div-by-zero/overflow "Error",
  locale decimal/thousands, exponent notation, `-0`/precision guards; full keyboard + numpad
  parity; floating centred single conditional-instance window, <200 ms, live theming/
  text-scaling; built by CMake, binary copied in by the setup executables [A35]
- **CLI environment seeds:** non-overwritten user `rc` (prompt/starship, fzf, zoxide, modern
  ls/cat/grep aliases), tmux/btop configs placed by provisioning (wizards in Stage 6) [A42]
- **Live-host setup checks:** after placement — greeter → login → bar → menu → terminal/
  picker/calculator all usable, then reboot and repeat; `setup verify` green [A71, A72]

### Done when

One command turns a newly installed Arch on this machine into Archew; re-running changes no
user-customised file; browser, GTK, Qt and LibreOffice pickers all open the own small window;
calculator opens from its keybinding.

**Stop here:** the whole setup reproducible from scratch, with own picker and calculator.

---

## Stage 5 — Hardening underneath

*Safe updates, recovery, security depth, diagnostics.*

### Build

- **Update pipeline:** `archew update` as the only update path (lock, sudo keepalive, free-space
  check, cache prune, backups, stay-awake inhibitor, Arch keyring refresh, payload refresh via
  setup executables, migrations, orphan removal, service restarts, boot/splash rebuild, hook,
  reboot offer); raw `pacman -Syu` blocked by pre-transaction hook (decision recorded in `20`);
  update-available bar indicator (background timer check, click runs update in floating
  terminal); AUR-helper packages after system packages; fwupd firmware updates; kernel
  `get|list|set`; pacman hooks (update guard, reload pause/resume during transactions,
  splash/initramfs rebuilds, passwordless-sudo revocation on payload removal) [A57]
- **Migrations:** timestamped one-shot scripts, run-once markers in `~/.local/state/archew/`,
  numeric order, `bash -euo pipefail`, tempfail (75) defers; fresh installs stamp all markers;
  pending-migration critical notification opening a floating terminal; `dev add-migration` [A58]
- **Backups & rollback (complete):** timestamped backup sets + manifest for every replaced
  file (config and `/etc`); `backup create|list|restore <id>` with diff before overwrite;
  previous payload kept locally for revert-by-re-setup; retention pruning on update [A59]
- **Reset & recovery:** `refresh <component>|config <path>` with backup+diff; `restart <component>` for ~15 stuck-able components; `reinstall files|configs` confirm-first;
  guided factory reset with finish-at-next-boot step; emergency compositor config from login
  screen; login-recovery service after suspend problems; TTY instructions documented;
  stranded-lock handling stress-tested (kill shell while locked → still locked) [A60, A44]
- **Diagnostics:** `debug [--no-sudo|--print]` single report (versions, package state, units,
  config errors, journal excerpts, hardware summary) + saved-to-file variant; `debug idle`;
  crash notifications with log opening and mute/watch; hardware rollcall health check
  (present/broken/absent) [A61]
- **Security depth:** passwordless polkit actions for curated installs and fingerprint
  enrolment; sudo conveniences (no-lecture, timeout, keepalive, temporary passwordless sudo
  with bar warnings + auto-revocation at boot/removal, wheel sudoers); fingerprint enrolment
  wizard (panel + streaming helper), PAM ordering for sudo/polkit/lock, verify/removal flow;
  hardened SSH server + authorised-key wizard; firewall wizard (deny incoming, explicit
  allowances); sudoless container group policy; relaxed faillock; passwordless login
  (explicit consent + warning indicator) `[LATER]`; FIDO2 `[LATER]` [A56]
- **Boot & login (smooth):** Plymouth splash-hold through greeter to desktop with one palette;
  greeter = display-manager config from Stage 4 plus login-recovery path; session env and
  `wayland-sessions` entry completed [A63]
- **Environment & identity:** branded `os-release`; default `.bashrc` sourcing Archew bootstrap
  (never overwritten), `/etc/profile.d`, `environment.d`; per-user display language/region
  separate from system locale (`language`, `locale generate|session`, `region formats`) [A62, A66]
- **Power edges:** charge limit (`battery limit on|off|once|toggle|status`), hybrid-GPU
  switching commands/toggle, low-battery hooks/escalation completion, hibernation setup/
  removal/availability checks on encrypted swap [A50, A46]
- **System-integration completion:** sleep hooks (lock, monitor restore, fingerprint restart,
  keyboard backlight, FUSE unmount), memory/OOM drop-ins, clock-resync timer, crash-watch,
  migrate/boot notify units, wallpaper daemon unit, udev tuning rules (I/O scheduler, NVMe
  power, per-hardware rules), tmpfiles/sysctl tuning — the full `15` §7 inventory placed and
  enabled [A62]

### Done when

Refreshing from the previous version applies all migrations, keeps every user config file and
leaves a working desktop; backups restore cleanly; `debug --print` runs without sudo prompts;
factory reset returns to a freshly set-up state with confirmation at every step.

**Stop here:** a setup that is safe to update and recoverable when it breaks.

---

## Stage 6 — Customisation depth

*Everything optional that makes it yours; CLI completeness.*

### Build

- **Capture extras:** screen recording (region/fullscreen, desktop/mic/webcam audio,
  always-visible recording indicator, webcam PiP overlay with resize keys, themed screencast
  share picker); annotation editor (arrow/rect/ellipse/freehand/highlight/text/blur/steps,
  undo/redo); colour picker with magnifier; region OCR (tesseract, language data) and QR
  decode (zbar); scroll capture `[LATER]` [A51, A52, A53]
- **Sharing & emoji:** LocalSend-style share clipboard/file/folder/receive; emoji picker
  (searchable, copies and types into the focused app) [A55, A25]
- **Calculator extras:** history list, copy/paste results, headless `eval` CLI, inline menu
  calculator [A36]
- **Icon sets:** separate sets, SVG-template sets recoloured from the palette;
  `icons list|current|set|install|update|remove|preview|switcher` [A30]
- **Full menu map:** all root routes completed — Appearance (theme/background/font/icons, bar,
  windows, workspace layout, animations, branding), Trigger (toggles, emoji, clipboard,
  capture, share, hardware, tests, reminders plumbing), Setup (defaults, plugins, security,
  config, keyboard, region, network, git), Install, Remove, Update, Learn — every row's
  `action:`/`when:`/`checked:` a working command, verified by the consistency test [A20]
- **Curated installers:** paired `install/remove <category> <name>` (browsers, terminals,
  editors, fonts, themes/icons, password managers, sync, messaging, VPN, dev environments,
  gaming launchers, services, AUR helper, preinstalls, region app sets `[LATER]`) — each does package + config seed +
  theme + window rules + launcher entry; passwordless via polkit actions [A41]
- **Web apps & TUIs:** webapp install/remove/remove-all, computed `StartupWMClass`
  focus-reuse, URL-scheme handlers; TUI launchers (float/tile desktop entries, shipped
  Activity Monitor/disk/containers TUIs, launch-or-focus) [A39]
- **Integrated services:** password managers, cloud sync, messaging, mesh VPN with tray/file-
  manager emblems; remote-desktop and gaming helpers [A41]
- **Package & system commands (complete):** `pkg add|drop|install|remove|present|missing|
  add-curated` fuzzy pickers, `pkg aur add|install`; `drive automount|info|password|select|
  unlock`; `disk/network speedtest`, `transcode` `[LATER]`; setup wizards for git identity,
  hostname, and the Stage 5 security flows' menu entries [A41, A42]
- **Hooks:** `~/.config/archew/hooks/<event>.d/` + flat file; events `post-boot`, `post-update`,
  `theme-set`, `font-set`, `battery-low`, `pre-refresh-pacman`; `hook install`, manual run;
  samples shipped (`*.sample`); failures non-fatal, timeouts [A64]
- **User overrides (complete):** compositor files + disable-defaults kill switches; shell
  settings; menu extensions; look (theme overlays/forks/git installs with executable-content
  stripping, per-theme user wallpapers, template overrides, icon/font installs); apps (web
  apps/TUIs, default-role changes, MIME, `env.d`, `.bashrc`, Compose/layouts/input methods);
  validation + reset commands for each surface; samples for all of them [A65]
- **Plugins & custom widgets (complete):** user plugin add-by-git/clone-first-party/validate/
  catalog; command modules (text / Waybar-style JSON) and QML bar widgets; custom widget
  scripts directory; compatibility promises (manifest `schemaVersion`, additive-only changes,
  stable namespaced IPC/menu/toggle/hook ids; updates never delete user extension folders) [A18, A65]
- **CLI completeness:** every `[CORE]` command group of `18` implemented (`theme` full
  subcommand set incl. `install|update|remove|extras`, `hyprland` full window/monitor set,
  `bar`/`plugin`/`system`/`notification`/`capture`/`clipboard`/`audio`/`network`/`bluetooth`/
  `powerprofiles`/`battery`/`brightness`/`display`/`device`/`input`/`language`/`locale`/
  `region`/`monitor`/`hook`/`refresh`/`restart`/`migrate`/`update`/`backup`/`setup`/`sudo`/
  `debug`/`default`/`launch`/`cmd`/`hw-*`); `commands --check` in the local test script;
  developer tools (`dev link|unlink|status`, `dev ui-preview`, `dev notification-demo`,
  `dev theme-preview`, `dev benchmark cli|theme-switcher`, `dev font`, `dev setup test`,
  `dev add-migration`, `look app|panel|bar-widget|theme`) [A70, A71]

### Done when

Every menu action is a working command; rules, themes, plugins, hooks, widgets and default
roles changed by the user survive update + reboot; recording/OCR/QR/emoji/sharing work by
keyboard.

**Stop here:** fully personalised — nothing left that forces the stock choice.

---

## Stage 7 — Polish and access

*Everything `[FULL]`/`[LATER]` that remains: access, language, optional modes.*

### Build

- **i18n framework:** no hard-coded strings (`qsTr()`/`tr()`, whole-string `%1`, CLDR
  plurals); flat JSON catalogs with language→base→English fallback; shell `Translations`/`I18n`
  APIs + shared `Translator` for first-party apps; live language switching without restart;
  locale-correct numbers/dates; region formats separate from language; full RTL mirroring;
  extraction/sync pipeline with test-script checks (missing/extra keys, placeholder/plural
  validation); English first, translations as catalogs land [A66, A67]
- **Input methods (complete):** fcitx5 CJK setup wizard, glyph-form handling in fontconfig,
  input-method configure flows [A14]
- **Accessibility (complete):** unified text-size 9–20 across shell/apps/terminals/GTK/Qt
  without clipping; reduce-motion everywhere; contrast rules and non-colour-only state cues;
  visual equivalents for audio alerts; complete keyboard operability audit [A67]
- **Onboarding:** welcome notifications, first-login cheat-sheet overlay wired to first-run
  markers, interactive wizards (keyboard, IME, language, region, timezone, git, hostname,
  security), one-time-step markers (`done check|mark|ensure`, `show done`), Learn menu,
  contextual tips [A68]
- **Branding & docs:** name/slug identity finalised, SVG+PNG+ASCII logo, icon-font glyph,
  About screen with hardware summary, replaceable about/screensaver imagery, splash colours/
  icon, terminal banner; user docs (README/screenshots, install guide, generated keybinding
  reference, theming/plugin/hooks guides, troubleshooting, in-desktop manual, man pages) and
  checkout docs (`AGENTS.md`, shell/theming/menu/plugin/app-building/migration guides) with
  freshness/link checks in the test script [A69, A31]
- **Splash & greeter (complete):** Plymouth theme from palette; own themed greeter (user
  list/avatar, password, layout switcher, session choice, power actions) on its own minimal
  compositor session; autologin option `[LATER]` [A31, A63]
- **Optional modes & widgets:** floating workspace mode with titlebars/cascade (titlebar
  plugin placed by setup); world clock (city-based, mini globe) and weather (keyless
  provider, caching, visibility-gated refresh) widgets/panels; reminders (persisted storage,
  indicator, interactive set-overlay, overdue firing at login); video wallpapers via
  wallpaper daemon; keyboard RGB from the palette `[LATER]`; display HDR/VRR `[LATER]`,
  launcher recency/favourites `[LATER]` [A13, A24, A25, A47, A29, A09, A21]
- **File manager extras:** split view, tabs, command-plugin emblems/sharing, network places
  depth; calculator extras (units/currency via libqalculate, programmer mode, memory keys)
  `[LATER]` [A34, A36]
- **Final QA:** the `19` §6 passes on the host — fresh setup, every-theme dark/light, scale
  9/12/20 + non-integer/mixed-DPI, English + long-word + RTL, full keyboard pass on US /
  non-QWERTY Latin / non-Latin layouts, robustness (suspend/resume ×20, lock stress, 100
  notifications, Wi-Fi/Bluetooth toggling, monitor hotplug, shell kill/restart, offline
  first login, low battery), update-from-previous-version; performance budgets enforced by
  the local test script (keybind→panel <100 ms, shell first frame <1 s, CLI help <100 ms,
  calculator <200 ms, chooser <300 ms, theme switch <1 s, idle CPU ≈0) [A71]

### Done when

Language switch re-renders everything; text size 20 clips nothing; every `19` §6 pass is
green on the host; all `[FULL]` tracker rows are closed.

**Stop here:** the finished Archew.

---

## Coverage index (tracker → stage)

| Stage | Tracker |
|---|---|
| 1 | A01, A02, A03, A04 (defaults), A05 (curves/mechanism), A06 (minimal keymap), A08 (generic rules), A09 (default monitor), A10 (input basics), A11 (mechanism), A37 (role stubs), A38 (foot), A62/A63 (session files), A65 (hypr user files), A70/A71/A72 (skeleton, setup spine, test entry) |
| 2 | A06 (full keymap, fast path), A07, A11 (named toggles), A12, A15, A16, A17, A18 (bar), A19 (framework), A20 (engine/roots), A21, A22, A25 (cheat-sheet overlay), A26 (system menu/confirm), A04 (look commands), A65 (shell/menu overrides), A67 (keyboard-only foundation), A68 (cheat sheet), A70/A71 (shell commands, look/benchmarks) |
| 3 | A04/A28 (live theming), A05 (toggle UI), A08 (per-family rules), A09 (monitor persistence), A10 (devices/layouts), A14 (fcitx5 service), A19 (hardware indicators), A23, A25 (clipboard/image overlays), A26 (OSD), A27, A29 (image wallpapers), A30 (fonts), A37 (defaults complete), A38 (support sets), A40, A43, A44 (PAM lock), A45, A46 (lid/sleep), A48, A49, A51 (screenshots), A54, A56 (polkit/keyring basics), A62 (app/portal configs) |
| 4 | A32, A33, A34 (ops/previews core), A35, A42 (CLI env seeds), A58 (fresh-install stamps), A62 (full inventory placed), A63 (DM/greeter config), A69 (branded os-release placed), A71 (setup checks), A72 (complete) |
| 5 | A44 (fingerprint completion), A46 (hibernation), A50, A56 (security depth), A57, A58 (runner), A59 (restore complete), A60 (reset/recovery complete), A61, A62 (hooks/units completion), A63 (splash-hold, login recovery), A66 (locale/region commands) |
| 6 | A18 (custom widgets), A20 (full menu map), A25 (emoji), A30 (icon sets), A36 (calculator extras), A39, A41, A42 (wizards), A51 (annotation), A52, A53, A55, A64, A65 (complete), A70 (full CLI + dev tools) |
| 7 | A13, A14 (CJK wizard), A21 (recency/favourites), A24, A25 (reminders overlay), A29 (video wallpapers), A31, A34 (extras), A36 (units/programmer/memory), A47, A63 (own greeter), A66 (framework), A67 (accessibility complete), A68 (onboarding), A69 (branding/docs), A71 (final QA) |
