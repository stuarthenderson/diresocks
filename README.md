<p align="center">
  <img src="assets/diresocks.png" alt="DireSocks logo" width="160" />
</p>

<h1 align="center">DireSocks</h1>

<p align="center">
  Diresocks is not a Firefox fork.  I'm too lazy for that.  It's just a lazy, vibe coded set of patches to add the long-requested Quick Dial feature. Diresocks is an unofficial Android browser build based on open-source Firefox for Android (Fenix), adding a synced <strong>Quick Dial Mode</strong> homepage and improved homepage navigation behaviour.
</p>

---

## Features

- **Quick Dial Mode** (*Settings → Homepage → Quick Dial Mode*)
  - Replaces the default Firefox homepage sections with a clean, configurable quick-dial grid (**1–8 columns**, default 5).
  - **Synced via Mozilla Bookmarks:** Quick Dials are stored in a `Quick Dial` folder under *Mobile Bookmarks* using Places' native synced bookmark ordering—no third-party sync service needed.
  - **Direct gestures:** tap to open, press-and-hold (>1s) + drag for reordering across rows and columns, or hold (2s) without dragging to open the edit/delete screen.
  - **Browser menu integration:** adds **Add Quick Dial** / **Edit Quick Dial** directly below *Bookmark page* in the browser menu when Quick Dial Mode is enabled.
- **Fix Homepage Behaviour** (*Settings → Homepage → Fix Homepage Behaviour*)
  - Tapping the Homepage button and selecting a Quick Dial (or Top Site) reuses your current tab instead of spawning duplicate tabs.
  - Pressing Back at the start of a tab's history returns to the homepage and closes the temporary tab so selecting another Quick Dial doesn't leave stale tabs behind.
- **Independent Package & Branding**
  - Uses package ID `com.shcbd.diresocks` (`com.shcbd.diresocks.debug` for Debug builds), so it installs cleanly side-by-side alongside official Firefox for Android.

## Repository Layout

```text
.
├── .github/workflows/build-release.yml   # GitHub Actions Release APK builder
├── assets/diresocks.png                  # Source DireSocks icon artwork
├── patches/                              # Self-contained patch series on upstream Firefox
│   ├── 0001-Rebrand-app-to-DireSocks-com.shcbd.diresocks.patch
│   ├── 0002-Add-QuickDialStorage-backed-by-synced-bookmarks.patch
│   ├── 0003-Add-Quick-Dial-Mode-settings-Homepage-grid-and-Edit-.patch
│   ├── 0004-Add-Quick-Dial-entry-to-browser-menus.patch
│   └── 0005-Add-Fix-Homepage-Behaviour-option.patch
├── upstream.env                          # Pinned upstream Firefox commit & version
├── LICENSE                               # Mozilla Public License 2.0 (MPL-2.0)
└── README.md
```

> **Note:** Patches `0002`–`0005` are completely independent of `0001` (rebranding) and apply cleanly on top of upstream Firefox `162.0.1` (`FIREFOX-ANDROID_162_0_1_RELEASE` / `ce6adfe35a90`) on their own.

---

## Installing a Release APK

1. Download the latest `DireSocks-<version>-arm64-v8a.apk` (and optional `SHA256SUMS.txt`) from the **Releases** page.
2. Verify the checksum if desired:
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
3. Transfer to your `arm64-v8a` Android device and install (enable *Install unknown apps* if prompted).

## Building Locally

```bash
source upstream.env
git clone --filter=blob:none --branch "$UPSTREAM_BRANCH" --single-branch "$UPSTREAM_REPO" firefox-src
cd firefox-src
git checkout "$UPSTREAM_COMMIT"
git am --3way ../patches/*.patch

./mach --no-interactive bootstrap --application-choice=mobile_android_artifact_mode --no-agentic-tools

cat > mozconfig <<'EOF'
ac_add_options --enable-project=mobile/android
ac_add_options --enable-artifact-builds
ac_add_options --target=aarch64
EOF

./mach build
./mach gradle fenix:assembleRelease -x lintVitalRelease
```

---

## License & Trademark Notice

- **License:** This repository and its patches to Mozilla Firefox for Android (Fenix) are licensed under the **Mozilla Public License, v. 2.0 (MPL-2.0)** — see [LICENSE](LICENSE). Complete corresponding source code consists of the pinned upstream [mozilla-firefox/firefox](https://github.com/mozilla-firefox/firefox) commit in `upstream.env` combined with the patches in `patches/`.
- **Trademarks:** **DireSocks** is an independent, unofficial project and is **not** affiliated with, endorsed by, or sponsored by the Mozilla Foundation or Mozilla Corporation. "Firefox" and the Firefox logos are trademarks of the Mozilla Foundation.
