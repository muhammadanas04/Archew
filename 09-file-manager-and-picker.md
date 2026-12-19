# 09 — File manager and file picker

Goal: one native, keyboard-first **file manager**, which is also the **file/folder picker for every
other app**: when any app asks the user to open or save a file, the same file manager appears in a
**small floating window** to do the selection and hands the result back to that app.

Omarchy reference: **Folio** (`/usr/bin/folio`, package `folio`, "Files") — a C++/Qt Quick app.
It is the default for `inode/directory`, launched with `Super+Shift+F`, and it registers itself as
the **xdg-desktop-portal FileChooser backend** (`folio chooser`). Documentation:
`/usr/share/doc/folio/{README,plugins}.md`.

## Part A — The file manager `[CORE]`

### Tech shape
- C++ backend (state, file operations, anything that can fail) exposed as a `QObject` with
  `Q_PROPERTY…NOTIFY` / `Q_INVOKABLE`; QML for layout and keys; one binary; CMake; `QGuiApplication`
  with `setDesktopFileName` so the compositor and launcher map the window to its desktop entry.
- Dependencies kept small: Qt6 base/declarative/svg/wayland/imageformats, libarchive (archives),
  zlib; ffmpeg/ffprobe through `QProcess` for media thumbnails; `qt6-webengine` optional for PDF
  preview.
- Follows the theme and language **live** (watch the palette file; `Material` light/dark; corners
  from the compositor rounding), follows text size, never hard-codes colours.

### Views and navigation
- [ ] Three views switchable with `Ctrl+1/2/3`: **columns** (Miller), **tree list** (Name, Size,
      Modified), **grid** (thumbnails). Remember the choice per folder `[FULL]`.
- [ ] Keyboard: arrows + `Enter` to open, `Backspace` up, `Alt+Left/Right` history, `Ctrl+L`
      path entry (type a path, `~` expansion, completion), type-to-filter, `/` recursive search,
      `Tab` toggles the sidebar, `?` shows all shortcuts.
- [ ] Sidebar: Home, pinned folders, Recents, Trash, mounted drives, network places `[FULL]`.
- [ ] Hidden files toggle (`Ctrl+H`), sort by name/size/date (folders first), stable ordering,
      natural sort for numbered files.
- [ ] Split view `Ctrl+Alt+N` `[FULL]`, tabs `[LATER]`.

### Selection and file operations
- [ ] Single selection by default; `Ctrl`/`Shift` multi; `Ctrl+A`; select-all only in chooser
      multi mode as well.
- [ ] Copy / cut / paste (`Ctrl+C/X/V`), paste-in-place with "copy" suffix, rename (`F2`),
      new folder (`Ctrl+Shift+N`), new empty file `[FULL]`, duplicate, delete to Trash (`Delete`),
      permanent delete (`Shift+Delete`, confirm), restore from Trash, empty Trash (confirm).
- [ ] Open with default app, open with… (menu of `.desktop` handlers), open terminal here
      `[FULL]`, properties (size, dates, permissions), set as wallpaper `[LATER]`.
- [ ] Archives: browse and extract (libarchive), create archive `[FULL]`.
- [ ] Drag and drop to and from other apps; copy/paste of files between windows.

### Previews
- [ ] **Quick look on `Space`**: pictures (async decode at view size), video thumbnails
      (`ffmpegthumbnailer`/ffmpeg) and playback preview `[FULL]`, audio cover/duration, PDF first
      page `[FULL]`, text and Markdown, archive listing.
- [ ] Thumbnails generated in a low-priority worker pool (1 worker on ≤2 cores, ≤2 otherwise);
      opening a folder never waits on thumbnails; cached on disk.

### Safety and robustness
- [ ] Never modify originals as a side effect of browsing. Destructive actions confirm, with
      Cancel as the safe default. Errors (permission denied, disk full, name too long) shown in the
      window, not only logged.
- [ ] Long operations (copy of a big tree) run on worker threads with progress, cancel, and
      continue after the window closes (`QEventLoopLocker`).
- [ ] Atomic saves, symlink-aware operations (replace vs follow asks), handling of filenames with
      unicode, spaces and newlines everywhere.
- [ ] Large folders stay responsive: virtualized lists, async directory enumeration, sort/filter
      off the GUI thread for big directories.

### Integration
- [ ] Default handler for `inode/directory`; MIME associations installed by the setup executables.
- [ ] **`org.freedesktop.FileManager1`** D-Bus service (`ShowFolders`, `ShowItems`,
      `ShowItemProperties`) so "Show in folder" from browsers reveals and selects the file. Own the
      well-known bus name `org.freedesktop.FileManager1` through a D-Bus service file
      (`Exec=<fm> --file-manager-service`).
