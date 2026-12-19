# 05 — Shell core (Quickshell host)

Goal: **one long-lived Quickshell process** that hosts every desktop surface — bar, launcher,
command menu, panels, overlays, notifications, lock screen, polkit agent, OSD — as plugins, with a
small
stable API, file-watched settings, live theme tokens, and an IPC surface that scripts and the
compositor can call without spawning a process per keypress.

Omarchy reference: `/usr/share/omarchy/shell/` — `shell.qml` (host, 87 KB), `Commons/` (19
singletons/helpers), `Ui/` (43 shared components), `services/` (17 host services), `plugins/`
(26 first-party plugin folders, each with a `manifest.json`). Launched as
`quickshell -n -p /usr/share/omarchy/shell`.

## 1. Process and lifecycle `[CORE]`

- [ ] `ShellRoot` entry (`shell.qml`). Launch with the "no duplicate" flag so a second launch
      reuses the running instance.
- [ ] **Covers**: a startup cover (solid/background surface that hides the first frames until the
      bar and background are ready, plus hidden cursor at start via the compositor's startup hold
      layer), a restart cover (shown while the shell restarts so the desktop does not flash), a
      shutdown cover (kept alive until the display manager/Plymouth takes over).
- [ ] Shared host services created once and **injected into plugins by property**, never re-imported
      as singletons through relative paths (relative imports silently create private copies):
      plugin registry, bar-widget registry, app library, brightness-key handler, background
      switcher/intro, shutdown cover.
- [ ] A dev "load patch" pragma lets `dev link` point the installed shell at the source checkout
      (setup symlink or environment override).
- [ ] Restart paths: `restart shell` (with cover), reload plugins on file change, rescan plugins
      on demand. The lock and polkit plugins are **keep-loaded** so a reload cannot destroy a lock
      client while the session is locked.
- [ ] Time-zone/clock-jump resilience: a user timer re-syncs the clock after a clock jump.

## 2. Plugin system `[CORE]`

Manifest (JSON, one per plugin folder):

```json
{
  "schemaVersion": 1,
  "id": "archew.clock",                 // namespace.name; also the IPC target and bar id
  "name": "Clock",
  "version": "1.0.0",
  "author": "…", "description": "…",
  "kinds": ["bar-widget"],               // bar | bar-widget | panel | overlay | menu | service
  "keepLoaded": true,                    // optional: mount at startup and never unload
  "entryPoints": { "barWidget": "BarWidget.qml", "panel": "Panel.qml", "service": "Service.qml" },
  "barWidget": {                         // only for kind bar-widget
    "displayName": "Clock", "description": "…", "category": "Time",
    "allowMultiple": false,
    "defaultSection": "right",
    "schema": [ { "key": "format", "type": "text", "label": "…", "defaultValue": "…" } ]
  },
  "omarchy": { "capabilities": ["authentication"], "clonePaths": [ … ] }   // optional, Archew-specific
}
```

- [ ] **Kinds**: `bar` (a full-bar implementation; only one active), `bar-widget` (lives in a bar
      section), `panel` (a window toggled by key/click), `overlay` (fullscreen layer), `menu`,
      `service` (no UI, or UI created on demand).
- [ ] Loading policy: services and `keepLoaded` panels mount at startup; other panels, overlays and
      menus load on first use.
- [ ] Discovery: first-party folder + `~/.config/archew/plugins/<id>/`; enabled unless listed in
      `disabledPlugins`; `plugins: []` in settings lists user plugins.
- [ ] Widget option **schema types** rendered by the settings UI: `boolean`, `text`, `number`,
      `select`, `multiselect` (with `noSelectionText`, `placeholderText`, `emptyText`, options).
- [ ] **Scoped plugin APIs** — a plugin gets narrow objects rather than the whole host: app
      library, bar state, bar-widget registry, first-party services, registry, shell (run,
      summon, toggle…). APIs are revoked when a plugin is disabled or reloaded.
- [ ] **Clone** a first-party widget/panel into the user plugin folder under `<user>.<name>` (with
      `clonePaths` for sibling files) and switch the bar to the clone; saved changes hot-reload.
- [ ] Commands: `plugin list|enable|disable|add <git-url>|clone <id>|remove|update|validate|catalog`.
- [ ] Validation: `plugin validate <dir>` checks manifest schema, entry files, QML lint, and that
      ids don't collide with first-party ids.
- [ ] Plugins are unsandboxed code in the shell process: document that, and lint third-party
      plugins for the security rules in §10.

## 3. IPC `[CORE]`

- [ ] Each plugin declares an `IpcHandler` with a `target` (its id, or a short alias such as
      `shell`, `notifications`, `media`, `idle`, `lock`, `osd`, `battery`, `nightlight`,
      `image-selector`, `background`).
