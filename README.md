# MVPlayer Native website

Published page: https://mvplayer.localhost.cc

The site is deployed to GitHub Pages by `.github/workflows/deploy.yml` directly from the `website/` directory of `wwr031x/MVPlayer-Native` (`main` branch). It no longer pulls the Doubao HTML preview.

## Current website content (Windows v1.0.11)

- Windows v1.0.11: new official plugin **官方主题 · 液态玻璃** (`official-liquid-glass`, `OfficialLiquidGlass.dll`) — real-time refractive liquid glass ported from Kyant0/AndroidLiquidGlass for the top bar capsule, player capsule, right drawer, search dropdown and avatar menu; can be toggled live in the plugin manager and falls back to the frosted solid panel when disabled.
- Official plugin center upgraded to **10 official plugins / 4 categories / 3 theme & overlay plugins**: MuseViz, OfficialLiquidGlass, OfficialOverlay, OfficialStats, OfficialTheme, OfficialTools, platform-kg, platform-ne, platform-qq and platform-qs. One-click install via `mvplayer://install-plugin?id=official-liquid-glass` or direct DLL download.
- v1.0.9 audio upgrades (highest-quality stream first, lossy-source post-optimization DSP, built-in AI audio remaster experimental) remain available in v1.0.11.
- 4 visualization modes: built-in 3D 舞台 plus MuseViz Mineradio 封面, 群唱舞台 and 莫比乌斯环.
- Plugin notes: enable/disable takes effect immediately; importing, deleting or replacing a dll requires a restart. Liquid glass plugin requires client v1.0.11 or newer.
