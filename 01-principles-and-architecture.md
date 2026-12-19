# 01 — Principles and architecture

Use this file to judge every later decision. If a design choice in another file is ambiguous,
the choice that best matches these principles wins.

## 1. Design principles

1. **Keyboard first.** Every action has a keybinding and every popup is a keyboard-driven list or
   panel (type to filter, arrows/Tab to move, Enter to act, Esc to close). The same action is also
   reachable by mouse from the bar. The keybinding set is mnemonic, conflict-free and documented
   in an in-desktop cheat sheet.
2. **Minimal and simple.** One sane default per concern, few visible options. Prefer fewer, better
   pieces: one terminal default, one browser default, one editor default, one file manager, one
   calculator. Power lives in config files and commands, not in more UI.
3. **One palette, one token set.** A single `colors.toml` per theme generates every app's colors.
   Spacing, type scale, corner radius and motion come from one token file consumed by the shell
   and the first-party apps.
4. **One long-lived shell process.** Bar, launcher, menu, panels, notifications, lock screen,
   polkit agent and OSDs all live in a single Quickshell process that is always warm, so a keypress
   turns into UI in tens of milliseconds and nothing flashes on start.
5. **Defaults are read-only, overrides belong to the user, state is separate.**
   `/usr/share/archew/` is written by the setup executables. `~/.config/archew/` and `~/.config/hypr/` belong to
   the user and are never overwritten by updates. `~/.local/state/archew/` holds everything tools
   remember (current theme, monitor settings, toggles, history).
6. **Everything is a command.** Anything the UI can do, a script can do through the `archew`
   CLI or the shell's IPC. UI and CLI are two front-ends over the same commands.
7. **Small tools over standard protocols.** Integrate through xdg-desktop-portal, D-Bus, MPRIS,
   StatusNotifierItem, `FileManager1`, `xdg-terminal-exec`, PipeWire, NetworkManager, BlueZ, UPower,
   fprintd, systemd — never through app-specific hacks where a protocol exists.
8. **React to events, never poll.** File watches, D-Bus signals, compositor events. If polling is
   unavoidable, do it only while something is visible.
9. **Safe to update.** Updates back up the files they are about to change first, run idempotent
   migrations, refresh only the installed payload files, and never discard user customization.
   Any config edit by a tool is backed up first.
10. **Say what's wrong.** Errors are shown in the window or as a notification and logged to the
    journal. No silent fallbacks that quietly do less.
11. **Fast.** No process spawn on the hot keypress path, lazy-load panels, offscreen-render tests,
    and a startup budget for every binary.
12. **Cohesive motion.** One set of durations and easing curves, a global "reduce motion" switch,
    and nothing animated that a single keystroke opens many times a day.

## 2. Layer map

| Layer | Responsibility | Main technology | Owned files |
|---|---|---|---|
| Base OS | Arch packages, kernel, firmware | pacman, systemd, mkinitcpio | `install/*.packages`, `etc-overrides/` |
| Session start | Login, environment, session scope | UWSM (or plain Hyprland session), display manager or own greeter, PAM | `default/uwsm/*`, `wayland-sessions/*.desktop` |
| Compositor | Windows, workspaces, monitors, input, keybindings | Hyprland with Lua config | `default/hypr/*.lua`, `~/.config/hypr/*.lua` |
| Shell | Bar, launcher, menu, panels, overlays, notifications, lock, polkit, OSD | Quickshell + QML | `shell/` |
| First-party apps | File manager + picker, calculator, capture tool, viewer/editor (optional) | C++/Qt Quick or QML, CMake, one binary each | one dir per app, binary copied into place by setup |
| Third-party apps | Terminal, browser, editors, viewers | distro packages + generated config | `config/<app>/`, `default/themed/*.tpl` |
| CLI | Self-documenting command router and helper scripts | Bash (strict), small Python where needed | `bin/`, `usr/bin/archew` |
| Support services | Audio, network, Bluetooth, power, secrets, portals | PipeWire, NetworkManager, BlueZ, UPower, gnome-keyring, xdg-desktop-portal | systemd units, pacman hooks, udev rules |
| Theming | Palette → every app | `colors.toml` + templates + apply scripts | `themes/`, `default/themed/`, `bin/archew-theme-*` |
| Lifecycle | Install, first boot, update, migrate, diagnose, recover | Bash + systemd + pacman hooks | `install/`, `migrations/`, `provisioning/` |

## 3. Process model and session timeline

```
boot ─► splash ─► greeter / autologin ─► PAM session (unlocks keyring, ssh-agent)
     ─► uwsm start … Hyprland
     ─► Hyprland loads Lua config: bootstrap → defaults → theme → user overrides → toggles
     ─► on "hyprland.start":
          dbus-update-activation-environment --systemd --all
          launch shell (startup cover is shown until the bar and background are ready)
          first-run / next-boot provisioning
          power-profile init, monitor watcher, drive automount, post-boot hook
     ─► shell host mounts: background, bar, launcher, notifications, lock, polkit, idle, OSD, menu…
     ─► idle → screensaver → lock → DPMS off ; lid close → lock ; suspend → lock
```

