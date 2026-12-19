# 18 — The `archew` command-line interface

Goal: one self-documenting command, `archew <group> <action> [args]`, through which everything the
desktop can do is scriptable. The UI (menu, panels) and the CLI are two front-ends over the same
commands.

Omarchy reference: `/usr/bin/omarchy` (a Bash router) dispatching to ~690 `omarchy-*` commands in
95 groups; help, JSON listing and collision checks are generated from header comments in each
command; `omarchy commands [--all|--json|--markdown|--check]`.

## 1. Router design `[CORE]`

- [ ] **Discovery**: scan the router's own directory and the system bin directory (override via
      env vars) for regular, executable `archew-*` files; skip symlinks' targets.
- [ ] **Metadata in the first lines of every command** (`# archew:key=value`): `group`, `name`,
      `summary`, `args`, `subcommand` (repeatable: `<args> — <summary>`), `examples`, `alias` /
      `aliases` (pipe-separated), `requires-sudo=true`, `hidden=true`. The first plain `#` comment
      is the fallback summary.
- [ ] **Routes**: the filename `archew-a-b-c` implies the fallback route `archew a b c`; the
      primary route is `archew <group> [<name>]`; both are registered plus aliases.
- [ ] **Dispatch order**: (1) the longest `archew-a-b` prefix that names a binary is executed with
      the remaining args; (2) `--help`/`-h` among the remaining args shows that command's help
      instead of running (`--json` prints a JSON record); (3) no remaining args and the command
      needs args → command help; (4) a single word naming a group → group help; (5) otherwise load
      only the candidate headers for the first word, then the full index; (6) unknown → exit 127
      with a "Did you mean…" suggestion.
- [ ] **Top level**: no args or `--help` → main help; `logout|reboot|shutdown` rewritten to
      `system <verb>`; `commands [--all|--json|--markdown|--check]` (the check fails on route
      collisions and metadata errors).
- [ ] **Lazy header scan**: only candidate headers for the typed first word are parsed; help stays
      fast (`dev benchmark cli`).
- [ ] `requires-sudo=true` commands re-exec through sudo (terminal) — or are hidden from the menu
      and invoked only by installers.
- [ ] Completion script for Bash; stable machine-readable listing for the menu.

## 2. Command conventions `[CORE]`

- Idempotent unless the name says otherwise (`toggle`, `cycle`, `next`).
- `--help` never executes anything; `-q` suppresses output on best-effort calls; `--json` where a
      caller may parse the result.
- Exit codes: `0` ok, `1` failure (message on stderr), `2` usage, `75` tempfail (retry later),
      `127` unknown command.
- No interactive prompts unless stdin is a TTY; privileged operations use sudo (terminal) or
      pkexec (graphical) — never both.
- Every command logs failures to the journal; scripts never `cd` or mutate the caller's
  environment; all paths quoted; `set -euo pipefail`.
- Shell scripts with `shellcheck` clean; Python helpers with `-I`, stdlib only where possible.

## 3. Command surface to implement

Groups and commands (AI/dictation groups removed). `[CORE]` groups first.

### Core `[CORE]`
- `commands [--all|--json|--markdown|--check]`, `version`, `version pkgs`
- `theme` — `set <name>`, `current`, `default`, `list`, `available`, `dir`, `refresh`, `bg next`,
  `bg set <path>`, `bg install`, `bg cache|generate`, `set templates|terminal|qt|gtk|browser|splash|
  splash-colors|splash-icon|icons|tmux|glass`, `install|update|remove|extras <url>`, `color <key>`
- `font` — `list`, `current`, `set <name>`, `cjk`
- `icons` — `list`, `current`, `set <name>`, `install <url>`, `update`, `remove`, `preview`,
  `switcher`
