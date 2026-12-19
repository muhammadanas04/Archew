# 20 — Roadmap and tracker

This is the build order, the master feature tracker, the risks, and the decisions a human should
make. Work milestone by milestone; each has an exit criterion that can be demonstrated in the
live session on this machine. Mark tracker rows `[x]` as they land.

## 1. Milestones

| # | Milestone | Deliverables | Exit criterion (demonstrable) |
|---|---|---|---|
| **M0** | Decisions and skeleton | Name and slug (Archew / `archew`); source layout (`01` §4); pinned versions (Hyprland with Lua config, Quickshell, Qt); payload archive layout; `archew` router with `commands`, `version`, `--help`; lint + one local test entry point; `AGENTS.md`; `dev link` | Clean checkout: lint and tests green; `archew commands` prints the first commands |
| **M1** | Minimal session | Session entry (`wayland-sessions/*.desktop`, session-manager env, `TERMINAL`/`EDITOR`); Hyprland Lua config skeleton (bootstrap, helpers, `looknfeel`, monitors default, input, autostart); minimal keymap (terminal, close, focus, workspaces, floating); reload validation + emergency config; default terminal + theme stub | Login → `Super+Enter` opens a terminal; windows tile; zero config errors; survives a broken user file |
| **M2** | Shell core | Shell host, covers, plugin system + manifests, IPC + `archew-shell`, settings file with hot reload, `Color`/`Style` tokens, UI kit essentials, global-shortcut fast path, dev gallery, look harness, live reload workflow (edit → reload → journal check) | A bar widget and a panel open from a keybinding in < 100 ms with no process spawned; plugin enable/disable works live |
| **M3** | Bar, menu, launcher | Bar v1 (all zones, workspaces, clock, menu button, tray skeleton); command menu (JSONC engine, root routes); keybindings menu + cheat sheet; app launcher; system menu | Every navigation/menu/launcher key in `04` works; launcher finds and focuses apps |
| **M4** | Theme system v1 | `colors.toml`, templates (compositor, shell tokens, terminals, btop, one editor), staged apply pipeline, theme menu + image picker, background renderer, stock themes (≥ 1 dark, 1 light), fonts, Qt/GTK basics | `theme set` re-colours bar, panels, terminal and borders live in < 1 s |
| **M5** | Panels and hardware | Audio, network, Bluetooth, power, display/brightness panels; keyboard-layout widget; tray; OSD; media/hardware keys; `hw-*` predicates; monitor settings persistence + hotplug; indicators | All panel keys in `04` work by keyboard; replugged monitors keep their settings |
| **M6** | Notifications, lock, idle | Notification server + toasts + history + silencing + keyboard control; lock screen with PAM; idle/screensaver/DPMS; lid and sleep hooks; crash notifications | Criteria in `12` §6, including "kill the shell while locked → still locked" |
| **M7** | File manager and picker | File manager v1 (views, navigation, file operations, previews); chooser mode; portal backend registration; window rules; `FileManager1`; `file select` CLI; tests | Criteria in `09` (browser, GTK, Qt and LibreOffice pickers use the small window) |
| **M8** | Calculator | App, evaluator, tests, binary copied into place by the setup executables, keybindings | Criteria in `10` §9 |
| **M9** | Capture and clipboard | Screenshots (region/window/fullscreen) + notification + save/copy; recording + indicator; colour picker; OCR/QR; clipboard manager; emoji picker | Criteria in `14` §7 |
| **M10** | Setup executables and payload | Setup executables that extract/copy the payload and modify the system; pacman package lists (official repos); setup stages (`apply system`, hardware, login, post-install; `provision user`, `provision first-run`); config seeding; this machine's hardware quirks; idempotent re-run on the host | One command turns a newly installed Arch on this machine into a bootable Archew install; re-run is a no-op for user files |
| **M11** | CLI completeness and extension points | All `[CORE]` commands in `18`; menu ↔ CLI consistency test; hooks; user override points with validation and samples; `refresh`/`restart`; defaults mechanism for all roles | Every menu action is a working command; five kinds of user customisation survive update + reboot |
| **M12** | Updates, migrations, diagnostics, security basics | Update pipeline + pacman hooks; migration runner + notify; file backups and rollback; `debug --print`; `reinstall`/factory reset; polkit actions; keyring; sudo conveniences; fingerprint; firewall wizard | Refreshing the payload from the previous version applies migrations and keeps user config; debug report works |
| **M13** | Docs, i18n, accessibility, onboarding, branding | Translation framework + no-hard-coded-strings audit; text size everywhere; reduce motion; first-run onboarding; docs set; branding; splash/greeter theming | Language switch re-renders everything; text size 20 clips nothing; new-user flow passes |
| **M14** | Polish and optional | Floating workspace mode, world clock, weather, reminders, video wallpapers, annotation tool, own greeter, everything `[LATER]` | Tracker `[FULL]` rows closed; QA checklists in `19` §6 pass |

Dependency notes: M2 → M3 → M4 are strictly ordered (the bar and menu need the host and tokens).
M5–M9 can be parallelised after M2/M3 (they only need the host, tokens and keymap). M7/M8 (the
apps) only need the theme tokens contract and can start after M2. M10 can start after M1 (the
setup executables copy what exists). M12 needs M10.

