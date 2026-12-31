<p align="center">
  <img src="banner.png" width="100%" alt="Bolt. A small, fast browser for Windows. The logo is a white lightning bolt in a ring going from blue to violet.">
</p>

<p align="center">
  <b>A small, fast Windows browser with an engine of its own, written from scratch in Rust.</b><br>
  It is not built on Chromium or Firefox. For the odd site that needs it, a button borrows the engine of Edge.
</p>

<p align="center">
  <a href="https://github.com/TTG24/bolt/releases/latest"><img src="download.png" width="270" alt="Download Bolt for Windows"></a>
</p>

<p align="center">
  <a href="https://github.com/TTG24/bolt/releases/latest"><img src="https://img.shields.io/github/v/release/TTG24/bolt?label=latest&color=3a7bf0" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows_11-64--bit-7042ec" alt="For 64-bit Windows 11">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#memory">Memory</a> ·
  <a href="#install">Install</a> ·
  <a href="#what-is-missing">What is missing</a> ·
  <a href="#security">Security</a>
</p>

> [!NOTE]
> This is a new engine. Please read [what is missing](#what-is-missing) and the [security notes](#security) before you rely on it.

## Features

| Feature | In Bolt |
|---|---|
| **Its own engine** | Written from scratch in Rust, not a Chromium build. |
| **Low memory** | Less than a third of what Edge used and less than half of Chrome's, on the pages we compared. |
| **Drawn by the graphics card** | Pages, video and WebGL. |
| **Ad blocking** | [uBlock Origin](https://github.com/gorhill/uBlock) is built in and on from the start. |
| **Extensions** | Install them from the Chrome Web Store or from Edge Add-ons. |
| **Compatibility mode** | If a site does not work, press the two arrows beside the star: it is shown with Edge's engine in the same tab, with the same sign-ins, extensions and settings. For that site, for that tab only, or for all sites. |
| **Everyday tools** | Bookmarks, history, private windows, find in page, printing and zoom. |
| **Notifications** | Sites have to ask first, and one switch in the settings turns that off for all. |
| **Themes** | Bolt's own look and Bloom, a pink sky with red flowers, each light and dark. |
| **Home button** | Right-click it to choose what it opens. |
| **Updates itself** | New versions are fetched in the background and checked before use. |

## Memory

On the pages we compared, Bolt used less than a third of the memory Edge did, and less than half of what Chrome did.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="memory-dark.svg">
    <img src="memory-light.svg" width="640" alt="Bar chart of memory use in Bolt, Edge and Chrome. Wikipedia: 38, 283 and 241 MB. GitHub: 71, 342 and 285 MB. YouTube video: 231, 791 and 551 MB. Spotify: 162, 656 and 460 MB.">
  </picture>
</p>

<p align="center"><sub>Bolt 1.0.2, Edge 159 and Chrome 159 with new profiles and no added extensions, 14 seconds after opening the page. The middle one of three visits. Shorter is better.</sub></p>

<details>
<summary>The same numbers as a table</summary>

| Page | Bolt | Edge | Chrome |
|---|---:|---:|---:|
| Wikipedia | 38 MB | 283 MB | 241 MB |
| GitHub | 71 MB | 342 MB | 285 MB |
| YouTube video | 231 MB | 791 MB | 551 MB |
| Spotify | 162 MB | 656 MB | 460 MB |

Edge and Chrome ran without a window, Bolt with one. Chrome is Google's build for tests. Counted is the memory that only the browser has, over all its processes.

</details>

## Install

1. Download **BoltSetup.exe** from the [latest release](https://github.com/TTG24/bolt/releases/latest).
2. Run it. It installs just for you, with no administrator prompt.
3. To make Bolt your default browser, pick it in **Windows Settings > Apps > Default apps**.

> [!NOTE]
> The installer is not code-signed, so Windows may warn that it is from an unknown publisher.
> Bolt needs 64-bit Windows 11. Windows 10 has not been tried.

To remove Bolt, use **Windows Settings > Apps > Installed apps**.

<details>
<summary>Coming from the old Bolt?</summary>

The [old Bolt](https://github.com/TTG24/bolt-browser) was built on Chromium's engine and is a separate program. When the new one starts for the first time, it copies the old one's bookmarks, home page and search engine. Sign-ins and extensions you added yourself do not come along. After that you can remove the old one in Windows Settings.

</details>

## What is missing

This is the first version of Bolt with its own engine. Most sites work, but some will look or behave differently than in Chrome. Please [tell us about them on Bolt's website](https://bolt.sommnas.org/#feedback). You don't need an account.

Compared with Chrome:

- **Video calls** (WebRTC) do not work in Bolt's own engine. Compatibility mode has them, but we have not tried any yet.
- **Push messages** are missing: sites can show notifications while Bolt is open, but not wake it when it is closed.
- **Widevine** is missing, so streaming services that only support it do not play. Protected video through Windows' own PlayReady works.
- **Compatibility mode** is not there in private windows, and databases that sites keep in it are separate. A tab in it needs more memory than a normal one.
- **Some sites** turn unknown browsers away or ask for a proof that you are human.
- **Very heavy web apps** run slower than in Chrome.
- **No sync** with an account, and passwords are not saved.

## Security

> [!IMPORTANT]
> No independent security firm has checked Bolt. For banking and other important accounts, a browser with a longer record is the safer choice for now.

Each page runs in a locked-down process of its own. What was looked at so far:

| Part | State |
|---|---|
| Network, separation of pages, media, installer, updates | Reviewed, and the serious findings fixed |
| Script engine, WebAssembly, and the part that makes machine code | Reviewed for 1.0.1, and the serious findings fixed. Smaller parts of the script engine were not looked at |
| Service workers and notifications | New in 1.0.18. Reviewed twice, and the serious findings fixed |
| Compatibility mode | New in 1.0.25 and tested, but not reviewed separately. Its engine is WebView2, a part of Windows that Microsoft updates, and Microsoft's SmartScreen checks the addresses opened in it |
| VPN and proxy extensions, drawings on the graphics card | New in 1.0.2 and tested, but not reviewed separately |

## Updates

Bolt looks for a new version shortly after it starts and every six hours. It downloads it in the background, checks that it was signed by the maker of Bolt, and uses it the next time it starts. You can also look from the menu, and turn this off with **Update automatically** at the top of the settings.

## Ad blocking

This is the real uBlock Origin, unmodified. Click its button to see what was blocked or to turn it off for a site. You can turn it off altogether or remove it under **Extensions**.

It needs a few seconds after Bolt starts, so the very first page can still show ads. Private windows do not run extensions.

## Licences

Bolt is not open source. uBlock Origin is a separate program under the GPL v3. Its licence, a link to its source, and the licences of the other parts are in [THIRD-PARTY.txt](THIRD-PARTY.txt).
