# 14 — Capture and clipboard

Goal: grab anything on screen — a region, a window, the whole screen, a colour, text, a QR code, a
recording with or without audio and webcam — from the keyboard, with instant feedback, saved and
copied by default; and keep a searchable clipboard history.

Omarchy reference: **Omasnap** (screenshots and annotation, Qt Widgets + layer-shell, modes
`smart|region|windows|fullscreen|scroll`), `capture-*` scripts, `gpu-screen-recorder` (recording),
`hyprpicker` (colour), `tesseract` (OCR), `zbar` (QR), shell plugin `clipboard/`
(`capture.sh`, `persist.sh`, `sweep.sh`, `ClipboardHistory.js`, overlay).

## 1. Screenshots `[CORE]`

- [ ] One tool, several modes — `capture screenshot [smart|region|windows|fullscreen|scroll] [copy|save]`:
  - **region** (default of *smart*): freeze the screen, drag a rectangle (dimensions shown), Enter
    or release to capture;
  - **window** (Enter in the selection overlay): pick a window by hover or with arrow keys / Tab;
  - **fullscreen** (Ctrl+Enter): whole monitor;
  - **scroll** `[LATER]`: stitch a scrolling region.
- [ ] Keys: `Print` → smart flow; `Super+Ctrl+Alt+C` alias; colour picker `Super+Print`; OCR
  `Super+Ctrl+Print`; recording `Alt+Print`.
- [ ] The selection overlay is a **layer surface** (namespace `selection`): the compositor enables
  its keys only while such a layer is open (`04-keybindings.md` §6).
- [ ] **Destination**: by default save to `~/Pictures/Screenshots` **and** copy to the clipboard,
  then show a notification with the thumbnail and **Open** / **Edit** actions. `copy` or `save`
  goes straight to that destination. Directory overridable by env/config; `autosave = false` →
  copy only with a 10-second preview.
- [ ] **Annotation** `[FULL]`: `--editor=overlay` (draw on the frozen screen) or `--editor=window`;
  arrow, rectangle, ellipse, freehand, highlight, text, blur/pixelate, numbered steps; undo/redo;
  copy or save when done.
- [ ] Correctness: multi-monitor, mixed scale (HiDPI + 1080p), rotated outputs, cursor inclusion
      toggle `[FULL]`, layer surfaces and bar included, Xwayland windows, fractional scaling — the
      saved image must match what is on screen pixel-for-pixel.
- [ ] Naming: `Screenshot_YYYY-MM-DD_HH-MM-SS.png` (no collisions); PNG default; JPEG option
      `[LATER]`.
- [ ] Performance: overlay visible in < 150 ms; capture on release without visible delay; works on
      software rendering.
- [ ] Implementation choice: own tool on `wlr-screencopy`/grim libraries, or scripts on
      `grim` + `slurp` + `swappy` as the minimal first version.

## 2. Screen recording `[CORE]` (webcam overlay `[FULL]`)

- [ ] `capture screenrecord [--fullscreen] [--with-desktop-audio] [--with-microphone-audio]
      [--with-webcam [--webcam-device=] [--webcam-size=]] [--resolution=]` and `--stop-recording`.
      Without `--fullscreen` a region picker opens first.
- [ ] Keys: `Alt+Print` toggles start/stop; menu rows: no audio · desktop audio · desktop +
      microphone · desktop + microphone + webcam · stop.
- [ ] **Recording indicator** in the bar (red dot indicator + tray item) with "Stop recording"
      action — a recording must never be invisible.
- [ ] Output to `~/Videos/Screencasts` (configurable); notification on finish with the path and
      **Open**; a debug mode writes a log for bug reports.
- [ ] Engine: `gpu-screen-recorder` (hardware encoders) with a software fallback (`wf-recorder`);
      pick automatically.
- [ ] Webcam overlay `[FULL]`: picture-in-picture bubble; size adjustable with keys
      (`Super+Alt+[` / `]`) and `capture webcam resize smaller|larger|reset|small|medium|large`;
      device picker.
- [ ] Screencast for apps: `xdg-desktop-portal-hyprland` + a themed share picker
      (`xdph.conf` → `custom_picker_binary`), indicator while a screencast is active `[FULL]`.

## 3. Colour picker, text capture, QR `[FULL]`

- [ ] Colour picker (`Super+Print`): hover shows magnifier + hex; click or Enter copies the colour
      to the clipboard and shows a notification; Esc cancels.
- [ ] OCR (`Super+Ctrl+Print`): select a region, extracted text goes to the clipboard (tesseract;
      ship at least English data, more languages as optional packages).
- [ ] QR (`capture qr`): select a region, decoded text goes to the clipboard (zbar).
- [ ] QR **generation** (Wi-Fi sharing) — see `13-hardware-panels.md`.

## 4. Clipboard manager `[CORE]`

- [ ] **Capture**: a user process watches the clipboard (Wayland data-control / `wl-paste
      --watch`), stores text entries in `clipboard-history.json` and images as files in
      `clipboard-images/`; skips clipboard managers' password hints and null/empty content; bounded
      (max entries, max image size); sweeps old images.
- [ ] **Overlay** (`Super+Ctrl+V`): searchable list (text previews, image thumbnails), arrows +
      Enter to **paste** into the focused app (copy to clipboard + send paste), copy instead of
      paste with a modifier, delete entry, clear all, pinned entries `[LATER]`.
- [ ] `clipboard paste text|file` helpers for scripts (paste a path or text as if typed).
- [ ] Universal copy/cut/paste keys — `04-keybindings.md` §5.
- [ ] Persistence across reboots; optional private/incognito mode that pauses capture `[FULL]`.

## 5. Sharing `[FULL]`

- [ ] LocalSend integration: `share file <path…>`, `share folder <path>`, `share clipboard`,
      `share receive`; menu **Trigger → Share**; firewall rule for its port.
- [ ] Taildrop/mesh-VPN file send/receive `[LATER]`; transcode-to-share (resize/re-encode
      pictures/videos) `[LATER]`.

## 6. Emoji picker `[FULL]`

- [ ] `Super+Ctrl+E`: searchable emoji list (by name and keywords); Enter copies and **types** the
      emoji into the focused app (clipboard + synthetic key); `menu emoji insert` for scripts.

## 7. Tests and acceptance

- [ ] Automated: screenshot of a known layout produces the expected pixel size on two monitors with
      different scales; clipboard capture handles 10 000 copies without growth beyond the limit;
      recording produces a playable file with audio when requested.
- [ ] Manual: every key in this file works on a laptop and a multi-monitor desktop; the bar shows
      the recording indicator for the whole recording.
- [ ] Acceptance: `Print` → drag → notification with thumbnail; `Super+Ctrl+V` lists the last
  copies; `Alt+Print` starts and stops a recording with the indicator visible.
