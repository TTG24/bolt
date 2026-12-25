# Bolt

A small, fast Windows browser with an engine of its own, written from scratch in Rust. It is not built on Chromium, Firefox or WebView2.

- **Low memory.** On the pages we compared, Bolt used about a sixth to a quarter of the memory Edge did (one visit each, 14 seconds after opening).

  | Page | Bolt | Edge |
  |---|---|---|
  | Wikipedia | 45 MB | 311 MB |
  | GitHub | 73 MB | 327 MB |
  | YouTube video | 203 MB | 797 MB |
  | Spotify | 140 MB | 648 MB |

- Pages, video and WebGL are drawn by the graphics card.
- [uBlock Origin](https://github.com/gorhill/uBlock) is built in and on from the start, and a script against the ads in Twitch's videos too.
- Extensions from the Chrome Web Store.
- Bookmarks, history, private windows, find in page, printing, zoom, and a Home button (right-click it to choose what it opens).

## This is a new engine

This is the first version of Bolt with its own engine. Most sites work, but some will look or behave differently than in Chrome. Please tell us about them under
[Issues](https://github.com/TTG24/bolt/issues).

What is missing compared with Chrome:

- Video calls (WebRTC), service workers (web apps that work offline, notifications from sites that are closed).
- Streaming services that only support Google's Widevine. Protected video through Windows' own PlayReady works.
- Some sites turn unknown browsers away or ask for a proof that you are human.
- Very heavy web apps run slower than in Chrome.
- No sync with an account, and passwords are not saved.

**Security:** each page runs in a locked-down process of its own. Before this release the network, the separation of pages, media, the installer and the updates were
reviewed and the serious findings fixed. The script engine was only reviewed in part: WebAssembly and the part that makes machine code were tested, but not reviewed.
No independent security firm has checked Bolt. For banking and other important accounts, a browser with a longer record is the safer choice for now.

## Install

Download **BoltSetup.exe** from the [latest release](https://github.com/TTG24/bolt/releases/latest) and run it. It needs 64-bit Windows 11. (Windows 10 has not been tried.)

- It installs just for you, with no administrator prompt.
- The installer is not code-signed, so Windows may warn that it is from an unknown publisher.
- To make Bolt your default browser, pick it in Windows Settings > Apps > Default apps.
- To remove it, use Windows Settings > Apps > Installed apps.

## Coming from the old Bolt

The [old Bolt](https://github.com/TTG24/bolt-browser) was built on Chromium's engine and is a separate program. When the new one starts for the first time it copies the old one's
bookmarks, home page and search engine. Sign-ins and extensions you added yourself do not come along. After that you can remove the old one in Windows Settings.

## Updates

Bolt looks for a new version shortly after it starts and every six hours. It downloads it in the background, checks that it was signed by the maker of Bolt, and uses it
the next time it starts. You can also look from the menu, and turn this off under **Settings > Fetch new versions of Bolt**.

## Ad blocking

This is the real uBlock Origin, unmodified. Click its button to see what was blocked or to turn it off for a site. It needs a few seconds after Bolt starts, so the very first
page can still show ads. On Twitch, the script from [TwitchAdSolutions](https://github.com/ryanbr/TwitchAdSolutions) can make a stream drop in quality or pause during some ad
breaks, and can stop working when Twitch changes its site. Both can be turned off or removed under **Extensions**. Private windows do not run extensions.

Bolt is not open source. uBlock Origin is a separate program under the GPL v3. Its licence, a link to its source, and the licences of the other parts are in
[THIRD-PARTY.txt](THIRD-PARTY.txt).