- [ ] A registry answers only the **first live, enabled handler per target** (the bar is built per
      monitor, so a target may have several copies) and only **functions the handler declares** —
      never QObject methods (`destroy()`), never inferred from the call.
- [ ] The CLI client `archew-shell [-q] <target> <method> [args…]` talks to the shell over its own
      socket and falls back to `qs ipc`. It finds the Wayland display from the runtime dir when
      called from SSH/TTY.
- [ ] Shell-level target functions to provide: `ping`, `desktopReady`, `summon <id> <json>`,
      `hide`, `toggle <id> <json>`, `togglePanelAt right:N`, `call <target> <method>`,
      `listPlugins`, `rescanPlugins`, `reloadPlugins`, `reloadConfig`, `enablePlugin`,
      `putBarWidget`, `moveBarWidget`, `setBarWidget`, `listShellConfig`,
      `toggleBarTransparency`, `applyTheme`, `cycleInput`, `switchBackground`,
      `themeIntroStatus`, debug helpers (bar geometry/widget spans).
- [ ] Plugin targets observed (keep the same coverage): workspaces, system-update, power, polkit,
      network, monitor, indicators, launcher, clock, bluetooth, bar, notifications (act, dismissOne,
      dismissAll, invokeLast, keyboard, showHistory, toggleDnd), media (playPause, next, previous),
      nightlight, idle, battery, lock, image-selector, background.
- [ ] Global shortcuts (see `04-keybindings.md` §4) are the no-spawn fast path into these targets.

## 4. Settings `[CORE]`

- [ ] `~/.config/archew/shell.json` — versioned JSON, canonical defaults shipped at
      `config/archew/shell.json`; the host falls back to the shipped file when the user has none.
- [ ] Once the user customizes anything (gesture or command), the user file is canonical — no
      deep merge with defaults except through explicit commands.
- [ ] **Hot reload**: file is watched; changes apply without restart.
- [ ] Subtrees: `version`, `idle` (`screensaver`, `lock` seconds), `bar` (`position`,
      `background`, `layout` with `left`/`centerBegin`/`center`/`centerEnd`/`right`/`tray` lists of
      `{ id, …options }`), `plugins`, `disabledPlugins`. There is no `dock` subtree: Archew has
      no dock.
- [ ] `~/.config/archew/shell.toml` — small settings (`[font] base-size`) layered over the theme's
      generated `shell.toml`.
- [ ] Mutations go through one function that validates, writes atomically, and backs up.
      `refresh shell` resets with backup.

## 5. Tokens: `Color` and `Style` singletons `[CORE]`

**Color** reads `current/theme/colors.toml` + the theme's `shell.toml` + the user's `shell.toml`
(all watched) and exposes: base roles (`foreground`, `background`, `accent`, `urgent`, `warning`,
`muted`, splash colors) and per-surface roles, each a colour with an optional alpha companion:

| Surface | Roles |
|---|---|
| bar | background (+alpha), text, active |
| popups | background (+alpha), text, border (+alpha) |
| tooltip | background (+alpha), text, border (+alpha) |
| notifications | background (+alpha), text, border (+alpha), countdown |
| menu | background (+alpha), text, border (+alpha), scrim (+alpha), selected background/text/border |
| polkit | background, text, text-error, border, border-error, accent, scrim |
| lock | background, text, placeholder, text-error, border, border-active, border-error, selection |
| image-picker | text, selected-border, unselected-border |

**Style** derives everything measurable:

- Font: `fontFamily` (monospace), `menuFontFamily`, `base-size` (12 px root; everything scales
  from it), sizes `caption 10 · body-small 11 · body 12 · subtitle 13 · title 14 · heading 16 ·
  display 24 · display-large 28`, icon sizes `icon-small/icon/icon-large`.
- Spacing scale (`space(px)`), tokens `xxs 2 · xs 3 · sm 4 · md 6 · lg 8 · xl 10 · xxl 12 ·
  xxxl 14 · huge 18`, control metrics (`control-gap 8`, `control-padding-x 10`,
  `control-padding-y 6`, `control-height 28`, `popup-row-height 28`, `panel-gap 14`,
  `panel-padding 18`, `popup-padding 14`, `row-gap 8`, `row-padding-x 12`, `label-gap 4`,
  dropdown widths…), scaling with font size by default.
- Bar metrics: `size-horizontal 26`, `size-vertical 28`, `icon-slot 27`, `icon-canvas 16`,
  `icon-size 12`, `status-slot 21`, notch height.
- Control state tokens (normal / hover-cursor / focus / selected / pressed / selection): colour,
  fill alpha, border, border width, border alpha — hover, keyboard cursor and focus read the same
  by default.
- Compositor-derived values: corner radius and gaps-out are read from the compositor on start and
  on every `configreloaded` event, so panels follow the user's corner choice.
- `reduceMotion` + `duration(ms)` (returns 0 when animations are off) + `easeOut` curve.
- Font resolution: ask fontconfig which family actually serves the configured name (fallback to
  monospace).

