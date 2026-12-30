# Changelog

All releases for **FlixHUB TV** and **FlixHUB Mobile**.

### [`v1.7.3`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.7.3) — FlixHUB TV v1.7.3 Patch (2026-12-30) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.7.3/app-release.apk)

## FlixHUB TV v1.7.3 Patch

Brings true real-time **frosted glass UI** to the Android TV video player HUD and fixes late/transparent popover rendering.

### What's New & Fixed
- **Live Frosted Glass Blur:** Added real-time Haze 2.1 Gaussian frosted glass blur behind all Android TV player controls, the scrubber, and every floating popover (`QUALITY`, `SERVERS`, `SETTINGS`, `AUDIO`, `SUBTITLES`, Speed).
- **Automatic SDR / HDR Surface Switching:** Streams SDR video on `TextureView` so live frames diffuse smoothly through frosted glass, while automatically switching to native `SurfaceView` for HDR10, HLG, and Dolby Vision hardware planes.
- **Zero Frame-0 Popover Lag:** Wrapped all four floating player popups directly inside `AppleInnerFrostedBox` (eliminating lagging sibling layouts), aligned tab/divider spacing, and tightened focus scaling.
- **Refined Blur & Fallback Legibility:** Tuned Gaussian blur radius (`28dp`), color saturation (`1.65x`), and API ≤ 30 / HDR scrim fallback (`88%` opacity) for consistent readability across TV devices.
- **Cleaner Popover Background:** Automatically hides the top-right FlixHub watermark while a player menu popover is open.

### Install
- **Existing users:** Open **Settings -> About FlixHub -> Check for Updates** to install automatically over the air.
- **Fresh install:** Download `app-release.apk` below and sideload it on your Android TV / Google TV device.

---

### [`v1.7.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.7.2) — FlixHUB TV v1.7.2 Hotfix (2026-12-30) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.7.2/app-release.apk)

## FlixHUB TV v1.7.2 Hotfix

Fixes Android TV playback failing with **"No playable source available right now."** / **"Stream link expired or unavailable."** while Mobile and Web worked normally.

### What's Fixed
- **Media3 Subtitle Crash Fixed:** Enabled legacy subtitle decoding in Android TV's `TextRenderer` and made HLS subtitle extraction explicit so external `.vtt`/`.srt` subtitle tracks no longer crash every server at playback start.
- **TrackSelector Preservation:** Passed our configured `TrackSelector.Factory` into `DefaultPreloadManager.Builder` and rebound `trackSelector` to the active player instance so preferred audio language chains, subtitle toggles, SD limits, and manual quality/track overrides actually take effect.
- **No Stale History URLs:** TV Home, Detail, and Franchise screens now stop passing stale watch-history URLs directly to ExoPlayer, with automatic fallback to full multi-server resolution if an initial URL fails.
- **Crash-Safe URL Probing:** Guarded `SinglePassProbe` with `toHttpUrlOrNull()` and header sanitization so malformed filename strings from upstream providers are rejected cleanly instead of crashing the app.
- **DNS Resilience:** Synced Android TV `providers.json` fallback DNS map with Mobile.

### Install
- **Existing users:** Open **Settings -> About FlixHub -> Check for Updates** to install automatically over the air.
- **Fresh install:** Download `app-release.apk` below and sideload it on your Android TV / Google TV device.

---

### [`v1.7.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.7.1) — FlixHUB TV v1.7.1 Hotfix (2026-12-29) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.7.1/app-release.apk)

## FlixHUB TV v1.7.1 Hotfix

### What's Fixed
- **Fixed TV playback failing on all media (No playable source / Stream link expired):** Play Services Cronet was bypassing SmartDns DoH, cross-domain redirect header sanitization, and HTTP/1.1 reset fallback, causing ERR_CONNECTION_RESET (-101). Playback now defaults to OkHttp + SmartDns DoH with automatic runtime fallback.
- **Header-preserving fallback:** Fallback media source construction now keeps Referer, Origin, and User-Agent headers instead of stripping them.
- **Regional audio languages in TV Settings:** Added **Tamil**, **Telugu**, and **Malayalam** to Settings -> Audio Language, synced defaultAudioLanguage, and unified ISO language mapping.
- **More reliable stream probing & audio switching:** Prevents SinglePassProbe from rejecting valid HLS segment CDNs that return HTTP 416/405 on tiny byte-range checks, parses both LANGUAGE and NAME attributes on HLS audio tracks, and tightens TV StreamResolver call timeouts (3.5s / 2.2s).

