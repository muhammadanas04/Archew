# 06 — Menu bar and app launcher

Goal: a **beautiful, clean, keyboard-friendly menu bar** as the primary point of contact with the
system — workspaces, clock, indicators, and compact status widgets whose popups are full panels —
and a fast, keyboard-driven **app launcher**.

> **No dock.** Archew deliberately has no dock: nothing is docked, pinned or minimised to a
> dock. Apps are started from the launcher, the command menu, keybindings or the bar; windows are
> tiled, floated, popped out or tucked away in the scratchpad.

Omarchy reference: `/usr/share/omarchy/shell/plugins/bar/` (`Bar.qml`, `BarModel.js`, `widgets/`,
`indicators/`, `README.md`), settings under `bar:` in `shell.json`. (Omarchy keeps its app grid in
a dock plugin, which Archew does not build; the app library and search it uses are
`shell/services/AppLibrary.qml` and `AppSearch.js`.)

## 1. Bar basics `[CORE]`

- [ ] One bar per monitor (a bar plugin instance per screen), as a `wlr-layer-shell` surface with
      an exclusive zone so windows never sit under it.
- [ ] `position`: `top | bottom | left | right` — every widget works in all four orientations;
      vertical bars are 28 px wide and text widgets fall back to icon-only forms.
- [ ] `background`: clear (none) · glassy (blur + translucency) · opaque. Colours from the theme's
      bar tokens (`background` + alpha, `text`, `active`).
- [ ] Size: 26 px horizontal / 28 px vertical, scaling with the font base size.
- [ ] Hidden with `toggle bar`; "full-screen desktop" hides bar and gaps together; hidden
      automatically behind a full-screen window (exclusive zone released).
- [ ] Monospace font at the shell base size; icons are Nerd Font glyphs fitted to a shared 12 px
      visual target on a 16 px canvas inside a 27 px slot, so every icon looks the same weight.
- [ ] Shared tooltip (hover), shared "one popup at a time" coordinator.

## 2. Layout model `[CORE]`

