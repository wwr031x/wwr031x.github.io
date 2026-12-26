# MVPlayer Native website

Published page: https://mvplayer.localhost.cc

The site is deployed to GitHub Pages by `.github/workflows/deploy.yml` directly from the `website/` directory of `wwr031x/MVPlayer-Native` (`main` branch). It no longer pulls the Doubao HTML preview.

## Current website content (v0.5.0 cross-platform)

- Windows v1.0.7: proportional window, panel and font scaling (1024×640 logical base), resize grip in the bottom-right corner.
- Cross-platform test build v0.5.0 download links for macOS / iOS / Android: MVPlayer-0.5.0-macos.zip, MVPlayer-0.5.0-ios-unsigned.ipa, MVPlayer-0.5.0-android.apk.
- Four-platform login fixes: NetEase NMTID polling + 803 cookie merge; QQ in-app QR scan (ptqrshow/qrsig/ptqrtoken + QQ OAuth code exchange + QQLogin musickey); Kugou QR now includes qrcode=; Qishui uses server qrcode_index_url PNG + csrf session polling + redirect_url cookie harvest (2046 falls back to Cookie login).
- All four platforms support in-app QR scan and Cookie paste in the cross-platform app; the website no longer marks macOS / iOS / Android as under development or an empty shell.
- 9 official plugins: MuseViz, OfficialOverlay, OfficialStats, OfficialTheme, OfficialTools, platform-kg, platform-ne, platform-qq and platform-qs.
- 4 visualization modes: built-in 3D 舞台 plus MuseViz Mineradio 封面, 群唱舞台 and 莫比乌斯环.
- Plugin notes: enable/disable takes effect immediately; importing, deleting or replacing a dll requires a restart.
