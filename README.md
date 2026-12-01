<div align="center">

<img src="assets/icon.png" width="128" alt="Choosy app icon">

# Choosy

**One click, and your whole Mac changes its look.**<br>
Light or dark mode, wallpaper and the theme of your dev tools (Ghostty, cmux, Rex, Zed, Cursor, VS Code, Claude Code, opencode, btop, starship, lsd, fish), switched together.

[![Download for macOS](https://img.shields.io/badge/Download-Choosy.dmg-f78e7a?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Andss-ye/choosy-releases/releases/latest/download/Choosy.dmg)

[![Website](https://img.shields.io/badge/website-getchoosy.pages.dev-f78e7a)](https://getchoosy.pages.dev)
[![Latest release](https://img.shields.io/github/v/release/Andss-ye/choosy-releases?label=release&color=f78e7a)](https://github.com/Andss-ye/choosy-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Andss-ye/choosy-releases/total?color=f78e7a)](https://github.com/Andss-ye/choosy-releases/releases)
![macOS 26+](https://img.shields.io/badge/macOS-26%2B-blue)
![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-M1%2B-blue)
[![License: Freeware](https://img.shields.io/badge/license-freeware-lightgrey)](LICENSE)

<img src="assets/window-dark.png" width="560" alt="Choosy's window: three themes with previews, the current one checked">

</div>

## What it does

You probably have a terminal theme, an editor theme, a wallpaper and a system mode that only match on a good day. Choosy keeps them in a **theme** and switches all of them at once, from the menu bar, from its window or from the terminal.

- **Finds what you use.** Choosy looks at what is installed and only touches those apps.
- **Eight base themes that work everywhere.** Gruvbox, Catppuccin, Rosé Pine and the Choosy pair, in light and dark. If an app is missing one, Choosy asks first, then installs the official theme files (pinned and checksum-verified) or the editor extension. After that it works offline, and **Installed by Choosy** removes it all in one click. Each one is editable: change its wallpaper, colors or per-app themes, and **Restore original** brings it back.
- **A painted wallpaper for each theme,** generated on your Mac in the theme's colors, set on every display and every Space.
- **Uses the themes your apps already have.** Say "Catppuccin Mocha" and each app gets its own Catppuccin Mocha. If an app doesn't have it, bring your own 16-color palette and Choosy generates the theme for Ghostty, Rex, Zed, btop, starship, lsd and fish.
- **Tiny and fast.** Native Swift and AppKit, a ~720 KB binary and about 28 MB of memory: the heavy work (downloads, painting wallpapers, reading app catalogs) runs in a short-lived process that gives all its memory back when it ends. A theme switch takes a couple of milliseconds; a theme file is under 1 KB.
- **Careful with your config.** It changes only the theme line or key, keeps your comments and symlinks, makes a backup first, and **Restore originals** puts every value back without touching your own edits.

## Supported apps

| App | What changes |
|---|---|
| macOS | Light or dark mode |
| Wallpaper | Any image, including dynamic `.heic`, on every display and every Space |
| [Ghostty](https://ghostty.org) | The light and dark slots of `theme`, or a generated theme; reloaded live on 1.4+ |
| [cmux](https://cmux.com) | The same Ghostty theme, reloaded live |
| Rex | The light or dark theme slot, following the system appearance; changes live while Rex is open |
| [Zed](https://zed.dev) | The light or dark slot of `"theme"`, or a generated theme |
| [Cursor](https://cursor.com) and [VS Code](https://code.visualstudio.com) | `workbench.preferredLight/DarkColorTheme` |
| [Claude Code](https://claude.com/claude-code) | `theme`, or the ANSI variant that follows your terminal colors |
| [opencode](https://opencode.ai) | `theme.name`, or `system` to follow your terminal colors |
| [btop](https://github.com/aristocratos/btop) | `color_theme`, reloaded live |
| [starship](https://starship.rs) | A `choosy` palette for its named colors |
| [lsd](https://github.com/lsd-rs/lsd) | `ls` colors from the palette, key by key in `colors.yaml` |
| [fish](https://fishshell.com) | `fish_config theme choose`, with a theme generated from the palette |

Missing your tool? [Ask for it](https://github.com/Andss-ye/choosy-releases/issues/new?template=feature.yml).

## Install

Paste this in Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/Andss-ye/choosy-releases/main/install.sh | sh
```

It downloads the latest `Choosy.dmg`, copies Choosy to **Applications** and opens it. Because `curl` does not mark the download as coming from a browser, macOS shows no warning. Read [`install.sh`](install.sh) first if you like: it is short.

Prefer the DMG?

1. [Download `Choosy.dmg`](https://github.com/Andss-ye/choosy-releases/releases/latest/download/Choosy.dmg), open it and drag **Choosy** to **Applications**.
2. Open Choosy. macOS blocks it the first time because the app is not notarized (see the [FAQ](#faq)). Click **Done**, then go to **System Settings → Privacy & Security**, scroll to the Choosy message and click **Open Anyway**.

Requires macOS 26 or later on a Mac with Apple Silicon (M1 or newer).

## Use it

The first time you open Choosy it saves your current setup as **Theme personalized 1** (and **2** for the other mode), so nothing changes until you pick something.

<img src="assets/editor.png" width="420" align="right" alt="The theme editor: name, mode, family, wallpaper, palette and a theme per app">

- **Window:** click a preview to apply that theme. **Details** shows what each app will get, **Edit** opens the editor and **Create new** starts from a family name or a blank palette. Below your themes are the **base themes**: pick one and Choosy offers to install whatever an app is missing. Their **Edit** works the same, with **Restore original** in the editor; saving the theme you're using applies it again.
- **Menu bar:** your themes, one click away.
- **Terminal:** `choosy list`, `choosy apply <theme>`, `choosy preview <theme>`, `choosy restore`. The installer prints how to add the `choosy` command.

Ghostty 1.4+, cmux and an open Rex change on their own (older Ghostty: press <kbd>⌘</kbd><kbd>⇧</kbd><kbd>,</kbd>), and lsd on the next `ls`. Claude Code and opencode pick up the new theme next time they start, fish in new shells. A theme that sets nothing for an app puts that app back on your own setting.

<br clear="right">

### Themes are files

Each theme lives in `~/.config/choosy/themes/<id>.json`:

```json
{
  "name": "Night shift",
  "mode": "dark",
  "family": "Catppuccin Mocha",
  "wallpaper": "~/Pictures/night.heic",
  "apps": { "btop": "tokyo-night" }
}
```

`choosy schema` prints the full format and `choosy validate` checks a file. AI coding agents can write them for you: point Claude Code or Cursor at the schema, and Choosy does the switching.

## Updates

Choosy updates itself with [Sparkle](https://sparkle-project.org). It checks once a day and on demand from **Check for Updates…** in the menu bar. Every update is verified with an EdDSA signature before it is installed.

## Privacy

Everything happens on your Mac. Choosy reads and writes only the config files of the apps listed above, the wallpaper settings, its own folder `~/.config/choosy` and, for base themes, `~/Library/Application Support/Choosy/Wallpapers`. Network requests: the update check (this repo's `appcast.xml`), and, only after you accept installing a base theme, its official files from GitHub and the extension from Open VSX through your editor's own CLI. Nothing about you is sent and nothing is cached on disk.

## FAQ

**Why does macOS warn me when I install from the DMG?**
Choosy is not notarized by Apple yet, which requires a paid developer account. It is signed with its own certificate, and every update is verified with a separate signature. The install command above avoids the warning, and updates never show it. If you would rather wait for the notarized version, that's a fair call.

**Will it mess up my dotfiles?**
It edits only the theme setting of each app, writes atomically, follows symlinks into your dotfiles repo and keeps a full backup of every file the first time it touches it. **Restore originals** (or `choosy restore`) puts each value back and keeps anything you edited yourself in the meantime.

**Why does it ask for Automation permission?**
Only if the direct way to switch light and dark mode isn't available, Choosy falls back to System Events, and macOS asks once.

**Does it work on Intel Macs?**
No, Choosy is built for Apple Silicon only.

**How do I uninstall it?**
Paste this in Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/Andss-ye/choosy-releases/main/install.sh | sh -s -- --uninstall
```

It removes the themes Choosy installed (your apps go back to their previous theme), restores every original setting and your wallpaper, and deletes the app, its command and its caches. Your own themes stay in `~/.config/choosy`; add `CHOOSY_PURGE=1` before `sh` to delete them too.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Andss-ye/choosy-releases/issues/new/choose).

## Made by Andrew

[LinkedIn](https://linkedin.com/in/andss-ye) · [Portfolio](https://andssye.vercel.app/) · [GitHub](https://github.com/Andss-ye)

Choosy is free to use. See [LICENSE](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md).
