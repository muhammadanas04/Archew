# 07 — Menus, panels, overlays, OSD

Goal: everything the shell draws **on demand**: the keyboard-driven **command menu** (the hub of
the desktop), the **panels** that hang off bar widgets, fullscreen **overlays**, the **OSD**, and
the **system menu**.

Omarchy reference: `shell/plugins/menu/`, `shell/plugins/panels/*`, `shell/plugins/osd/`,
`shell/plugins/{emojis,clipboard,image-picker,reminders}/`, and the menu definition
`/usr/share/omarchy/default/omarchy/omarchy-menu.jsonc` (492 ids).

## 1. The command menu `[CORE]`

The single most important UI: `Super+Space` opens a fuzzy-searchable list of everything the desktop
can do, organised in nested routes.

- [ ] **Definition is data**, not code: a JSONC file of routes. Default file ships in the package;
      users extend/override through `~/.config/archew/extensions/archew-menu.jsonc` (dotted ids
      imply hierarchy; reusing an id overrides that row). Both files are watched; edits apply
      without restart.
- [ ] Row schema: `label`, `icon` (icon-font glyph), `action` (shell command string), `when`
      (show only if command succeeds), `checked` (show check mark), `disabled`, `aliases`
      (extra search terms), `alt` (alternative action while Alt is held), `description`.
      Sections have a `title`.
- [ ] `when`/`checked`/`disabled` expressions are evaluated **in one batched subprocess** per
      refresh, never one process per row.
- [ ] Navigation: type to fuzzy-search across labels and aliases; arrows/Tab/Shift+Tab; Enter runs;
      Backspace/Esc goes back one level and closes at root; `?` shows help; rows that open a
      submenu are marked. Selected row shows its action/hint.
- [ ] Open from the bar's menu widget (grows out of it, like other panels) or centred on the
      focused monitor when summoned by key. Target ≈ 30 ms cold.
- [ ] Sub-menus that are **dynamic providers**: apps, fonts, kernels, languages, backups,
      themes — computed by a command that prints rows as JSON.
- [ ] Special modes: **keybindings search** (every live binding; default route for `Super+K`),
      dmenu-style `select` (pick one line) and `input` (type a value) so scripts can ask the user
      for a choice without a terminal.
- [ ] Commands: `menu toggle|summon|close|refresh|ping [route]`.
- [ ] **Alt actions** and **check marks** make one menu serve as a settings UI (exclusive options
      such as bar position show a check mark on the current value).

### Menu map to ship (AI and dictation rows removed) `[CORE]` unless noted

```
root
├─ Apps                               (app launcher)
├─ Appearance
│  ├─ Theme · Background · Font · Icons
│  ├─ Menu bar: Hide/Show · Position (top/bottom/left/right)
│  │            · Background (opaque/glassy/clear)
│  │            · Indicators (battery %, clock formats ×15)
│  ├─ Windows: Gaps on/off · Corners (theme/sharp/rounded)
│  │           · Transparency (opaque/transparent/glassy) · One-window ratio
│  ├─ Workspace layout (tiling/floating/scrolling)
│  ├─ Animations on/off
│  └─ Branding: About (text/image/default) · Screensaver (text/image/default)
├─ Trigger
│  ├─ Toggle: Stay awake · Notifications/silence · Night light · Screensaver · Crash capture
│  ├─ Emoji · Clipboard history · Reminder
│  ├─ Capture: Screenshot · Screenrecord (no audio / desktop audio / + mic / + webcam / stop)
│  │           · Text (OCR) · QR · Colour
│  ├─ Share (clipboard/file/folder/receive) · Transcode
│  ├─ Hardware: Laptop display · Mirror display · GPU (dGPU/iGPU) · Touchpad · Touchpad haptics
│  │            · Touchscreen
│  ├─ Tests: network speed test · disk speed test
│  └─ Reminder: set · show · clear
├─ Setup
│  ├─ Defaults: Browser · Terminal · Editor
│  ├─ Plugins: enable · disable · add · clone · remove
│  ├─ Security: Fingerprint · FIDO2 · SSH server · SSH agent · Sudoless docker
│  │            · Passwordless sudo · Passwordless login · Secure Boot
│  ├─ Config: open Hyprland / night-light / Compose config in the editor
│  ├─ Keyboard: keybindings file · keyboard inputs · input methods
│  ├─ Input wizard · Region: language · formats · timezone
│  ├─ Network: DNS (DHCP/Cloudflare/Google/Custom) · hostname · Wi-Fi QR
│  └─ Git (name/email)
├─ Install   (curated, optional): packages · CLI tools · services (password managers, sync,
│            messaging, VPN) · dev environments · editors · style (theme/background/icons/fonts)
│            · gaming launchers · browsers · web app · terminal · TUI · AUR helper · preinstalls
├─ Remove    mirrors Install + themes/icons + security features + factory reset
├─ Update    update now · kernel · reset config to default (per component)
│            · extra themes/icons · restart process (browser, shell…) · restart hardware
│            (audio, Wi-Fi, Bluetooth, trackpad) · firmware · disk password · time
├─ Learn     keybindings · about/manual · Hyprland docs · community
└─ System    about · screensaver · lock · suspend · hibernate · logout · backups (restore)
             · reboot · reboot to firmware · shutdown
```

