# Chess Clock App — System Architecture

## Overview
**Chess Clock App** is built with React Native, Expo (SDK 52), and TypeScript. It provides a tournament-grade, offline-first digital chess clock with microsecond-level accuracy, zero timer drift, and robust multi-platform audio/haptic feedback.

```
+---------------------------------------------------------------+
|                        User Interface                         |
|  App.tsx, PlayerClock, CenterControlBar, SettingsModal, ...   |
+-------------------------------+-------------------------------+
                                |
                                v
+-------------------------------+-------------------------------+
|                       State & Hooks Layer                     |
|           useChessClock.ts (AppState, Tick listener)          |
|           SettingsContext.tsx (Preferences & Presets)         |
+---------------+-------------------------------+---------------+
                |                               |
                v                               v
+---------------+---------------+   +-----------+---------------+
|     Headless Timing Engine    |   |     Services Layer        |
|  ChessClockEngine.ts          |   |  audioService.ts          |
|  presets.ts                   |   |  hapticsService.ts        |
|  time.ts (Monotonic clock)    |   |  storageService.ts        |
+-------------------------------+   +---------------------------+
```

---

## 1. Timing Engine Core (`src/engine/`)
The timing engine is completely headless and decoupled from React components.

- **Monotonic High-Resolution Provider (`time.ts`)**:
  Uses `performance.now()` where available, backed by `Date.now()`. Ensures that system clock adjustments (NTP updates, daylight savings, manual clock changes) never cause negative deltas or inaccurate increments.
- **Drift Elimination (`ChessClockEngine.ts`)**:
  Calculates time differences using monotonic timestamps `(now - lastTickTime)` rather than trusting `setInterval` intervals. Over thousands of ticks, timing drift is mathematically zero.
- **Adaptive Tick Rate**:
  - Regular play (> 10s): 100ms interval for CPU power saving.
  - Scramble phase (≤ 10s): 50ms interval for smooth millisecond/tenths rendering.
- **Delay & Increment Timing Methods**:
  - **Fischer (+)**: Adds increment immediately upon completing a move.
  - **Bronstein (B)**: Refunds the elapsed move time up to the delay limit, never exceeding the turn's starting time.
  - **Simple Delay (D)**: Dedicated delay bank counts down before main clock decreases.
  - **Handicap & Multi-Stage**: Supports asymmetric starting times and secondary time controls triggered by move thresholds.

---

## 2. Audio & Feedback Architecture (`src/services/`)
- **Native Android & iOS**:
  Uses `expo-av` with embedded base64 data URIs (`soundData.ts`) and asset preloading. This guarantees zero file-path resolution errors on native devices and 100% offline playback.
- **Web Audio API**:
  Synthesizes sounds dynamically using `AudioContext` with zero latency for web deployments (GitHub Pages).
- **Haptic Engine (`hapticsService.ts`)**:
  Integrates `expo-haptics` with light, medium, and heavy impacts corresponding to move completion, low-time alerts, and flag fall.
- **Audio Routing & Concurrency**:
  Audio clicks are debounced (45ms threshold) to prevent clipping during rapid blitz taps. Volume levels are normalized with master volume multiplier controls.

---

## 3. State Management & Offline Persistence (`src/state/`)
- **`useChessClock.ts`**:
  Orchestrates the active player state, background app lifecycle hooks (`AppState`), and engine events.
- **`SettingsContext.tsx`**:
  Stores custom presets, selected themes, volume, haptics, and player names on-device using `@react-native-async-storage/async-storage`.
- **Zero Cloud Dependency**:
  100% functional without an internet connection.

---

## 4. UI/UX Design System (`src/theme/tokens.ts`)
- Modern dark themes: Graphite, Midnight, Emerald, and Classic Wood.
- Dynamic responsive orientation handling: Portrait and Landscape with 180° inversion for table play.
- Center dead-zone controls prevent accidental mis-taps during intense time scrambles.
