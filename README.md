<div align="center">

<img src="assets/flixhub_logo.png" alt="FlixHUB Logo" width="140" />

# FlixHUB — TV & Mobile

**Cinema-grade streaming for Android TV, Google TV, and Android Mobile.**

[![TV Release](https://img.shields.io/badge/FlixHUB%20TV-v1.6.0%20Stable-0A84FF?style=for-the-badge)](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.6.0)
[![Mobile Release](https://img.shields.io/badge/FlixHUB%20Mobile-v1.3.0%20Stable-30D158?style=for-the-badge)](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.3.0)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20TV%20%7C%20Google%20TV%20%7C%20Mobile-5E5CE6?style=for-the-badge)](https://github.com/Arise-in/FlixHUB-Patch/releases)
[![Downloads](https://img.shields.io/github/downloads/Arise-in/FlixHUB-Patch/total?style=for-the-badge&color=FF9F0A)](https://github.com/Arise-in/FlixHUB-Patch/releases)
![Badge](https://hitscounter.dev/api/hit?url=https%3A%2F%2Fgithub.com%2FArise-in%2FFlixHUB-Patch&label=VIEWS&icon=github&color=%23cfe2ff&message=&style=social&tz=UTC)

[Download Releases](https://github.com/Arise-in/FlixHUB-Patch/releases) • [Platform Comparison](#-platform-comparison--specs) • [TV Previews](#-android-tv-previews) • [Mobile Previews](#-android-mobile-previews) • [Changelogs](#-changelogs)

</div>

---

## Download & Install

<!-- RELEASE_START -->
- **Latest TV Release:** [`v1.6.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.6.0) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.6.0/app-release.apk)
- **Latest Mobile Release:** [`mobile-v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/untagged-82a58dbdee1e8589b3e3) • [Download `FlixHUB-Mobile-v1.3.0.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/untagged-82a58dbdee1e8589b3e3/FlixHUB-Mobile-v1.3.0.apk)
- **Total Downloads:** **572**
<!-- RELEASE_END -->

| Edition | Tag | Version (Build) | Target Devices | APK Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FlixHUB TV** | [`v1.6.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.6.0) | `1.6.0` (`versionCode 13`) | Android TV / Google TV (`minSdk 24`, `targetSdk 34`) | `12.50 MB` | `dcf2746256bb40c30a29ec35b3b5a4c50426106a96066bc671809bbbe0fdc8e8` |
| **FlixHUB Mobile** | [`mobile-v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.3.0) | `1.3.0` (`versionCode 8`) | Android Phones & Tablets (`minSdk 24`, `targetSdk 34`, 1GB+ RAM tuned) | `12.25 MB` | `090dae777b406b9ba9f879bce5189c2735d1deb02b9a4e6f6f3848f5a419a43a` |

1. Download the matching APK (**`app-release.apk`** for Android TV / Google TV, or **`flixhub-mobile-release.apk`** for Android Phones).
2. Install on your device (`Settings → Security → Install Unknown Apps`).
3. On Android TV, future updates can also be pulled in-app via **Settings → About → Check for Updates** (Ed25519 signature + SHA-256 verified).

---

## Android TV Previews

| Home & Translucent Sidebar | Title Detail & Extras |
| :---: | :---: |
| ![TV Home](assets/home.png) | ![TV Detail](assets/detail.png) |

| D-Pad Search & Provider Filters | Frosted Glass Player HUD |
| :---: | :---: |
| ![TV Search](assets/search.png) | ![TV Player HUD](assets/player.png) |

---

## Android Mobile Previews

<div align="center">
<table>
  <tr>
    <th align="center">Home &amp; Hero Billboard</th>
    <th align="center">Scrolled Blur &amp; Floating Bar</th>
    <th align="center">Detail &amp; Sticky Header Blur</th>
    <th align="center">Search &amp; Discovery</th>
    <th align="center">Frosted Profile &amp; Library</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/mobile_home.png" alt="Mobile Home" width="180" /></td>
    <td align="center"><img src="assets/mobile_home_scrolled.png" alt="Mobile Scrolled Glass" width="180" /></td>
    <td align="center"><img src="assets/mobile_detail.png" alt="Mobile Detail Sticky Blur" width="180" /></td>
    <td align="center"><img src="assets/mobile_search.png" alt="Mobile Search" width="180" /></td>
    <td align="center"><img src="assets/mobile_profile.png" alt="Mobile Profile Glass" width="180" /></td>
  </tr>
</table>
</div>

---

## Platform Comparison & Specs

| Capability / Architecture | FlixHUB TV (`v1.6.0` Stable) | FlixHUB Mobile (`v1.3.0` Stable) |
| :--- | :--- | :--- |
| **UI Stack** | Kotlin + Jetpack Compose for TV (`androidx.tv`) | Kotlin + Jetpack Compose (`material3`) |
| **Navigation & Input** | 60fps D-Pad pivot scrolling (`BringIntoViewSpec`), wall locks, spring focus scaling (`AppleTvFocusable`), auto-hiding translucent sidebar + Top/Channel hubs | Floating frosted-glass bottom pill bar (`AppleFloatingGlassBottomBar`) with slide-to-switch haptic physics, top glass header, and zero-allocation `ModifierNodeElement` touch bounce |
| **Glass & Ambient Blur** | Real-time Haze `Performance` glass + pre-blurred `FastStackBlurTransformation` ambient backdrops | Real-time Haze `Performance` glass (capped at `12.dp`) + pre-blurred `FastMobileStackBlurTransformation` ambient canvases, automatic low-RAM scrim fallback |
| **1GB RAM & Scroll Tuning** | Leanback focus cache, deferred `800ms+` native trailer extraction (`WebView` disabled), Coil hardware bitmaps | `MobileCardImage` leaf isolation (no scroll-time `ImageRequest` rebuilds), subscriber-counted `BreathingClockRegistry`, bound-cancelled `animateDecay` fling physics, `128MB` / `16MB` low-RAM ExoPlayer cache, ART `baseline.prof` AOT |
| **Media & Streaming Engine** | Media3 ExoPlayer with dual audio tracks, playback speeds, SDH captions, skip-intro, multi-source streams, trailers | Media3 ExoPlayer landscape player (`1.0x–2.0x`, subtitles, audio tracks, InSight, Up Next, Next Episode) + Screenscape/VidNest/YouTube resolution |
| **Offline Library & Storage** | Watchlist, Watch History, external USB drive support, resumable 4K downloads | Persistent Watchlist, Offline Downloads, and Continue Watching / History tabs (`Library`) |
| **Security & Pairing** | Native C++ vault (`libflixcore.so` + AES-256-GCM `core.pak`), QR/Firebase pairing, Ed25519-signed OTA (`manifest.json.sig`) | Native C++ vault (`libflixcore.so` + AES-256-GCM `core.pak`), Firebase Auth & profile switching, Ed25519-signed mobile OTA updates |

---

## Key Features Across Both Editions

### FlixHUB TV (`v1.6.0` Stable)
- **Pure `FLIX HUB` Content-Ready Splash:** Spring-animated aperture & `FH` → `FLIX HUB` morph with 12-stick spinner that holds until Home/Hero content is ready (zero blank screens).
- **tvOS-Inspired Cinema Interface:** Pure OLED black (`#000000`) canvas with Haze translucent side drawer (`Search`, `Home`, `Live TV`, `Movies`, `Anime`, `Series`, `Library`, `Settings`), 29 tvOS SVG icons, Hero Billboard auto-carousel, `#1`/`#2` Trending Anime rank badges, and TMDB-mapped Anime metadata.
- **Redesigned Live TV & 60fps D-Pad Navigation:** Solid channel number + SVG logo preview card, D-Pad HUD control, live channel-number tuning, startup section persistence, pivot glide, and `tvWallLock`.
- **External USB & Offline Downloads:** Self-contained offline media storage with 4K multi-audio downloads, pause/resume/cancel controls, and frosted glass Episode/Info dialogs.
- **Signed In-App OTA Updates:** Cryptographically verified via Ed25519 (`manifest.json.sig`) and APK SHA-256 validation before installation.

### FlixHUB Mobile (`v1.3.0` Stable)
- **Pure `FLIX HUB` Content-Ready Splash & Random Login Trailer:** Seamless spring-animated splash gating until Home/Login is ready, plus random Movie/Series/Anime trailer playback behind the clean Apple TV-style frosted login card.
- **Floating Liquid-Glass Navigation:** Draggable bottom frosted-glass pill bar (`Home`, `Movies`, `Series`, `Anime`, `Library`, plus glowing `Search` orb), mandatory Haze glass pills, and sticky blurred top headers.
- **Smooth 60/120fps Scrolling:** Eliminates per-row Haze blur passes in Detail screens, offloads ambient blur to pre-blurred `StackBlur` bitmaps, isolates Coil state inside leaf composables, and stops skeleton frame clocks when unmounted.
- **Full Detail, Live TV Search & Companion Player:** Parallax hero + trailer autoplay preview, TMDB logos and `4K` / `Dolby Vision` / `Dolby Atmos` / `SDH` badges, pinned manual Live TV channel search bar, Cast & Crew carousels, and full-screen landscape Media3 playback.
- **Unified Account & Profiles:** Seamless Firebase account sign-in, profile switching, Watchlist / History sync, Auto-Play Next Episode, and Auto-Skip Intros toggles.
- **Signed Mobile OTA Updates:** Check for mobile-only releases in Settings, verify the Ed25519-signed manifest and APK checksum, then install securely.

---

## Changelogs

<!-- CHANGELOG_START -->
### [`mobile-v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/untagged-82a58dbdee1e8589b3e3) — FlixHUB Mobile v1.3.0 Stable () • [Download `FlixHUB-Mobile-v1.3.0.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/untagged-82a58dbdee1e8589b3e3/FlixHUB-Mobile-v1.3.0.apk)

## FlixHUB Mobile v1.3.0 Stable (Build 8)

- Pure `FLIX HUB` splash animation with content-ready gating until Home/Login is ready
- Random Movie, Series & Anime trailer backdrop on Mobile Login with clean Apple TV-style Terms sheet
- 60/120fps Mobile Detail scrolling by removing per-row Haze blur passes and `LazyColumn` re-capture
- Pinned manual Live TV channel search bar, mandatory Haze glass pills, and TMDB-mapped Anime enrichment
- SHA-256 (`FlixHUB-Mobile-v1.3.0.apk`): `090dae777b406b9ba9f879bce5189c2735d1deb02b9a4e6f6f3848f5a419a43a`

### [`v1.6.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.6.0) — FlixHUB TV v1.6.0 Stable (2026-12-04) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.6.0/app-release.apk)

## FlixHUB TV v1.6.0 Stable (Build 13)

- Pure `FLIX HUB` splash animation with content-ready gating (never dismisses onto blank screens)
- Reordered TV sidebar (`Search`, `Home`, `Live TV`, `Movies`, `Anime`, `Series`, `Library`, `Settings`) with 29 tvOS SVG icons
- Live TV D-Pad HUD navigation, channel-number entry while playing, startup section persistence, and redesigned preview card
- TMDB-mapped Anime metadata & `#1`/`#2` Trending Anime rank badges with Hindi/multi-audio server support
- Mandatory frosted Haze glass pills across TV surfaces
- SHA-256 (`app-release.apk`): `dcf2746256bb40c30a29ec35b3b5a4c50426106a96066bc671809bbbe0fdc8e8`

### [`v1.5.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.5.1) — FlixHUB TV v1.5.1 Stable (2026-12-02) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.1/app-release.apk)

- Stable Android TV & Google TV release v1.5.1 (Build 12)
- Fixed Search screen D-Pad focus routing, eliminated 34 nested glass-on-glass blur passes in TvKeyboard, and unified Browse Categories into a single scrollable list
- Fixed Home screen horizontal scrolling vertical shake by locking card metadata heights and adding a vertical BringIntoView deadzone
- All 50 unit tests & R8 Release build verified

### [`v1.5.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.5.0) — FlixHUB TV v1.5.0 Stable (2026-11-30) • [Download `FlixHUB-TV-v1.5.0.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.0/FlixHUB-TV-v1.5.0.apk)

## FlixHUB TV v1.5.0 is here!

The latest stable build for Android TV and Google TV is ready to install.

- Version 1.5.0 (Build 11)
- APK: [FlixHUB-TV-v1.5.0.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.5.0/FlixHUB-TV-v1.5.0.apk)
- SHA-256: `d18470f100787081081ef9d8e4347b1b4cbd7374f72a45bd4c406d86c7c61617`

Includes the signed manifest and signature for verified in-app OTA updates.

### [`mobile-v1.1.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.1.2) — FlixHUB Mobile v1.1.2 Stable (2026-11-30) • [Download `FlixHUB-Mobile-v1.1.2.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.2/FlixHUB-Mobile-v1.1.2.apk)

## FlixHUB Mobile v1.1.2 is here!

This update brings mobile-only, signed in-app OTA updates to FlixHUB Mobile.

- Version 1.1.2 (Build 7)
- Open **Settings → App Updates** to check for mobile releases
- Downloads and signed manifests are verified before installation
- APK: [FlixHUB-Mobile-v1.1.2.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.2/FlixHUB-Mobile-v1.1.2.apk)
- SHA-256: `172850bbd02a41af3de2f57a7d5690f04eacd9515f593a5e9ce2352af7b1fc78`

**First install:** versions before 1.1.2 do not include an active mobile OTA screen. Install this APK once manually; future mobile updates can then be checked in Settings.

### [`mobile-v1.1.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.1.1) — FlixHUB Mobile v1.1.1 Stable (2026-11-30) • [Download `FlixHUB-Mobile-v1.1.1.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.1/FlixHUB-Mobile-v1.1.1.apk)

## FlixHUB Mobile v1.1.1 is here!

The latest stable build for Android phones and tablets is now available.

- Version 1.1.1 (Build 6)
- APK: [FlixHUB-Mobile-v1.1.1.apk](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.1.1/FlixHUB-Mobile-v1.1.1.apk)
- SHA-256: `72bf746ed2a0de668a2d65cf46bf245f903efeb494cb5e982b7490f5acfe29ac`

### [`v1.4.2`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.2) — FlixHUB TV v1.4.2 Stable (2026-11-29) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.2/app-release.apk)

- Stable Android TV & Google TV release v1.4.2 (Build 10)
- Fixed D-Pad focus loss crash on login action buttons and added persistent encrypted TV session cache
- Live progressive frosted blur on Android 11+ TVs & borderless frosted glass pairing modal
- Updated QR pairing to activate.flixhub.us/activate with 4.5-minute aligned TTL

### [`v1.4.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.4.0) — FlixHUB TV v1.4.0 Stable (2026-11-28) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.4.0/app-release.apk)

## FlixHUB TV `v1.4.0` Stable

Latest stable release of **FlixHUB TV** for Android TV & Google TV (`versionCode 8`).

### Highlights
- **60fps D-Pad Fluidity:** Pivot-anchored scrolling (`BringIntoViewSpec`), zero-escape wall locks, spring focus scaling, and translucent frosted-glass navigation drawer.
- **Offline 4K & External USB:** Resumable background downloads, external USB removable storage support, Episode & Show Info glass modals, and Media3 ExoPlayer dual-time HUD.
- **Native Vault & Signed OTA:** `libflixcore.so` + AES-256-GCM `core.pak` security vault with Ed25519-verified OTA updates.

### Checksum (`app-release.apk`)
- **SHA-256:** `5eadeff75e767fd08902a4633097cf507207ab5e97331036e3f49cd709a64a0f`

### [`mobile-v1.0.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/mobile-v1.0.0) — FlixHUB Mobile v1.0.0 Stable (2026-11-28) • [Download `flixhub-mobile-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/mobile-v1.0.0/flixhub-mobile-release.apk)

- Updated Android Mobile release v1.0.0 (Build 5)
- Enhanced monochrome kinetic typography login UI with borderless frosted glass modal, sliding Google/Email switcher & floating action dock
- Updated TV activation URL to activate.flixhub.us/activate with fallback support & Guest mode
- Shared BreathingSkeletonClock & optimized Coil image pipeline

### [`v1.3.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.1) — FlixHUB TV v1.3.1 (2026-11-27) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.1/app-release.apk)

FlixHUB TV v1.3.1 — Login & QR Activation upgrade, 4KHDHub/VidNest streams, Offline Library & Ed25519-signed OTA.

### [`v1.3.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.3.0) — FlixHUB TV v1.3.0 — Login Upgrade & Offline 4K (2026-11-27) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.3.0/app-release.apk)

Login Upgrade, VidNest & Screenscape 4KHDHub/HDHub 4K support, Offline Library & Downloads, and Ed25519-signed OTA.

### [`v1.1.1`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.1) — v1.1.1 (2026-11-26) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.1/app-release.apk)

Signed FlixHub TV v1.1.1 OTA release (Ed25519 verified).

### [`v1.1.0`](https://github.com/Arise-in/FlixHUB-Patch/releases/tag/v1.1.0) — v1.1.0 (2026-11-26) • [Download `app-release.apk`](https://github.com/Arise-in/FlixHUB-Patch/releases/download/v1.1.0/app-release.apk)

Signed FlixHub TV v1.1.0 OTA release (Ed25519 verified).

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

[Full Changelog](CHANGELOG.md)
<!-- CHANGELOG_END -->

---

## Star History

<a href="https://www.star-history.com/#Arise-in/FlixHUB-Patch&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Arise-in/FlixHUB-Patch&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Arise-in/FlixHUB-Patch&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Arise-in/FlixHUB-Patch&type=Date" />
  </picture>
</a>

---

<div align="center">
  <sub>An <strong>Aniflix</strong> Product • Built for Android TV, Google TV &amp; Android Mobile</sub>
</div>