## 2. Master feature tracker

Priority: C = `[CORE]`, F = `[FULL]`, L = `[LATER]`. Doc = file with the detailed checklist.

| ID | Feature | Doc | Prio | Milestone |
|---|---|---|---|---|
| A01 | Session entry, environment, session manager | 01, 03 | C | M1 |
| A02 | Hyprland Lua config: bootstrap, helpers, module split | 03 | C | M1 |
| A03 | Reload validation, reload guard, emergency config, refresh | 03 | C | M1 |
| A04 | Look and feel defaults + user commands (corners, transparency, gaps, animations) | 03 | C | M1–M3 |
| A05 | Animations and curves; animations toggle | 03, 05 | C | M1 |
| A06 | Full keymap + binding action kinds + global shortcuts | 04 | C | M1–M5 |
| A07 | Universal clipboard keys | 04 | C | M3 |
| A08 | Window rules (generic + per app family) | 03 | C | M1–M5 |
| A09 | Monitors: saved settings, hotplug, mirror, clamshell, per-monitor workspaces | 03 | C | M5 |
| A10 | Input: layouts, touchpad, devices, gestures | 03, 13 | C | M1, M5 |
| A11 | Toggles as state | 03 | C | M3 |
| A12 | Grouping, scratchpad, drop-down console, pop-out, width save | 03 | C | M3 |
| A13 | Floating workspace mode + titlebars | 03, 06 | F | M14 |
| A14 | Input methods (fcitx5) + CJK setup | 03, 13 | F | M13 |
| A15 | Shell host, covers, plugin system, IPC | 05 | C | M2 |
| A16 | Settings (`shell.json`/`shell.toml`) + hot reload + mutations | 05 | C | M2 |
| A17 | Tokens (`Color`, `Style`), motion, UI kit, dev gallery | 05 | C | M2–M3 |
| A18 | Bar: zones, widgets, gestures, custom widgets | 06 | C | M3 |
| A19 | Indicators (stay-awake, DND, night light, recording, reminders, warnings) | 06, 07 | C | M3–M9 |
| A20 | Command menu (JSONC), full menu map | 07 | C | M3, M11 |
| A21 | App launcher + app library + search | 06 | C | M3 |
| A22 | **No dock**: launcher-only app access, scratchpad instead of minimise, nothing docked or pinned | 04, 06 | C | M3 |
| A23 | Panels: audio, network, Bluetooth, power, display, clock/calendar | 07, 13 | C | M5 |
| A24 | World clock, weather | 07, 13 | F | M14 |
| A25 | Overlays: clipboard history, image picker, emoji, reminders | 07, 14 | C/F | M3–M9 |
| A26 | OSD; system menu; confirm dialog | 07 | C | M3–M5 |
| A27 | Theme format, templates, pipeline, validation | 08 | C | M4 |
| A28 | Live re-theming: shell, terminals, btop, editor, Qt, GTK, browser | 08 | C/F | M4 |
| A29 | Wallpapers, background renderer, switcher, video wallpapers | 08 | C/F | M4, M14 |
| A30 | Fonts, fontconfig, CJK glyph forms; icon sets | 08, 17 | C/F | M4 |
| A31 | Splash and greeter theming | 08, 15 | F | M13 |
| A32 | File manager v1 | 09 | C | M7 |
| A33 | File chooser portal backend (small window) + `FileManager1` + `file select` | 09 | C | M7 |
| A34 | File manager extras (split, tabs, plugins, network places) | 09 | F/L | M14 |
| A35 | Calculator app | 10 | C | M8 |
| A36 | Calculator extras (history, copy, CLI eval, menu inline calc) | 10 | F | M14 |
| A37 | Defaults mechanism (roles, mimeapps, terminal list, editor wrapper) | 11 | C | M3, M11 |
| A38 | Terminal support set + configs; editor support set; browser integration | 11 | C | M3–M11 |
| A39 | Web apps and TUI launchers | 11 | F | M11 |
| A40 | Viewers (image/video/music, PDF) | 11 | F | M9–M11 |
| A41 | Curated installers/removers; package commands | 11, 18 | C/F | M11 |
| A42 | CLI/shell skeleton (rc, prompt, fzf, tmux, btop, git setup) | 11 | F | M11 |
| A43 | Notification daemon | 12 | C | M6 |
| A44 | Lock screen (PAM, fingerprint) | 12, 15 | C | M6, M12 |
| A45 | Idle, screensaver, DPMS, inhibitors | 12 | C | M6 |
| A46 | Lid, sleep, hibernation | 12, 13 | C/F | M6, M12 |
| A47 | Reminders | 12 | F | M14 |
| A48 | Audio, media, network, Bluetooth, power/battery, brightness, tray | 13 | C | M5 |
| A49 | VPN, Wi-Fi QR, captive portal, DNS picker | 13 | F | M11 |
| A50 | Charge limit, hybrid GPU, low battery hooks | 13, 16 | F | M11 |
| A51 | Screenshots + annotation | 14 | C/F | M9, M14 |
| A52 | Screen recording + indicator + webcam overlay | 14 | C/F | M9, M14 |
| A53 | Colour picker, OCR, QR | 14 | F | M9 |
| A54 | Clipboard manager + capture scripts | 14 | C | M9 |
| A55 | Sharing (LocalSend etc.) | 14 | F | M11 |
| A56 | Polkit agent + actions; keyring; sudo conveniences; fingerprint; firewall; SSH wizard | 15 | C/F | M6, M12 |
| A57 | Update pipeline + pacman hooks + update indicator | 15 | C | M12 |
| A58 | Migrations runner + notify | 15 | C | M12 |
| A59 | File backups and rollback (restore backed-up files; previous payload) | 15 | C | M12 |
| A60 | Reset/recovery: refresh, reinstall, factory reset, login recovery | 15 | C | M11–M12 |
| A61 | Diagnostics (`debug --print`, `debug idle`, crash tooling) | 15 | C | M12 |
| A62 | System integration inventory (units, hooks, udev, sysctl, /etc overrides) | 15 | C | M10–M12 |
| A63 | Boot (cmdline, bootloader, splash) and login (display manager, greeter) | 15 | F | M10, M14 |
| A64 | Hooks framework + samples | 16 | C | M11 |
| A65 | User overrides: compositor, shell, menu, look, apps, environment | 16 | C | M11 |
| A66 | i18n framework, plurals, RTL, region formats | 17 | C | M13 |
| A67 | Accessibility: text size, reduce motion, keyboard-only, contrast | 17 | C | M13 |
| A68 | Onboarding: first-run, cheat sheet, wizards, Learn menu | 17 | C | M13 |
| A69 | Branding and docs | 17 | C | M13 |
| A70 | CLI router + full command surface | 18 | C | M0, M11 |
| A71 | Tests, lint, benchmarks, versioning | 19 | C | M0–M14 |
| A72 | Setup executables, payload placement, hardware leaves, live-host checks | 02 | C | M10 |

