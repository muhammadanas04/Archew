# 08 — Theme system

Goal: **one palette drives everything.** A theme is a folder with a `colors.toml` and a few
wallpapers. Applying it regenerates every app's colors — compositor borders, shell surfaces,
terminals, editors, system monitor, Qt and GTK apps, browser, boot splash and login screen — and
the change is live where possible.

Omarchy reference: `/usr/share/omarchy/themes/` (24 themes), templates in
`/usr/share/omarchy/default/themed/*.tpl` (23 templates), generated output in
`~/.local/state/omarchy/current/theme/`, per-app apply scripts `archew-theme-set-*`, icon templates
in `/usr/share/omarchy/icons/{arcade,original,papercraft}/*.svg.tpl`.

## 1. Theme format `[CORE]`

```
themes/<slug>/                 # slug becomes the display name (tea-house → "Tea House")
├── colors.toml                # the palette — required
├── backgrounds/               # 2–4 wallpapers, ≥ 1920×1080, named 1-<name>.jpg, 2-<name>.jpg…
├── preview.png                # screenshot shown in the theme picker   [FULL]
├── shell.toml                 # optional: replaces the generated shell token file
├── hardware                   # optional: hardware hints                   [LATER]
└── (optional overrides for generated files, e.g. an editor colorscheme)
```

`colors.toml` — every key required:

| Group | Keys |
|---|---|
| meta | `mode` = `dark` \| `light` |
| roles | `accent`, `selection`, `muted` |
| backgrounds | `background`, `dark_background`, `darker_background`, `lighter_background` |
| foregrounds | `foreground`, `dark_foreground`, `light_foreground`, `bright_foreground` |
| 16 colours | `red`, `yellow`, `orange`, `green`, `cyan`, `blue`, `magenta`, `brown` and `bright_` versions of red, yellow, green, cyan, blue, magenta |

- [ ] Contrast rules enforced by the validator: `foreground` on `background` ≥ 7:1; `accent` and
      the 16 colours on `background` ≥ 3:1.
- [ ] Colours may be written quoted, bare, or with a trailing comment; accept all three.
- [ ] Wallpapers must be redistributable (photographs/artwork with a compatible licence). Never
      generate wallpapers procedurally.

## 2. Template pipeline `[CORE]`

- [ ] Templates in `default/themed/<config-name>.tpl`, using `{{ background }}`, `{{ foreground }}`,
      `{{ accent }}`, `{{ color0 }}`–`{{ color15 }}` and modifiers (`_strip` = without `#`,
      `_rgb`) plus a few helpers (gradient for compositor borders). Users may override a template
      with `~/.config/archew/themed/<config-name>.tpl`.
- [ ] `theme set <name>`:
  1. resolve the theme (case-insensitive name or slug; user overlay with the same slug wins on top
     of the stock files; a fork is just another slug);
  2. render **all** templates into a staging dir, then atomically make it
     `~/.local/state/archew/current/theme/` (with `theme.name`, a `background` symlink to the
     chosen wallpaper, an `icons/` dir, a generation counter);
  3. run the per-app apply scripts and fire the `theme-set` hook;
  4. notify (optional) and run the background intro if enabled.
- [ ] Generated files to ship templates for (each is a checklist item):

| Target | Output file | Applied by |
|---|---|---|
| Compositor borders (active/inactive, gradient angle) | `hyprland.lua` | compositor reload (module in state dir) |
| Shell tokens | `shell.toml` | shell `Color`/`Style` watchers |
| Terminals: foot, Alacritty, Kitty, Ghostty | `foot.ini`, `alacritty.toml`, `kitty.conf`, `ghostty.conf` | terminal stubs include the generated file; running terminals reload |
| System monitor | `btop.theme` | btop reload |
| Editors: Neovim, Helix, VS Code family `[FULL]` | `neovim.lua`, `helix.toml`, `vscode-theme.json` | editor reads on start |
| Qt apps | KDE color scheme file (`qtengine.colors`) | Qt platform theme (`QT_QPA_PLATFORMTHEME`) |
| GTK apps | gsettings: color-scheme, accent, theme, icons | `theme set gtk` |
| Browser | browser theme + managed policy colour | `theme set browser` |
| tmux / CLI pickers | `tmux.conf` colours, `gum` style env | restart tmux; env for scripts |
| Input method theme | `fcitx5-theme.conf` `[FULL]` | fcitx5 reload |
| Screen-share picker | CSS for the picker `[FULL]` | picker reads on start |
| Boot splash + login screen | colour/icon files on the EFI partition | `theme set splash` |
| Keyboard backlight RGB | per-vendor RGB file `[LATER]` | vendor tool |
| Icon set recolouring | `icons/` `[FULL]` | icon theme switch |
| App colorschemes shipped by a theme (Obsidian etc.) `[LATER]` | `obsidian.css` | app CSS |

