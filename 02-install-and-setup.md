# 02 — Install and setup

Goal: a set of setup executables that, run on a newly installed Arch system, extract/copy the
Archew's payload into place and modify the system accordingly — staged, idempotent, re-runnable,
seeding user config without ever clobbering it, detecting this machine's hardware quirks, and
undoable. This is a personal setup for one machine and one user: the payload is a local source
checkout (or a tarball of it) kept on this machine, and the executables place its files.

Omarchy reference: `/usr/share/omarchy/install/` (`config/`, `hardware/`, `helpers/`, `login/`,
`post-install/`, `provisioning/`, `user/`, `*.packages` lists), command groups `install`,
`remove`, `pkg`, `version`, `reinstall`; first-party apps as single binaries.

## 1. Deployment model `[CORE]`

- [ ] **Setup executables on a newly installed Arch.** The target is an Arch system that already
      boots (base system, kernel, firmware, network enough to reach the mirrors). One entry
      point (`archew setup install`, or `./install.sh` from the checkout) runs the stages in §5:
      it installs Arch packages with pacman, extracts/copies the payload tree into
      `/usr/share/archew/`, links commands into place, writes system files, seeds `~/.config/`,
      and enables services. Partitioning and the base Arch installation itself are out of scope;
      if the system was installed with `archinstall`, the same stages run afterwards chrooted
      or on first boot.
- [ ] The payload is the checkout itself (or a versioned tarball of it): scripts, shell, config
      defaults, themes, migrations, setup stages, and the built first-party binaries. The
      setup executables are the only thing that writes outside the checkout and `~/.config/`.
- [ ] Tuned for this machine: package lists and hardware leaves are written for the hardware
      actually present; predicates (§6) still guard each leaf so a leaf only runs where it fits.

## 2. Source layout `[CORE]`

```
archew/
├── bin/                  # archew-* commands (setup copies/links them into /usr/bin and
│                         #   /usr/share/archew/bin/)
├── config/               # default user config (seeded into ~/.config)
├── default/              # hypr/ Lua defaults, themed/ templates, i18n/, menu/, uwsm/, splash/, …
├── shell/                # Quickshell host + first-party plugins
├── themes/  icons/  applications/  logo.svg
├── migrations/
├── install/              # setup executables, hardware leaves, package lists, provisioning
├── etc-overrides/        # system-wide files the setup writes into /etc (backed up first)
├── payload.manifest      # every file the setup places outside the checkout, for verify/remove
├── docs/
└── apps/<name>/          # first-party apps, each its own CMake project; setup copies the
                          #   built binary into place
```

## 3. Payload installation `[CORE]`

- [ ] **The setup executables place the payload** (one version for everything, tracked by the
      `version` file): copy/extract the payload tree to `/usr/share/archew/` (scripts, shell,
      config defaults, themes, migrations, applications, setup stages); copy commands to
      `/usr/bin/` (real files or links into `/usr/share/archew/bin/`); copy first-party app
      binaries to `/usr/share/archew/bin/`; write system files from `etc-overrides/` — `/etc`
      drop-ins, systemd units, sysctl, tmpfiles, udev, polkit, sudoers fragments, fonts, boot
      splash, initramfs hooks — each backed up first (see `15` §4); write
      `wayland-sessions/*.desktop` and application entries; one copy step per first-party app
      (file manager, calculator, capture tool, viewer, wallpaper daemon); a titlebar plugin
      for floating mode if needed `[FULL]`.
- [ ] Record every placed file in `payload.manifest` (relative to the checkout, with its
      destination), so `archew setup verify` can check the install and `remove` can undo it
      file by file.
- [ ] Third-party software comes from the official Arch repositories with pacman, from the
      lists in §4. An AUR helper (`yay`/`paru`, installed by the setup if wanted) `[FULL]` is
      only a tool the setup/commands use to install packages that are not in the official
      repositories.
- [ ] Build first-party apps locally with CMake during setup (or copy prebuilt binaries from
      the payload tarball); the setup fails loudly if a build tool or dependency is missing
      and prints the exact `pacman -S` line that fixes it.
- [ ] Version file + `version`, `version-pkgs` commands. Re-running the setup refreshes
      payload files in place; user config under `~/.config/` is never overwritten (backups
      first, see `15` §4).

## 4. Package lists by layer `[CORE]`

| Layer | Packages (verify names on current Arch) |
|---|---|
| Base | `base`, kernel + headers + firmware, `base-devel`, `git` |
| Compositor / session | `hyprland`, `hyprland-utils` family (picker, sunset), `quickshell`, session manager (`uwsm`), `xdg-terminal-exec`, `xdg-user-dirs`, a minimal compositor for the greeter if used |
| Portals | `xdg-desktop-portal`, `-gtk` (fallback), `-hyprland`, share picker |
| Shell runtime deps | polkit, PipeWire stack, NetworkManager (+ VPN plugins), BlueZ + utils, UPower, power-profiles-daemon, brightness control, `ddcutil`, gnome-keyring/libsecret, `playerctl`-equivalent via MPRIS, `socat` |
| Audio | pipewire, wireplumber, alsa-utils, pamixer, rtkit |
| Graphics / capture | grim, slurp, gpu-screen-recorder (+ wf-recorder fallback), ImageMagick, libvips, ffmpeg, ffmpegthumbnailer, tesseract (+ eng data), zbar, qrencode, wtype, wl-clipboard |
| Fonts | a Nerd Font (monospace), Noto Sans/Serif, Noto emoji, Noto CJK, a bitmap/terminus fallback `[LATER]` |
| Toolkits | qt6 base/declarative/multimedia/svg/wayland/imageformats, Qt platform theme, GTK themes extra, cursor theme |
| Terminal / CLI | foot, starship, tmux, lazygit, fzf, fd, ripgrep, bat, eza, zoxide, jq, gum, btop, man-db, plocate, a `yay`/`paru` AUR helper `[FULL]` |
| Input | fcitx5 core (+ CJK addons) `[FULL]` |
| Network / system services | avahi + nss-mdns, systemd-resolved, ufw, udisks2, thermald `[FULL]`, cups + helpers `[FULL]` |
| Login / boot | display manager (greetd or equivalent), Plymouth `[FULL]`; the existing bootloader from the Arch install is left in place — the setup only adds splash/cmdline/mkinitcpio pieces when wanted |
| Apps | first-party apps + default third-party apps (browser, editor, PDF viewer, office `[LATER]`) |
| Dev / runtime (optional) | docker/podman, nodejs, build tools — only if wanted `[LATER]` |

