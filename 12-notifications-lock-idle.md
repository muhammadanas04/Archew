# 12 — Notifications, lock screen, idle, reminders

Goal: the shell owns three always-on services that a desktop cannot live without: a notification
daemon, a lock screen, and an idle/screensaver/DPMS controller — all themed, keyboard-controlled,
and robust (a crash must never leave the session unlocked).

Omarchy reference: `shell/plugins/notifications/` (service + `Toast`, `DeedButton`, `Delivery`,
`Detect`, `Icons`, `Layout`, `Markup`, `Security`, `Store`), `shell/plugins/lock/` (service +
`LockView`, `FingerprintModel`), `shell/plugins/services/idle/` (+ `screensaver.py`),
`shell/plugins/reminders/`; state `notifications/{history,live,quiet}.json`.

## 1. Notification daemon `[CORE]`

Runs inside the shell as the `org.freedesktop.Notifications` server (no mako/dunst).

### Protocol
- [ ] `Notify(app_name, replaces_id, app_icon, summary, body, actions, hints, expire_timeout)` →
      id; `CloseNotification(id)`, `GetCapabilities`, `GetServerInformation`; `NotificationClosed`
      signal with reason (expired / dismissed / requested / undefined); `ActionInvoked` signal.
- [ ] Hints: `urgency`, `category`, `icon-image` / `image-data` / `image-path`, `desktop-entry`,
      `progress` (0–1 or -1), `resident`, `transient`, `suppress-sound`, `sound-name`,
      `action-icons`, `x-kde-origin-name`, `sender-pid`.
- [ ] `expire_timeout` honoured: -1 = server default, 0 = never; critical urgency never times out.
- [ ] `replaces_id` updates the existing toast in place (progress bars for file copies, media
      metadata).

### Security (non-negotiable)
- [ ] Summary and body are **plain text**: strip markup (optionally keep bold/italic/links through a
      strict whitelist that never produces remote loads). Never render `AutoText`.
- [ ] Images: only `file://` and inline data, size-limited and down-scaled; never fetch remote URLs.
- [ ] Action keys validated against the notification's declared actions; app identity from
      `sender-pid`/`desktop-entry`, not from the body text.
- [ ] A notification cannot trigger a shell command by itself; actions only return the action key to
      the caller.

### UX
- [ ] Toasts stack below the bar on the focused monitor (or the monitor the bar's notification
      corner is on), newest at the bottom, max N visible (rest queued).
- [ ] Toast layout: app icon (from `desktop-entry`, else image, else fallback), summary, body (≤ 3
      lines, expandable), optional large image, inline action buttons, close button, countdown
      ring/progress bar that pauses on hover; critical toasts use the urgent colour.
- [ ] Same-app notifications group into a stack ("3 new from X"); clicking expands.
- [ ] Click = invoke the default action (if any) and close; keyboard: dismiss one/all, act on last,
      open history, toggle silencing (`04-keybindings.md`).
- [ ] **History** (`history.json`): list of past notifications with timestamps, reopen/replay
      action, clear; survives restart.
- [ ] **Silencing / Do Not Disturb** (`quiet.json`): toggle with bar indicator; optional durations
      (1 h, 8 h, until morning) `[FULL]`; critical notifications bypass only if the user allows.
- [ ] Per-app mute list (used for "process crashed" and noisy apps) `[FULL]`.
- [ ] Sound: none by default; optional subtle sound respecting `suppress-sound` `[LATER]`.
- [ ] Inline replies `[LATER]`.

