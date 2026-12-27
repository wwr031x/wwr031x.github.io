# MVPlayer Native website

Published page: https://mvplayer.localhost.cc

The site is deployed to GitHub Pages by `.github/workflows/deploy.yml` directly from the `website/` directory of `wwr031x/MVPlayer-Native` (`main` branch). It no longer pulls the Doubao HTML preview.

## Current website content (v0.5.0 cross-platform)

- Windows v1.0.7: proportional window, panel and font scaling (1024×640 logical base), resize grip in the bottom-right corner; this is the only fully usable build.
- Cross-platform test build v0.5.0 download links for macOS / iOS / Android: MVPlayer-0.5.0-macos.zip, MVPlayer-0.5.0-ios-unsigned.ipa, MVPlayer-0.5.0-android.apk.
- **macOS / iOS / Android are labelled as shell-only previews**: the website now states in the hero download row, the 多端下载 section (section notice + each of the three platform cards), the install step, the FAQ and the closing CTA that these builds are “目前仅为空壳播放器，大多数功能都不可用” (shell player only, most features unavailable); card badges read 预览版 · v0.5.0.
- Four-platform login fixes only apply to the Windows build (NetEase NMTID polling + 803 cookie merge; QQ in-app QR scan + QQ OAuth code exchange; Kugou QR with qrcode=; Qishui server QR PNG + csrf session polling with 2046 Cookie fallback). The shell builds do not have these flows wired up.
- 9 official plugins: MuseViz, OfficialOverlay, OfficialStats, OfficialTheme, OfficialTools, platform-kg, platform-ne, platform-qq and platform-qs.
- 4 visualization modes: built-in 3D 舞台 plus MuseViz Mineradio 封面, 群唱舞台 and 莫比乌斯环.
- Plugin notes: enable/disable takes effect immediately; importing, deleting or replacing a dll requires a restart.