Rules:

- The compositor is started through a session manager (UWSM in Omarchy) so apps land in a systemd
  user scope and environment propagation is correct.
- `hl.on("hyprland.start", …)` (or `exec-once` in classic config) is the **only** autostart list.
  No duplicate autostart in desktop files unless the unit is a systemd user service.
- The shell must be launchable from a TTY/SSH recovery path and must find the right Wayland
  display when `WAYLAND_DISPLAY` is unset (recover it from the compositor socket in the runtime
  dir).
- One instance only: launching the shell again focuses/reuses the running instance.

## 4. Directory layout

System (written by the setup executables, read-only at runtime):

```
/usr/share/archew/
├── bin/               # archew-<topic>-<action> scripts and small binaries
├── config/            # default config templates seeded into ~/.config on install
├── default/           # hypr/ (Lua defaults), themed/ (templates), i18n/, omarchy-style menu/, uwsm/
├── shell/             # Quickshell host (shell.qml) + plugins/ + Commons/ + Ui/ + services/
├── themes/            # stock themes (colors.toml + backgrounds/)
├── icons/  logo.svg  icon.png
├── applications/      # desktop entries Archew ships
├── migrations/        # <timestamp>.sh migrations, run once each
├── install/           # setup executables, package lists, provisioning, post-install
├── etc-overrides/     # system-wide config files the setup writes into /etc (os-release, faillock, …)
└── version
/usr/bin/archew        # the command router
/usr/share/wayland-sessions/archew.desktop
/usr/share/dbus-1/services/*.service        # portal backends, FileManager1
/usr/lib/systemd/user/archew-*.service      # user units
```

User (owned by the user, never overwritten by updates):

```
~/.config/archew/
├── shell.json          # shell/bar/idle settings (machine-edited, hot-reloaded)
├── shell.toml          # small settings: [font] base-size
├── language            # display language code
├── keyboard-layouts    # chosen layouts
├── plugins/<ns>.<name>/        # user plugins
├── extensions/archew-menu.jsonc  # menu additions/overrides
├── hooks/<event>.d/            # automation hooks
├── defaults/  themed/  themes/  backgrounds/  bar/modules/  bar/scripts/
~/.config/hypr/
├── hyprland.lua  bindings.lua  monitors.lua  input.lua  looknfeel.lua  autostart.lua
├── hyprsunset.conf   xdph.conf   .luarc.json
├── archew-mimeapps.list
~/.config/<terminal>/ …                     # terminal, editor, btop, tmux, starship, …
~/.local/state/archew/                      # runtime state (see below)
```

## 5. Config vs state

| Kind | Examples | Location | Edited by |
|---|---|---|---|
| Installed defaults | Lua defaults, templates, stock themes, default menu, default shell.json | `/usr/share/archew/` | setup executables only |
| User config | keybindings, look and feel, bar layout, hooks, custom themes | `~/.config/archew/`, `~/.config/hypr/` | user or `archew` commands (with backup) |
| Runtime state | current theme + generated files, monitor settings, toggles, per-workspace layout, clipboard/notification history, "done" markers, migration ledger, battery stats | `~/.local/state/archew/` | tools only |

Omarchy reference state layout (names only):
`current/theme/{colors.toml, shell.toml, hyprland.lua, terminal configs, …}`,
`monitors/{settings,workspaces}`, `toggles/hypr/*.lua`, `workspace-layouts/<n>.lua`,
`notifications/{history,live,quiet}.json`, `clipboard-history.json`, `clipboard-images/`,
`indicators/`, `battery/`, `done/`, `migrations/`, `settings/weather.json`.

## 6. Conventions

- **Name/slug**: Archew, slug `archew` (lowercase). Same slug for installer prefix, config dir, command prefix.
- **Commands**: one script per action, named `archew-<topic>-<action>`, self-describing through a
  header comment (`group`, `summary`, `args`, `examples`). Ship the real files in `/usr/bin/` and
  symlink them into `/usr/share/archew/bin/` (or the reverse), so both the router and scripts that
  assume the installed path find them. The router builds help and collision checks from these
  headers. See `18-cli-commands.md`.
- **Plugins**: ids are `<namespace>.<name>`; first-party namespace is `archew`. Plugin ids are also
  IPC targets, bar-widget ids and menu ids.
- **Formats**: JSON for machine-edited settings, JSONC for hand-edited menus, TOML for palettes
  and style tokens, Lua for the compositor config.
- **Logging**: shell logs to the journal under a stable identifier; scripts log to stderr and the
  journal; never write logs into config dirs.
- **Exit codes**: `0` ok, `1` user-visible failure, `2` usage error. Support a quiet `-q` mode on
  best-effort calls.
- **Atomic writes**: write temp file + rename for every state or config file a tool rewrites.
- **Privilege**: `sudo` in a visible terminal, `pkexec` (with a human-readable reason) from a
  graphical process. Ship polkit policies for the few actions that should not need a password
  (e.g. installing curated apps).

## 7. Key data flows to design once and reuse