- [ ] Per-app apply commands: `theme set templates|terminal|qt|gtk|browser|splash|splash-colors|
      splash-icon|icons|keyboard|tmux|glass|fcitx5|…`. Each is idempotent and safe to run alone.
- [ ] `theme refresh` re-applies the current theme (used after updates or template changes).
- [ ] **Theme install from git**: keep everything except what can run code (`*.lua`, terminal
      configs, anything naming a program to launch or an extension to install) — those are
      regenerated and the skip is reported on stderr. Detect a clone by its `.git` directory.
- [ ] `theme install|update|remove|extras <url>` for third-party themes; `theme list`, `theme
      current`, `theme default`, `theme available`, `theme dir`, `theme color <key>`.

## 3. Live propagation mechanisms `[CORE]`

1. **File watchers** — shell singletons, first-party apps watch `colors.toml`/`shell.toml` (re-arm
   the watcher when files are replaced; watch the nearest existing ancestor).
2. **Reload signals** — running terminals reload config on theme change (`restart terminal`).
3. **Regenerated config** — for apps that read config only at start (btop, editors): regenerate;
   users restart or the apply script restarts what is safe to restart.
4. **Environment** — for CLI tooling (styled pickers used by installer and setup wizards).
5. **Settings portal / gsettings** — publish `color-scheme` (dark/light from `mode`) and the
      accent colour so GTK4/libadwaita and portal-aware apps follow `[FULL]`.
6. **Restart** — compositor picks up borders on config reload; shell never needs a restart.

## 4. Shell tokens (`shell.toml`) `[CORE]`