In-app OTA update is signed with Ed25519 and upgrades seamlessly over v1.7.0 and earlier.

---

### [`mobile-v1.4.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.4.1) — FlixHUB Mobile v1.4.1 Hotfix (2026-12-29) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.4.1/FlixHUB-Mobile-v1.4.1.apk)

## FlixHUB Mobile v1.4.1 Hotfix

### What's Fixed
- **Reduced occasional buffering:** Switched primary media transport to OkHttp + SmartDns DoH (eliminating Cronet connection-reset stalls), tuned LoadControl buffers (25s/35s min, 60s/105s max, 4.5s rebuffer resume), and added fast retry backoff (up to 3 retries capped at 1.2s) with instant failover on HTTP 403/404/410/451.
- **More accurate regional audio selection (Tamil, Telugu, Malayalam):** Stops treating generic multi/dual tags or server aliases as confirmed languages, reads both LANGUAGE and NAME attributes on HLS audio tracks, verifies target audio with SinglePassProbe before switching servers, and surfaces a clear notice if a loaded server lacks the requested track.
- **Regional language Settings:** Added **Malayalam** alongside Tamil and Telugu in Settings -> Preferred Audio Language, and unified language-to-ISO mapping across Mobile and TV.
- **Header-preserving fallback:** Preserves Referer, Origin, and User-Agent headers if custom MediaSource creation falls back.

In-app OTA update is signed with Ed25519 and upgrades seamlessly over v1.4.0 and earlier.

---

### [`v1.7.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.7.0) — FlixHUB TV v1.7.0 Stable (2026-12-28) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.7.0/app-release.apk)

## FlixHUB TV v1.7.0 Stable

The fastest, sharpest, and best-sounding **FlixHUB TV** release yet!

### What's New
- **Engine v6.0:** Faster startup with disk-persisted server health, Media3 segment preloading, HTTP/3 transport, hot-standby failover, and silent link refresh.
- **Dolby-Adaptive Audio Presets:** **Full Dynamic Range**, **Reduce Loud Sounds**, and **Reduce Noise (Voice)** are now in **Settings → Audio** (and in both player audio menus), adapting dynamically on Dolby Atmos / Digital+ / Digital streams.
- **Hindi-First Audio:** Plays **Hindi → Original → English** out of the box with live codec badges.
- **Full Catalog Parity:** 24+ Home mega sections, 20 Movies & 20 Series shelves, and Branded Franchise Timelines (Latest-First & Chronological).
- **Hardened & Android 15/16 Ready:** 16 KB aligned native library, locked-down WebViews, and safer manifest defaults.

### Easy Install
Paste this link in **Downloader by AFTVnews** on your Android TV / Google TV / Fire TV:
https://github.com/Arise-in/FlixHUB-Patch/releases/latest/download/app-release.apk

