# 11 — Default apps, launchers and app discovery

Goal: a small set of well-chosen default apps, each reachable by a keybinding, themed by the same
palette, and swappable through one "defaults" mechanism — so Archew stays minimal while users can
bring their own browser, terminal or editor.

Omarchy reference: `default/applications/mimeapps.list`, `config/hyprland-mimeapps.list`, the
`default`, `install`, `remove`, `launch`, `webapp`, `tui` command groups, `default/uwsm/default`.

## 1. Defaults mechanism `[CORE]`

Keybindings and scripts name a **role**, never a binary. A role resolves to the user's choice.

| Role | Default (suggested) | Alternatives to support | Resolution |
|---|---|---|---|
| Terminal | foot | Alacritty, Kitty, Ghostty | `TERMINAL=xdg-terminal-exec` + `~/.config/xdg-terminals.list` |
| Editor (GUI + `$EDITOR`) | Neovim in a terminal, or a small GUI editor | Helix, VS Code-family, Emacs, Sublime | `$EDITOR="archew-launch-editor --inline"`; text MIME types → `archew-launch-editor.desktop` |
| Browser | Chromium-family | Chrome, Brave, Edge, Firefox, Zen | http/https handler → `archew-browser.desktop` (an indirection that launches whichever browser is default) |
| Files | own file manager (`09`) | any | `inode/directory` |
| Images / video / music | one viewer or a light image viewer + mpv | any | MIME defaults |
| PDF | a document viewer | any | `application/pdf` |
| Markdown `[FULL]` | writing app or editor | any | `text/markdown` |
| Calendar / contacts `[LATER]` | web app | — | `text/calendar` etc. |

- [ ] `default <role> [<choice>]` — prints the current choice with no argument; installs the
      chosen app if missing; updates the one place that matters (mimeapps entry, terminal list,
      editor state). Exposed in the menu under **Setup → Defaults**.
- [ ] MIME defaults in three layers: shipped `/usr/share/applications/mimeapps.list`, a
      compositor-specific `archew-mimeapps.list` (routes web links through the browser
      indirection), and the user's `~/.config/mimeapps.list` which always wins.
- [ ] Do **not** export `BROWSER` session-wide: it makes `xdg-settings` refuse to change the
      default browser and breaks browsers' own "set as default" buttons. Interactive shells may get
      it from the shell rc.
- [ ] Session env lives in the session manager's env files (`TERMINAL`, `EDITOR`, …), overridable
      by the user in `~/.config/uwsm/env.d/` (or equivalent).

## 2. Terminal `[CORE]`

- [ ] Default foot; `install terminal <name>` installs and makes default; `default terminal <name>`
      switches.
- [ ] Per-terminal config **stub** in `~/.config/<terminal>/` that includes the generated theme
      file from the state dir (so theme switches need no rewrite), plus: font family/size (system
      monospace font), padding, scrollback, URL hints, font-size keys, new-window-in-cwd binding.
- [ ] Window transparency: terminals are tagged `terminal` and get the user's transparency choice
      (opaque / transparent / glassy) through compositor rules — not through terminal opacity
      settings.
- [ ] `launch terminal [dir]`: opens in the active terminal's working directory when invoked from
      a terminal (helper `cmd terminal cwd`), fast path via the terminals list, fallback
      `xdg-terminal-exec`; started under the session scope (`uwsm-app`) with a sane OOM policy.
- [ ] `restart terminal` reloads running terminals after theme/font changes (foot: new windows).
- [ ] Universal clipboard works in terminals (`04-keybindings.md` §5).
- [ ] `Super+Alt+Enter`: tmux session launcher `[FULL]`; floating terminal for presentations
      `[LATER]`; drop-down console (`03` §6).

## 3. Editor `[CORE]`

- [ ] `archew-launch-editor` opens the default editor on a file (`%f`), with `--inline` for
      `$EDITOR` callers that need a terminal editor; "cwd" variant `[FULL]`.
- [ ] `default editor <name>` records the choice in state and repoints all text/code MIME types.
- [ ] `install editor <name>` for VS Code-family, Zed, Sublime, Helix, Emacs `[FULL]`.
- [ ] Editor colors from the theme templates (Neovim, Helix, VS Code) — see `08-theme-system.md`.
- [ ] Optional first-party minimal config-file editor (one job: edit dotfiles safely) `[LATER]`.

## 4. Browser `[CORE]`

- [ ] `archew-launch-browser [url] [--private]`: hands the URL to a running instance, otherwise
      starts the default browser under the session scope; maps `--private` to the browser's own
      flag.
- [ ] Flags file per Chromium-family browser (Wayland ozone, native frame, password store through
      the keyring, no first-run noise); managed policy with the theme colours.
- [ ] Window rules per browser class; `Super+Shift+Enter` / `Super+Shift+B` open, `Super+Shift+Alt+B`
      private window; focus the existing window when already open.
- [ ] Prewarm service so the browser opens instantly on capable machines `[LATER]`.
- [ ] Bundled extensions (copy-URL, video download helper) `[LATER]`.

## 5. Web apps `[FULL]`