- `toggle` — `<flag> [on|off|toggle]`, `enabled <flag>`, plus named: `animations`, `bar`,
  `fullscreen-desktop`, `idle`, `nightlight`, `notification-silencing`, `screensaver`,
  `crash-capture`, `suspend`, `touchpad`, `touchscreen`, `input-device`, `hybrid-gpu`
- `hyprland` — `window close-all|pop|tile|tiled-fullscreen-toggle|transparency
  [opaque|transparent|glassy]|transparency-toggle|gaps-toggle|width save|restore|
  single-square-aspect-toggle`, `workspace layout default [tiling|floating|scrolling]|toggle|current`,
  `monitor scaling|resolution|rotate --monitor X …`, `monitor-layout`, `monitor internal
  [on|off|toggle]`, `monitor internal mirror [on|off|toggle]`, `monitor identity|focused|watch|
  clamshell|laptop|external-active|persist|config-upgrade`, `corners [theme|sharp|rounded]`,
  `animations off`, `reload-guard pause|resume`, `session locked|lock-stranded`,
  `software-rendering`, `focus-app`
- `shell` — `[-q] <target> <method> [args…]`; `menu toggle|summon|close|refresh|ping [route]`,
  `menu keybindings [--print]`, `menu select|input|file|images|emoji|emoji-insert|clipboard|
  share|plugin|timezone|region-formats`
- `bar` — `position`, `background`, `move <id> --section|--after`, `put <id>`, `set <id> <key>
  <value>`, `get <id> <key>`, `reset`, `defaults`, `use`; `launcher` — `toggle|rescan`
- `plugin` — `list|enable|disable|add|clone|remove|update|validate|catalog`
- `system` — `lock|logout|reboot|shutdown|firmware`, `lid close|open|inhibit`, `sleep lock|
  monitor`, `wake`, `stats`, `wait-drm`, `login [--reset|--from-<other-dm>]`, `login-recover`
- `notification` — `send`, `dismiss`, `wait`, `time`, `battery`, `weather`; `osd`; `reminder
  <minutes> [msg]|-i|show|clear`
- `capture` — `screenshot [smart|region|windows|fullscreen|scroll] [copy|save]`, `screenrecording
  [--fullscreen|--stop-recording|…flags]`, `region`, `text`, `qr`, `webcam list|resize`
- `clipboard` — `open`, `paste text`, `paste file`; `file` — `select`
- `audio` — `output volume <raise|lower|mute-toggle|+N|-N>`, `output switch`, `output sink`,
  `output set-default`, `input mute`, `input set-default`, `source switch`, `sink-availability`
- `network` — `status`, `wifi on|off|toggle|list|scan|connect|disconnect|forget|password|connected`,
  `ethernet …`, `band [auto|2.4|5|6]`, `password <if>`, `qr`, `captive-portal`; `dns
  [DHCP|Cloudflare|Google|Custom]`
- `bluetooth` — `status|on|off|toggle|list|scan|info|pair|connect|disconnect|forget|trust|untrust`,
  `device <mac>`, `power`
- `powerprofiles` — `list|set [ac|battery] <profile>|init`; `battery` — `status|low|present`,
  `limit on|off|once|toggle|status`; `power present`
- `brightness` — `display [N%|+N%|-N%]`, `display ddc`, `keyboard up|down|cycle|off|restore`,
  `keyboard mute`; `display` — `text size [9–20|reset]`
- `device` — `touchpad [on|off|toggle]`, `touchscreen …`, `keyboard toprow [mediakeys|fnkeys]`,
  `gpu-hybrid`
- `input` — `method status|cycle|configure`; `language <code>|list`; `locale generate`,
  `locale session`; `region`, `region formats <code>|default`, `region set`
- `monitor state`, `weather status|location [--set]|icon`, `tray context-menu <item-id>`
- `hook [name] [args…]`, `hook install <event> <script>`
- `refresh <component>`, `refresh config <path>`; `restart <component>` (shell, terminal, tmux,
  browser, audio, bluetooth, wifi, trackpad, night-light, compose, btop, hyprctl)