- [ ] One list set for this machine, plus an "optional/hardware" list that is not installed by
      default (GPU drivers, vendor tools).

## 5. Setup stages `[CORE]`

All stages are **idempotent** (safe to re-run; `--upgrade` path re-applies without touching user
files) and log to a file.

**Stage 0 — preflight** `[CORE]`
- [ ] Verify Arch, root/sudo, network, free disk space; detect an existing desktop
      environment/display manager and warn; detect secure boot; record choices (region,
      language) in `/etc/archew/`.

**Stage 1 — system (root, in the installed system)** `[CORE]` — `apply system`
1. Refresh the Arch keyring (`pacman-key`/`archlinux-keyring`); place payload system files
   (§3, backed up first); browser initial preferences and managed policy; lockout limits;
   lock-screen PAM service; SSH hardening bits; container group policy; locale fallback;
   language; region environment; **enable services** (network, resolved, power profiles,
   Bluetooth, printing, OOM handling, display manager, firewall); **firewall** `[FULL]`;
   mask `NetworkManager-wait-online`.
2. *Hardware*: run idempotent hardware leaves (vendor/model/GPU fixes, speaker tuning, firmware
   packages) — packages and services queued and flushed in one transaction.
3. *Login*: configure the display manager/greeter and enable it.
4. *Post-install*: place udev rules and remaining payload files; finalise permissions.

**Stage 2 — user (as the user)** `[CORE]` — `provision user --first-install`
- [ ] Create standard folders and GTK bookmarks; set default theme (`theme set`); browser setup;
      Compose file; language; region; input method; default keyring; seed launcher entries; MIME
      defaults; **stamp every migration as applied**; write the marker.

**Stage 3 — first login** `[CORE]` — `provision first-run`
- [ ] Enable and start the user units (sleep lock, monitor recovery, migrate notify, crash watch,
      clock resync, input method, wallpaper daemon); apply splash colours; welcome notifications;
      Wi-Fi prompt when offline `[FULL]`; one-time markers.

**User creation** `[CORE]`
- [ ] The user exists before Stage 1 (the setup may create it: `useradd -m -G wheel`).

## 6. Hardware quirks framework `[CORE: framework + common cases]`

- [ ] **Predicates**: `hw-*` scripts answering one question each (laptop, lid closed, clamshell,
      external monitors, vendor/model match, GPU vendor, hybrid GPU, NVIDIA variant, software
      rendering fallback, touchpad, touchscreen, fingerprint reader, webcam) — usable from Lua,
      shell and the shell's `when:` expressions.
- [ ] **Leaves**: `install/hardware/<leaf>.sh`, each idempotent and matched by a predicate; a
      manifest of which leaves run for which hardware; a `rollcall`-style health check that lists
      what is present, broken or absent `[FULL]`.
- [ ] Common cases to cover first: NVIDIA (proprietary/open, GSP modes), hybrid GPU laptops, AMD,
      Intel, software-rendering fallback, laptop lid + internal display recovery,
      Bluetooth/wireless chip quirks.

## 7. Uninstall and reset `[FULL]`

- [ ] `reinstall files` (re-copy the payload over the installed files) / `reinstall configs` /
      `reinstall` (nuclear, interactive); removing Archew deletes exactly the files in
      `payload.manifest`, restores backed-up `/etc` files where recorded, and leaves user config
      in place; document restoring the previous display manager; factory reset path (see `15`).

## 8. Live-host checks `[CORE]`

Testing happens on the host itself, in the running session (see `19-testing.md`):

- [ ] After the payload is placed and after every config change: `hyprctl reload` +
      `hyprctl configerrors` clean, shell restart clean, journal free of errors.
- [ ] After setup on a fresh Arch install on this machine: greeter → login → bar → menu →
      terminal/file picker/calculator all usable; then reboot and repeat.
- [ ] This machine's hardware matrix: its GPU, monitors (including mixed scale), lid/touchpad/
      touchscreen/fingerprint paths that exist on it.

## 9. Acceptance criteria

- From a minimal Arch install, one setup command produces a bootable Archew: greeter → session →
  bar → menu, with no manual config.
- Re-running the setup changes nothing the user customised; every `/etc` file it modifies was
  backed up first.
- `setup verify` finds every file in `payload.manifest` in place with the right content, and
  the pacman-installed packages from §4 are all present.
