# Making an add-on for The Line

An add-on plugs into [The Line](/desktop/the-line) without The Line ever depending on it. It can run code for the whole shell, draw a wallpaper, draw over the windows, show figures in the dashboard, have its own page in Settings and bind keys. It can be as small as two files, and a pull request puts it in everyone's Settings: see [Sharing it](#sharing-it). [Rinne](/desktop/rinne), the Game of Life wallpaper, is built this way and is the complete example: [github.com/shinigami-os/the-line-rinne](https://github.com/shinigami-os/the-line-rinne).

## How The Line finds an add-on

An add-on is a folder `the-line-addons/<id>/` holding a manifest, `addon.json`. The Line looks in your own data folder first, then the system's:

```
~/.local/share/the-line-addons/<id>/addon.json     yours (wins over the system's)
/usr/share/the-line-addons/<id>/addon.json          installed by a package
```

The manifest names the type it gives each hook: a `.qml` file beside the manifest, or a type of a QML module when the add-on has a compiled part. The Line never `import`s them: it asks for each type by name, so a missing or broken add-on only counts as absent (logged once), and a screen that showed its wallpaper gets its previous picture back.

After installing or removing an add-on, tell the running shell:

```sh
qs -p /usr/share/the-line ipc call line addonRefresh        # read the folders again
qs -p /usr/share/the-line ipc call line addonUnload <id>    # let it go before its files are removed
```

Settings › Add-ons does both by itself for the add-ons it installs.

## The smallest one

Two files in `~/.local/share/the-line-addons/hello/`, and nothing to build:

```json
{ "id": "hello", "api": 1, "name": "Hello", "about": "A word in the corner of the screen", "overlay": "HelloOverlay" }
```

```qml
// HelloOverlay.qml
import QtQuick
import TheLine.Ui

Item {
    required property var shell
    required property string screenName
    readonly property bool wantsInput: false
    readonly property bool wantsKeys: false

    Text {
        anchors { right: parent.right; bottom: parent.bottom; margins: 20 }
        text: "hello"
        color: Theme.muted
        font.family: Theme.mono
    }
}
```

Run `addonRefresh` (above) and it shows. The files beside the manifest can use each other by name, as in any QML folder.

## The manifest

```json
{
  "id": "rinne",
  "api": 1,
  "name": "Rinne",
  "version": "1.1",
  "about": "Conway's Game of Life as a living wallpaper",
  "module": "TheLine.Rinne.Addon",
  "shell": "RinneShell",
  "wallpaper": { "component": "RinneWallpaper", "label": "Rinne", "thumbnail": "thumbnail.png" },
  "overlay": "RinneOverlay",
  "dashboard": "RinneFigures",
  "settings": { "object": "RinneSettings", "keywords": "life conway cells glider pattern wallpaper" },
  "hypr": "hypr.lua"
}
```

| Key | What it is |
|---|---|
| `id` | the add-on's name, the same as its folder; a wallpaper is saved as `"addon:<id>"` |
| `api` | `1`; a manifest with another value is skipped |
| `name`, `about` | shown in Settings |
| `version` | optional, shown in Settings when no flux package gives one |
| `module` | the QML module (URI) that holds every type below. Leave it out when they are `.qml` files beside the manifest (`"overlay": "HelloOverlay"` is `HelloOverlay.qml`) |
| `shell`, `wallpaper`, `overlay`, `dashboard`, `settings`, `hypr` | the hooks, all optional: see below |

## The shell interface

Every object The Line makes from an add-on gets a `shell` property: the only part of The Line an add-on talks to. An add-on must not import The Line's own modules (`qs.services`, its files), which change without notice; [The Line UI](https://github.com/shinigami-os/the-line-ui) (`import TheLine.Ui`: `Theme`, `Anim`, `Time` and the shared parts) is meant to be used.

