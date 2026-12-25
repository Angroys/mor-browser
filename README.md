# MOR Browser in Blood

A small macOS browser inspired by [Zen](https://zen-browser.app): tabs in a sidebar, essentials,
pinned tabs, workspaces and split view. It is written in
[Blood](https://github.com/anomalyco/blood) only, without Rust or C helpers.

- It uses the system's WebKit, the engine of Safari. Zen uses Gecko, the engine of Firefox, so
  Firefox add-ons and Zen mods do not work here. No code, name or artwork comes from Zen.
- Blood is an early pre-alpha language, and this is a first version. Do not use it as your main browser.

## Build

Needs Blood 0.0.23 on Apple silicon and the Xcode Command Line Tools.

```sh
blood test
blood build browser.main -o mor-browser-blood
./mor-browser-blood --smoke   # 41 checks with real pages and hidden windows
./mor-browser-blood
```

`blood check` and `blood lint` without file names also check Blood's own `objc` package, which 0.0.23
refuses as a dependency. Check these files instead: `blood check *.blood` (without `package.blood`).

## What works

- Essentials, pinned and normal tabs, workspaces, split view (side by side or stacked), compact mode
- Address field with search, back, forward, reload, zoom, links that open new tabs, error pages
- Closed tabs can be reopened; closing a pinned tab puts it back to its home address
- The session is saved within about two seconds of a change, in a file only you can read
- Tabs that were not seen for 20 minutes are unloaded, unless they play media or hold typed text.
  They come back with their back/forward list.
- The close button only hides the window. Cmd+Q quits.

All shortcuts are in the menu bar. Right-click a tab or the workspace name for more.

Settings are in `~/Library/Application Support/MOR Browser (Blood)/settings.json`:

```json
{ "unload_after_minutes": 20, "search": "https://duckduckgo.com/?q={}" }
```

`0` minutes turns unloading off. `--profile DIR` uses another folder and keeps cookies in memory.

## What is missing

- Downloads, file pickers, and the alert, confirm and prompt boxes of pages
- Camera and microphone, `mailto:` and other links to apps
- Find in page, address suggestions, history, bookmarks, site icons
- Moving tabs by dragging, changing the sidebar width, more than two pages in a split
- An app bundle, signing and updates. It cannot be the default browser.
- Quitting from the Dock or by logging out skips the last save: up to two seconds of changes and the
  back/forward lists are lost.

## License

MPL-2.0, see [LICENSE](LICENSE).
