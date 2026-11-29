# Changelog

All releases for **FlixHUB TV** and **FlixHUB Mobile**.

### [`v1.4.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.2) — FlixHUB TV v1.4.2 Stable (2026-11-29) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.2/app-release.apk)

- Stable Android TV & Google TV release v1.4.2 (Build 10)
- Fixed D-Pad focus loss crash on login action buttons and added persistent encrypted TV session cache
- Live progressive frosted blur on Android 11+ TVs & borderless frosted glass pairing modal
- Updated QR pairing to activate.flixhub.us/activate with 4.5-minute aligned TTL

---

### [`v1.4.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.0) — FlixHUB TV v1.4.0 Stable (2026-11-28) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.0/app-release.apk)

## FlixHUB TV `v1.4.0` Stable

Latest stable release of **FlixHUB TV** for Android TV & Google TV (`versionCode 8`).

### Highlights
- **60fps D-Pad Fluidity:** Pivot-anchored scrolling (`BringIntoViewSpec`), zero-escape wall locks, spring focus scaling, and translucent frosted-glass navigation drawer.
- **Offline 4K & External USB:** Resumable background downloads, external USB removable storage support, Episode & Show Info glass modals, and Media3 ExoPlayer dual-time HUD.
- **Native Vault & Signed OTA:** `libflixcore.so` + AES-256-GCM `core.pak` security vault with Ed25519-verified OTA updates.

### Checksum (`app-release.apk`)
- **SHA-256:** `5eadeff75e767fd08902a4633097cf507207ab5e97331036e3f49cd709a64a0f`

---

### [`mobile-v1.0.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.0.0) — FlixHUB Mobile v1.0.0 Stable (2026-11-28) • [Download `flixhub-mobile-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.0.0/flixhub-mobile-release.apk)

## FlixHUB Mobile `v1.0.0` Stable

Initial stable release of **FlixHUB Mobile** for Android phones & tablets (`versionCode 5`).

### Highlights
- **Liquid-Glass UI:** Floating frosted-glass bottom pill bar, glowing search orb, sticky detail header blur, and ambient blurred backdrops (Haze `Performance` mode + pre-blurred StackBlur).
- **1GB+ RAM & Scroll Fluidity:** Eliminates Chromium `WebView` trailer inflation during browsing, isolates image state inside `MobileCardImage`, stops unmounted skeleton clocks, uses `ModifierNodeElement` touch bounce, and ships an ART `baseline.prof` AOT profile.
- **Full Companion Experience:** Home, Movies, Series, Anime, Search, Library (Watchlist / Downloads / History), Profile switching, and Landscape Media3 ExoPlayer.

### Checksum (`flixhub-mobile-release.apk`)
- **SHA-256:** `4046e58e81e82b651226593ab833c23c935e53cb23e4931225306131dea581e6`

---

### [`v1.3.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.1) — FlixHUB TV v1.3.1 (2026-11-27) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.1/app-release.apk)

FlixHUB TV v1.3.1 — Login & QR Activation upgrade, 4KHDHub/VidNest streams, Offline Library & Ed25519-signed OTA.

---

### [`v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.0) — FlixHUB TV v1.3.0 — Login Upgrade & Offline 4K (2026-11-27) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.0/app-release.apk)

Login Upgrade, VidNest & Screenscape 4KHDHub/HDHub 4K support, Offline Library & Downloads, and Ed25519-signed OTA.

---

### [`v1.1.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.1) — v1.1.1 (2026-11-26) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.1/app-release.apk)

Signed FlixHub TV v1.1.1 OTA release (Ed25519 verified).

---

### [`v1.1.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.0) — v1.1.0 (2026-11-26) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.0/app-release.apk)

Signed FlixHub TV v1.1.0 OTA release (Ed25519 verified).

---

### [`v1.0.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.0.0) — FlixHub TV v1.0.0 (2026-11-26) • [Download `FlixHUB-v1.0.0.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.0.0/FlixHUB-v1.0.0.apk)

## FlixHub TV `v1.0.0`

Initial production release for **Android TV** and **Google TV** — an **Aniflix** product.

### What's New
- **tvOS-Inspired Frosted Glass UI:** Translucent acrylic panels, Hero Billboard, and unified Home, MovieHUB, AnimeHUB+, Sports, Search, Library, and Settings hubs.
- **60fps D-Pad Navigation:** Pivot-anchored horizontal glide, zero-escape wall locks, and debounced navigation audio (automatically muted inside the video player).
- **Hardware-Accelerated Playback:** Media3 ExoPlayer with multi-audio tracks, playback speed controls, SDH closed captions, and frosted glass HUD drawers.
- **In-App OTA Updater:** Frosted glass update modal with live download progress, SHA-256 verification, and automatic post-install relaunch.

### Checksum (`app-release.apk`)
- **SHA-256:** `807d37eb55552d36cee31f9e27634128078ddfe172b12cb1625ec4d1b7ad0910`
<img width="488" height="272" alt="Screenshot 2026-11-25 095820" src="https://github.com/user-attachments/assets/ff1fecbb-f60c-422f-9d48-e9c3e95e56f8" />
