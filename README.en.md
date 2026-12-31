<div align="center">
  <img src="docs/assets/keykey-logo.png" alt="KeyKey for macOS Logo" width="108" height="108" />
  <h1>KeyKeyMac: Upinel Edition</h1>
  <p>English + Quick + En2Zh mixed typing</p>
  <p><strong>The goal: the only input method you need on your computer, without even switching between English and Chinese.</strong></p>
  <p>
    <a href="README.md"><strong>繁體中文</strong></a> &nbsp;|&nbsp; <strong>English</strong>
  </p>
  <p>
    <a href="https://github.com/Upinel/KeyKeyMac/releases/latest"><img src="docs/assets/badge-release.svg" alt="Release v1.1.3.2" height="24" /></a>
    <a href="#download-and-install"><img src="docs/assets/badge-platform.svg" alt="macOS 13+: Apple Silicon and Intel" height="24" /></a>
    <a href="#privacy"><img src="docs/assets/badge-privacy.svg" alt="Privacy: Offline IME, 0 Telemetry" height="24" /></a>
    <a href="LICENSE.txt"><img src="docs/assets/badge-license.svg" alt="License: MIT" height="24" /></a>
  </p>
</div>

English, Quick 5 (速成五代) and English-to-Chinese translation (En2Zh) all work in one mode. Type English to get English, type a Quick code to pick Chinese, or type an English word to find the Chinese when you can't recall the code.