Generated from the palette with overridable sizes: `[bar]` (background, alpha, text, active,
`scale-with-font`, `size-horizontal`, `size-vertical`), `[hyprland]` (active-border gradient
tokens shared by lock/notifications/menu borders), `[controls]` (state tokens for normal /
hover-cursor / focus / selected, with colour, fill alpha, border, border width, border alpha;
pressed and selection fill alphas), `[spacing]` (scale, per-token overrides), `[font]`
(`base-size` root, per-token sizes), plus per-surface colour sections (popups, tooltip,
notifications, menu, polkit, lock, image-picker). A theme may ship its own `shell.toml` to replace
the generated one; the user's `~/.config/archew/shell.toml` is layered on top (e.g. `[font]
base-size = 13`).

## 5. Wallpapers and background `[CORE]` (video `[FULL]`)

- [ ] Background is drawn by the shell (`background` service plugin): image on every monitor,
      cross-fade transitions on change, click-through to the desktop, static for screencasts.
- [ ] `theme bg next` cycles the theme's wallpapers; `theme bg set <path>` uses any image (or
      video) as the background; user wallpapers for a theme go in
      `~/.config/archew/backgrounds/<theme-slug>/` (`theme bg install`).
- [ ] **Background switcher** (`Super+Ctrl+Space`): fullscreen image-grid overlay of the current
      theme's wallpapers with previews; also used by the theme picker.
- [ ] Video wallpapers `[FULL]`: a small wallpaper daemon decodes video/gif to frames for the
      shell and a still for the lock screen; CPU-friendly (pause when hidden/fullscreen).
- [ ] Thumbnail cache for large images (`theme bg cache|generate`) so the picker is instant.
- [ ] Background intro on theme change `[LATER]` (short cinematic transition; disable-able, and
      on first boot only when the hardware can afford it).
- [ ] Default theme: one strong dark theme (e.g. a Tokyo Night–like palette) plus at least one
      light theme; machine-specific choice wins when present.

## 6. Fonts `[CORE]`

- [ ] Default monospace Nerd Font (ships ligature-free variant with icons); fallback chain with
      Noto Sans/Serif, emoji and CJK (variable) so no glyph is a box.
- [ ] `font list|current|set <name>` — installed Nerd Fonts; `font set` changes the system
      monospace font, terminals, bar and apps, and fires the `font-set` hook.
- [ ] `fontconfig` defaults shipped as `/etc/fonts/conf.d/50-archew.conf`; a small private icon
      font for brand glyphs if needed.
- [ ] `font cjk [jp|kr|sc|tc|hk|default]` chooses glyph forms for CJK text.
- [ ] `install font <display-name> <package> <family>` adds more fonts from the menu.

## 7. Icons `[FULL]`

- [ ] App icon sets are separate from themes (user may keep one set across themes): `icons
      list|set|install <git-url>|update|remove|preview|switcher`.
- [ ] Ship 1–3 sets as **SVG templates recoloured from the palette** (icon foreground/accent from
      `colors.toml`), regenerated on theme change into the state `icons/` dir and referenced by
      an icon-theme name written to gsettings/`gtk-icon-theme-name`.
- [ ] Icon geometry in the bar: glyphs fitted to a shared visual size (see `06-bar-and-launcher.md`).

## 8. Look options that belong to the user, not the theme `[CORE]`

Corners (theme/sharp/rounded), window transparency (opaque/transparent/glassy), gaps, animations,
bar background. These are toggles/commands (see `03-hyprland-config.md`) and must not be reset by
a theme change.

## 9. Boot splash and login screen `[FULL]`

- [ ] Boot splash (Plymouth script) and the greeter read the palette (`background`, `foreground`,
      `accent`) and logo; `theme set splash` writes them; disk-unlock prompt follows too.
- [ ] Re-run after updates that touch the splash packages (pacman hook).

## 10. Theming third-party toolkits `[FULL]`

| Toolkit | Mechanism |
|---|---|
| Qt 5/6 | platform theme that reads a generated KDE color scheme (`qtengine`) or `qt6ct` palette; `QT_QPA_PLATFORMTHEME` set session-wide; never override it per-app |
| GTK 3/4 | gsettings: `color-scheme`, `accent-color`, theme (Adwaita / Adwaita-dark), icons, cursor; optional glass CSS for translucent GTK surfaces `[LATER]` |
| Chromium family | managed policy with the theme colours; browser theme file |
| Firefox | policies + theme `[LATER]` |
| Terminals / TUI | generated config files |

## 11. Validation and preview tooling `[CORE]`

- [ ] `theme validate <dir>`: required keys, contrast, wallpaper count/size.
- [ ] Offscreen **theme preview** (`dev theme preview`, used by the theme picker's large view):
      renders background + bar + terminal + window mock in the palette to an image.
- [ ] Tests: every stock theme passes validation and renders; every template renders for a dark
      and a light palette; golden baselines for the generated `shell.toml` tokens.

## 12. Pitfalls

- Light themes: nothing may hard-code white-on-accent; use `accent`-foreground contrast rules.
- Replacing files by rename breaks inotify watchers — re-arm and watch an ancestor.
- Generating into the live directory non-atomically makes apps read half-written files — stage
      then swap.
- Terminal templates must not name a program (shell command) in third-party themes.
- Qt's platform theme is global: a per-app override breaks the desktop's own dialogs.

## 13. Acceptance criteria

- `theme set <light theme>` then `theme set <dark theme>`: bar, panels, notifications, lock
  screen preview, terminal (new and existing windows), btop, Qt app, GTK app and window borders all
  change within a second, without logging out.
- A user overlay with only `accent` changed works and survives updates.
- The theme picker shows previews for all stock themes in under a second.
