# 00 — README: building Archew, an Omarchy-like Arch Linux skin

This folder is a **planning pack**, not a detailed design. It lists the steps, features and
components needed to build **Archew**, a personal Arch Linux desktop skin, in the spirit of
[Omarchy](https://omarchy.org/): **Hyprland** as the compositor, **Quickshell** (QML) as the shell,
and small, focused tools around them. It is written to be read by an **AI agent that will do the
implementation**. Each file is a self-contained brief for one area.

## What the result should feel like

- **Keyboard above all.** Everything is reachable with a keybinding: windows, workspaces, apps,
  menus, panels, volume, brightness, screenshots, the file picker, the calculator. The mouse is
  optional, not required.
- **Minimal and simple.** One sane default per thing, few options, no clutter. The bar is clean,
  popups are quiet, the desktop gets out of the way.
- **Complete.** Not just a window manager config. It ships with the pieces a daily desktop needs:
  a beautiful menu bar, a command menu, a native file manager that **also acts as the file/folder
  picker** for every app (small window), a **minimal calculator app**, notifications, lock screen,
  theming that reaches every app, setup executables that place all of it on a newly installed
  Arch system, an update path, and a command-line interface.
- **Cohesive.** One palette drives every surface. Motion, spacing, fonts and corners follow one set
  of tokens. Switching the theme changes everything, live.

## Scope

| In scope | Out of scope (explicitly skipped) |
|---|---|
| Everything in the file index below, unless tagged `[LATER]` | AI assistants, coding-agent panels, agent account/usage widgets, local LLM tooling, voice dictation. Leave the extension points (hooks, plugins, menu items) clean so these can be added later, but do **not** build them. **A dock** — the desktop has a menu bar and an app launcher only; nothing is docked, pinned or minimised to a dock. |

## How to read this pack

1. **Read `01-principles-and-architecture.md` first**, then `20-roadmap-and-tracker.md` for the build
   order. After that each file can be read on its own.
2. Every requirement carries a priority tag:
   - `[CORE]` — the first usable setup cannot run without it.
   - `[FULL]` — needed for the complete Archew setup.
   - `[LATER]` — optional; build after everything else is solid, or never.
3. **Name and slug:** the project is **Archew**, slug `archew` (the binary, installer prefix,
   config directory and desktop-file prefix). Use the slug consistently everywhere:
   `/usr/share/archew/`, `~/.config/archew/`, `archew-<command>`, `archew.<plugin>` ids,
   `org.archew.*` D-Bus/polkit names.
4. **"Omarchy reference" blocks are orientation only.** They describe how Omarchy 4.6.1 does it on
   the machine this pack was researched on (Hyprland 0.57.2, Quickshell 0.3.2). Use them to
   understand the moving parts and as a feature checklist. Do not paste Omarchy source into the new
   project unless its license allows it; re-implement from the behaviour described here. Always
   check current upstream docs before writing version-sensitive config (Hyprland window-rule and
   Lua syntax change between releases).
5. Items marked **verify** are facts to confirm against the installed versions at build time rather
   than trust blindly.

## File index

| File | Area |
|---|---|
| `01-principles-and-architecture.md` | Design principles, layering, process model, directory and state layout, conventions, protocols |
| `02-install-and-setup.md` | Source layout, payload, setup executables, first-boot provisioning, hardware quirks, uninstall, live-host checks |
| `03-hyprland-config.md` | Hyprland configuration (Lua), look and feel, window rules, layouts, monitors, input, autostart, env |
| `04-keybindings.md` | Complete default keymap, modifier grammar, binding action kinds, global shortcuts, help, rebinding |
| `05-shell-core.md` | Quickshell host: plugin system, IPC, settings, tokens, UI kit, motion, performance, dev workflow |
| `06-bar-and-launcher.md` | Menu bar (widgets, zones, gestures, custom widgets) and the app launcher — **no dock** |
| `07-panels-and-menus.md` | The command menu, bar panels, overlays, OSD, system menu, full menu map |
| `08-theme-system.md` | Theme format, template pipeline, live re-theming of every app, wallpapers, fonts, icons, splash/greeter |
| `09-file-manager-and-picker.md` | Native file manager and the portal file chooser ("small window" picker for every app) |
| `10-calculator.md` | The minimal calculator app |
| `11-apps-and-defaults.md` | Default apps (terminal, editor, browser, viewers), launchers, web apps and TUIs, app discovery |
| `12-notifications-lock-idle.md` | Notification daemon, lock screen, idle/screensaver/DPMS, reminders plumbing |
| `13-hardware-panels.md` | Audio, media, network, Bluetooth, power/battery, displays/brightness, tray, weather, indicators |
| `14-capture-and-clipboard.md` | Screenshots, screen recording, color picker, OCR/QR, clipboard manager, sharing |
| `15-security-updates-system.md` | Polkit, keyring, sudo/fingerprint, SSH/firewall, update pipeline, migrations, system units, boot/login, recovery |
| `16-user-extension-points.md` | Hooks, overrides, plugins, custom widgets/menu items/themes/web apps |
| `17-i18n-accessibility-onboarding.md` | Translations, RTL, formats, accessibility, first-run onboarding, branding, docs |
| `18-cli-commands.md` | The `archew` command router and the full command surface |
| `19-testing.md` | Test strategy, lint, live-host checks, performance budgets, versioning |
| `20-roadmap-and-tracker.md` | Milestones, master feature tracker, risks, open decisions |
| `21-implementation-approach.md` | Build order: shallow-to-deep stages, each a complete usable build |

## Ground rules for the implementing agent

- **Never break the live session.** Every config change must have a validation step
  (`hyprctl reload` + `hyprctl configerrors`, a restart cover for the shell) and a recovery path
  (TTY, emergency config, `refresh` commands). Test by reloading in the live session
  (`hyprctl reload` + `hyprctl configerrors`, shell restart) and checking the journal.
- **System files are read-only at runtime.** Defaults are placed in `/usr/share/archew/` by the
  setup executables. The user owns `~/.config/archew/` and `~/.config/hypr/`. Tools may edit
  user config but must **back it up
  first** and must never overwrite it on upgrade.
- **Runtime state is not config.** Anything a tool writes to remember a choice (monitor settings,
  toggles, current theme, history) goes under `~/.local/state/archew/`, never into a config file
  the user edits.
- **React to events, never poll** with a timer where an event exists. Where polling is unavoidable,
  stop it while nothing is visible.
- **Keyboard-first UI**, **one palette**, **say what's wrong** (errors are shown, never silently
  swallowed), **idempotent scripts** (safe to run twice), **atomic writes** for anything user-facing.
- **Treat all dynamic text as untrusted** in QML (`Text.PlainText` for anything from files, network,
  notifications, IPC), and never interpolate untrusted values into shell commands.
- **Definition of done per component:** feature works by keyboard and mouse, follows theme and text
  size live, has a test or a documented manual check, is listed in the menu and/or has a keybinding,
  and is covered in `20-roadmap-and-tracker.md`.