[Full Install Guide](https://github.com/Arise-in/FlixHUB-Patch/blob/main/docs/INSTALL.md) • [Join Discord](https://discord.gg/2DNcKaxqY)

---

### [`mobile-v1.4.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.4.0) — FlixHUB Mobile v1.4.0 Stable (2026-12-28) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.4.0/FlixHUB-Mobile-v1.4.0.apk)

## FlixHUB Mobile v1.4.0 Stable

The biggest **FlixHUB Mobile** upgrade yet — faster streaming, real audio DSP, GPU upscaling in Settings, and harder security!

### What's New
- **Engine v6.0:** Disk-persisted host health, Media3 chunk preloading, HTTP/3 transport, hot-standby failover, and silent link refresh.
- **Audio & Upscale Settings:** All 3 Dolby-adaptive audio presets + Hindi-first language picker + full GPU Upscaler controls (**Auto**, **Off**, **Low CAS**, **Medium Anime Edge**, **High Anime4K**, **Force 4K Supersampling**) now live right in **Settings**.
- **Dolby-Adaptive DSP:** Native Dolby passthrough when presets are off; dynamic PCM DSP / DynamicsProcessing FX when enabled — zero double-compression.
- **Hardened & Android 15/16 Ready:** 16 KB aligned native library, locked-down WebViews, and safer manifest defaults.

### Easy Install
Tap **FlixHUB-Mobile-v1.4.0.apk** below, open it, allow **Install from this source**, and tap **Install**! Updating over an older build keeps all your lists, history, and downloads safe.

[Full Install Guide](https://github.com/Arise-in/FlixHUB-Patch/blob/main/docs/INSTALL.md) • [Join Discord](https://discord.gg/2DNcKaxqY)

---

### [`v1.6.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.6.0) — FlixHUB TV v1.6.0 Stable (2026-12-04) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.6.0/app-release.apk)

## FlixHUB TV v1.6.0 Stable (Build 13)

- Pure `FLIX HUB` splash animation with content-ready gating (never dismisses onto blank screens)
- Reordered TV sidebar (`Search`, `Home`, `Live TV`, `Movies`, `Anime`, `Series`, `Library`, `Settings`) with 29 tvOS SVG icons
- Live TV D-Pad HUD navigation, channel-number entry while playing, startup section persistence, and redesigned preview card
- TMDB-mapped Anime metadata & `#1`/`#2` Trending Anime rank badges with Hindi/multi-audio server support
- Mandatory frosted Haze glass pills across TV surfaces

---

### [`mobile-v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.3.0) — FlixHUB Mobile v1.3.0 Stable (2026-12-04) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.3.0/FlixHUB-Mobile-v1.3.0.apk)

## FlixHUB Mobile v1.3.0 Stable (Build 8)

- Pure `FLIX HUB` splash animation with content-ready gating until Home/Login is ready
- Random Movie, Series & Anime trailer backdrop on Mobile Login with clean Apple TV-style Terms sheet
- 60/120fps Mobile Detail scrolling by removing per-row Haze blur passes and `LazyColumn` re-capture
- Pinned manual Live TV channel search bar, mandatory Haze glass pills, and TMDB-mapped Anime enrichment

---

### [`v1.5.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.5.1) — FlixHUB TV v1.5.1 Stable (2026-12-02) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.1/app-release.apk)

- Stable Android TV & Google TV release v1.5.1 (Build 12)
- Fixed Search screen D-Pad focus routing, eliminated 34 nested glass-on-glass blur passes in TvKeyboard, and unified Browse Categories into a single scrollable list
- Fixed Home screen horizontal scrolling vertical shake by locking card metadata heights and adding a vertical BringIntoView deadzone
- All 50 unit tests & R8 Release build verified

---

### [`v1.5.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.5.0) — FlixHUB TV v1.5.0 Stable (2026-11-30) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.0/FlixHUB-TV-v1.5.0.apk)

## FlixHUB TV v1.5.0 is here!

The latest stable build for Android TV and Google TV is ready to install.

- Version 1.5.0 (Build 11)
- APK: [FlixHUB-TV-v1.5.0.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.0/FlixHUB-TV-v1.5.0.apk)

Includes the signed manifest and signature for verified in-app OTA updates.

---

### [`mobile-v1.1.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.1.2) — FlixHUB Mobile v1.1.2 Stable (2026-11-30) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.2/FlixHUB-Mobile-v1.1.2.apk)

## FlixHUB Mobile v1.1.2 is here!

This update brings mobile-only, signed in-app OTA updates to FlixHUB Mobile.

- Version 1.1.2 (Build 7)
- Open **Settings → App Updates** to check for mobile releases
- Downloads and signed manifests are verified before installation
- APK: [FlixHUB-Mobile-v1.1.2.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.2/FlixHUB-Mobile-v1.1.2.apk)

**First install:** versions before 1.1.2 do not include an active mobile OTA screen. Install this APK once manually; future mobile updates can then be checked in Settings.

---

### [`mobile-v1.1.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.1.1) — FlixHUB Mobile v1.1.1 Stable (2026-11-30) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.1/FlixHUB-Mobile-v1.1.1.apk)

## FlixHUB Mobile v1.1.1 is here!

The latest stable build for Android phones and tablets is now available.

- Version 1.1.1 (Build 6)
- APK: [FlixHUB-Mobile-v1.1.1.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.1/FlixHUB-Mobile-v1.1.1.apk)

---

### [`v1.4.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.2) — FlixHUB TV v1.4.2 Stable (2026-11-29) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.2/app-release.apk)

- Stable Android TV & Google TV release v1.4.2 (Build 10)
- Fixed D-Pad focus loss crash on login action buttons and added persistent encrypted TV session cache
- Live progressive frosted blur on Android 11+ TVs & borderless frosted glass pairing modal
- Updated QR pairing to activate.flixhub.us/activate with 4.5-minute aligned TTL

---

### [`v1.4.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.0) — FlixHUB TV v1.4.0 Stable (2026-11-28) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.0/app-release.apk)

## FlixHUB TV `v1.4.0` Stable

Latest stable release of **FlixHUB TV** for Android TV & Google TV (`versionCode 8`).

### Highlights
- **60fps D-Pad Fluidity:** Pivot-anchored scrolling (`BringIntoViewSpec`), zero-escape wall locks, spring focus scaling, and translucent frosted-glass navigation drawer.
- **Offline 4K & External USB:** Resumable background downloads, external USB removable storage support, Episode & Show Info glass modals, and Media3 ExoPlayer dual-time HUD.
- **Native Vault & Signed OTA:** `libflixcore.so` + AES-256-GCM `core.pak` security vault with Ed25519-verified OTA updates.

---

### [`mobile-v1.0.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.0.0) — FlixHUB Mobile v1.0.0 Stable (2026-11-28) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.0.0/flixhub-mobile-release.apk)

- Updated Android Mobile release v1.0.0 (Build 5)
- Enhanced monochrome kinetic typography login UI with borderless frosted glass modal, sliding Google/Email switcher & floating action dock
- Updated TV activation URL to activate.flixhub.us/activate with fallback support & Guest mode
- Shared BreathingSkeletonClock & optimized Coil image pipeline

---

### [`v1.3.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.1) — FlixHUB TV v1.3.1 (2026-11-27) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.1/app-release.apk)

FlixHUB TV v1.3.1 — Login & QR Activation upgrade, 4KHDHub/VidNest streams, Offline Library & Ed25519-signed OTA.

---

### [`v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.0) — FlixHUB TV v1.3.0 — Login Upgrade & Offline 4K (2026-11-27) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.0/app-release.apk)

Login Upgrade, VidNest & Screenscape 4KHDHub/HDHub 4K support, Offline Library & Downloads, and Ed25519-signed OTA.

---

### [`v1.1.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.1) — v1.1.1 (2026-11-26) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.1/app-release.apk)

Signed FlixHub TV v1.1.1 OTA release (Ed25519 verified).

---

### [`v1.1.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.0) — v1.1.0 (2026-11-26) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.0/app-release.apk)

Signed FlixHub TV v1.1.0 OTA release (Ed25519 verified).

---

### [`v1.0.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.0.0) — FlixHub TV v1.0.0 (2026-11-26) &bull; [Download](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.0.0/FlixHUB-v1.0.0.apk)

## FlixHub TV `v1.0.0`

Initial production release for **Android TV** and **Google TV** — an **Aniflix** product.

### What's New
- **tvOS-Inspired Frosted Glass UI:** Translucent acrylic panels, Hero Billboard, and unified Home, MovieHUB, AnimeHUB+, Sports, Search, Library, and Settings hubs.
- **60fps D-Pad Navigation:** Pivot-anchored horizontal glide, zero-escape wall locks, and debounced navigation audio (automatically muted inside the video player).
- **Hardware-Accelerated Playback:** Media3 ExoPlayer with multi-audio tracks, playback speed controls, SDH closed captions, and frosted glass HUD drawers.
