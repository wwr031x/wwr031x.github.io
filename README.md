# MVPlayer Native website

Published page: https://mvplayer.localhost.cc

The site is deployed to GitHub Pages by `.github/workflows/deploy.yml` directly from the `website/` directory of `wwr031x/MVPlayer-Native` (`main` branch). It no longer pulls the Doubao HTML preview.

## Current website content (v1.0.12)

- Windows v1.0.12 is the only download offered on the website. The macOS / iOS / Android download links (old cross-platform v0.4.0 builds) are shut down and removed from the site; copy now states Windows-only downloads.
- Windows v1.0.12: EQ equalizer overhaul — 80 Bluetooth audio device profiles across 10 brand groups (including 2025–2026 flagships), 10-band EQ with ±12 dB, 10 curated presets, auto pre-amp compensation and soft limiting to eliminate bass hum, plus a liquid-glass device selector.
- Other v1.0.12 updates: MuseViz Mobius ring rendering speedup, cache usage statistics and cleanup, remembered window and desktop-lyrics positions, and a global play/pause hotkey.
- Official plugin center upgraded to **10 official plugins / 4 categories / 3 theme & overlay plugins**: MuseViz, OfficialLiquidGlass, OfficialOverlay, OfficialStats, OfficialTheme, OfficialTools, platform-kg, platform-ne, platform-qq and platform-qs. One-click install via `mvplayer://install-plugin?id=official-liquid-glass` or direct DLL download.
- v1.0.9 audio upgrades (highest-quality stream first, lossy-source post-optimization DSP, built-in AI audio remaster experimental) remain available in v1.0.12.
- 4 visualization modes: built-in 3D 舞台 plus MuseViz Mineradio 封面, 群唱舞台 and 莫比乌斯环.
- Plugin notes: enable/disable takes effect immediately; importing, deleting or replacing a dll requires a restart. Liquid glass plugin requires client v1.0.11 or newer.
