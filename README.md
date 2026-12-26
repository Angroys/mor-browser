# zen-browser-blood: a Zen Browser inspired macOS sidebar browser written in Blood

zen-browser-blood is a small macOS browser inspired by [Zen](https://zen-browser.app) and written in [Blood](https://github.com/anomalyco/blood) only, offering sidebar tabs, essentials, pinned tabs, workspaces, and split view without Rust or C helpers. It runs on Apple silicon using the system's WebKit engine rather than Zen's Gecko engine, so Firefox add-ons and Zen mods do not work and no code, name, or artwork comes from Zen. Blood is an early pre-alpha language (built with 0.0.23), and this is a first version that you should not use as your main browser.

- It uses the system's WebKit, the engine of Safari. Zen uses Gecko, the engine of Firefox, so
  Firefox add-ons and Zen mods do not work here. No code, name or artwork comes from Zen.
- Blood is an early pre-alpha language, and this is a first version. Do not use it as your main browser.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Needs Blood 0.0.23 on Apple silicon and the Xcode Command Line Tools.

```sh
blood test
blood build browser.main -o zen-browser-blood
./zen-browser-blood --smoke   # 41 checks with real pages and hidden windows
./zen-browser-blood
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

Settings are in `~/Library/Application Support/zen-browser-blood/settings.json`:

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

## Questions

### Can zen-browser-blood replace Zen Browser as a daily browser?

No, this is a first version built in early pre-alpha Blood 0.0.23 and should not be used as your main browser. It lacks downloads, file pickers, page alert/confirm/prompt dialogs, camera and microphone access, `mailto:` links, find in page, history, bookmarks, site icons, address suggestions, tab dragging, sidebar resizing, app bundling, signing, updates, and default-browser support. Quitting from the Dock or logging out can also lose up to two seconds of session changes and back/forward lists.

### Do Zen mods and Firefox extensions work in zen-browser-blood?

No, zen-browser-blood uses macOS's system WebKit engine (the engine of Safari) instead of Gecko, which Zen uses. Because of that, Firefox add-ons and Zen mods do not work here, and the project shares no code, name, or artwork with Zen.

### Which Zen features does zen-browser-blood include?

It supports essentials, pinned and normal tabs in a sidebar, workspaces, side-by-side or stacked two-page split view, and compact mode. It also saves sessions automatically, reopens closed tabs, and unloads tabs unseen for 20 minutes unless they play media or contain typed text, configurable in `settings.json`.

## License

MPL-2.0, see [LICENSE](LICENSE).
