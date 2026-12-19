# 04 — Keybindings

Goal: a complete, mnemonic, conflict-free default keymap where **everything** is reachable from the
keyboard, plus the machinery that makes bindings fast (no process spawn on the hot path),
discoverable (cheat sheet, keybinding menu), and safe to change (rebind API, validation).

Omarchy reference: `/usr/share/omarchy/default/hypr/bindings/*.lua`, the `o.bind` helper, and
`default/omarchy/shortcuts` (the list of targets routed straight to the shell). `omarchy menu
keybindings --print` prints the live table.

## 1. Modifier grammar `[CORE]`

| Tier | Meaning | Examples |
|---|---|---|
| `Super + key` | instant, many times a day | focus, workspaces, close, menu |
| `Super + Shift + key` | apps and less-frequent window actions | browser, file manager, calculator, move window |
| `Super + Ctrl + key` | panels and menus | audio, network, theme menu, lock |
| `Super + Alt + …` | the "back"/variant of a Super action | previous layout, scratchpad move, fine resize |
| `Super + Shift + Ctrl + …` | rare, potentially disruptive | theme menu, dismiss notifications, record |
| Media/hardware keys (`XF86*`), bare or with `Alt`/`Shift` | volume, brightness, playback; `Alt` = fine step, `Shift` = alternate action | ±1 % volume, next output device |
| `Print`, lid switches, power button | capture and hardware events | screenshot, lock on lid close, power menu |

Rules:

- `Super` is the only leader; leave `Ctrl`/`Alt` alone inside apps except for the deliberate
  universal clipboard keys.
- Bind digits and layout-sensitive symbols by **keycode** (`code:10`–`code:19` for 1–0, `code:20`
  minus, `code:21` equal, `code:34`/`code:35` brackets, `code:49` grave, `code:201` pause) so the
  map survives non-US layouts.
- Every binding has a human description — it is what the cheat sheet and the menu show.
- Anything that opens with a key also closes with the same key (menus and panels toggle).
- Bindings that must work on the lock screen use `{ locked = true }` (volume, brightness, media,
  power button, lid).
- Do not bind around the tmux prefix: `Ctrl+Space` in a terminal is passed through when no input
  method consumes it.

## 2. Action kinds `[CORE]`

A binding's action is one of:

| Form | Behaviour |
|---|---|
| `"command args"` | run a shell command |
| `hl.dsp.…(...)` | a compositor dispatcher |
| Lua function | arbitrary logic (context-sensitive actions) |
| `{ launch = "app", focus = "^class$" }` | launch (or focus if already open) |
| `{ default = "browser" }` | the user's default for a role: `browser`, `editor`, `files`, `files-cwd`, `terminal-tmux`… |
| `{ webapp = "https://…", focus = true }` | open (or reuse) a web-app window |
| `{ tui = "btop", focus = true }` | run a terminal program in its own (floating) window |
| `{ menu = "theme" }` | toggle a menu route |
| `{ panel = "archew.network" }` | toggle a shell panel |
| `{ panel_at = "right:3" }` | toggle the 3rd widget's panel in the bar's right section |
| `{ ipc = "media.next" }` | argument-free IPC call into the shell |
| `{ audio = "raise" }`, `{ brightness = "lower" }` | routed to the shell's OSD-aware handlers |

## 3. Default keymap `[CORE]`

Proposed defaults for Archew (same scheme as Omarchy unless noted). `code:` equivalents are
listed once in §1.

### Windows

