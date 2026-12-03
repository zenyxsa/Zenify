# Zenify

**Zenify** is a modern, midnight-navy and electric-blue Android music player transformed and maintained by **ZenyxSA**.

- **Developer:** ZenyxSA ([@zenyxsa](https://github.com/zenyxsa)) · Instagram: [@latiosmv](https://instagram.com/latiosmv)
- **Target package ID:** `app.zenify.stable`
- **Current published v2.4.1 APK:** Still uses `app.myspoti.stable`; the APK must be rebuilt from source before the new ID takes effect.
- **Version:** `2.4.1` (`versionCode: 1175`)
- **Min SDK:** Android 10 (API 29) · **Target SDK:** API 36

---

## Features & Enhancements

- **Clean Startup & Navigation:** Orpheon migration prompts and triggers completely removed.
- **Zenify Identity:** Updated app name, launcher and splash icons, notifications, MediaSession, widget labels, and About page featuring a clickable `@zenyxsa` GitHub profile link.
- **Midnight Navy & Electric Blue UI:** Immersive look enabled by default with blurred album-art backgrounds on Now Playing, a floating glassmorphic mini-player, rounded cards, and electric-blue / purple accents (`#060914`, `#0C1326`, `#3B82F6`, `#8B5CF6`).
- **Performance & Battery:** Disabled unnecessary background GitHub release polling on startup while preserving `baseline.prof` AOT compilation, Glide image caching, and Media3/ExoPlayer playback.

---

## Feature direction & UI inspiration

The following ideas are based on the music-player reference screenshots supplied for this project. They describe a **feature direction / implementation roadmap**, not a claim that every item is already available in the current v2.4.1 APK. Availability should be confirmed in the app before treating a roadmap item as shipped.

### 1. Home and discovery

A personalised home screen can make music discovery and playback easier:

- **Content filters:** Switch between All, Music, Podcasts, and Audiobooks.
- **Quick library shortcuts:** Show Liked Songs and frequently played or saved playlists as compact artwork cards.
- **Playlist and album artwork:** Use a two-column card layout with readable titles and artwork.
- **Upcoming releases:** Provide a discovery section for upcoming music and pre-save links when a supported source provides them.
- **Persistent mini-player:** Keep the current track, artist, artwork, play/pause, and next-track controls accessible while browsing.

### 2. Liked Songs library

A dedicated Liked Songs page can provide a focused view of saved tracks:

- Display the playlist artwork, title, owner, and total song count.
- Offer **Play** and **Shuffle** actions.
- Provide quick access to supported download and library actions.
- Show each track's artwork, title, artist, and available album information.
- Make the like/favourite state easy to recognise and change.

### 3. Display and language personalisation

A settings area inspired by the reference can expose visual and playback preferences:

- **Accent colour:** Offer selectable colour presets, such as green, blue, purple, pink, and orange.
- **System font:** Allow users to choose between the app's typography and the device's system font.
- **Liquid Glass:** Optional translucent, blurred surfaces that visually reflect the content behind them.
- **AMOLED theme:** A true-black background option intended for OLED/AMOLED displays.
- **Canvas:** Optional short looping visuals for supported tracks.
- **Canvas on Wi-Fi only:** Prevent those visuals from loading over mobile data.
- **Music videos:** An optional video experience where a compatible source supports it.
- **Picture-in-picture:** A compact playback window, subject to Android support and the app's playback implementation.
- **Player information:** Optional source/quality details and a configurable compact player capsule.
- **DJ and shuffle/repeat preferences:** Keep optional discovery and playback behaviours configurable.

Each setting should be independently controllable, persist across app restarts, and explain its data, network, battery, or compatibility implications where relevant.

### 4. Extensions and music sources

An extension catalogue could let users discover optional integrations without making every service part of the core app. The supplied reference shows examples named:

- Melzo
- Fresh Home
- SoundCloud
- Solid Source
- Qobuz
- DJ Mode

These names are examples from the reference UI, **not a statement that Zenify currently ships or supports those extensions**. Any integration would need to be implemented and tested separately. Before adding an extension, document its provider, permissions, supported features, version, compatibility, and whether it requires an account or API access. Respect each provider's terms and available APIs; do not imply that a catalogue entry guarantees access to a streaming service.

---

## Download & Install

- **ARM64 (arm64-v8a — Recommended for modern 64-bit Android phones):** [Download Zenify-arm64-v8a.apk (v2.4.1)](https://github.com/zenyxsa/Zenify/releases/download/v2.4.1/Zenify-arm64-v8a.apk)
- **ARMv7 (armeabi-v7a — 32-bit Android phones):** [Download Zenify.apk (v2.4.1)](https://github.com/zenyxsa/Zenify/releases/download/v2.4.1/Zenify.apk)
- **Releases Page:** [Zenify v2.4.1 Release](https://github.com/zenyxsa/Zenify/releases/tag/v2.4.1)

Install on Android 10+:

```bash
adb install -r Zenify-arm64-v8a.apk
```

---

## Verification

- **arm64-v8a (`Zenify-arm64-v8a.apk`):** Zipaligned & v3-signed (SHA-256: `91b81a0fc1cf5154b33afb660a552efe0b461a293177775c7bd5222e3d293705`).
- **armeabi-v7a (`Zenify.apk`):** Zipaligned & v3-signed (SHA-256: `b4ae64df49493d925cc71e2411890e45144df7d24136fc8676314ca91a7f8a50`).

---

Developed by **ZenyxSA** · [github.com/zenyxsa](https://github.com/zenyxsa)