### Senders and helpers
- [ ] `notification send <title> [body]` (notify-send compatible; picks the calling app's icon),
      `notification dismiss`, `notification wait <match>` (for scripts), `notification time|battery|
      weather` (info as a notification), reminders, low battery, updates available, first-run tips.
- [ ] **Crash capture**: a user service watches `systemd-coredump`/OOM events and shows "Process
      crashed" with an action to open the log; `crash mute <program>`; `crash watch`;
      `toggle crash-capture`.
- [ ] `dev notification demo` renders sample notifications in every layout for visual QA.

### Tests
- [ ] D-Bus conformance (gdbus calls for every method/signal), markup fuzzing, image size limits,
      50-toast stress (no lag), replacement/progress updates, DND behaviour, restart persistence.

## 2. Lock screen `[CORE]`

- [ ] Uses the Wayland session-lock protocol (Quickshell `WlSessionLock`); one lock surface per
      monitor; shows a blurred/dimmed wallpaper still, large clock (date optional), password field.
- [ ] **PAM** conversation (Quickshell `Services.Pam`) against a dedicated PAM service
      `archew-lock-password`; when fingerprints are enrolled a second service
      `archew-lock-fingerprint` accepts a finger swipe (`FingerprintModel`). The user's auth choice
      is stored (password vs fingerprint) and switches automatically.
- [ ] Wrong password: shake + error text, keep the field focused; caps-lock hint `[FULL]`; no
      lock-out counter that an attacker can use for DoS beyond PAM's own.
- [ ] `keepLoaded: true` so a plugin reload cannot destroy the lock client while the compositor
      still holds the lock.
- [ ] Triggers: `Super+Ctrl+L`, system menu, idle timeout, lid close, `loginctl lock-session`
      (sent by systemd before sleep), before suspend (sleep-lock user unit), after wake.
- [ ] Compositor must allow session-lock restore after a compositor reload (`allow_session_lock_restore`)
      and the shell must re-create the lock on reload.
- [ ] **Stranded-lock recovery**: if the shell dies while the session is locked, detect it
      (`session lock stranded`) and re-lock immediately or end the session safely — never leave an
      unlocked desktop. Document the TTY path.
- [ ] Fingerprint enrolment is a separate wizard (see `15-security-updates-system.md`).

## 3. Idle, screensaver, DPMS `[CORE]`

- [ ] Idle detection in the shell (idle-notify protocol; no separate idle daemon). Settings in
      `shell.json`: `idle.screensaver` (seconds, default 150) and `idle.lock` (default 300),
      measured since the last user input.
- [ ] Sequence: screensaver → lock → display off (`loginctl` / DPMS) → optional suspend
      `[FULL]`. Any input wakes; after wake the session is locked (no re-lock delay).
- [ ] Inhibitors: **stay awake** toggle (bar indicator; `toggle idle stay-awake|allow-idle|status`),
      applications' idle-inhibit (video players), ongoing update, remote session `[LATER]`;
      separate policy on battery vs AC `[LATER]`.
- [ ] `toggle idle` disables/re-enables locking when idle, with a bar indicator while disabled.
- [ ] **Screensaver** `[FULL]`: dim to black with a slow, minimal animation of the brand mark or a
      user-chosen image/text; `toggle screensaver`; `launch screensaver` to preview; branding
      commands (`branding screensaver <image|text|reset>`).
- [ ] `debug idle` prints why the display is awake (which inhibitor, since when).

## 4. Lid, sleep, hibernation `[CORE]` (hibernation `[FULL]`)

- [ ] Lid close: lock; if external monitors are active stay in clamshell mode, otherwise suspend
      `[FULL]`; lid open restores the internal display; `system lid inhibit` for presentations.
- [ ] Before suspend: lock, unmount FUSE mounts, stop services that break across sleep; after
      resume: re-apply monitor config (`system sleep monitor`), fingerprint reader restart,
      keyboard backlight restore.
- [ ] Hibernate: `hibernation setup|remove|available|encrypted` — requires a swap partition/file
      and a resume kernel parameter; refuse to enable hibernation unless swap is encrypted (or
      warn clearly).
- [ ] `toggle suspend` hides suspend from the system menu.

## 5. Reminders `[FULL]`

- [ ] `reminder <minutes> [message]`, interactive `-i` (overlay: pick a duration, type a label),
      `reminder show`, `reminder clear`.
- [ ] Persisted in state (survive restart; overdue ones fire at next login); bar indicator while
      one is pending; fires as a critical notification.

## 6. Acceptance criteria

- `notify-send` from any app shows a themed toast that can be dismissed, acted on, and found in
  history; silencing works and is visible in the bar.
- Lock with `Super+Ctrl+L`: all monitors locked, password unlocks, wrong password shakes, fingerprint
  unlocks when enrolled, killing the shell while locked does not expose the desktop.
- Leaving the machine idle shows screensaver at `idle.screensaver`, locks at `idle.lock`, turns the
  display off after; stay-awake prevents all of it.
