# 19 — Testing on the host

Goal: changes are verified at every level — pure logic, config validity, real UI, and the live
session on this machine — with visual QA through an offscreen render harness, followed by
realtime checks in the running session. Testing is local and immediate: the local test script
and the live host session are the whole pipeline.

## 1. Test pyramid `[CORE]`

| Level | What | Tooling |
|---|---|---|
| Unit | shell JS models (menu model, bar model, history, search scoring), Lua helpers and binding table (load the config against a stub `hl`/`o` API), command scripts, C++ backends of first-party apps, evaluator of the calculator, portal option parsing | `qmltestrunner`/Qt Test, `bats`, Lua test runner, CTest |
| Config validity | Hyprland config loads with zero errors; keybinding table has no unintended collisions; every plugin manifest validates; every menu `action:`/`when:`/`checked:` command exists; shortcuts list match registered IPC targets; stock themes pass validation; templates render for dark and light palettes; migrations are idempotent | local test script (§2) |
| UI | load the **real** QML offscreen with real theme/translator and a fake backend; drive keys and clicks; fail on any QML warning | Qt Test + `QT_QPA_PLATFORM=offscreen` |
| Visual | render bar strips, panels, theme previews, apps to images; compare against reviewed baselines `[FULL]`; always review light + dark, base size 9/12/20, one RTL and one long-word language | look/preview harness |
| Live session | on the running host session, after reload/restart: drive the shell via IPC and `hyprctl` — open menu, toggle each panel, send notifications, lock/unlock, portal file chooser through `gdbus`; assert with screenshots and state queries; watch the journal | `archew-shell`, `hyprctl`, manual checklist (§6) |
| Setup | re-run the setup executables on the host (idempotent refresh of the payload); assert every manifest file is placed, services enabled, no config errors, first-run markers present. A truly fresh run happens when Arch is reinstalled on this machine (§6) | `setup verify` (`02`) |

- [ ] Every project has one entry point (`bin/test`) that builds and runs all of its tests
      offscreen; the top-level test script runs the same for the whole tree.
- [ ] Guard against false greens: a test binary not registered with `add_test` never runs, and
      `ctest` with nothing to run passes — assert the expected number of tests.
- [ ] Tests never read the user's real config: temp dirs, fake `hyprctl`, fake language files.
- [ ] Tests that need tools fail without them (never skip) and name the exact `pacman -S`
      line that provides them.

## 2. Lint and format `[CORE]`

- [ ] `qmllint` on every QML file (unqualified access disabled), `qmlformat`; `shellcheck` +
      `shfmt` on scripts; `luacheck` + Lua language server with the compositor stubs; JSON/JSONC
      schema validation; `editorconfig`; spell check; license headers.
- [ ] The local test script (§3) runs lint + fast tests; it is the gate for considering a
      change done. Optional pre-commit hooks run the same script.

## 3. Local test runs `[CORE]`

1. **Fast**: lint → unit + config validity → offscreen UI tests. Runs in seconds; run before
   every reload of the live session.
2. **After applying**: build the apps, refresh the payload with the setup executables,
   `hyprctl reload`, restart the shell, check `hyprctl configerrors` and the journal.
3. **Before calling a change done**: the live-session pass — drive menu, panels,
   notifications, lock/unlock and the file chooser on the host, plus the visual harness for
   any UI change.

- [ ] One command each (`bin/test`, `archew setup verify`); results printed locally, nothing
      uploaded anywhere.

## 4. Performance budgets and benchmarks `[CORE]`

| Path | Budget |
|---|---|
| Keybind → panel/menu visible | < 100 ms (menu ≈ 30 ms) |
| Shell start → first frame | < 1 s |
| Router help (`archew --help`, `archew commands`) | < 100 ms |
| Calculator window | < 200 ms |
| File chooser window | < 300 ms |
| Theme switch end-to-end | < 1 s |
| Shell idle CPU | ≈ 0; memory bounded |

- [ ] Benchmarks: `dev benchmark cli`, `dev benchmark theme-switcher`; startup timing tests for
      first-party apps; recorded baselines, and the local test script fails when a budget is
      exceeded `[FULL]`.

## 5. Developer environment `[CORE]`

- [ ] `dev link` / `dev unlink`: point the installed Archew at the source checkout (the setup
      symlinks `/usr/share/archew/` to the checkout, or an environment override does the same),
      so the live session runs the code being edited.
- [ ] **Live reload workflow**: edit → validate (`hyprctl reload` + `hyprctl configerrors`,
      shell restart when QML changed) → check the journal. A broken config is fixed from the
      TTY with the emergency config/`refresh` commands, then reloaded — this is the test loop,
      on the host itself.
- [ ] `dev ui-preview` gallery of every shared component; `dev notification demo`;
      `dev theme preview`.
- [ ] `look <target>` harness: offscreen render of apps, panels, bar widgets, themes with error
      output — required before calling any UI change done.
- [ ] `dev add-migration`, `dev setup test`, `dev font`, `dev status`.

## 6. Manual QA checklists `[CORE]`

Run on the host, in the live session, after the fast tests pass:

- **Fresh setup**: on a newly installed Arch on this machine, run the setup executables; every
  first-run step completes; no error notifications; reboot and log in again cleanly.
- **Theme pass**: every stock theme, dark and light; bar, menus, panels, notifications, lock,
  terminal, file manager, calculator; contrast; no hard-coded colours.
- **Scale pass**: text size 9 / 12 / 20; monitor scale 1 / 1.5 / 2; mixed-scale multi-monitor.
- **Language pass**: English + one long-word language + one RTL language.
- **Keyboard pass**: everything in `04-keybindings.md` on a US, a non-QWERTY Latin and a non-Latin
  layout.
- **Robustness**: suspend/resume ×20, lock/unlock stress, 100 notifications, Wi-Fi/Bluetooth
  toggling, monitor hotplug, shell kill/restart, offline first login, low battery.
- **Update pass**: refresh the payload from the previous version → `archew update` → all
  migrations applied, user config intact, pre-update file backups restorable.

## 7. Versioning and payload updates `[CORE]`

- [ ] Semantic versioning in the `version` file, for the payload and the manifest/API schema;
      a CHANGELOG entry per version in the checkout; version the payload archive/tarball with
      the same number when one is made.
- [ ] Updating means: take the new payload (checkout or tarball), re-run the setup executables
      to refresh installed files, run migrations — user config untouched, `/etc` backups taken
      first (§4 of `15`).
- [ ] Migration discipline: every breaking change to config/state ships with a timestamped
      migration; migrations are reviewed as carefully as code.
- [ ] Deprecation policy: commands and config keys are deprecated with a warning for at least one
      minor version before removal.

## 8. Acceptance criteria

- A clean checkout runs one command and reports lint, unit, config-validity and UI results in
  under a few minutes on this machine.
- The local test script fails on: a QML warning, a config error, a missing menu command, an
  unvalidated manifest, a hard-coded colour in a first-party surface, a missing translation key.
- A versioned payload refreshes the installed Archew on the host via the setup executables and
  leaves a working desktop after reboot.