1. **Hot keybind → shell.** Compositor binding for `{ menu }`, `{ panel }`, `{ ipc }`,
   `{ audio }`, `{ brightness }` targets is routed to the running shell as a registered global
   shortcut: no process is spawned per keypress. Targets not registered still work through the
   `archew-shell` command.
2. **Script → shell.** `archew-shell [-q] <target> <method> [args…]`. Only the first live handler
   for a target answers, and only functions the handler declares are callable (never QObject
   internals such as `destroy()`).
3. **Bar click → panel.** A widget owns a panel plugin; clicking or pressing its keybinding toggles
   the panel; one open panel per bar section; closes on outside click/Esc.
4. **Theme switch.** `archew theme set X` → copy theme → render templates into
   `current/theme/` → notify via file change → shell `Color`/`Style` singletons, first-party apps and
   terminals reload live → per-app apply scripts for apps without watchers → `theme-set` hooks.
5. **App launch.** Bindings name a *role* (`terminal`, `browser`, `editor`, `files`), not a binary;
   a launcher command resolves the role to the user's default and focuses the existing window if
   one matches.
6. **File picker.** App → xdg-desktop-portal → preferred FileChooser backend (own file manager in
   `chooser` mode) → small floating window → URI list returned through the portal.
7. **Notification.** App → `org.freedesktop.Notifications` (shell's server) → toast under the bar,
   history file, indicators, keyboard control.

## 8. Protocols and building blocks to use (do not reinvent)

| Need | Use |
|---|---|
| Compositor control and events | Hyprland Lua API (`hl.*`), `hyprctl`, Hyprland event socket |
| Bar/panel surfaces | `wlr-layer-shell` (Quickshell `Wayland`), exclusive zones, layers (bottom/top/overlay) |
| Lock | `ext-session-lock-v1` (Quickshell `WlSessionLock`) + PAM conversation |
| Idle | `ext-idle-notify-v1`, loginctl idle hints, idle-inhibit from apps |
| Global shortcuts | Hyprland global shortcuts registered by the shell |
| Notifications | `org.freedesktop.Notifications` server (Quickshell `Services.Notifications`) |
| Tray | StatusNotifierItem host (Quickshell `Services.SystemTray`) |
| Media | MPRIS (Quickshell `Services.Mpris`) |
| Audio | PipeWire/WirePlumber (Quickshell `Services.Pipewire`) |
| Privilege prompts | polkit agent (Quickshell `Services.Polkit`), pkexec |
| Network / Bluetooth / Power | NetworkManager, BlueZ, UPower, power-profiles-daemon |
| Secrets | Secret portal → gnome-keyring (PAM-unlocked) |
| File dialogs | xdg-desktop-portal FileChooser backend interface |
| Screen sharing | xdg-desktop-portal-hyprland + a themed share picker |
| Terminal indirection | `xdg-terminal-exec` |
| "Show in folder" | `org.freedesktop.FileManager1` |
| Color scheme to apps | Settings portal (`color-scheme`) — expose dark/light from the theme |
| Text size to apps | Settings portal `text-scaling-factor` + shell base size |

## 9. Omarchy reference: pieces observed (orientation only)

| Piece | Where in Omarchy | Worth knowing |
|---|---|---|
| Hyprland config | `~/.config/hypr/*.lua` loads `default/hypr/*` from the installed payload | Native Lua in Hyprland 0.57; `o.bind`, `o.window` helpers; state drop-ins for toggles |
| Shell host | `/usr/share/omarchy/shell/shell.qml` | One `ShellRoot`; plugin registry, scoped plugin APIs, IPC, startup/restart/shutdown covers |
| First-party plugins | `shell/plugins/*` (each with `manifest.json`) | bar, menu, notifications, lock, polkit, osd, clipboard, emojis, image-picker, reminders, background, panels/*, services/* (Omarchy also has a dock — **not built** in Archew) |
| Command router | `/usr/bin/omarchy` → `omarchy-*` scripts | ~690 scripts, help generated from header comments |
| Theme pipeline | `themes/<name>/colors.toml` → `default/themed/*.tpl` → `~/.local/state/omarchy/current/theme/` | Templates for terminals, btop, editors, Hyprland borders, shell tokens, Qt palette, splash |
| File picker | Folio registers `org.freedesktop.impl.portal.desktop.folio` (`folio chooser`) | Preferred over `gtk` for FileChooser in `hyprland-portals.conf` |
| Calculator | `omacalc` (Qt Quick, single binary) | Own expression engine; depends only on Qt6 + portal |
| Session | `uwsm start … hyprland.desktop`, env in `uwsm/env.d` | `TERMINAL=xdg-terminal-exec`, `EDITOR=<launcher>` |
| Menu | `default/omarchy/omarchy-menu.jsonc` (492 routes) + user `extensions/` | `when:`/`checked:` expressions, actions are shell commands |
| Lifecycle | `install/`, `migrations/` (timestamped scripts), `provision-*`, `update` | Update = payload refresh (re-run setup executables) + pacman packages + migrations + config refresh + restarts |
