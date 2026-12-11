# Chess Clock App — Release Changelog

## [v1.1.0] — 2026-11-15
### Fixed
- **Android Audio Native Playback**: Resolved silent audio on native Android devices. Integrated embedded base64 data URIs (`soundData.ts`) directly into `Audio.Sound.createAsync`, removing external URI resolution issues.
- **Android Permissions Cleanup**: Removed unnecessary permissions (`RECORD_AUDIO`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`) from AndroidManifest and Expo configuration. Configured `microphonePermission: false` in Expo AV plugin.
- **Master Volume & Mute Safety**: Fixed volume clamping to strictly normalize values between 0.0 and 1.0.

### Added
- Automated audio and settings unit tests (`src/engine/__tests__/audio_settings.test.ts`).
- Dual-path audio fallback with native Expo AV and Web Audio API synthesizer.
- Standalone production release APK: `ChessClockPro-v1.1.0.apk`.

---

## [v1.0.2] — 2026-11-14
### Added
- Official high-resolution brand logo and adaptive icon across Android, Web, and PWA.
- Full preset library: Bullet, Blitz, Rapid, Classical, and Delays.
- Multi-theme support: Graphite, Midnight, Emerald, and Classic Wood.

---

## [v1.0.1] — 2026-11-14
### Added
- Initial release of Chess Clock Pro for Android and Web.
- Headless monotonic timing engine with zero drift over thousands of ticks.
- Fischer, Bronstein, and Simple Delay support.
- Handicap and multi-stage tournament control modes.
- On-the-fly mid-game time adjustment.