| Member | What it gives |
|---|---|
| `locked` | the session is locked |
| `onBattery` | running on battery |
| `primaryScreen` | the main screen's name |
| `idleDim`, `idleLock` | the idle steps from Settings › Power & idle, in minutes (0: never) |
| `bars` | the music visualiser's bars while it runs, 64 numbers from 0 to 1, the lowest sounds first (empty otherwise); `barsChanged` comes up to 60 times a second |
| `wallpaperScreens(id)` | the screens showing add-on `id`'s wallpaper (and the one the picker previews it on) |
| `showWallpaper(id, screen, on)` | put the add-on's wallpaper on `screen` (`""`: every screen), or give the screen back the picture it replaced |
| `readout(name, text, level)` | a value changed by one of your keys: the clock tile shows its name and value, as for the volume; `level` (0 to 1) also draws the line as a gauge, `-1` draws none |
| `keysLost()` (signal) | the keyboard an overlay had is gone (a click on another screen, a window) |
| `toastShown(screen)` (signal) | a notification's toast appeared on `screen` |

## The hooks

### shell: one object for the whole shell

Made once when the shell starts (and again after `addonRefresh`), with `shell` set. It is where an add-on keeps its state, its IPC (`IpcHandler`) and its global shortcuts (`GlobalShortcut` with `appid: "the-line"`). Two optional properties plug into The Line:

- `tools`: entries for the launcher, `[{ id, name, about, keywords, run: screen => ..., toggle: () => bool, bind: "Group: what it does" }]` (`toggle` makes it an on/off switch; `bind` shows the key bound with that description).
- `sheet`: tabs for the cheat sheet (Super+F1), `[{ name, groups: [{ group, rows: [{ keys: [["Ctrl", "Z"], ["Ctrl", "Shift", "Z"]], text }] }] }]`.

### wallpaper: an Item for each screen

