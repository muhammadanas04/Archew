# 16 — User extension points

Goal: a user can change almost anything **without editing installed payload files** and without losing the
change on update. Every extension point is a documented, validated, hot-reloaded surface.

Omarchy reference: `~/.config/omarchy/{hooks,extensions,plugins,themed,themes,backgrounds,defaults,
branding}/`, `~/.config/hypr/*.lua`, command groups `hook`, `plugin`, `theme`, `webapp`, `tui`,
`bar`, and `omarchy-refresh-*` for resets.

## 0. Rules that apply to every extension point `[CORE]`

- Never edit `/usr/share/archew/` — changes are lost on the next update. Reads are fine.
- A tool that rewrites a user file backs it up first (timestamped copy) and writes atomically.
- Saving a file in an extension location applies it live wherever possible; otherwise the command
  says what must restart.
- Each extension point has: a validation command, a documented format, a reset command, and a
  sample in the shipped `~/.config` seed.

## 1. Hooks `[CORE]`

Scripts that run on system events. `~/.config/archew/hooks/<event>.d/*` (any number, independent)
plus an optional flat `hooks/<event>` file that runs first.

| Event | Arguments | Fired by |
|---|---|---|
| `post-boot` | — | compositor autostart, after the desktop is up |
| `post-update` | — | `archew update`, late (after packages, migrations and service restarts) inside its sudo authorization |
| `theme-set` | theme slug | `theme set` |
| `font-set` | font name | `font set` |
| `battery-low` | battery level | battery watcher |
| `pre-refresh-pacman` | — | after pacman config is written, before the transaction (so `IgnorePkg` edits shape it) `[FULL]` |

- [ ] `hook install <event> <script>` copies the script in and makes it executable; `hook <event>
      [args…]` runs an event's hooks by hand (for testing).
- [ ] Ship samples as `*.sample` (rename to activate): play a warning sound on low battery, show a
      notification on theme/font change, a post-boot action, an `IgnorePkg` tweak for
      `pre-refresh-pacman`.
- [ ] Hooks run as the user with the user's `PATH`; failures are reported, never fatal to the
      caller; timeouts on each hook `[FULL]`.

## 2. Compositor (Hyprland) `[CORE]`

- [ ] User Lua files in `~/.config/hypr/`: `bindings.lua` (add with `o.bind`, replace with
      `o.rebind`, remove with `o.unbind`), `monitors.lua`, `input.lua`, `looknfeel.lua`,
      `autostart.lua` (`o.launch_on_start`), plus free-form lines in `hyprland.lua`
      (e.g. `o.window("class", { workspace = "5" })`).
- [ ] Kill switches set before the defaults load: disable all default bindings / only
      preinstalled-app bindings / default gestures / monitor-panel settings.
- [ ] Validation: `hyprctl reload` + `hyprctl configerrors` after edits; `menu keybindings
      --print` lists the live table; `setup keyboard keybindings` opens the file.
- [ ] Reset: `refresh hyprland` (all stubs) or `refresh config hypr/<file>`.

## 3. Shell `[CORE]`

- [ ] **Settings**: `~/.config/archew/shell.json` and `shell.toml`, hot-reloaded; managed by the
      `bar`, `plugin`, `toggle` commands so users rarely edit them.
- [ ] **Plugins**: `~/.config/archew/plugins/<ns>.<name>/` with a manifest; hot-reload on save;
      `plugin add <git-url>`, `plugin clone <id>` (copy a first-party widget/panel into the user
      folder and switch to the clone), `plugin enable|disable|list|update|remove|validate`.
- [ ] **Custom bar widgets**: command modules and QML modules in the bar layout
      (`06-bar-and-launcher.md` §5).
- [ ] **Menu extensions**: `~/.config/archew/extensions/archew-menu.jsonc` — add rows under
      existing routes, add new routes, override a row by reusing its id; hot-reloaded.
- [ ] **Toggles**: all feature toggles are user state (`toggle <name>`), never config edits.

## 4. Look `[CORE]`

- [ ] **Themes**: overlay (same slug, only changed files), fork (new slug), git install
      (`theme install <url>`), user wallpapers per theme (`backgrounds/<theme-slug>/`), custom
      wallpaper for any theme (`theme bg set <path>`).
- [ ] **Theme templates**: `~/.config/archew/themed/<name>.tpl` overrides a built-in template for
      every theme (ship a `.tpl.sample`).
- [ ] **Icon sets**: `icons install <git-url>`; **fonts**: `install font <name> <package> <family>`.
- [ ] **Branding**: about image/text and screensaver image/text
      (`branding about|screensaver <image|text|reset>`).

## 5. Apps and defaults `[FULL]`

- [ ] Web apps and TUI launchers (`11-apps-and-defaults.md`), default apps per role, curated
      installs, hidden/shown launcher entries.
- [ ] MIME associations through `xdg-mime` / `mimeapps.list`.

## 6. Environment and shell `[FULL]`

- [ ] Desktop environment variables: a file in the session manager's `env.d` (plain `export`
      lines; errors there send the user back to the login screen, so keep the syntax simple and
      tell the user how to undo).
- [ ] `~/.bashrc` (never overwritten): aliases, functions, exports for terminals.
- [ ] Input: Compose sequences (`~/.XCompose`), keyboard layouts, input methods.

## 7. Language and region `[FULL]`

- [ ] `language <code>`, region formats, timezone, weather location — stored per user; see
      `17-i18n-accessibility-onboarding.md`.

## 8. Compatibility promises `[CORE]`

- [ ] Manifest `schemaVersion`; additive changes only within a version.
- [ ] IPC targets and methods are namespaced by plugin id; the shell-level API is small and
      documented; first-party ids are reserved.
- [ ] Hook event names and arguments are stable; new events are added, not changed.
- [ ] Menu ids and toggle names are stable identifiers.
- [ ] A migration or refresh never deletes files in the user's extension folders.

## 9. Acceptance criteria

- A user can add a keybinding, a bar widget, a menu row, a hook and a theme overlay, and all five
  survive `archew update` and a reboot.
- Each extension point has a sample, a validator and a reset command.
