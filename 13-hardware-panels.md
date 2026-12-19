# 13 — Hardware panels and services

Goal: every piece of hardware a laptop or desktop has is controllable from the keyboard and
visible in the bar: audio, media playback, networking, Bluetooth, power and battery, displays and
brightness, the tray, plus small conveniences (weather, keyboard layout, cameras).

Omarchy reference: `shell/plugins/panels/{audio,network,bluetooth,power,monitor,clock,weather,
elsewhen,camera}/`, `shell/plugins/services/{media,battery,nightlight}/`, `shell/services/
{BrightnessKeys,BrightnessModel}`, the `audio`, `network`, `bluetooth`, `powerprofiles`, `battery`,
`brightness`, `display`, `device`, `weather`, `camera` command groups, and hardware detection
scripts (`hw-*`).

## 1. Audio `[CORE]`

- [ ] PipeWire + WirePlumber; control through Quickshell's Pipewire module (fallback to `pamixer`
      / `wpctl` in scripts).
- [ ] Keys: volume ±5 % (±1 % with Alt), mute, mic mute; `Shift+Mute` switches to the next output
      device keeping the mute state; `Shift+Play` switches the media source/player. Every change
      shows the OSD.
- [ ] **Audio panel**: master volume + mute; output device picker; input (mic) slider, mute, device
      picker; per-application mixer (bind streams to devices); "default device" setters
      (`audio output set default`, `audio input set default`).
- [ ] Bar widgets: audio (icon + scroll), microphone (in-use indicator via node monitor) `[FULL]`.
- [ ] Device hotplug: new sinks/sources appear immediately; when a device vanishes, fall back to
      the default; `audio sink availability` for scripts.
- [ ] Bluetooth audio: auto-connect the last A2DP device `[FULL]`; codec display `[LATER]`.
- [ ] Per-hardware **speaker tuning** (PipeWire filter chains, EQ) selected by hardware match
      `[LATER]`; `restart audio` for recovery.
- [ ] Ear-protection limiter / max volume cap `[LATER]`.

## 2. Media playback `[FULL]`

- [ ] MPRIS service in the shell (Quickshell `Services.Mpris`): now-playing title/artist/cover,
      play/pause/next/previous keys, source switching when several players exist.
- [ ] Bar widget: scrolling title + artist; cover-art popup card; scroll = previous/next.
- [ ] Respects idle-inhibit from players (see `12-notifications-lock-idle.md`).

## 3. Network `[CORE]`

- [ ] NetworkManager (Quickshell `Networking` or `nmcli`); `nmtui` remains the fallback for exotic
      setups.
- [ ] **Network panel**: Wi-Fi/Ethernet state and strength, scan list (signal, security, connected
      mark), connect with password prompt (remember option), known networks with forget,
      radio/airplane toggle, Ethernet connect/disconnect/DHCP/static `[FULL]`.
- [ ] Commands: `network status`, `network wifi on|off|toggle|list|scan|connect|disconnect|forget|
      password`, `network ethernet …`, `network band [auto|2.4|5|6]`, `network password
      <interface>`, `network qr` (Wi-Fi QR for sharing), `network captive-portal` (detect + open
      browser), `restart wifi`.
- [ ] **DNS picker**: DHCP · Cloudflare · Google · Custom (via `systemd-resolved`).
- [ ] Wi-Fi QR panel `[FULL]`.
- [ ] Captive-portal detection opens the browser in a dedicated window rule `[FULL]`.
- [ ] Offline at first login → prompt to connect `[FULL]`.
- [ ] **VPN** `[FULL]`: NetworkManager VPN plugins (WireGuard/OpenVPN/import), list + toggle +
      bar indicator; mesh VPN (Tailscale) panel `[LATER]`.
- [ ] Speed test `[LATER]`; hostname setup (`setup hostname`).

## 4. Bluetooth `[CORE]`

- [ ] BlueZ (Quickshell `Bluetooth` or `bluetoothctl`); bar widget highlighted while a device is
      connected; right-click toggles the radio.
- [ ] **Bluetooth panel**: radio toggle, discovery, paired/known device list (connected, trusted,
      battery), connect/disconnect/pair/trust/untrust/forget, quick-connect for audio devices.
- [ ] Commands: `bluetooth status|on|off|toggle|list|scan|info|pair|connect|disconnect|trust|untrust`,
      `bluetooth device <mac>`, `restart bluetooth`.
- [ ] Privacy defaults: not discoverable unless pairing; `apply bluetooth privacy` `[FULL]`.
- [ ] Pairing agent service for just-works devices `[FULL]`; Obex file receive `[LATER]`.

## 5. Power and battery `[CORE]`

- [ ] UPower (Quickshell `Services.UPower`): level, time to empty/full, charging state, health;
      bar widget hidden on machines without a battery (`battery present`).
