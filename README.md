# Firebat (Firefox 160.0.1 Custom Portable Build)

**Firebat** is a custom, **100% portable** Windows x86-64 build of **Firefox 160.0.1** (`FIREFOX_160_0_1_RELEASE`) featuring:
1. **Hot-toggleable Screen Capture Exclusion** (`SetWindowDisplayAffinity`) across all top-level browser windows (main window, detached tabs, popups, dialogs, Picture-in-Picture, and DevTools).
2. **Hot-toggleable Taskbar Button Hiding** (`ITaskbarList::DeleteTab` / `AddTab`) while keeping windows accessible in `Alt + Tab`.
3. **Full GUI Customization** enabled out of the box (`userChrome.css` / `userContent.css`, Compact Mode, Vertical Tabs, System Titlebar toggle, Toolbar Customizer).
4. **100% Portable Execution** via a lightweight native launcher (`Firebat.exe`) that stores the entire user profile inside a local `profile\` directory next to the executable (zero `%APPDATA%` writes, zero installer required).
5. **Custom Branding & Multi-Resolution Icons** (`Firebat` window titles, About dialog, executable/window icons at 16, 24, 32, 48, 64, 128, and 256 px).

Everything is **disabled by default** (`false`) on first launch so Firebat behaves identically to stock Firefox until you toggle a feature.

---

## Firebat vs. Stock Firefox

| Feature | Stock Firefox 160.0.1 | Firebat 160.0.1 |
|---|---|---|
| **Screen Capture Exclusion** | Not available | `Ctrl + Win + Alt` / Menu / `about:config` (`WDA_EXCLUDEFROMCAPTURE` & `WDA_MONITOR`) |
| **Hide Taskbar Icon (Keep Alt-Tab)** | Not available | `Left Shift + Right Ctrl` / Menu / `about:config` (`ITaskbarList`) |
| **New Window Inheritance** | N/A | Detached tabs, PiP, DevTools, dialogs, and new windows inherit active state |
| **Session Persistence** | N/A | Saved in `prefs.js`; restored automatically on next launch |
| **`userChrome.css` / `userContent.css`** | Disabled (`false`) | Enabled by default (`toolkit.legacyUserProfileCustomizations.stylesheets = true`) |
| **Compact Density Mode** | Hidden (`false`) | Enabled by default (`browser.compactmode.show = true`) |
| **Quick GUI Controls in Menus** | Scattered | Unified in Hamburger (`≡`) and View menus (Vertical Tabs, Compact Mode, System Titlebar, CSS folder) |
| **Portability** | Installs to Program Files & `%APPDATA%` | 100% self-contained (`Firebat.exe` + local `profile\` folder) |
| **Branding & Executable Name** | Mozilla Firefox (`firefox.exe`) | Firebat (`Firebat.exe` launcher -> `firefox.exe` internal engine) |

---

## Controls & Shortcuts

### Keyboard Shortcuts (Hot-Toggle, No Restart Required)
- **`Ctrl + Win + Alt`**: Toggle **Exclude Windows from Capture** (`WDA_EXCLUDEFROMCAPTURE` — windows disappear from OBS/WGC/BitBlt/Discord/Teams/Zoom screen shares, showing the desktop behind them).
- **`Left Shift + Right Ctrl`**: Toggle **Hide from Taskbar** (`ITaskbarList::DeleteTab` / `AddTab` — removes/restores the taskbar button while keeping the window in `Alt + Tab`).

### Menu Toggles (Hamburger Menu `≡` & `View` Menu)
- **Excluir ventanas de capturas (`Ctrl+Win+Alt`)**
- **Ocultar de la barra de tareas (`Shift Izq+Ctrl Der`)**
- **Recuadro negro en vez de invisible** *(uses `WDA_MONITOR` instead of `WDA_EXCLUDEFROMCAPTURE` when capture exclusion is enabled)*
- **GUI Customization Section:**
  - *Personalizar barras y botones...* (`cmd_CustomizeToolbars`)
  - *Pestañas verticales* (`sidebar.verticalTabs`)
  - *Modo compacto* (`browser.uidensity`)
  - *Barra de título del sistema* (`browser.tabs.inTitlebar`)
  - *Abrir carpeta CSS (`userChrome.css`)* — creates/opens `<profile>\chrome\userChrome.css`

### `about:config` Preferences
- `widget.windows.exclude-from-capture.enabled` (`bool`, default `false`)
- `widget.windows.exclude-from-capture.blackout` (`bool`, default `false`)
- `widget.windows.hide-from-taskbar.enabled` (`bool`, default `false`)
- `toolkit.legacyUserProfileCustomizations.stylesheets` (`bool`, default `true`)
- `browser.compactmode.show` (`bool`, default `true`)
- `svg.context-properties.content.enabled` (`bool`, default `true`)

---

## How It Works Internally

### 1. Preferences (`modules/libpref/init/StaticPrefList.yaml`)
Three static boolean preferences are registered with `mirror: always` so C++ widget code can read them lock-free via `StaticPrefs::widget_windows_*()`:
- `widget.windows.exclude-from-capture.enabled`
- `widget.windows.exclude-from-capture.blackout`
- `widget.windows.hide-from-taskbar.enabled`

### 2. Win32 Capture Exclusion & Taskbar Visibility (`widget/windows/nsWindow.cpp` & `nsWindow.h`)
- **Observer Registration:** At the start of `nsWindow::Create`, three `Preferences::RegisterCallback` observers are registered once (`sObserversRegistered`) for the preferences above.
- **Window Enumeration:** When any preference changes, `OnCapturePrefChanged` / `OnTaskbarPrefChanged` enumerates all UI-thread windows via `::EnumThreadWindows(::GetCurrentThreadId(), ...)` and resolves each `HWND` to its `nsWindow*` using `WinUtils::GetNSWindowPtr(aHwnd)`.
- **Display Affinity (`ApplyDisplayAffinity()`):**
  - Skips child windows (`WS_CHILD`).
  - Maps `enabled == false` → `WDA_NONE`; `enabled == true && blackout == false` → `WDA_EXCLUDEFROMCAPTURE` (`0x11`); `enabled == true && blackout == true` → `WDA_MONITOR` (`0x1`).
  - Calls `::SetWindowDisplayAffinity(mWnd, affinity)`.
- **Taskbar Visibility (`ApplyTaskbarVisibility()`):**
  - Skips child windows (`WS_CHILD`) and `WindowType::Popup` (so menus/tooltips never get phantom taskbar buttons).
  - Uses a singleton `StaticRefPtr<ITaskbarList>` (`CLSID_TaskbarList`, `HrInit()`).
  - Calls `DeleteTab(mWnd)` when hidden, or `AddTab(mWnd)` when visible (`::IsWindowVisible(mWnd)`).
  - **Explorer Race Mitigation:** In `nsWindow::Show(true)`, Windows Explorer processes `HSHELL_WINDOWCREATED` asynchronously after `::ShowWindow` / `::SetWindowPos`. When `hide-from-taskbar` is enabled, Firebat applies `DeleteTab` immediately and also dispatches a `50 ms` delayed re-application via `NS_DelayedDispatchToCurrentThread` so newly opened windows never flash or stick on the taskbar.
- **Modifier-Only Hotkeys (`nsWindow::ProcessMessage`):**
  - XUL `<key>` elements cannot match modifier-only combos or distinguish Left Shift vs. Right Ctrl.
  - Inside `WM_KEYDOWN` / `WM_SYSKEYDOWN` and `WM_KEYUP` / `WM_SYSKEYUP`, `nsWindow::ProcessMessage` checks `::GetAsyncKeyState` with edge-latching (`sCaptureHotkeyDown`, `sTaskbarHotkeyDown`) for `Ctrl + Alt + (LWin|RWin)` and `VK_LSHIFT + VK_RCONTROL`, toggling the corresponding preference via `Preferences::SetBool`.

### 3. UI Integration (`browser/base/content/`)
- `browser-sets.inc.xhtml`: Declares commands (`cmd_toggleExcludeFromCapture`, `cmd_toggleHideFromTaskbar`, `cmd_toggleBlackoutCapture`, `cmd_toggleVerticalTabs`, `cmd_toggleCompactMode`, `cmd_toggleSystemTitlebar`, `cmd_openChromeFolder`) inside `<commandset id="mainCommandSet">`.
- `browser-sets.js`: Handles all commands inside `mainCommandSet`'s `"command"` listener (required by Firefox's strict browser-chrome CSP) and keeps menu checkboxes synchronized via `SyncFirebatMenuCheckboxes()` on `popupshowing` (`menu_viewPopup`) and `ViewShowing` (`appMenu-mainView`).
- `appmenu-viewcache.inc.xhtml` & `browser-menubar.inc.xhtml`: Expose all toggles in the Hamburger menu and View menu.

### 4. 100% Portable Launcher (`Firebat.exe`)
A lightweight native Win32 GUI binary (`wWinMain`, `/SUBSYSTEM:WINDOWS`, embedded multi-res `firefox.ico` + `VERSIONINFO`) that:
1. Resolves its own directory via `GetModuleFileNameW`.
2. Creates `<dir>\profile` if absent.
3. Spawns `<dir>\firefox.exe -no-remote -profile "<dir>\profile"` (forwarding any CLI arguments/URLs).

---

## How to Build from Source (Windows 11 x64)

### Prerequisites
1. **Git** and **MozillaBuild** (`C:\mozilla-build\`, tested with 4.2.1).
2. **Visual Studio 2022** with **MSVC 14.44+** and **Windows 11 SDK `10.0.26100.0` or higher**.
3. **LLVM / Clang 19.1.7** (`clang-cl.exe`, `lld-link.exe`, `llvm-rc.exe`, `libclang.dll`).
4. **Rust** (`stable-x86_64-pc-windows-msvc`, tested with `1.100.0`) + **`cbindgen` ≥ `0.29.4`** (`cargo install cbindgen --force`).
5. **NASM** (`2.16.03+`), **Node.js** (`24.x` / LTS), **NSIS** (`3.10+`, needed by `mach package`).
6. **Windows App SDK & `windows` crate 0.62.2:**
   - `./mach artifact toolchain --from-build winappsdk-x86_64-pc-windows-msvc`
   - Download `windows-0.62.2.crate` from crates.io and set `MOZ_WINDOWS_RS_DIR` to its extracted folder.

### `mozconfig`
```ini
ac_add_options --enable-application=browser
ac_add_options --with-branding=browser/branding/firebat
ac_add_options --enable-release
ac_add_options --enable-optimize
ac_add_options --disable-tests
ac_add_options --disable-debug
ac_add_options --disable-debug-symbols
ac_add_options --without-wasm-sandboxed-libraries
mk_add_options MOZ_OBJDIR=@TOPSRCDIR@/obj-firebat
```

### Build & Package Commands (inside MozillaBuild shell)
```bash
export MOZ_WINDOWS_RS_DIR="C:/Users/<user>/.mozbuild/windows-rs/windows-0.62.2"
export MOZ_WINDOWS_APP_SDK_DIR="C:/Users/<user>/.mozbuild/winappsdk-x86_64-pc-windows-msvc"
export RUST_MIN_STACK=16777216

./mach configure
./mach build
./mach package
```
The compiled portable runtime is produced in `obj-firebat/dist/firefox/`. Compile `Firebat.exe` alongside it to bind the portable `profile\` folder.

---

## SmartScreen Notice
Because Firebat is an open-source custom build without a paid commercial Authenticode certificate, Windows Defender SmartScreen may display an *"Unrecognized app"* warning when downloaded from the internet. Before extracting the `.zip`, right-click it → **Properties** → check **Unblock** → **Apply** (or in PowerShell: `Unblock-File .\Firebat-160.0.1-win64-portable.zip`).