> **This is an independent variant.** It diverged from Keith Li's [keithligh/KeyKeyMac](https://github.com/keithligh/KeyKeyMac) at v1.1.3 and now follows its own direction. The original puts Cantonese first and stays aligned with its Windows and Linux editions. This variant focuses on mixed English + Quick + En2Zh typing on macOS.
>
> **For the record:** the Quick mixed modes were first proposed to the original project in [keithligh/KeyKeyMac PR #10](https://github.com/keithligh/KeyKeyMac/pull/10). Because of differences in cross-platform architecture and product direction, the PR was not merged. It was closed on 31 December 2026, and this project has continued independently since.

## A note from the author

This is a variant of Keith Sir's KeyKeyMac that lets you type **English + Quick + En2Zh** together without switching input methods.

Keith Sir's original mixes **Cangjie + Cantonese + En2Zh** and puts Chinese first. English is committed with `Enter`, so for longer English text you would usually switch input methods. I built on that to mix **English (typed naturally: `Space` adds a space, `Enter` does not) + Quick (whole words from joined codes) + En2Zh**.

The main trade-off is that Quick's usual number 1 candidate is now number 2, because number 1 is reserved for natural English typing. Quick candidates all move back one place, and in return English can simply be typed.

— Upinel

## How it works

These are the defaults in **Mixed (Quick 5 + EN)**. `␣` is the Space bar and `⏎` is Enter:

| To type | Keys | Result |
| :--- | :--- | :--- |
| English | `hello` `␣` | `hello` (space added) |
| A web address | `google.com` `⏎` | `google.com` (no space) |
| Code, or any English you want without a trailing space | `console.log` `⏎` | `console.log` (no space) |
| Open a site from the browser address bar | `google.com` `⏎` `⏎` | The first commits `google.com`, the second opens the site |
| A Quick character | `ha` `2` | 香 |
| A word from joined Quick codes | `hion` `2` | 我們 |
| A four-character word | `dwjjmwlp` `2` | 東南西北 |
| English to Chinese | `but` `2` | 但係 |

**A full mixed sentence:** `I go to school by bus, and 今日天氣好好` ("the weather is lovely today"), without switching input methods.

| Part | Keys | Result |
| :--- | :--- | :--- |
| English | `I` `␣` `go` `␣` `to` `␣` `school` `␣` `by` `␣` `bus,` `␣` `and` `␣` | `I go to school by bus, and ` (a space after each word) |
| Quick characters | `on` `3` `a` `2` | 今日 |
| English to Chinese | `weather` `2` | 天氣 |
| A word from joined Quick codes | `vdvd` `2` | 好好 |

- **Your typed English is always candidate 1.** Space commits it, and Chinese candidates start at `2`.
- **Join Quick codes to get whole words.** This covers 2–4 character words in the lexicon plus your own associated phrases. Words you have picked before move up.
- **En2Zh:** `forget` offers 唔記得 and `lift` offers 𨋢, for example. You can also import your own `CustomEnglishTranslation.txt`.
- **Always half-width:** punctuation keys give half-width output regardless of Full-Width mode or `Shift+Space`. For Chinese punctuation, use Quick's `z` codes, such as `zb` then `2` for ，.

### Typing English sentences

Press Space once per word. It commits the English and adds the space, just like normal English typing. Punctuation typed straight after a word gets no extra space, as in `but,`.

| Add a space after choosing the typed English | Keys |
| :--- | :--- |
| On (default) | `I␣go␣to␣school` |
| Off | `I␣␣go␣␣to␣␣school` |

The setting is in **Preferences → Cangjie**, under mixed input. If you upgrade from v1.1.3.1 or earlier, a choice you already saved is kept.

The same page has an option to add a space after English committed with `Enter`, and one to stop putting English first.

## Two Quick mixed modes

| Mode | Includes |
| :--- | :--- |
| **Mixed (Quick 5 + EN)** | The focus of this variant: English, Quick 5 and En2Zh |
| **Mixed (Quick 5 + Cantonese + EN)** | The same, plus Cantonese romanization candidates |

English typing, joined codes, half-width punctuation and settings are identical in both. New installs enable only these two modes, with the dark theme and a horizontal candidate window.

All 12 input methods from the original are still included, such as Smart Cantonese, Cangjie, 5-Stroke, Hanyu Pinyin and Phonetic. Enable them in **Preferences → General**. Custom `.cin` tables work too.

## Download and install

Requires macOS 13 or later, on Apple Silicon or Intel.

| File | Description |
| :--- | :--- |
| **[KeyKeyMac-1.1.3.2.pkg](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/KeyKeyMac-1.1.3.2.pkg)** | Installer (recommended) |
| [KeyKeyMac-1.1.3.2-Universal.dmg](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/KeyKeyMac-1.1.3.2-Universal.dmg) | Disk image with the installer and uninstaller |
| [SHA256SUMS.txt](https://github.com/Upinel/KeyKeyMac/releases/download/v1.1.3.2/SHA256SUMS.txt) | Checksums |

1. **Install:** run the `.pkg`. It is not notarized by Apple, so if macOS blocks it, go to **System Settings → Privacy & Security** and click **Open Anyway**.
2. **Switch to KeyKey:** press `⌃Space` or `🌐`. If it is missing, add KeyKey under **System Settings → Keyboard → Text Input → Input Sources → Edit…**, or log out and back in.
3. **Start typing:** new installs use **Mixed (Quick 5 + EN)**. Press `Ctrl + \` to switch to the version with Cantonese romanization.

Upgrading from an earlier version or from the original keeps your settings. If you are still in another input method, click the KeyKey icon in the menu bar and choose a mixed mode.

> **You can have either this variant or the original installed, not both.** They share the same app name and location, so the one installed last replaces the other. Your phrases and settings are kept.

**Update:** go to **Preferences → About** and check for updates. This checks this project's releases, so it will not move you to the original.

**Uninstall:** run `Uninstall KeyKeyMac.command` from the `.dmg`. Your personal phrases are kept by default.

## What's still missing

Never having to switch is the goal. These limits remain:

- **English with digits:** digits pick candidates while the candidate window is open, so typing something like `mp3` may select a candidate.
- **Words containing a single-key character:** 一個, 大家 and similar words can't be typed as joined codes yet. Enter them one character at a time.
- **Quick wildcards:** `?` and `*` are punctuation in the mixed modes, not wildcards.

[Pull requests](https://github.com/Upinel/KeyKeyMac/pulls) are welcome.

## Interface

These screenshots come from the original project. They show the interface both versions share, not the new Quick mixed modes.

<img src="docs/assets/hero-showcase.png" alt="KeyKey floating status bar, candidate windows, symbol picker and reverse lookup" width="100%" />

<details>
<summary><strong>More screenshots</strong></summary>
<br />
<img src="docs/assets/imk-tools-showcase.png" alt="On-screen punctuation keyboard, symbol picker, horizontal candidates and menu bar icons" width="100%" />
<table>
  <tr>
    <td width="50%"><img src="docs/assets/prefs-cangjie.png" alt="Cangjie and Quick settings" width="100%" /></td>
    <td width="50%"><img src="docs/assets/prefs-cantonese.png" alt="Smart Cantonese settings" width="100%" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/prefs-generic-cin.png" alt="Generic and custom .cin table settings" width="100%" /></td>
    <td width="50%"><img src="docs/assets/prefs-appearance.png" alt="Appearance settings" width="100%" /></td>
  </tr>
</table>
</details>

## Privacy

The input method runs entirely offline and contains no networking code. What you type and your personal phrases stay on your computer. The Preferences app contacts GitHub only when you check for updates.

## Build from source

Requires Xcode Command Line Tools and Rust.

```bash
rustup target add aarch64-apple-darwin x86_64-apple-darwin

# Build, run all tests, and package the .pkg and .dmg
./Tools/build-macos.sh --package

# Build and install for your own account
./Tools/build-macos.sh --install-user
```

- **Input engine:** `EngineRust/`, pure Rust with no external crates.
- **macOS interface:** `MacOS/`, using InputMethodKit, AppKit and SwiftUI.
- **Do not run `Tools/sync-from-keykeywin.sh` as is.** It overwrites `EngineRust/` with the original author's engine, which removes the Quick mixed modes.

## Original author and related projects

KeyKeyMac was created by **Keith Li** ([LinkedIn](https://www.linkedin.com/in/keithlihk/), [keithli.com](https://keithli.com)). The engine, lexicon and macOS interface here are all built on that work, with thanks. The English + Quick variant is maintained by [Upinel](https://github.com/Upinel), so please don't report its issues to the original author.

If you mainly type Cantonese, or need another platform, use the original author's editions:

- [KeyKeyMac](https://github.com/keithligh/KeyKeyMac): the original for macOS, Cantonese first
- [KeyKeyWin](https://github.com/keithligh/KeyKeyWin): Windows 11
- [KeyKeyLinux](https://github.com/keithligh/KeyKeyLinux): Ubuntu
- [NewYale](https://github.com/keithligh/NewYale): the NewYale Cantonese romanization scheme

## License

[MIT License](LICENSE.txt). Lexicon sources and their licences are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

<sub>This is an independent community open-source project and is not affiliated with, endorsed by, or sponsored by the Education Bureau (EDB) of the Hong Kong SAR Government or Yahoo.</sub>
