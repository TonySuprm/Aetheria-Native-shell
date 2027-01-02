# Aetheria Native (Windows)

Aetheria Native is a high-performance Windows desktop media & streaming application powered by **Tauri v2**, **Rust**, **Axum Relay**, and embedded **libmpv** D3D11 playback.

## Download & Install

Grab the latest Windows builds from the [Releases](../../releases) page:

- **`AetheriaSetup.exe`** — Custom self-contained Windows installer bundling `Aetheria.exe`, `libmpv-2.dll`, `ffmpeg.exe`, `yt-dlp.exe`, and runtime libraries.
- **`AetheriaSetup-normal.exe`** — Standard Inno Setup Windows installer.
- **`Aetheria.exe`** — Standalone desktop executable (requires `libmpv-2.dll`, `ffmpeg.exe`, and `yt-dlp.exe` alongside it or on `PATH`).

## Extensions

Aetheria ships clean without built-in scrapers. To add streaming sources, download **`Lyra.lyra`** from [lyra-shell](https://github.com/TonySuprm/lyra-shell/releases) and import it via **Settings → Extensions & Addons → Import `.lyra`**.

## Key Features

- **Embedded `libmpv` D3D11 Player + Miniplayer**: Live D3D11 video preview miniplayer when navigating away from playback, chapter markers, Skip Intro / Skip Outro controls, Neural/FilmDeck shaders, and OpenSubtitles v3 + local `.srt`/`.ass` support.
- **HDR / HDR10 / HDR10+ / DV Support & Transparent Link Cards (`v0.2.10`)**: Optional **gpu-next** (libplacebo D3D11) playback with automatic HDR/DV passthrough, BT.2390 tone-mapping, and a live player HDR badge (**off by default** in **Settings → Playback** for low-end PCs), plus translucent stream cards over full 4K episode backdrops.
- **Home Layout, Seasonal Anime Logos & Kitsu Integration (`v0.2.10`)**: Continue Watching pinned on top, optional **Hide Local Files & Catalogues on Home** toggle, original title logos for **Anime This Season** and **Anime Airing Today**, preinstalled Kitsu Anime addon with TMDB episodes & cast (using Kitsu IDs for links), separated Search results (**TMDB** on top, **Kitsu** below), auto-refreshing seasonal catalogs, full-season deep linking for Season 3+ entries, arc-aware Torrentio resolution (fixing Monogatari S3+), and English-only Donghua titles & logos.
- **Local Files & Audio Library**: Dedicated **Local Files & Audio** row matching local videos & music to TMDB posters, animated clearlogos, and album art with persistent resume memory.
- **Settings & Stream Verification Control**: Optional live playable-link verification toggle (`Verify live playable links`) alongside hardware decode, Debrid, and Stremio addon support (Stremio links skip redundant verification).

## License

Copyright © 2026 TonySupreme