## 2. Panels `[CORE]`

A panel hangs off its bar widget (or opens at the focused monitor when summoned by key). Built on
the shared `KeyboardPanel`: grows from the widget and fades, morphs into a neighbouring panel in
the same bar section, grows to fit content that arrives late, closes on outside click/Esc, only
one open per bar section.

- [ ] Every panel: keyboard cursor (arrows), scrollable lists, search where the list is long,
      sliders adjustable with arrows, clear empty/error states, RTL-aware.
- [ ] A **panel key catcher** holds keyboard focus while open (compositor focus grab) so typed
      keys reach the panel, not the window behind.

| Panel | Contents `[CORE]` |
|---|---|
| **Audio** | master volume slider, mute, output-device picker, input (mic) slider + mute + picker, per-app mixer, "test"/balance `[LATER]` |
| **Bluetooth** | radio toggle, discovery toggle, device list with connected/trusted/battery state, connect/disconnect/pair/forget, codec info `[LATER]` |
| **Display** | brightness slider, keyboard backlight, laptop display on/off, mirroring on/off, layout presets, per-monitor scale/resolution/refresh/rotation pickers, night light toggle + schedule, text size, link to full display settings |
| **Network** | Wi-Fi/Ethernet state, scan list with signal and security, connect (password prompt), known networks (forget), airplane mode, DNS picker, Wi-Fi QR, VPN list `[FULL]` |
| **Power** | battery level/time/health, charging state, power profile per power source, charge limit `[FULL]`, lid/suspend options, device info, suspend/hibernate |
| **Clock / calendar** | month grid, ISO week numbers, month stepping, today highlight, world-clock selection |
| **World clock** `[FULL]` | chosen cities with local times and day/night, mini globe, city search |
| **Weather** `[FULL]` | current conditions + multi-day forecast for the chosen location, set location |
| **Emoji** (as panel or overlay) | searchable emoji list, insert into the active app |
| **Camera** `[LATER]` | camera in use/relay status |

## 3. Overlays (fullscreen layers) `[CORE]` / `[FULL]`

| Overlay | Purpose |
|---|---|
| **Clipboard history** `[CORE]` | search, preview (text and images), paste or copy the chosen entry, delete, clear |
| **Image picker** `[CORE]` | fullscreen image-grid carousel used by the wallpaper and theme pickers and any caller with a directory of images. Renders only visible slices (+1 prefetch), decodes asynchronously at card size, low-priority thumbnail worker. File-based selection round trip (caller passes `selectionFile` + `doneFile`), IPC `open`/`cancel`, stays loaded |
| **Emoji picker** `[FULL]` | search by name/keywords; inserts into the focused app (copy + type) |
| **Reminder flow** `[FULL]` | set a reminder from natural durations and a label; show/clear |
| **Keybindings cheat sheet** `[CORE]` | grouped table of every live binding; searchable |
| **Confirm dialog** `[CORE]` | used by destructive rows (shutdown, factory reset, format): Enter confirms, Esc cancels, safe default focus |

## 4. OSD `[CORE]`

- [ ] Volume and brightness changes show a compact overlay (icon + level bar) that fades after
      ~1 s; repeated keys move the same overlay (no stacking).
- [ ] States: muted, mic muted, keyboard backlight, night light on/off, stay-awake, layout switch,
      workspace layout change. Keep OSDs minimal — a thin bar near the active monitor's corner.
- [ ] OSD is suppressible (`osd` command; setting) and never steals focus or appears on the lock
      screen unless the action was `locked`.

## 5. System menu `[CORE]`

`Super+Escape` or the power button: lock, suspend, hibernate (if available), logout, backups →
restore, reboot, reboot to firmware, shutdown, plus About (version, hardware summary) and
screensaver. Destructive rows confirm first. `logout|reboot|shutdown` typed on the CLI route here
too.

## 6. UX rules for all shell surfaces `[CORE]`

- Open and close with the same key; Esc always closes one level.
- Nothing steals focus from a typing user unless summoned by an explicit key.
- All text plain-text rendered; all lists keyboard-navigable; all colours/spacing from tokens.
- Panels must look right in light and dark themes, at base size 9–20, and mirrored for RTL.
- Long operations (scan Wi-Fi, pair Bluetooth) show progress and can be cancelled with Esc.
- Errors appear inside the panel ("Wi-Fi adapter not found", "No networks — scan again"), never
  only in a log.

## 7. Acceptance criteria

- From a cold shell, `Super+Space` → menu visible in ≤ 50 ms; typing "theme" filters to the theme
  rows; Enter applies; the bar and windows re-colour live.
- Every route in the menu map exists, is reachable, and its `when:` conditions are correct on a
  laptop without Bluetooth and on a desktop without a battery.
- Each panel can be operated end-to-end with the keyboard only.