Its type gets four properties, and must have them all: `shell`, `screenName`, `paused` and `still`. `paused` is `true` while nothing of it can be seen (under a fullscreen window, for one): run nothing then. `still` is `true` on the lock screen, where The Line blurs and dims it like a picture: draw one frame and stop, unless your own settings let it go on slowly there. It lies under the windows and takes the clicks of the bare desktop. `label` and `thumbnail` (a file in the add-on's folder) put it in the "Living" lane of both wallpaper pickers, where the full-screen preview shows it live. Draw only while it is seen: a wallpaper that redraws makes the compositor redraw that screen every frame.

### overlay: an Item over the windows, for each screen

It sits on The Line's own surface, over the wallpaper's preview and under the tiles, and gets `shell` and `screenName`. Two properties decide its input:

- `wantsInput`: while `true`, every click of that screen is the overlay's (an editor);
- `wantsKeys`: while `true`, the overlay has the keyboard, through one focus grab that covers every screen whose overlay wants it. A click elsewhere ends the grab, and `shell.keysLost()` says so.

Both `false`, it only draws, and the pointer and the keys still reach the windows (Rinne's idle corruption works this way). The surface is gone while a window is fullscreen.

### dashboard: an Item in the performance dashboard

Shown under the machine's figures in the dashboard (Super+P), with `shell` and `shown` set; its `implicitHeight` is the room it takes. Read your figures on `Time.tick` (from TheLine.Ui, one tick a second for the whole shell), and only while `shown`.

### settings: a page in Settings

`settings.object` is a type the settings app makes once, with `shell` set. It gives:

- `rows`: the page's settings, in the format of Settings' own: `{ group, key, kind, label, sub, keywords }` plus what the kind needs. Kinds: `toggle`; `slider` (`min`, `max`, `step`, `unit`, `decimals`); `choice` (`choices: [{ value, label }]`); `stops` (`stops: [{ value, label }]`); `text` (`placeholder`, `validate`: a regex); `info` (`value`); `link` (`url`); and `addon`, a row of your own: `component` names a type of your module, which gets `setting` and `active` and handles `key(event)` while selected.
- one property per `key`, read by the rows, and `set(key, value)`, called when a row changes one.

The page hangs under Settings › Add-ons, and the settings search and the launcher find it, through `settings.keywords` and every row's words. The add-on keeps its own settings file, so its values outlive a removal (Rinne writes `~/.config/the-line/addons/rinne.json`).

### hypr: keys

A Lua file of Hyprland binds, loaded through `~/.config/the-line/hypr/addons.lua` with The Line's own `bind()`, passed as `the_line_bind`. Use it, and give each key a description `"Group: what it does"`: Settings › Shortcuts can then move it, and the cheat sheet and the launcher show it.

```lua
local bind = the_line_bind or function(combo, action, opts) hl.bind(combo, action, opts) end
bind("SUPER+G", hl.dsp.global("the-line:rinneEditor"), { desc = "Rinne: open the editor" })
```

The global `the-line:rinneEditor` is a `GlobalShortcut { appid: "the-line"; name: "rinneEditor" }` in the shell object.

## Building and installing

An add-on made only of QML has nothing to build: its folder is the add-on. This part is for one with a module of its own, in C++ or not.

The QML module goes where Qt finds modules, the folder where The Line looks for add-ons. With CMake:

```cmake
qt_add_qml_module(myaddon URI My.Addon VERSION 1.0 QML_FILES qml/MyShell.qml qml/MyWallpaper.qml)
install(TARGETS myaddon LIBRARY DESTINATION ${QT6_INSTALL_QML}/My/Addon)
install(FILES ${CMAKE_BINARY_DIR}/My/Addon/qmldir DESTINATION ${QT6_INSTALL_QML}/My/Addon)
install(FILES addon/addon.json addon/hypr.lua addon/thumbnail.png DESTINATION share/the-line-addons/my-addon)
```

A module whose QML imports Quickshell only loads inside the shell; keep C++ types and anything you want to test elsewhere in a module of their own (Rinne has `TheLine.Rinne` for the engine and `TheLine.Rinne.Addon` for the hooks).

While you work on it, no install is needed: link the add-on's folder as yours, and start the shell with your build on the import path.

```sh
ln -s "$PWD/addon" ~/.local/share/the-line-addons/my-addon
QML_IMPORT_PATH="$PWD/build" qs -p /usr/share/the-line
```

On Kira Linux an add-on is a package like any other, with a [kotodama recipe](/flux/kotodama-recipes) that builds and installs it (Rinne's is `kira-the-line-rinne`). Settings › Add-ons installs and removes the add-ons The Line knows. Any other one it finds in those folders loads all the same, and is listed there under "Others found here", with its version, its folder and its page.

## Sharing it

[the-line-addons](https://github.com/shinigami-os/the-line-addons) is the list The Line reads when someone presses **Check for new add-ons** in Settings › Add-ons. Your add-on stays in your own repo, on your own account: the list only links to it, and a pull request adds the link.

1. Put the add-on in a public repo, with a license. `addon.json` sits at its root, or one folder down.
2. Fork [the-line-addons](https://github.com/shinigami-os/the-line-addons), link your repo under the `id` of your `addon.json`, and check it:

   ```sh
   git submodule add --depth 1 https://github.com/you/your-addon addons/my-addon
   tools/index.py --check my-addon
   git commit -am "feat: add my-addon" && git push
   ```

3. Open a pull request. The same check runs on it, and the code is read before it is merged. A few minutes after that, everyone's Settings can find it.

The link is to one exact commit, the one that was read, and that is what people get. To ship a newer version, open a pull request that moves it:

```sh
git submodule update --init --remote addons/my-addon
git commit -am "feat: my-addon 1.1"
```

What gets turned down: an add-on that does something its `about` doesn't say, sends anything out without asking, fetches code to run, imports The Line's own modules, or redraws all the time while nothing of it is seen.

Settings installs an add-on made only of QML by itself, into `~/.local/share/the-line-addons/`, without root. One with a `module` needs building, so the list shows it but it has to come as a package: say so in the pull request.