## 3. Risk register

| Risk | Impact | Mitigation |
|---|---|---|
| Hyprland Lua API and window-rule syntax change between releases | config breaks | Pin the compositor version; isolate the API behind the `o.*` helpers; config-load test in the local test script on every bump |
| Quickshell module/API churn | shell breaks | Pin; keep an adapter layer between UI and backend modules |
| Portal FileChooser specifics (secret variants, async request objects) | picker fails for some apps | Verify against the installed portal; keep the GTK backend as fallback; integration tests with real toolkits |
| Shell crash while the session is locked | unlocked desktop | `keepLoaded` lock client; stranded-lock detection and re-lock; dedicated stress test |
| One long-lived process is a single point of failure | desktop disappears | restart cover; automatic restart; minimal fallback bar; kill/restart test |
| NVIDIA / hybrid GPU / laptop quirks | broken login or graphics | hardware predicates, software-rendering fallback, emergency config, live-host hardware checks |
| Mixed-scale multi-monitor bugs | blurry or misplaced UI | scale pass in QA; tests at 1 / 1.5 / 2 |
| Update breaks user config | loss of customisation | never overwrite user files; migrations; timestamped file backups before every change |
| Polling creeps in | idle CPU, battery drain | performance budgets; event-driven rule; idle CPU check in the benchmark script |
| Scope creep from `[LATER]` items | never ships | milestone discipline: close `[CORE]` first |
| Security of plugins and notifications | code execution / data leak | unsandboxed-plugin warning, plain-text rendering, validation, no remote loads |

## 4. Decisions for the human (defaults recommended)

Already decided by the project owner: **no dock** — no dock plugin, settings, commands, menu rows
or keybindings; apps launch from the launcher, the menu, keybindings or the bar. This is a
personal setup for one machine and one user, applied by setup executables to a newly installed
Arch system; testing is realtime on the host.

1. **Name and slug** — decided: **Archew**, slug `archew`; everything is named after it.
2. **Payload placement** — setup executables copy/extract the payload (checkout or tarball)
   into `/usr/share/archew/` and write system files with backups (recommended); third-party
   packages come from the official Arch repos (plus an AUR helper only when needed).
3. **Compositor config format** — native Hyprland Lua on a pinned release ≥ 0.57 (recommended) vs
   classic `hyprland.conf`.
4. **Default apps** — terminal: foot; browser: a Chromium-family browser; editor: Neovim in a
   terminal plus a GUI option; viewer: one image/media viewer + a PDF viewer.
5. **First-party app stack** — C++/Qt Quick with CMake, one binary per app (recommended: same
   stack as the shell's toolkit, theme and test harness).
6. **Boot loader** — keep the bootloader the Arch install already has; the payload only adds
   splash, kernel-cmdline and mkinitcpio pieces when wanted.
7. **Display manager** — greetd-based greeter (own themed greeter later) vs. a themed SDDM for the
   first release.
8. **Raw `pacman -Syu`** — warn but allow (recommended for v1) vs. block like Omarchy.
9. **Update source** — the local checkout (or a versioned payload tarball kept on this machine)
   is the source the setup executables refresh the installed Archew from.
