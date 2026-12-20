# Changelog

## v1.1.1 — 2026-12-20
- **Desktop Fullscreen Player (`⤢`)**: full-bleed blurred cover art backdrop, large artwork display, synced karaoke lyrics toggle, full playback controls, and `Esc` to exit.
- **Playlist Right-Click Menu**: right-click any playlist in the desktop sidebar (expanded or collapsed) to open, edit title/description, change cover art, or delete.
- **Enhanced Update Dialog**: shows version transition (`v1.1.0 → v1.1.1`) and a formatted "What's new" changelog directly in the app.

## v1.1.0 — 2026-12-20
- **In-App Auto-Updater (Android & Windows)**: checks GitHub Releases automatically, downloads with progress, and launches the installer / Windows self-updater.
- **Local Range Stream Proxy (`127.0.0.1`)**: streams `googlevideo.com` audio via 512 KB byte-range chunks to prevent YouTube CDN throttling/stalls, plus load timeout guard and desktop playback error reporting.
- **Multi-Language UI**: instant switching between Russian, English, and Japanese (`RU` / `EN` / `日本語`).
- **Direct YouTube Video Links & Long Mixes**: paste single YouTube / YouTube Music video URLs directly in Search or Playlist Import, with search duration support up to 6 hours.
- **Lyrics, Infinite Radio & Custom Media**: synced karaoke lyrics (`lrclib.net`), autoplay radio queue, next-track preloading, 2×2 playlist auto-collage, and custom profile avatars / playlist covers via Supabase Storage.
