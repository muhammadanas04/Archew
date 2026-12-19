# 15 — Security, updates and system integration

Goal: Archew is trustworthy (privilege prompts, keyring, lock, firewall), updatable without
breaking the user's setup (own update pipeline with file backups and migrations), observable
(diagnostics), and recoverable (reset, factory reset, fallback session) — and all the system-level
plumbing (units, hooks, udev, sysctl, boot, login) is accounted for.

Omarchy reference: command groups `update`, `migrate`, `hook`, `restart`, `refresh`, `reinstall`,
`setup`, `sudo`, `boot`, `kernel`, `version`, `system`; `install/`,
`migrations/` (timestamped scripts), `etc-overrides/`; units and drop-ins from the payload's
`etc-overrides/` placed by the setup executables.

## 1. Privilege and authentication `[CORE]`

- [ ] **Polkit agent inside the shell** (themed dialog; replaces any standalone agent). Shows who
      is asking and why; error state on wrong password. A caller can pre-register a **reason** for
      a specific command line so prompts from scripts are self-explanatory
      (`archew-shell -q archew.polkit expect "<command>" "<reason>"` before `pkexec`).
- [ ] Privilege rule: `sudo` in a visible terminal; `pkexec` (with a reason) from graphical
      processes and scripts. Never wrap commands that elevate themselves.
- [ ] **Shipped polkit actions** (passwordless for the active local session, narrowly scoped):
      installing curated apps; fingerprint enrolment. Each action names one helper binary.
- [ ] **Keyring**: gnome-keyring unlocked at login through PAM; the **Secret portal** is routed to
      it (`org.freedesktop.impl.portal.Secret=gnome-keyring`); a default keyring is created at
      first login; `ssh-agent` provided through the keyring or a dedicated agent (`setup security
      ssh-agent`); browser password store bound to the keyring.
- [ ] **sudo conveniences**: no-lecture, longer timeout, keepalive during long operations;
      temporary passwordless sudo (`sudo passwordless [MINUTES|permanent|--disable]`) with **bar
      warning indicators** while active and automatic revocation at boot and on setup removal;
      wheel group sudoers entry.
- [ ] **Fingerprint for sudo, polkit and lock** (`setup security fingerprint`): enrolment wizard
      (panel + privileged helper streaming one event per line), PAM ordering (`fingerprint
      first`), verification touch, removal. **FIDO2** `[LATER]`.
- [ ] **Passwordless login** (auto-unlock of the disk at boot for unattended reboots) `[LATER]` —
      only with explicit user consent; warning indicator while enabled.
- [ ] **SSH server + firewall wizard** (`setup security sshd`): hardened sshd, authorized key entry,
      firewall rules. **Firewall** `[FULL]`: deny incoming, allow outgoing, explicit allowances for
      file sharing and containers.
- [ ] Sudoless container group (docker/podman) `[FULL]`; faillock limits relaxed to a sane value.

## 2. Update pipeline `[CORE]`

- [ ] `archew update` (alias `up`) is **the** way to update. Raw `pacman -Syu` is discouraged and
      blocked by a pre-transaction hook (with a clear message) — decide whether to keep the block.
- [ ] Steps, in order:
  1. log to a file; take an **update lock** (one at a time);
  2. check free space; confirm (skip with `-y`); authorize sudo with a keepalive;
  3. prune the package cache; back up every file the update will replace (§4);
  4. start a stay-awake inhibitor; refresh the Arch keyring;
  5. refresh the payload by re-running the setup executables from the checkout/tarball, then
     upgrade system packages with pacman;
  6. if migrations are pending: restart the shell, run migrations (§3);
  7. remove orphans; clear the "update available" indicator;
  8. restart services that need it (not the whole session); run the `post-update` hook;
  9. rebuild boot files / splash when their inputs changed (must pass, else fail);
  10. stop the inhibitor; offer a reboot when required.
- [ ] **Update indicator**: a background check (timer, rate-limited) lights the bar widget when
      updates are available; clicking runs the update in a floating terminal.
- [ ] AUR packages updated after system packages when an AUR helper is present `[FULL]`.
- [ ] Firmware updates (fwupd) `[FULL]`; kernel selection (`kernel list|set`) `[FULL]`.
- [ ] Pacman hooks: update guard, pause/resume compositor config reload during transactions (so a
      half-upgraded config is not loaded), boot-splash rebuild on splash-related upgrades,
      initramfs rebuild when its inputs change, passwordless-sudo revocation on payload removal.

## 3. Migrations `[CORE]`

- [ ] One-off scripts named `<unix-timestamp>.sh` in `migrations/`, each starting with a one-line
      purpose. Run once per user: marker files under `~/.local/state/archew/migrations/`.
- [ ] Runner: numeric order, `bash -euo pipefail`, waits for the package database lock, exit 75
      (tempfail) defers and holds the queue, any other failure stops the queue and is reported.
- [ ] Fresh installs stamp every marker so nothing runs.
- [ ] Pending migrations are announced by a critical notification whose action opens a floating
      terminal running the migration.
- [ ] `dev add-migration` scaffolds one. Migrations must be idempotent and safe to re-run.

## 4. Backups and rollback `[CORE]`

- [ ] Before the setup executables write or the update replaces any file outside the checkout,
      copy the current version to a timestamped backup directory under
      `~/.local/state/archew/backups/` (system files: `/var/backups/archew/`), recorded in a
      manifest so `restore` knows exactly what came from where.
- [ ] `backup create|list|restore <id>`: restore any recorded backup set file by file, with a
      diff shown before overwriting. Keep the previous payload (checkout history or the
      previous tarball) so a bad payload refresh can be reverted by re-running the setup
      executables from it.
