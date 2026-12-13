# Northstar Wealth releases

Downloads and update information for the **Northstar Wealth** desktop app: a local, encrypted
personal-finance app. Your data never leaves your computer.

## Download

Get the latest installer from [Releases](https://github.com/maierwalter/northstar-wealth-releases/releases/latest):

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `Northstar-Wealth_<version>_windows-x64-setup.exe` |
| macOS, Apple silicon | `Northstar-Wealth_<version>_macos-arm64.dmg` |
| macOS, Intel | `Northstar-Wealth_<version>_macos-x64.dmg` |
| Linux (x86-64) | `Northstar-Wealth_<version>_linux-x86_64.AppImage` |

Betas are marked *Pre-release*. After you install the app, it updates itself: see
**Settings → Updates**.

The installers aren't signed with an Apple or Microsoft developer certificate yet, so Windows
SmartScreen or macOS Gatekeeper may warn you the first time you open the app.

## Screenshots

`screenshots/` holds pictures of the app for the website, taken with the built-in demo
household (no real data). Each page comes in `-light.png` and `-dark.png`, 2880×1800
(1440×900 at 2×):

`dashboard`, `projections`, `goals`, `loans`, `pensions`, `cash-flow`, `check-ins`,
`crisis-test`, `warnings`, plus `create-vault-light.png`, the first screen a new user sees.

![Dashboard](screenshots/dashboard-light.png)

They're served over Pages too, for example
`https://maierwalter.github.io/northstar-wealth-releases/screenshots/dashboard-dark.png`.
To retake them, run `pnpm build && node tools/screenshots/capture.mjs <dir>` in the main project.

## Online demo

`demo/` is a static, read-only build of the app with the demo household, served at
`https://maierwalter.github.io/northstar-wealth-releases/demo/`. It replays answers recorded from a
real server, so it needs no backend. To embed it:

```html
<iframe src="https://maierwalter.github.io/northstar-wealth-releases/demo/"
        title="Northstar Wealth demo" width="100%" height="800" loading="lazy"></iframe>
```

To rebuild it, run `pnpm build && node tools/demo/build.mjs <dir>` in the main project and replace
`demo/` with the output.

## Update manifests

The app reads these files over GitHub Pages:

- `https://maierwalter.github.io/northstar-wealth-releases/stable.json`: the stable channel
- `https://maierwalter.github.io/northstar-wealth-releases/beta.json`: the beta channel (whichever
  is newer, the latest beta or the latest stable release)

The release workflow in the main project writes both files. Don't edit them by hand, with one
exception: to make an update required, set `"minimum_version"` in a channel's file. Users below
that version can't dismiss the update dialog, and later releases keep the value.

Every update is signed. The app installs only updates that verify against the project's public
key.
