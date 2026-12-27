# Skylume Browser

A Rust desktop browser based on [Gunwale](https://github.com/Hansolox80/gunwale/tree/2b2aa45615b9a9d3114e79a067b02b9a8009aaad). Skylume opens with a moonlit lake, a search box and vertical tabs. It uses a separate application identity, profile and internal URL scheme. Browser updates are opt-in.

## Getting started

On Windows 10 or 11 x64, run the setup executable or extract the portable ZIP and start **skylume.exe**. Keep WebView2Loader.dll beside the executable in the portable build. The Microsoft Edge WebView2 runtime is required. The preview builds are unsigned.

| Action | Control |
| --- | --- |
| Open a new tab | Ctrl+T |
| Focus the address bar | Ctrl+L |
| Toggle the sidebar | Ctrl+B |
| Compare two tabs | Ctrl+Alt+S |
| Search open tabs | Ctrl+Shift+A |
| Group tabs | Right-click a tab |
| Change themes and the new tab background | skylume://settings |
| View local statistics | skylume://stats |

Memory Saver unloads eligible inactive tabs after 15 minutes. Reopening a sleeping tab reloads the page. Pin important tabs and save any unfinished work. Blocking of ads and trackers is enabled by default and filter lists can refresh over the network. No Skylume account is needed.

## Build

Install stable Rust with Cargo. Windows builds use the MSVC desktop C++ tools and WebView2. macOS builds use Xcode command line tools and WKWebView. On Debian or Ubuntu install build-essential, pkg-config, libssl-dev, libgtk-3-dev, libsoup-3.0-dev and libwebkit2gtk-4.1-dev.

```sh
cargo test --locked
cargo build --release --locked
```

Run the executable in target/release. To run the optional engine suite on a desktop with a display, use `MB_ENGINE_TESTS=1 cargo test --locked --test engine`. On Windows with MSVC, use packaging/windows/make_portable.ps1 or compile packaging/windows/installer.nsi with NSIS. GNU cross-builds require the x64 loader from the pinned webview2-com-sys package, passed as WEBVIEW2_LOADER to NSIS. On Linux use packaging/linux/build_deb.sh. On macOS see packaging/macos/build_app.sh.

## Architecture and limitations

The Tao event loop in src/app handles windows, navigation and input. src/tabs.rs tracks tab and group state. Memory Saver releases inactive webviews and rebuilds them on activation. build.rs embeds the UI at compile time. The new tab is rendered in the existing toolbar view. Settings live in src/config.rs and the browser stores history and bookmarks in SQLite.

The optional local vault uses AES-256-GCM. Windows protects its key with DPAPI. Linux uses a keyring when available. On macOS and Linux without a keyring, the key is stored in a local file with owner-only permissions. Anyone with access to that profile may be able to read saved data. This preview has not undergone an independent security audit. Keep the system engine up to date.

## Credits

Forked from Gunwale 1.0.0-beta.7.1, copyright 2026 The Gunwale Contributors. Changes include new branding, a landscape new tab, sidebar defaults, separate profile and update settings, and Windows cross-build support. See [LICENSE](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md).