- `migrate [--pending]`, `migrate notify`
- `backup create|list|restore <id>` (timestamped file backups, `15` §4); `setup install|verify|remove`
  (run the setup executables; verify every `payload.manifest` file, `02` §3)
- `update [-y]`, `update available|status|confirm|lock|stay-awake|requires-free-space|analyze-logs|
  pacman|system-pkgs|orphan-pkgs|pkg-prune|aur-pkgs|keyring|firmware|boot|boot-splash|restart|
  user-notify`
- `pkg add|drop|install|remove|present|missing|add-curated`, `pkg aur add|install`; `kernel
  get|list|set`
- `setup` — `keyboard`, `input`, `git`, `hostname`, `security fingerprint|fido2|sshd|ssh-agent|
  sudoless-docker|passwordless-sudo|passwordless-login`, `security fingerprint enroll`
- `sudo passwordless [MINUTES|permanent|--disable]`, `sudo keepalive`, `sudo docker`
- `debug [--no-sudo] [--print]`, `debug idle`
- `default <role> [<choice>]`; `launch terminal [dir]|browser [url] [--private]|editor|files|
  files-cwd|tui|or-focus|or-focus-tui|about|manual|screensaver|versions`; `cmd terminal-cwd|
  present|missing`
- `hw-*` predicates (one per question; see `02-install-and-setup.md` §6), `hw match`,
  `hardware rollcall` `[FULL]`

### Full-completeness `[FULL]`
- `install <category> <name>` / `remove <category> <name>` (browsers, terminals, editors, fonts,
  icons/themes, services, AUR helper, preinstalls), `install and launch`, `remove launcher-entry`
- `webapp install|remove|remove-all`, `webapp window-class`, `webapp handler <scheme>`; `tui
  install|remove|remove-all`
- `hibernation setup|remove|available|encrypted`; `sleep disabled`
- `share clipboard|file|folder|receive`
- `drive automount|info|password|select|unlock`
- `provision first-run|user|owner|next-boot|hardware`; `done check|mark|ensure`, `show done`;
  `state set|clear`; `apply system|hardware|pacman|lock|fingerprint-pam|bluetooth-privacy`
- `boot backend|rebuild|switch|secure|cmdline set|unset|get|partitions|notify`, `boot sync`
- `branding about|screensaver <image|text|reset>`; `show logo`; `ascii <text>`
- `reinstall`, `reinstall configs`, `reinstall pkgs`; `system factory reset`,
  `system factory reset finish`
- `restart` coverage for every component above; `runs <component>` (is it running)
- `disk speedtest`, `network speedtest`, `transcode` `[LATER]`
- `crash mute <program>|watch`
- `upload log <file>`

### Developer tools `[FULL]`
- `dev link|unlink`, `dev status`, `dev add-migration`, `dev ui-preview`, `dev notification-demo`,
  `dev theme-preview`, `dev benchmark cli`, `dev benchmark theme-switcher`, `dev font`,
  `dev setup test`
- `look app|panel|bar-widget|theme <target>` — offscreen render harness producing an image and the
  QML errors (used by tests and by anyone reviewing UI changes)

## 4. Menu ↔ CLI consistency `[CORE]`

- [ ] Every menu row's `action:` is a documented command; a test parses the menu JSONC, checks that
      each action's command exists (or is a known internal), and that each `when:`/`checked:`
      command exists.
- [ ] Every `[CORE]` command appears in the menu or has a keybinding (no hidden features).
- [ ] `commands --check` runs in the local test script (`19`).

## 5. Acceptance criteria

- `archew commands` lists every command with a one-line summary; `archew theme --help` lists that
  group; `archew theme set --help` shows args and examples without running anything.
- `archew commands --json` is parseable and used by the menu builder.
- A script can do everything the UI can do: theme, toggles, bar layout, panels, notifications,
  file selection, capture, updates.
