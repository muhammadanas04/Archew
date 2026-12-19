# 10 — Calculator

Goal: a **minimal calculator app** in the spirit of Omarchy's Omacalc — a small, quiet, themed
window with a big result display and a keypad, driven by the keyboard, opened instantly with a
keybinding.

Omarchy reference: **Omacalc** (`/usr/bin/omacalc`, package `omacalc`, "Dead-simple calculator
built with Qt Quick"). A single Qt Quick binary (≈ 355 KB) that depends only on Qt6
base/declarative/wayland and `xdg-desktop-portal`. Keypad-style with its own small built-in
evaluator (no libqalculate). Visible operations: Add, Subtract, Multiply, Divide, Percent, Equals,
Toggle sign, All clear, Backspace, Error. Launched by `Super+Shift+Q` and the `XF86Calculator` key
(in Omarchy it is also pinned in its dock — Archew has no dock). Translated into ~45 languages.

## 1. Shape `[CORE]`

- [ ] C++ backend (expression state, evaluation) as a `QObject`; QML for the window and keys;
      QML compiled into the binary; one binary; CMake; `QGuiApplication` +
      `setDesktopFileName("<calc>")`.
- [ ] Desktop entry: `Categories=Utility;Calculator;`, `Keywords=calculator;math;`,
      `StartupWMClass=<calc>`, SVG icon in the hicolor theme.
- [ ] Small floating window, default ≈ 320×480 logical px, minimum ≈ 260×360, resizable; centred
      on the focused monitor or at its last position `[FULL]`.
- [ ] **Single instance**: pressing the keybinding again raises/focuses the existing window (and
      optionally toggles it closed).
- [ ] **Startup budget**: window visible in < 200 ms. Nothing heavy on the GUI thread; no media
      or WebEngine modules linked (they add seconds on some GPUs).

## 2. Layout `[CORE]`

```
┌──────────────────────────┐
│              12 × 3.5 =   │   expression line (muted, small)
│                  42      │   result (large, right-aligned, auto-shrinks)
├──────────────────────────┤
│  AC   ±    %    ÷        │
│  7    8    9    ×        │
│  4    5    6    −        │
│  1    2    3    +        │
│  0  (wide)   .   =       │
└──────────────────────────┘
```

- [ ] Big result display: auto-reduces font size to fit; thousands separators in the user's
      locale; exponent notation for very large/small values; a fixed maximum of significant digits
      so `0.1 + 0.2` shows `0.3`.
- [ ] Expression line shows the pending operation (`12 × 3.5`); after `=` it shows the full
      expression and its result.
- [ ] Keypad buttons: numbers, decimal point, `+ − × ÷`, `=`, `%`, `±`, `AC`, backspace (icon
      button or within `AC` long-press `[LATER]`). Operator and `=` keys use the theme accent;
      digit keys use the theme's surface colours.
- [ ] Keyboard and keypad do the same thing; keypad is optional convenience.

## 3. Behaviour `[CORE]`

- [ ] Immediate-execution (keypad) model, like a classic calculator: digits build an operand, an
      operator queues, `=` evaluates the chain left to right with standard precedence
      (`× ÷` before `+ −`), and typing a new operator after `=` continues from the result.
- [ ] `±` toggles the sign of the current operand (or of the result after `=`).
- [ ] `%` turns the current operand into a percentage of the previous operand (context-aware:
      `200 + 10 %` = 220) `[CORE]`; a plain percentage of the last result when there is no
      previous operand.
- [ ] Backspace deletes the last digit of the current operand.
- [ ] `AC` clears the entry; pressing it again clears the whole expression.
- [ ] Errors (division by zero, overflow, malformed input) show **Error** in the display; any
      digit key starts fresh; no dialogs, no sounds.
- [ ] Decimal separator: input accepts both `.` and `,`; display uses the user's locale. The
      numpad works with NumLock on or off.
- [ ] Number limits: guard against overflow (switch to exponent notation beyond ~1e15, underflow
      to 0 below ~1e-9), avoid `-0` display.

## 4. Keyboard `[CORE]`

| Keys | Action |
|---|---|
| `0`–`9`, numpad digits | digits |
| `+ - * /` (and numpad operators) | operators |
| `Enter`, `=`, numpad Enter | equals |
| `.`, `,` | decimal point |
| `Backspace` | delete last digit |
| `Esc`, `Delete` | clear entry; a second press clears all |
| `%` | percent · `F9` or `Ctrl+Minus` toggle sign `[FULL]` |
| `Ctrl+C` `[FULL]` | copy the result as plain text |
| `Ctrl+V` `[FULL]` | paste digits/an expression |
| `Ctrl+Q`, `Super+Q`, window close | quit (no confirmation needed — nothing to lose) |
| `?` `[FULL]` | shortcuts overlay |

## 5. Integration `[CORE]`

- [ ] Keybindings `Super+Shift+Q` and `XF86Calculator` (`{ launch = "<calc>", focus = "^<calc>$" }`
      so it focuses when already open).
- [ ] Appears in the app launcher; normal window management
      (floats by default via a window rule: `float`, `size`, `center`).
- [ ] **Theming live**: watches the current theme palette (`accent`, `background`, `foreground`
      and the rest); `Material` light or dark according to the theme mode; corners follow the
      compositor rounding; nothing drawn on the accent uses hard-coded white — use the palette's
      accent-foreground rule.
- [ ] **Text size**: follows the desktop text scale (`text-scaling-factor` through the settings
      portal) so the display grows with the user's setting.
- [ ] **Language**: every visible string through `tr()`/`qsTr()`; numbers and date-free output
      through `Qt.locale()`; RTL mirrored layout.
- [ ] React to events, never poll: theme file watcher (re-armed when files are replaced), rounding
      re-read on the compositor's `configreloaded` event.

## 6. Optional extensions (after the core is solid) `[FULL]` / `[LATER]`

- [ ] Small **history** list (last results; click or arrow keys to reuse) `[FULL]`
- [ ] Copy result on `Ctrl+C`; "paste into previous window" action `[FULL]`
- [ ] Headless CLI: `<calc> eval "2+2"` prints the result (no display needed; `offscreen`
      platform) `[FULL]`
- [ ] Inline calculation in the command menu (typing an expression shows the result; Enter
      copies) `[FULL]` — shares the same evaluator library
- [ ] Units and currency conversion through `libqalculate`/`qalc` (optional dependency, e.g.
      `5 km to mi`) `[LATER]`
- [ ] Programmer mode (hex/bin/dec, bitwise) `[LATER]`
- [ ] Memory keys (M+, M−, MR) `[LATER]`

## 7. Tests `[CORE]`

- [ ] Evaluator unit tests (one case per behaviour in §3): precedence, chaining after `=`,
      sign toggle, percent in context, backspace, division by zero, rounding (`0.1 + 0.2`),
      overflow/underflow, locale separators.
- [ ] Real-window test: load the real `Main.qml` offscreen with the real theme/translator/backend,
      drive keys with `QTest`, assert display values, fail on any QML warning.
- [ ] Visual check through Archew's look/preview harness: dark theme, light theme, large text,
      a long language (e.g. German), an RTL language; no clipped or misaligned keys.
- [ ] Startup timing test on the target: `calc` → window in `hyprctl clients` under 200 ms.

## 8. Pitfalls

- `font.pixelSize` is an int; auto-shrink must re-measure on every text change.
- A `Material` highlighted `Button` ignores `Material.foreground` for its caption — replace the
      content item for captions drawn on the accent.
- Single-key shortcuts must be disabled while a text field has focus (the app has no text field,
      but the paste/history features may add one).
- `QGuiApplication` aborts without a display: use `QT_QPA_PLATFORM=offscreen` for `--help`,
      `--version` and the headless CLI.
- Never leave the window un-closable; the app quits when its last window closes.

## 9. Acceptance criteria

- `Super+Shift+Q` shows the calculator in under 200 ms; `12 × 3.5 =` shows `42`; `7 ÷ 0` shows
  `Error`; `AC` recovers; `Esc` `Esc` clears; `Ctrl+Q` quits.
- Switching theme re-colours the window without restart; text-size change scales it.
- The same binary, run with `eval`, prints correct results for the unit-test cases.