- [ ] Five sections in order along the bar: `left`, `centerBegin`, `center`, `centerEnd`, `right`,
      plus `tray` (drawn inside the tray's drawer).
- [ ] `center` is a box whose widgets are centred as **one group** on the exact middle of the bar;
      `centerBegin` and `centerEnd` hang off its two edges and move outward as it grows (they meet
      in the middle when the box is empty). This keeps the clock perfectly centred.
- [ ] Config: `bar.layout.<section>` is a list of `{ "id": "archew.clock", …options }`. The id maps
      to a registered widget (first-party, user plugin, command module or QML module).
- [ ] Widgets receive injected properties: `bar` (the bar/shell root), `moduleName`, `settings`,
      and `fixedEdge` (`start|end|center`) so a widget that grows (tray drawer, indicator peek)
      keeps its anchor. A widget moved to another section keeps running; its `fixedEdge` and
      `settings` change in place — bind, don't read once.

Bar API available to widgets: `foreground`, `background`, `urgent`, `fontFamily`, `position`,
`vertical`, `barSize`, `run(command)`, `showTooltip(target, text)`, `hideTooltip(target)`,
`requestPopout(owner)`, `releasePopout(owner)`.

Default layout (sensible starting point):

| Section | Widgets |
|---|---|
| left | menu button · workspaces |
| centerBegin | indicators |
| center | clock |
| centerEnd | world clock `[FULL]` · weather `[FULL]` · system-update |
| right | tray · camera `[LATER]` · keyboard-layout · bluetooth · audio · network · display · power |
| tray | (StatusNotifierItems) |

## 3. Widget catalogue `[CORE]` unless noted

Each widget: what it shows, and what left / middle / right click and scroll do. **Every action must
also be reachable by keybinding** (the `Super+Ctrl+<key>` panel keys and `Super+Ctrl+N` for the Nth
right-hand widget).

| Widget | Shows | Interactions |
|---|---|---|
| **menu** | logo | left = main menu · right = terminal |
| **workspaces** | one indicator per workspace; focused one shows its layout (tiling/floating/scrolling); workspaces holding windows are marked `[FULL]` | left = focus, or cycle the focused workspace's layout · scroll = switch workspace `[FULL]` |
| **clock** | date/time label | left = calendar panel · right = cycle label format · middle = timezone selector |
| **indicators** | small manual-state icons (revealed on hover unless `alwaysShow`) | left = indicator action |
| **active-window** `[FULL]` | title of the focused window (truncated) | left = focus/raise `[LATER]` |
| **keyboard-layout** | current layout | left = cycle layout |
| **media** | scrolling track + artist of the MPRIS player | left = play/pause · middle = next · scroll = prev/next · right = cover-art popup card |
| **microphone** `[FULL]` | mic icon + level; highlighted while in use | left = mute · middle = audio panel · scroll = source volume |
| **audio** | volume icon | left/middle = audio panel · right = mute · scroll = volume |
| **bluetooth** | icon, highlighted while connected | left = panel · right = radio on/off |
| **network** | Wi-Fi/Ethernet icon + signal | left = panel |
| **display** (`monitor`) | brightness icon | left = display panel |
| **power** | battery/AC icon (+ optional percentage) | left = power panel · right = toggle percentage |
| **system-update** | icon when updates are available | left = run update |
| **tray** | StatusNotifierItems in a hover-revealed drawer | hover = reveal · right on chevron = manage (hide items) |
| **weather** `[FULL]` | icon + temperature | left = forecast panel · right = full notification |
| **world clock** (`elsewhen`) `[FULL]` | time in chosen cities, mini globe | left = world-clock panel |
| **spacer** | fixed gap (`size`) | — |

**Indicators** (each a tiny component; `items` selects a subset, `allowMultiple` instances):
stay-awake, do-not-disturb (notifications silenced), night light, screen recording, reminder due,
remote session `[LATER]`, passwordless sudo active (warning), passwordless login active (warning).

**Clock formats** (user picks in the menu; stored as widget options): `dddd HH:mm`, with `formatAlt`
(dates/ISO week), and stacked variants (`HH — mm`). 12/24-hour variants, with/without seconds.

## 4. Direct manipulation on the bar `[FULL]`

- [ ] Drag empty bar space (or click-and-hold) to move the bar to another screen edge.
- [ ] Double-left-click empty centre space cycles clear → glassy → opaque.
- [ ] Drag widgets to reorder; drop on another section moves them.
- [ ] All of it also available as commands: `bar position`, `bar background`,
      `bar move <id> --section S | --after <id>`, `bar put <id>`, `bar set <id> <key> <value>`,
      `bar get`, `bar reset` (back to built-in layout).

## 5. Custom widgets `[FULL]`

- [ ] **Command modules** (`type: "command"`): `{ id, exec, interval, tooltip, onClick }`; output
      is plain text or Waybar-style JSON `{"text","tooltip","class","alt"}`. No interval = run
      once; keep polling widgets out of the default bar.
- [ ] **QML modules** (`type: "qml"`): `~/.config/archew/bar/modules/<id>.qml` (or `source`), an
      `Item` with `implicitWidth/Height`, using `WidgetButton`/`BarIconButton` so icons match.
- [ ] **Plugins**: third-party widgets are plugins with `kinds: ["bar-widget"]`, placed with
      `bar put <id> --section right`.

## 6. App launcher `[CORE]`

A standalone shell plugin (`archew.launcher`) that depends on no other surface — no bar, no dock.

- [ ] Opened by `Super+Alt+Space` and by the **Apps** row of the command menu; the same key closes
      it. Routed as a registered global shortcut so no process is spawned per keypress.
- [ ] **Search first**: a centred search field; typing filters by name, generic name, keywords,
      exec and aliases with fuzzy matching; the results are a short list (6–9 rows: icon, name, a
      muted match on keyword/generic name); Enter launches the best match; arrows/Tab move; Esc
      closes.
- [ ] **Launch or focus**: if the app is already running, focus it instead of starting a second
      copy (per-entry opt-out).
- [ ] **All-apps view** `[FULL]`: with an empty query, a scrollable grid of every entry behind the
      field (toggled with a key).
- [ ] **App library**: desktop files from `/usr/share/applications`,
      `~/.local/share/applications`, Flatpak/Snap exports when present; `NoDisplay` and
      `OnlyShowIn`/`NotShowIn` respected; a shipped hidden-entries list keeps internal helpers
      (print applets, input-method tools, printing, office sub-apps, video4linux tools…) out; the
      directories are watched so installing or removing an app shows up immediately.
- [ ] Icons resolved through the current icon theme and sized to a shared target.
- [ ] Budget: visible in < 100 ms; the app library is kept warm in the shell; searching 1 000
      entries shows no lag.
- [ ] Commands: `launcher toggle|rescan`. `[LATER]`: frequency/recency ranking, categories,
      favourites.

## 7. Where the reference dock's jobs went

| Job in Omarchy's dock | In Archew |
|---|---|
| Launch apps (grid) | the launcher (§6), the menu's **Apps** row, keybindings |
| Pinned apps | default-app keybindings (`04-keybindings.md`); users bind their own apps |
| Running-app indicators | the workspaces widget marks workspaces that hold windows `[FULL]`; `Alt+Tab` cycles windows |
| Minimise to dock (`Super+M`) | none — there is no minimise. Tuck a window away with the scratchpad: `Super+Alt+S` hides it, `Super+S` shows hidden windows; `Super+M` is free |
| Dock on floating workspaces | floating mode needs no dock: launch from the launcher, the menu or keys (`03-hyprland-config.md` §6) |

## 8. Multi-monitor and edge cases `[FULL]`

- [ ] Bar on every monitor or only on the primary (option) `[FULL]`.
- [ ] Popups open on the monitor of the bar that was clicked; keyboard-summoned panels and the
      launcher open on the focused monitor.
- [ ] WebCam notch / rounded-corner cut-outs: bar content respects a notch height.
- [ ] HiDPI scale changes: the bar re-reads sizes when the compositor announces a config reload.

## 9. Acceptance criteria

- The bar renders on every edge, in clear/glassy/opaque, in dark and light themes, with no clipped
  or misaligned icons at base size 9–20.
- Every widget's panel opens by mouse and by key; the same key closes it.
- Reordering widgets by drag persists to `shell.json` and survives restart.
- The bar costs no measurable idle CPU (no timers while nothing changes).
- `Super+Alt+Space` opens the launcher; three letters find the app; Enter launches or focuses.
- No dock exists anywhere: no dock plugin, settings subtree, command, menu row or keybinding.