- [ ] Retention: keep the last few backup sets; prune older ones on update.

## 5. Reset and recovery `[CORE]`

- [ ] `refresh <component>` / `refresh config <path>`: copy the shipped config back with a
      timestamped backup (and show a diff); `restart <component>` for services and apps that get
      stuck (shell, terminal, audio, Bluetooth, Wi-Fi, trackpad, browser, tmux).
- [ ] `reinstall configs` (reset every Archew config in `$HOME`), `reinstall pkgs`, `reinstall`
      (nuclear, interactive, offers reboot) — all confirm first.
- [ ] **Factory reset**: guided, destructive, with a finish step at next boot.
- [ ] Recovery paths: emergency compositor config from the login screen; login recovery service
      after suspend problems; TTY instructions in the docs; lock stranded handling
      (`12-notifications-lock-idle.md`).

## 6. Diagnostics `[CORE]`

- [ ] `debug [--no-sudo] [--print]`: one report with versions (Archew, compositor, shell, kernel),
      package state, enabled units, config errors, recent journal excerpts, hardware summary.
- [ ] `debug idle` (why awake), crash notification and log opening (`12`), `rollcall`-style
      hardware health check `[FULL]`, `debug` report saved to a file `[FULL]`,
      `version|version-pkgs`.

## 7. System integration inventory `[CORE]` unless noted

Everything Archew installs **outside** `/usr/share` and `$HOME`:

| Kind | Items |
|---|---|
| Payload source | local source checkout or payload tarball on this machine, placed by the setup executables; official Arch repos (plus an AUR helper) for third-party packages |
| Systemd user units | sleep-lock, recover-internal-monitor, migrate-notify, boot-notify, crash-watch, clock-resync (timer), fcitx5, Bluetooth pairing agent, wallpaper daemon, update notify `[LATER]`, browser prewarm `[LATER]` |
| Systemd system units | boot confirm/sync, splash hold, shutdown splash/handoff, memory caps `[LATER]`, hardware-specific services |
| Unit drop-ins | greeter waits for DRM, session keeps the shell alive, faster shutdown, sleep hooks (lock, monitor restore, fingerprint restart, keyboard backlight, FUSE unmount), memory settings, OOM policy |
| Pacman hooks | see §2 |
| Polkit | actions (§1) |
| udev rules | I/O scheduler for NVMe/eMMC, NVMe power tuning, per-hardware rules (webcams, capture cards, HID) `[LATER]` |
| tmpfiles.d | clean browser temp dirs, remove passwordless-sudo fragments at boot, CPU tuning `[LATER]`, zswap/THP settings `[LATER]` |
| sysctl.d | inotify watchers limit, file-handle limits, network congestion control `[LATER]`, swappiness `[LATER]` |
| /etc overrides | `os-release` branding, `nsswitch` (mDNS + resolved), faillock, CUPS config, Plymouth theme, default `.bashrc` |
| Fonts / fontconfig | defaults config, private icon font |
| XKB | custom compose/layout option fragment |
| NetworkManager | conf.d and dispatcher snippets `[LATER]` |
| PipeWire / ALSA | client/jack conf.d, UCM overrides for specific hardware `[LATER]` |
| Boot | kernel cmdline defaults, mkinitcpio hooks and presets, Plymouth splash — written into the Arch install's existing bootloader setup; optional Secure Boot `[LATER]` |
| Login | display manager config; own greeter (compositor + Quickshell greeter) `[FULL]`; autologin option `[LATER]` |
| Services enabled at install | NetworkManager, resolved, power-profiles-daemon, Bluetooth, CUPS (socket/path), avahi, Printing, OOMD/thermald `[FULL]`, firewall, display manager; mask `NetworkManager-wait-online` |
| Printing `[FULL]` | CUPS + helper + print applet; discover network printers |
| Regions `[LATER]` | region-specific defaults (mirrors, default apps, bindings, theme) |

## 8. Boot and login `[FULL]`

- [ ] Smooth visual boot: Plymouth splash → greeter → desktop, with the same palette at every
      stage (splash "hold" so the picture does not flash to a console between stages).
- [ ] Greeter: user list/avatar, password, layout switcher, session choice, reboot/shutdown; themed
      by the current theme; runs on its own minimal compositor session.
- [ ] Session start through the session manager (`uwsm start …`) so environment and scopes are
      right; `wayland-sessions/archew.desktop`; environment files for `TERMINAL`, `EDITOR`.
- [ ] First boot: hardware provisioning steps queued for first boot.

## 9. Environment and shell integration `[FULL]`

- [ ] `os-release` identity (`NAME`, `ID`, `ID_LIKE=arch`, version) so tools and neofetch-style
      summaries recognise Archew.
- [ ] Default `.bashrc` sources Archew's environment bootstrap (sets `ARCHEW_PATH` and `PATH`)
      and rc; `/etc/profile.d` snippet for login shells; `environment.d` for the user manager.
- [ ] Locale: system locale stays a sane default; display language chosen per user
      (`language`, `locale generate`, `locale session`); region formats (dates, numbers, units)
      separate from language.

## 10. Acceptance criteria

- `pkexec` from any script shows Archew's themed prompt with the reason; wrong password recovers.
- A full `archew update` on an older install applies all pending migrations, keeps every user
  config file, leaves a working desktop, and the pre-update backups (§4) restore cleanly.
- `debug --print` runs without sudo prompts and produces a single useful report.
- Factory reset returns the machine to a freshly set-up state (payload re-placed, default
  config re-seeded from backups of the user's own files) with confirmation at every step.
