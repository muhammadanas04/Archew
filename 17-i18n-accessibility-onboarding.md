# 17 — Internationalisation, accessibility, onboarding, branding, docs

Goal: Archew speaks the user's language, scales to their eyes and hands, teaches itself on first
use, has a clear identity, and is documented.

Omarchy reference: `default/i18n/` (50+ locales, `locales.json`, `regions.json`, extraction
allowlist, translation manifest), shell `Commons/{I18n,Translations,Plural,Numbers}`,
`default/regions/`, command groups `language`, `locale`, `region`, `setup`, `branding`, `ascii`;
first-run provisioning and the **Learn** menu.

## 1. Languages `[CORE: framework + English]` `[FULL: translations]`

- [ ] **No hard-coded user-visible strings.** QML `qsTr()`, C++ `tr()`; every string whole with
      `%1` placeholders (`.arg()`), never sentences glued together; counted strings as plurals.
- [ ] **Catalogs**: flat JSON per locale (`en.json` canonical, one file per language); fallback
      chain: exact language → base language (`pt-BR` → `pt`) → English → the key itself.
- [ ] Shell API: a `Translations` component for plugin-owned strings (`t(key)`, `tn(key, count)`)
      and an `I18n` singleton for the shell's catalog (`formatNumber`, format locale, right-to-left
      flag, reading-key helper).
- [ ] First-party apps share one `Translator` class: reads the language file, loads compiled
      catalogs, sets the default locale and layout direction, re-renders on change.
- [ ] **Live switch** — changing the language re-renders the shell and apps without restart; calls
      stay inside bindings; strings built once are rebuilt on the change signal.
- [ ] **Plurals** per CLDR categories (English `one`/`other`; Russian `one/few/many/other`;
      Arabic six; Japanese `other` only); every catalog supplies the categories its language needs
      and an `other` form.
- [ ] **Numbers and dates** through the user's formats: decimal separator, digit set, date/time
      patterns (`Qt.locale(formatLocale)`, never `Qt.formatDate` with the process locale).
- [ ] **Region formats are separate from language**: dates, times, numbers, units (`region
      formats`, `menu region-formats`), timezone (`menu timezone`), region edition (default
      app/mirror/binding sets per region) `[LATER]`.
- [ ] **Right-to-left** (Arabic, Hebrew, Persian, Urdu): content under a mirrored root;
      `Popup`/`Dialog` set mirroring on their content and button box; anything positioned by
      explicit `x` computes its mirrored position; back/forward glyphs swap; Left/Right keys go
      through the reading-key helper.
- [ ] Desktop entries: `Name[lang]`, `Comment[lang]`; brand names, units and keyboard keys stay
      untranslated; logs and diagnostics in English.
- [ ] **Pipeline and tests**: extraction script with an allowlist; sync script that keeps every
      catalog in step with `en.json`; the local test script fails when a translated string is
      missing from `en.json`,
      a catalog has extra keys, placeholders differ, or a plural form is missing.
- [ ] Locale registry: supported codes with display names, plural rule, text direction, sample
      formats. Locale generation (`locale generate`, `locale session`); system locale stays a sane
      default, display language is per user.
- [ ] Minimum for the first setup: the framework, English, and an audit proving no hard-coded
      strings. Translations follow.

## 2. Accessibility `[CORE: basics]` `[FULL]`

- [ ] **Text size 9–20** applied everywhere at once: shell base size (type scale and spacing),
      first-party apps, terminals, GTK (`text-scaling-factor`), Qt apps; UI never clips at 20.
- [ ] **Reduce motion**: `toggle animations` disables all animation, blur and shadows.
- [ ] **Keyboard-only**: every feature operable without a mouse; visible keyboard cursor in every
      list and panel; focus order sensible; documented in the keybinding reference.
- [ ] **Colour**: theme contrast rules (7:1 body, 3:1 accent); state never conveyed by colour alone
      (icon + colour); indicators distinguishable for common colour-vision deficiencies.
- [ ] **Hearing**: visual equivalents for audio warnings (low battery, timers) `[FULL]`.
- [ ] **Screen reader**: not supported at first — say so in the docs; keep controls real text
      items so a future AT-SPI bridge is possible `[LATER]`.
- [ ] Input comfort: touchpad/touchscreen toggles, keyboard top-row mode, pointer speed, input
      methods, Compose.
- [ ] Touch: larger targets come with the text scale `[LATER]`.

## 3. Onboarding `[CORE]` `[FULL]`

- [ ] **First login**: welcome notifications — try another theme, show the keybindings cheat
      sheet; Wi-Fi prompt when offline `[FULL]`.
- [ ] **Cheat sheet overlay** (one screen): menu, terminal, file manager, calculator, workspaces,
      where to find everything (`Super+K`).
- [ ] **Setup wizards** (interactive; a floating terminal or a panel): keyboard layouts, input
      methods `[FULL]`, language, region formats, timezone, git identity, hostname, security
      (fingerprint, SSH server, firewall) `[FULL]`.
- [ ] **One-time steps** tracked with markers (`done check|mark|ensure <name>`, `show done`) so
      invitations and migrations never repeat.
- [ ] **Learn menu**: keybindings, manual/about, Hyprland documentation, community links.
- [ ] Discoverable next steps after the first update `[FULL]`; contextual tips `[LATER]`.

## 4. Branding `[CORE]`

- [ ] Name and slug; logo as SVG + PNG + ASCII art; an icon-font glyph for the bar's menu button;
      default-theme wallpapers; **About** screen (`launch about`) with logo, version, hardware
      summary; screensaver branding (image/text); boot splash colours and icon; `os-release`
      identity.
- [ ] User-replaceable: about image/text, screensaver image/text
      (`branding about|screensaver <image|text|reset>`).
- [ ] Terminal banner (system info on first shell) `[FULL]`; `show-logo`, `ascii <text>`
      `[LATER]`; custom desktop-entry keys for titlebar icons `[LATER]`.

## 5. Documentation `[CORE: core docs]` `[FULL]`

- [ ] **User docs**: README with screenshots, install guide, keybinding reference (generated from
      the live binding table), theming guide, plugins guide, hooks guide, troubleshooting/FAQ,
      in-desktop manual (`launch manual`), self-documenting CLI (`archew commands`, `archew <group>
      --help`, `--help` on every command) `[FULL]`, man pages `[LATER]`, website `[LATER]`.
- [ ] **Checkout docs**: `AGENTS.md` for coding agents working on the source checkout
      (conventions, test loop, look harness), shell development guide, theming reference (tokens,
      templates, generated files), menu reference, plugin manifest reference, app-building guide
      (scaffold, C++-logic/QML-layout split, portal file dialogs, atomic saves, tests, startup
      budgets), migration authoring guide.
- [ ] Every doc has a check that it stays true (generated where possible; link check in the
      local test script).

## 6. Acceptance criteria

- Switching the display language re-renders bar, menu, panels, file manager and calculator without
  restart; numbers and dates follow the region; an RTL language mirrors every panel.
- Text size 20 leaves no clipped control in the bar or any first-party app.
- A new user can go from first login to "I know how to open things" using only the onboarding.