- [ ] `webapp install "Name" <url> [icon-url] [custom-exec] [mime-types]` writes
      `~/.local/share/applications/<slug>.desktop` whose `Exec` opens the URL as an app window
      (`<browser> --app=<url>`), with a computed `StartupWMClass` so `{ webapp = url, focus = true }`
      bindings can focus the existing window. Icon fetched from the site (apple-touch-icon /
      favicon service) and cached.
- [ ] `webapp remove [Name]`, `webapp remove all`; interactive prompt without arguments.
- [ ] URL-scheme handlers as web apps (mailto, meeting links) `[FULL]`.
- [ ] Do not ship AI web apps. Ship none preinstalled by default beyond what the user adds.

## 6. TUI launchers `[FULL]`

- [ ] `tui install "Name" "command" float|tile <icon-url-or-name>` → desktop entry that runs the
      command in a terminal in its own window with the chosen tiling style; `tui remove`,
      `tui remove all`.
- [ ] Ship: **Activity Monitor** (system monitor TUI), disk usage `[FULL]`, containers TUI when
      docker is installed.
- [ ] `launch tui`, `launch or focus tui` (focus the running window instead of starting another).

## 7. Viewers and office `[FULL]`

- [ ] Image viewer (fast, zoom/rotate, next/prev, set as wallpaper `[LATER]`); video/music player
      (or one combined viewer); PDF viewer; optional office suite and image editor as curated
      installs.
- [ ] Screenshot/annotation tool — see `14-capture-and-clipboard.md`.

## 8. App discovery for the launcher `[CORE]`

- [ ] **App library**: scan XDG application dirs (+ Flatpak/Snap exports when present) for
      `.desktop` files; parse Name, GenericName, Exec, Icon, Categories, Keywords, `NoDisplay`,
      `OnlyShowIn`/`NotShowIn`, `StartupWMClass`, `X-TerminalArg*`; watch directories for changes.
- [ ] **Search index**: fuzzy match on name, generic name, keywords, exec; stable ordering;
      update incrementally.
- [ ] **Hidden-entries list** (shipped) for internal helpers that must not appear in the launcher.
- [ ] Region-specific application sets (e.g. different default web apps per region) `[LATER]`.
- [ ] **Preinstalls bundle** and `install preinstalls` / `remove preinstalls` (which also drops
      their keybindings).

## 9. Curated installers and removers `[FULL]`

- [ ] `install <category> <name>` / `remove <category> <name>` pair for every curated app, plus
      `install --help` listing everything, and the same rows in the menu (Install / Remove).
      Categories (no AI): **browsers**, **terminals**, **editors**, **fonts**, **icons/themes**,
      **services** (password managers, cloud sync, messaging, VPN/mesh), **dev environments**
      `[LATER]`, **gaming launchers** `[LATER]`.
- [ ] Installers do the full job: package, config seed, theme, window rules, launcher entry,
      keybinding (opt-in), and a matching `remove`.
- [ ] Passwordless install for curated apps through a shipped polkit action (so a setup wizard or
      script can install without a sudo prompt in a terminal) `[FULL]`.

## 10. Package management `[CORE]`

- [ ] `pkg add <pkg…>` (official repos), `pkg drop <pkg…>`, `pkg install` / `pkg remove` (fuzzy
      pickers over available/installed packages), `pkg present` / `pkg missing` guards for scripts.
- [ ] `pkg aur add` through an AUR helper (paru or yay) `[FULL]`; `pkg defaults` prints the
      platform's package set.

## 11. Command-line environment `[FULL]`

- [ ] Bash skeleton: `rc` (prompt, completions, key bindings), aliases, functions (folder
      bookmarks, extract, tmux helpers), completions for the `archew` CLI; `~/.bashrc` sources the
      Archew's rc and is **never overwritten** by updates.
- [ ] Prompt (starship config), fzf integration, `fzf`-style Ctrl-R history search, directory
      jumper (zoxide), modern `ls`/`cat`/`grep` replacements aliased.
- [ ] tmux config (prefix, themed status bar), lazygit config, btop config, git defaults
      (`setup git`).
- [ ] `xdg-user-dirs`, GTK bookmarks for the standard folders, default folder layout.

## 12. Services with desktop integration `[FULL]`

- [ ] Password managers (1Password, Bitwarden): install, polkit/keyring glue where needed, window
      rules, a keybinding the user can take (e.g. `Super+Shift+/`).
- [ ] Cloud sync, messaging, mesh VPN: install/remove; optional status emblems in the file
      manager `[LATER]`; tray icons appear in the bar's tray.

## 13. Remote desktop, VMs, gaming `[LATER]`

- [ ] Host/client for remote desktop; game launchers with correct window rules;
      hybrid GPU switching per app.

## 14. Acceptance criteria

- `default browser firefox` installs if needed and every web link, `Super+Shift+Enter` and web
  app launch now use Firefox; `default` with no argument prints the table.
- `install terminal ghostty` then `Super+Enter` opens Ghostty themed like the rest.
- The app launcher lists every installed GUI app with icons, hides internal helpers, and launching
  a running app focuses it.