## 6. Shared UI kit `[CORE]`

Build these once; every panel, popup and first-party app reuses them:

`BarWidget` (base), `WidgetButton` (bar font/colors/hover/tooltip/press), `BarIconButton`,
`BarIconContent`, `BarIndicator`, `PopupCard` (grows from a bar widget, fades, closes on outside
click, RTL-aware), `KeyboardPanel` (grows from its bar icon, morphs into a neighbouring panel in the
same section, grows for late content, key catcher), `Panel`, `PanelController` (one-open
coordination), `PanelActionButton`, `PanelHero`, `PanelSectionHeader`, `PanelSeparator`,
`PanelSlider`, `PanelToolTip`, `PopupMenuRow`, `OverlayWindow` (fullscreen layer), `Border`,
`BorderOverlay`/`BorderSurface` (draw borders over compositor-rounded surfaces), `Button`,
`ButtonGroup`, `HeroButton`, `Toggle`, `ToggleSwitch`, `Dropdown`, `SearchableDropdown`,
`MultiSelect`, `FilterInput`, `TextField`, `NumberField`, `ConfirmDialog`, `SizedImage`,
`BackgroundMedia` (image/video), `CursorSurface`, `PointerMoveGate`, `WheelScroll`,
`IconContentBounds`, `OpticalGlyph`, `EdgeMist`, `SpeedTestOverlay`, `PluginBarApi`.

- [ ] A **dev gallery** panel that renders every component in every state, on demand.

## 7. Motion `[CORE]`

- Durations through `duration(ms)`; ease-out curves only (`easeOut` = cubic-bezier
  (0.23, 1, 0.32, 1)); never ease-in or bounce; linear only for constant motion.
- Under 300 ms; exits shorter than entrances (~180 ms in, ~120 ms out).
- Never scale from 0 — start at 0.95–0.97 with opacity 0.
- Do not animate what a single keystroke opens many times a day; it should just appear.
- `toggle animations` turns it all off (also blur and shadows).

## 8. Backend modules to build on `[CORE]`

Quickshell built-ins used by the reference shell: `Quickshell.Hyprland` (events, workspaces,
monitors, dispatch, focus grabs, global shortcuts), `Quickshell.Wayland` (layer surfaces, session
lock), `Quickshell.Io` (processes, file views), `Services.Notifications`, `Services.Polkit`,
`Services.Pam`, `Services.Pipewire`, `Services.UPower`, `Services.Mpris`, `Services.SystemTray`,
`Networking`, `Bluetooth`. **Verify** module availability on the pinned Quickshell version and keep
an adapter layer so a backend swap does not touch UI code.

## 9. Performance rules `[CORE]`

- Lazy-load panels/overlays; `keepLoaded` only where latency or correctness demands it.
- Batch subprocess work: menu `when:`/`checked:` expressions evaluate in one batched subprocess.
- Debounce file-watch reloads; synchronous reads only for tiny files where stale content would be
  wrong (see `WatchedFile`: watch first, then read).
- Budgets: keypress → visible panel < 100 ms; menu open ≈ 30 ms cold; shell start to first frame
  < 1 s; idle CPU ≈ 0.

## 10. Security rules for shell and plugins `[CORE]`

- All dynamic text rendered as plain text (`Text.PlainText`), never `AutoText` — markup-shaped
  input can load remote resources.
- Validate and bound data from network, files, IPC and command output before showing or saving.
- Fixed HTTPS sources, timeouts and size limits for any network fetch; background refresh must be
  disclosed and switchable.
- Never interpolate untrusted values into shell commands (use a quoting helper).

## 11. Logging, diagnostics and dev tooling `[CORE]` (`dev` items `[FULL]`)

- [ ] Stable journal identifier; `debug [--no-sudo] [--print]` gathers versions, packages, units,
      config errors and recent logs into one report; `debug idle` explains why the screen is awake.
- [ ] `dev link` / `dev unlink` (use a checkout instead of the installed files), `dev status`.
- [ ] `dev ui-preview` (gallery), `dev notification demo`, `dev theme preview`, `dev benchmark cli`,
      `dev benchmark theme-switcher`, `dev font`, `dev setup test`, `dev add migration`.
- [ ] An offscreen **look/preview harness**: render a widget on a bar strip, a panel, a full theme
      (background + bar + terminal + window mock) or a first-party app to an image, with QML errors
      listed, without touching the live session. This is the main visual-QA tool.

## 12. Acceptance criteria

- A keybinding opens the menu/panel with no visible delay and no process spawned.
- Editing `shell.json`, a plugin file, or the theme file applies live.
- Disabling a plugin removes its widgets/panels and revokes its API without restarting.
- Killing and restarting the shell leaves the desktop usable (bar returns, lock stays held if
  locked).