- [ ] **Power panel**: battery stats, power profile per power source (AC / battery: power-saver ·
      balanced · performance via power-profiles-daemon), charge limit, lid/suspend options,
      device info, suspend/hibernate entries.
- [ ] Commands: `powerprofiles list|set [ac|battery] <profile>|init|floor`; `battery status|low|
      present`; `battery limit on|off|once|toggle|status` (80 % charge cap per vendor) `[FULL]`.
- [ ] **Low battery**: `battery low <level>` hook → warning sound + notification; critical →
      automatic power-saver and (optionally) suspend.
- [ ] Hybrid GPU laptops: dGPU/iGPU switch (`device gpu hybrid`, `toggle hybrid gpu`) `[FULL]`.
- [ ] Suspend/hibernate/lid handling lives in `12-notifications-lock-idle.md`.

## 6. Displays and brightness `[CORE]`

- [ ] **Display panel**: brightness slider, keyboard backlight, laptop display on/off, mirroring
      on/off, layout presets, per-monitor scale/resolution/refresh/rotation pickers, night light
      toggle and schedule, text size.
- [ ] Brightness keys handled by the shell so the OSD is instant: display (backlight; DDC/CI for
      external monitors `[FULL]`), keyboard backlight (up/down/cycle/mute), fine steps with Alt,
      min/max with Shift.
- [ ] Monitor commands and saved per-monitor settings — see `03-hyprland-config.md` §8.
- [ ] **Night light**: toggle (`toggle nightlight`), schedule via hyprsunset-style config
      (`hyprsunset.conf` profiles, `restart hyprsunset`), bar indicator.
- [ ] Zoom keys (cursor zoom factor); screen-share picker themed (`14`).
- [ ] HDR / VRR / 10-bit / wide gamut `[LATER]`; colour profiles `[LATER]`.

## 7. System tray `[CORE]`

- [ ] StatusNotifierItem host (Quickshell `Services.SystemTray`) in a hover-revealed drawer in the
      bar; item icons, tooltips, left/middle/right click and context menus (DBusMenu).
- [ ] Item management: hide/show specific items (`tray context menu <item-id>`).
- [ ] Legacy XEmbed tray icons: unsupported — document `[LATER]`.

## 8. Keyboard layout, input methods, devices `[CORE]` (IME `[FULL]`)

- [ ] Keyboard-layout bar widget and `Super+I` / `Super+Shift+I` cycling; layout set up through
      `setup keyboard` (writes the layouts file consumed by the compositor config).
- [ ] Input-method framework (fcitx5) with a status indicator, `input method status|cycle|
      configure`, CJK setup wizard; IME-aware bindings (`03` §9, `04` §3).
- [ ] Device toggles: touchpad, touchscreen on/off/toggle (function keys and commands, state as
      toggles), keyboard top-row mode, touchpad haptics level on supported hardware.

## 9. Cameras and microphones `[FULL]` (extras `[LATER]`)

- [ ] Camera in-use bar widget (PipeWire video source monitor) and mic in-use indicator.
- [ ] Camera relay / v4l2 loopback for effects `[LATER]`; image tuning (brightness, gamma…) per
      hardware `[LATER]`; camera guard (LED/privacy kill switch) `[LATER]`.

## 10. Weather and world clock `[FULL]`

- [ ] Weather widget: icon + temperature; forecast panel; location set with `weather location
      --set <place>`; data from a keyless provider (e.g. Open-Meteo + geocoding), cached,
      refreshed on a slow timer only while the panel/widget is visible, with network use disclosed
      and switchable.
- [ ] World clock widget: chosen cities, day/night, mini globe, city search; state in
      `shell.json` (cities with IANA zones).

## 11. Drives, disks, power buttons `[FULL]`

- [ ] Automount removable drives (UDisks2), notifications with "Open" (in the file manager);
      drive info; encrypted-drive keyfile unlock at login `[FULL]`; change disk encryption
      password (`drive password`).
- [ ] Disk usage viewer (treemap) `[FULL]`; disk speed test `[LATER]`.
- [ ] Hardware detection library (`hw-*`): small predicates (is laptop, has NVIDIA, hybrid GPU,
      vendor/model match, touchpad, fingerprint reader, software rendering) used by config,
      installer and panels to show only relevant rows.

## 12. Acceptance criteria

- Every key in `04-keybindings.md` under "Media and hardware keys" works on a laptop with media
  keys and through the commands on a keyboard without them; each shows the OSD.
- Audio/network/Bluetooth/power/display panels each complete their main task (switch device,
  join a Wi-Fi, connect a headset, change profile, change brightness) with the keyboard only.
- A desktop without Bluetooth, battery or backlight shows no broken widgets or empty panels.