| Keys | Action |
|---|---|
| `Super+Q`, `Super+W` | Close window |
| `Ctrl+Alt+Delete` | Close all windows on the workspace |
| `Super+J` | Toggle split orientation |
| `Super+T` | Toggle floating / tiling |
| `Super+F` | Full screen |
| `Super+Ctrl+F` | Tiled full screen (maximise within the bar) |
| `Super+Alt+F` | Full width |
| `Super+O` | Pop window out (float + pin) |
| `Super+Home` / `Super+Alt+Home` | Restore / save window width |
| `Super+← → ↑ ↓` | Focus window in direction |
| `Super+Shift+← → ↑ ↓` | Swap window in direction |
| `Super+minus` / `Super+equal` | Grow / shrink width 100 px |
| `Super+Shift+minus` / `Super+Shift+equal` | Shrink up / grow down 100 px |
| `Super+Alt+minus/equal` · `Super+Ctrl+minus/equal` | same with 25 px · 300 px |
| `Super` + left-drag · `Super` + right-drag | Move window · resize window |
| `Alt+Tab` / `Alt+Shift+Tab` | Cycle windows next / previous (raised on top) |
| `Super+G` | Toggle grouping (tabbed windows) |
| `Super+Alt+G` | Move window out of group |
| `Super+Alt+← → ↑ ↓` | Move window into the group in that direction |
| `Super+Alt+Tab` / `Super+Alt+Shift+Tab` | Next / previous window in group |
| `Super+Ctrl+←/→` | Group focus left / right |
| `Super+Alt+1…5` | Switch to window N in the group |
| `Super+Alt+scroll` | Cycle windows in the group |
| `Super+Backspace` | Toggle transparency of the active window |
| `Super+Shift+Backspace` | Toggle gaps |
| `Super+Ctrl+Backspace` | Toggle single-window square aspect |

### Workspaces

