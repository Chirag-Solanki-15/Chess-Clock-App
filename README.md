# Chess Clock App ⏱️♟️

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen?style=for-the-badge&logo=github)](https://chirag-solanki-15.github.io/Chess-Clock-App/)
[![Tests](https://img.shields.io/badge/Automated%20Tests-20%2F20%20Passing-success?style=for-the-badge)](https://github.com/Chirag-Solanki-15/Chess-Clock-App)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict%20Typecheck%20Clean-blue?style=for-the-badge&logo=typescript)](https://github.com/Chirag-Solanki-15/Chess-Clock-App)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge)](LICENSE)

**Live Website**: [https://chirag-solanki-15.github.io/Chess-Clock-App/](https://chirag-solanki-15.github.io/Chess-Clock-App/)  
**GitHub Repository**: [https://github.com/Chirag-Solanki-15/Chess-Clock-App](https://github.com/Chirag-Solanki-15/Chess-Clock-App)  
**Author**: Chirag Solanki ([@Chirag-Solanki-15](https://github.com/Chirag-Solanki-15))

A tournament-grade, offline-first digital Chess Clock application built with **React Native**, **Expo (SDK 52)**, and **TypeScript**. Designed for competitive chess players, arbiters, and enthusiasts who require microsecond-accurate timekeeping, custom delay/increment configurations, and an intuitive user interface.

---

## 🌟 Key Features

### 1. Hardware-Accurate Monotonic Timing
- **Zero Drift Engine**: Computes elapsed time using monotonic delta timestamps (`performance.now()`). The clock remains perfectly accurate even during system load, thread jitter, or background app switching.
- **Adaptive Refresh Loop**: Ticks at 100ms during normal play to maximize battery life, dynamically accelerating to 50ms during time scrambles ($\le 10$ seconds) for fluid decimal readouts.
- **Background Synchronization**: Preserves real-world elapsed time if minimized or interrupted by a phone call.
- **False-Tap & Mis-Click Protection**: 45ms tap debounce and inactive clock rejection guard against accidental double-presses.

### 2. Comprehensive Time Controls & Modes
- **Official Presets**:
  - **Bullet**: `1+0`, `1+1`, `2+1`
  - **Blitz**: `3+0`, `3+2`, `5+0`, `5+3`, `5+5`
  - **Rapid**: `10+0`, `15+10`, `30+0`
  - **Classical**: `60+0`, `90+30`, and FIDE `40/90m + 30m (+30s)`
  - **Delay Presets**: `5m d3` (USCF Simple Delay), `10m d5`, `3m b2` (Bronstein), `5m b3`
- **Supported Timing Rules**:
  - **Fischer Increment (+)**: Extra time added immediately after each turn.
  - **Bronstein Delay (b)**: Elapsed move time is refunded up to delay limit; time never exceeds turn start.
  - **Simple Delay (d)**: USCF countdown bank absorbs initial seconds of each move.
  - **Handicap Mode**: Asymmetric starting times for odds matches (e.g., 5 min vs 1 min).
  - **Multi-Stage Tournament Controls**: Configurable move milestones with secondary time additions.

### 3. Dual-Path Audio & Haptic Feedback
- **Native Android / iOS (`expo-av`)**: Embedded base64 audio data URIs guarantee 100% reliable offline playback with zero file path resolution issues.
- **Web Audio API**: Real-time synthesized waveforms for instant, zero-latency browser play.
- **Audio & Haptic Customization**:
  - Move Click sound
  - Low-time warning beeps (triggered once per second during final 10s)
  - Timeout buzzer / alarm
  - Master volume slider (0% to 100%) and audition `[▶ Test]` preview buttons
  - Multi-level haptic vibration feedback for physical devices

### 4. Tournament UI & UX
- **Themes**: Graphite, Midnight OLED, Emerald Jade, and Classic Wood.
- **Table Orientation**: Invert top clock 180° for head-to-head tabletop play.
- **Central Dead-Zone**: Narrow control strip (Pause, Reset, Adjust, Presets, Settings) placed safely between clocks to prevent accidental touches.
- **On-the-Fly Adjustments**: Pause anytime to modify time or move counters mid-game.
- **Keep Awake**: Automatically prevents device screen dimming or sleeping during active games.

---

## 📁 Repository Structure

```
Chess-Clock-App/
├── App.tsx                     # Main application container & modal coordinator
├── index.ts                    # Expo application entry point
├── package.json                # Project dependencies and test scripts
├── app.json                    # Expo configuration, permissions, icons & baseUrl
├── tsconfig.json               # Strict TypeScript configuration
├── .gitignore                  # Clean hygiene rules (no APKs, no caches, no secrets)
├── assets/                     # Application visual and sound assets
│   ├── chess-clock-logo.png    # Official brand identity
│   ├── icon.png                # App icon
│   ├── adaptive-icon.png       # Android adaptive icon
│   ├── favicon.png             # Web browser tab icon
│   └── sounds/                 # 16-bit 44.1kHz PCM sound files
├── src/
│   ├── components/             # Reusable UI components
│   │   ├── PlayerClock.tsx     # Player timer face & move counter
│   │   ├── CenterControlBar.tsx# Central dead-zone control bar
│   │   ├── SettingsModal.tsx   # Audio, theme, and game options sheet
│   │   ├── PresetSelector.tsx  # Preset picker grid
│   │   ├── TimeAdjustModal.tsx # Mid-game time adjustment dialog
│   │   └── CustomPresetModal.tsx# Custom time control builder
│   ├── engine/                 # Headless timing engine core
│   │   ├── ChessClockEngine.ts # Drift-free monotonic clock calculations
│   │   ├── presets.ts          # Preset definitions & factory functions
│   │   ├── time.ts             # Monotonic time provider
│   │   ├── types.ts            # TimingMethod, PlayerState, and types
│   │   └── __tests__/          # 20 Automated unit test suites
│   ├── services/               # Device & storage services
│   │   ├── audioService.ts     # Dual-path audio engine
│   │   ├── soundData.ts        # Embedded base64 audio data URIs
│   │   ├── hapticsService.ts   # Tactile feedback engine
│   │   └── storageService.ts   # On-device offline storage
│   ├── state/                  # React state & hooks
│   │   ├── useChessClock.ts    # Engine hook with AppState lifecycle
│   │   └── SettingsContext.tsx # Offline preferences provider
│   └── theme/
│       └── tokens.ts           # Color tokens & theme palettes
└── docs/                       # Project documentation
    ├── architecture.md         # In-depth architectural design
    ├── user-guide.md           # Player manual & feature guide
    ├── development.md          # Setup, build, and contribution guide
    └── releases.md             # Changelog and version history
```

---

## 🧪 Automated Testing

The project maintains **20 automated test suites** with 100% test pass rates:

```bash
# Run all tests
npm test

# Run 15 Timing Engine tests (drift, increments, delays, handicaps)
npm run test:engine

# Run 5 Audio & Settings tests (clamping, debouncing, WAV validation)
npm run test:audio

# TypeScript strict type checking
npx tsc --noEmit
```

---

## 🚀 Quick Setup & Installation

### Local Development
```bash
# 1. Clone repository
git clone https://github.com/Chirag-Solanki-15/Chess-Clock-App.git
cd Chess-Clock-App

# 2. Install dependencies
npm install

# 3. Start Expo development server
npx expo start
```

### Build for Web
```bash
npx expo export --platform web
```

### Build Android APK
```bash
cd android
./gradlew assembleRelease
```

---

## 👤 Author

**Chirag Solanki**  
- GitHub: [@Chirag-Solanki-15](https://github.com/Chirag-Solanki-15)  
- Email: chiragkishansolanki15@gmail.com  

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