- [ ] Default launch keys: `Super+Shift+F` (home), `Super+Alt+Shift+F` (directory of the active
      terminal window — obtained from the terminal's working directory helper).
- [ ] A normal tiled window in browse mode; opened from the app launcher, the command menu, its
      keybindings or `inode/directory`.
- [ ] Optional **plugins** (command-based, JSON output) for status emblems (sync folders), share
      (LocalSend), remote machines over SFTP, transcode `[LATER]`.

## Part B — The file chooser ("opens in a small window") `[CORE]`

### What it is
The same binary, run in **chooser mode**, implements the backend interface
`org.freedesktop.impl.portal.FileChooser` that `xdg-desktop-portal` talks to. Any app that uses the
portal's file dialog — Flatpak/Snap apps, portal-aware GTK/Qt apps, browsers, LibreOffice with
`GTK_USE_PORTAL=1` — gets the file manager's small window instead of a foreign-looking GTK dialog.

### Pieces to ship
- [ ] Portal description `/usr/share/xdg-desktop-portal/portals/archew.portal`:
      `[portal] DBusName=org.freedesktop.impl.portal.desktop.archew` + `Interfaces=…FileChooser;`
      (+ `FileManager1` where applicable) + `UseIn=archew;Hyprland;`.
- [ ] D-Bus activation `/usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.archew.service`
      with `Exec=<fm> chooser`.
- [ ] A separate desktop entry `<fm>-chooser.desktop` (so window icons, app id and compositor
      rules can target the chooser specifically), and a distinct Wayland app id for the chooser
      window (e.g. set the desktop file name in chooser mode).
- [ ] Portal preference (shipped as user config so it wins): `~/.config/xdg-desktop-portal/
      hyprland-portals.conf` (and the system copy `/usr/share/xdg-desktop-portal/
      hyprland-portals.conf`):
      ```
      [preferred]
      default=hyprland;gtk
      org.freedesktop.impl.portal.FileChooser=<fm>;gtk
      org.freedesktop.impl.portal.Secret=gnome-keyring
      ```
      Keep `xdg-desktop-portal-gtk` installed as the fallback backend.
- [ ] CLI helper for scripts: `archew file select [--directory] [--save] [--multiple]
      [--path DIR] [--title T]` → prints the chosen path(s), empty + exit 1 on cancel.

### D-Bus contract — **verify** against the installed xdg-desktop-portal
- Methods `OpenFile(parent_window, title, options)`, `SaveFile(…)`, `SaveFiles(…)`; each returns a
  request object; the result arrives as `Response(response, results)` on that object
  (0 success · 1 cancelled · 2 other). Introspect a working backend to confirm:
  `gdbus introspect --session --dest org.freedesktop.impl.portal.desktop.gtk --object-path /org/freedesktop/portal/desktop`.
- Options to honour: `accept_label`, `multiple`, `directory`, `filters` (list of name + glob
  patterns and/or MIME types), `current_filter`, `choices` `[LATER]`, `current_folder`,
  `current_name`. **Note:** recent portals deliver `current_folder`/`current_name` as *secret*
  variants that must be unwrapped through the Secret portal (which is why the Secret portal is
  configured to gnome-keyring) — confirm on the installed version and support both plain and
  wrapped forms.
- Results: `uris` (`file://…` list), `writable` where supported, `choices`.

### Window behaviour — the "small window"
- [ ] **Floating** window, default about 820×560 logical px (clamped to ≤ 70 % of the monitor),
      minimum 480×320; remembered size `[FULL]`.
- [ ] Opens on the **focused monitor**, centred — or over the parent window when the parent handle
      can be resolved (`xdg_foreign` transient parenting) `[FULL]`.
- [ ] Slim chrome: no full sidebar by default (`Tab` toggles places), compact toolbar (path bar,
      search, filter, new-folder), list, and a bottom bar (name field in Save mode + Cancel +
      Accept). No heavy features on the dialog path.
- [ ] Compositor rule for the chooser app id: `float`, `size`, `center`, `stayFocused`, no
      dim/blur behind unless standard; on close, focus returns to the requesting app.
- [ ] Startup budget: visible in < 300 ms (lazy-init previews; nothing heavy on the GUI thread).

### Dialog behaviour
- [ ] **Start folder**: `current_folder` → last folder used by this app `[FULL]` → home (Open) or
      the app's suggested dir (Save).
- [ ] **Filters** become a dropdown (default = `current_filter` or the first); non-matching files
      are hidden (toggle to show).
- [ ] **Open file**: single click selects, `Enter`/double-click accepts; `multiple` allows
      `Ctrl`/`Shift` multi-select and the Accept button shows the count.
- [ ] **Open folder** (`directory`): files hidden; `Enter` enters a folder, the Accept button
      returns the current folder (or the selected one).
- [ ] **Save file**: name field prefilled from `current_name`; a typed name without extension gets
      the active filter's extension; `Enter` saves; an existing name asks to overwrite/replace;
      invalid characters or read-only folder → inline error, never a silent failure.
- [ ] **Save files** (multiple names) `[FULL]`.
- [ ] Cancel (`Esc`, close button, Cancel) returns an empty result with response "cancelled".
- [ ] Keyboard set identical to the main app where it makes sense: arrows, `Enter`, `Backspace`,
      `Alt+Left/Right`, `Ctrl+L`, `/` search, `Ctrl+H` hidden files, `F2` rename,
      `Ctrl+Shift+N` new folder, `Delete`, `?` help.
- [ ] Themed like the app; dark/light; text size; translated; RTL.

### Which apps get the picker (coverage matrix) `[FULL]`
| Toolkit | How it reaches the picker |
|---|---|
| Flatpak / Snap / sandboxed | always through the portal |
| GTK 3 / GTK 4 (non-sandboxed) | native GTK dialog unless `GTK_USE_PORTAL=1` — set it session-wide after verifying no side effects on other GTK dialogs `[FULL]` |
| Qt 5 / Qt 6 | first-party Qt apps call `org.freedesktop.portal.FileChooser` directly (never `QFileDialog`/`QtQuick.Dialogs`, which can fall back to Qt's own dialog); third-party Qt apps keep their native dialog unless the Qt platform theme also provides a portal-based file-dialog helper — investigate implementing that in Archew's platform theme `[FULL]` |
| Chromium / Electron (browsers, VS Code, Obsidian) | test: Chromium-based apps use the portal file dialog on Wayland in recent versions; otherwise document the per-app switch `[FULL]` |
| Firefox | policy `widget.use-xdg-desktop-portal.file-picker=1` `[FULL]` |
| LibreOffice (GTK build) | portal when `GTK_USE_PORTAL=1` |
| Terminal scripts | `archew file select` (above); optional TUI fallback based on a terminal file manager `[LATER]` |

### Tests
- [ ] Unit: option parsing (filters, current folder/name, wrapped secrets), result building,
      extension handling, overwrite decision.
- [ ] UI: offscreen drive of the real QML with a fake backend — every mode (open / open-multi /
      folder / save / save-overwrite), keyboard-only, fail on any QML warning.
- [ ] Integration on a real session: trigger through the frontend
      (`gdbus call --session --dest org.freedesktop.portal.desktop --object-path /org/freedesktop/portal/desktop --method org.freedesktop.portal.FileChooser.OpenFile "" "Title" "{}"`),
      then with `GTK_USE_PORTAL=1 zenity --file-selection`, a GTK4 app, a Qt6 app, a Chromium
      upload, LibreOffice "Save As"; assert the file/folder actually reaches the app; cancel
      returns nothing.
- [ ] Window-rule test: the chooser floats at the right size on the focused monitor.
- [ ] Edge cases: paths with spaces/unicode, very large directories, recent:// and search://
      URIs (map to real paths) `[LATER]`, network shares `[LATER]`.

## Pitfalls
- Do not set `QT_QPA_PLATFORMTHEME` per app to force portals — it breaks the desktop's Qt theme.
- The backend must return a request object immediately and answer later; blocking the D-Bus call
  while the dialog is open breaks the frontend's expectations.
- Handle the portal being replaced or stopping mid-dialog (survive; never hang the caller).
- The chooser must not show up in the launcher as a separate app (NoDisplay) and must not be
  restored by session managers.

## Acceptance criteria
- In a browser upload, a GTK app, a Qt app and LibreOffice, "Open…" shows Archew's file manager
  in a small floating window; selecting returns the right file; cancel returns nothing; focus
  returns to the app.
- "Save As…" offers a name field, the right filter, overwrite confirmation, and writes where the
  user chose.
- `Super+Shift+F` opens the full file manager; `Super+Alt+Shift+F` opens it at the terminal's
  directory; both are fully keyboard-drivable.
- The file manager follows a theme switch and text-size change without restart.