| Keys | Action |
|---|---|
| `Super+1…0` | Switch to workspace 1–10 |
| `Super+Shift+1…0` | Move window to workspace |
| `Super+Shift+Alt+1…0` | Move window silently (don't follow) |
| `Super+Tab` / `Super+Shift+Tab` | Next / previous workspace |
| `Super+Ctrl+Tab` | Former workspace |
| `Super+scroll` | Next / previous workspace |
| `Super+S` · `Super+Alt+S` | Toggle scratchpad (shows hidden windows) · hide the active window in the scratchpad |
| `Super+grave` · `Super+Shift+grave` | Toggle drop-down console · move window into it |
| `Super+L` / `Super+Alt+L` · `XF86Display` | Cycle layout forward / back |
| `Super+Shift+Alt+← → ↑ ↓` | Move workspace to that monitor |
| `Super+Shift+Ctrl+← → ↑ ↓` | Move window to that monitor |
| `Ctrl+Alt+Tab` / `Ctrl+Alt+Shift+Tab` | Focus next / previous monitor |
| `Super+slash` / `Super+Alt+slash` | Monitor scaling up / down |

### Apps

| Keys | Action |
|---|---|
| `Super+Enter` | Terminal |
| `Super+Shift+Enter`, `Super+Shift+B` | Browser |
| `Super+Shift+Alt+B` | Private browser window |
| `Super+Shift+F` · `Super+Alt+Shift+F` | File manager · file manager in the active window's directory |
| `Super+Shift+N` | Editor |
| `Super+Shift+Q`, `XF86Calculator` | Calculator |
| `Super+Shift+T` | Activity monitor (system monitor TUI) |
| `Super+Shift+D` | Containers TUI, only if installed |
| `Super+Alt+Enter` | tmux session, only if installed |
| `Super+Alt+Space` | App launcher |

### Menu, appearance, desktop

| Keys | Action |
|---|---|
| `Super+Space`, `Super+Pause` | Main menu |
| `Super+Escape`, power button | System menu (lock, suspend, logout, reboot, shutdown…) |
| `Super+K` | Keybindings cheat sheet |
| `Super+Shift+Space` | Toggle bar |
| `Super+Ctrl+Space`, `Super+Ctrl+W` | Background switcher |
| `Super+Ctrl+T`, `Super+Shift+Ctrl+Space` | Theme menu |
| `Super+Ctrl+O` | Toggle menu (stay awake, silence notifications, night light, screensaver…) |
| `Super+Ctrl+H` | Hardware menu (laptop display, mirroring, touchpad, touchscreen) |
| `Super+Ctrl+Alt+F` | Full-screen desktop (hide bar and gaps together) |

### Panels

| Keys | Action |
|---|---|
| `Super+Ctrl+A` | Audio |
| `Super+Ctrl+B` | Bluetooth |
| `Super+Ctrl+D` | Display |
| `Super+Ctrl+N` | Network |
| `Super+Ctrl+P` | Power |
| `Super+Ctrl+Alt+D` | Calendar |
| `Super+Ctrl+Alt+E` | World clock |
| `Super+Ctrl+1…9` | Open the panel of the Nth widget in the bar's right section |

### Capture, clipboard, sharing

| Keys | Action |
|---|---|
| `Print` | Screenshot |
| `Alt+Print` | Start / stop screen recording |
| `Super+Print` | Colour picker |
| `Super+Ctrl+Print` | Text from screen (OCR) |
| `Super+Ctrl+C` | Capture menu |
| `Super+Ctrl+E` | Emoji picker |
| `Super+Ctrl+V` | Clipboard history |
| `Super+A` / `Super+C` / `Super+X` / `Super+V` | Select all / copy / cut / paste (terminal-aware) |
| `Super+Ctrl+S` | Share menu |
| `Super+Ctrl+period` | Transcode for sharing |

### Notifications, reminders, information

| Keys | Action |
|---|---|
| `Super+comma` | Dismiss, invoke or focus the last notification |
| `Super+Alt+comma` | Dismiss last |
| `Super+Shift+comma` | Dismiss all |
| `Super+Ctrl+comma` | Control notifications with the keyboard |
| `Super+Shift+Alt+comma` | Notification history |
| `Super+Ctrl+Alt+comma` | Toggle notification silencing |
| `Super+Ctrl+R` / `Super+Ctrl+Alt+R` / `Super+Shift+Ctrl+R` | Set / show / clear reminders |
| `Super+Ctrl+Alt+T` / `…B` / `…W` | Show time / battery remaining / weather as a notification |

### System

| Keys | Action |
|---|---|
| `Super+Ctrl+L` | Lock |
| `Super+Ctrl+I` | Toggle locking when idle |
| `Super+Ctrl+Delete` | Toggle the laptop's own display |
| `Super+Ctrl+Alt+Delete` | Toggle mirroring to external displays |
| `Super+Ctrl+Z` / `Super+Ctrl+Alt+Z` | Zoom in / reset zoom |
| `Super+I` / `Super+Shift+I` | Next / previous keyboard layout |
| `Super+Alt+[` / `Super+Alt+]` | Webcam overlay smaller / larger while recording |
| `Ctrl+Space` (in a terminal) | Passed through to the terminal (tmux prefix) when no IME is active |

### Media and hardware keys

| Keys | Action |
|---|---|
| Volume up / down · `Alt+` same | ±5 % · ±1 % |
| Mute · `Shift+Mute` | Toggle mute · switch to next output device (keeping mute state) |
| Microphone mute | Toggle microphone mute |
| Brightness up / down · `Alt+` same · `Shift+` same | ±5 % · ±1 % · min / max |
| Keyboard brightness up / down / backlight key | Keyboard backlight step / cycle |
| Touchpad on / off / toggle keys | Enable / disable touchpad |
| Play/pause, Next, Previous | Media control |
| `Alt+Play`, `Alt+Shift+Play` | Next / previous track |
| `Shift+Play`, `Shift+Pause` | Switch media source (player) |
| Eject key | Eject removable media |
| Lid open / close | Clamshell handling: lock on close, restore panel on open |

### Keys deliberately left free

Omarchy also binds `Super+Ctrl+X` and `Super+Shift+Ctrl+A` (AI agent panel/launcher), a block of
`Super+Shift+<letter>` keys to preinstalled web apps, and `Super+M` to minimise a window into its
dock. These are **out of scope** — Archew has no dock, and a window is tucked away with the
scratchpad instead. Leave the keys free, and ship the web-app ones as commented examples in the
user's `bindings.lua` template so users can bind their own web apps with
`{ webapp = "https://…", focus = true }`.

## 4. Global shortcuts: the fast path `[CORE]`

- [ ] The shell registers Hyprland **global shortcuts** for every menu route, panel, volume and
      brightness action and argument-free IPC call, e.g. `menu root`, `panel archew.network`,
      `audio raise`, `brightness lower`, `ipc media.next`, `ipc notifications.showHistory`,
      `panelAt right:1…9`.
- [ ] A binding whose target is registered is dispatched straight to the running shell — no
      process is spawned per keypress. A target missing from the list still works through the
      `archew-shell` command.
- [ ] The list is data (one line per shortcut in a file), read by both the compositor helper and
      the shell, so the two cannot drift.

## 5. Universal clipboard `[CORE]`

- [ ] `Super+C/X/V/A` send `Ctrl+C/X/V/A` to the active window. If the active window is tagged
      `terminal`, send `Ctrl+Shift+C/V` instead (terminals reserve `Ctrl+C` for interrupt).
- [ ] Key state is sent down, then released after a short timer, so apps see a real key press.
- [ ] `paste` is also exposed as a helper for other bindings (e.g. paste from clipboard manager).

## 6. Contextual bindings `[FULL]`

- [ ] Bindings that exist only while a layer is open (e.g. the screenshot selection overlay:
      `Enter` = window, `Ctrl+Enter` = fullscreen, `Tab` = next window, arrows = pick window) are
      created disabled and enabled on the compositor's `layer.opened` event for that namespace,
      disabled on `layer.closed`.
- [ ] Reference-count multiple layers of the same namespace.

## 7. Help and discoverability `[CORE]`

- [ ] **Keybindings menu** (`Super+K`): searchable list of every live binding grouped by area,
      showing keys, description, and the action's command. Backed by
      `archew menu keybindings --print` so scripts can read it too.
- [ ] **First-run cheat sheet**: after first login show a compact overlay: `Super+Space` menu,
      `Super+Enter` terminal, `Super+K` all keys, `Super+1..0` workspaces, `Super+Shift+…` apps.
- [ ] Every panel and dialog documents its own keys (`?` overlay in first-party apps).
- [ ] The "Learn" section of the menu links to the keybinding reference, the Hyprland wiki and the
      project docs.

## 8. Rebinding and customization `[CORE]`

- [ ] User file `~/.config/hypr/bindings.lua` with `o.bind(keys, description, action)` to add,
      `o.rebind(...)` to replace an existing binding (it removes the old one first),
      `o.unbind(keys)` to remove.
- [ ] Before rebinding, a tool must list the existing binding for those keys and tell the user
      what it was.
- [ ] Flags to disable groups of defaults: all bindings, or only preinstalled-app bindings.
- [ ] `omarchy`-style command to open the bindings file in the editor; changes apply on save
      (auto-reload) and are validated with `hyprctl configerrors`.
- [ ] `setup keyboard` wizard: pick layouts interactively; it updates the input config.

## 9. Testing `[CORE]`

- [ ] A test loads the whole config (against the stub `hl`/`o` API) and fails on any config
      error; the live config is additionally checked on the host with `hyprctl configerrors`
      after every reload.
- [ ] A **collision check** parses the binding table and fails on duplicate `keys + mouse`
      combinations that are not intentional toggles.
- [ ] A baseline test compares the printed binding table against a reviewed baseline, so accidental
      key changes are caught in review.
- [ ] Manual matrix: US layout + one non-Latin layout + one non-QWERTY Latin layout; laptop with
      media keys; keyboard without media keys.

## 10. Pitfalls

- Two dispatchers on the same key are not merged by Hyprland — combine them in one Lua action.
- A binding to a symbol name (e.g. `MINUS`) differs per layout; `code:20` does not.
- `Super+comma`/`period`/`slash` need `keyboard.key("COMMA")`-style resolution on some layouts;
      use the helper, not literals.
- Bindings on the lock screen must be `locked`, or volume/brightness die on the lock screen.
- Do not bind anything a first-party app uses for typing; single-key shortcuts inside apps are
  disabled while a text field has focus.
