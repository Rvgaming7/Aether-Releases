# Aether

**Aether** (`com.aether.music`) is a lightweight, local-first Android music player built around Obsidian & Champagne Gold Liquid Glass design, a 32-bit floating-point studio DSP pipeline, and high-resolution audio playback.

---

## Download

- **Latest Release:** [Aether v1.0.0](https://github.com/Rvgaming7/Aether-Releases/releases/tag/v1.0.0)
- **Android APK:** [`Aether-v1.0.0-release.apk`](https://github.com/Rvgaming7/Aether-Releases/releases/download/v1.0.0/Aether-v1.0.0-release.apk)
- **Package ID:** `com.aether.music`
- **Minimum Android:** Android 8.0 (API 26)
- **Release Channel:** `stable`
- **Signing Certificate SHA-256:** `292994550536ed2bfe1f0867ecfac381bc826f63a948c12a4d7d46872dd2eb2d`

---

## Features

- **Audiophile 32-bit Float DSP Engine:** 10-band Equalizer, Tube Warmth, Spatial Width, Bauer Crossfeed, Loudness Boost, True-Peak Guard, and Lipshitz TPDF Dither.
- **5 Signature Now Playing Skins:** Liquid Soundstage, Vinyl Spindle, Cyber Studio, Swiss Monolith, and Bento Pod, with Light and Dark themes.
- **Local-First Library & Offline Vault:** Local MediaStore playback, playlists, favorites, listening history, and offline vault caching.
- **Lyrics & Discovery:** Synchronized and syllable-timed lyrics, Devanagari romanization, Music Chemistry insights, Sound ID, and Music Together LAN/room sync.
- **Verified In-App Updater:** Checks public release metadata over HTTPS, verifies SHA-256 and signing certificate continuity locally, and installs via Android's official Package Installer.

---

## Screenshots

> Add release screenshots here before publishing:
> - `screenshots/home.png` — Home & Continue Listening
> - `screenshots/now-playing.png` — Now Playing & Skins
> - `screenshots/audio-lab.png` — Audio Laboratory & EQ
> - `screenshots/light-theme.png` — Editorial Light Theme

---

## Privacy

- **100% Local-First:** No user accounts, no analytics SDKs, no crash-reporting telemetry, and no advertising.
- **Zero Embedded Credentials:** Public update checks (`update.json`) use unauthenticated HTTPS against this public release repository.
- **Your Library Stays Yours:** Playlists, preferences, listening stats, and downloaded audio remain stored locally on your device.

---

## Installation Guide

1. Download **`Aether-v1.0.0-release.apk`** from the [Releases](https://github.com/Rvgaming7/Aether-Releases/releases) page.
2. *(Optional)* Verify the APK SHA-256 checksum matches `SHA256SUMS.txt` (`4862b61b338094d3dcf7e16615946af991ed0737f19631b4dd8751149abcc690`).
3. Tap the downloaded APK on your Android device. If prompted, allow **Install unknown apps** for your browser or file manager, then confirm installation in Android's system installer.

---

## Updating Aether

Aether includes a built-in updater under **Settings → Multiroom & About → Software Updates** (and displays an in-app notification banner when a newer stable release is available):

1. Tap **Check for Updates** (or tap **Update** on the in-app banner).
2. Review the version number and release notes, then tap **Update**.
3. Aether downloads the APK, verifies its exact byte size, SHA-256 checksum, package ID (`com.aether.music`), and signing certificate (`292994550536ed2bfe1f0867ecfac381bc826f63a948c12a4d7d46872dd2eb2d`), and opens Android's standard package installer.
4. All existing playlists, preferences, listening history, and Offline Vault files are preserved across updates.

*(Note: Never install a `com.aether.music.debug` build over the official release build; Android requires matching package IDs and signing certificates for in-place updates.)*

---

## Support & Issue Reporting

- **Bug Reports & Feature Requests:** Open an issue in the [Aether-Releases Issues](https://github.com/Rvgaming7/Aether-Releases/issues) tracker with your Android version, device model, and steps to reproduce.
- **Checksums & Verification:** Every release includes `SHA256SUMS.txt` and `update.json` for independent verification.
