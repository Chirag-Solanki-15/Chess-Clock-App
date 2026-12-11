# Chess Clock App — Developer Guide

This guide covers setup, running tests, local development, building the web application, and packaging Android APKs.

---

## 🛠️ Prerequisites

- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher
- **Expo CLI**: bundled via `npx expo`
- **Java Development Kit (JDK)**: JDK 17 (for Android native builds)
- **Android SDK**: Build Tools 34.0.0+ (for APK creation)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Chirag-Solanki-15/Chess-Clock-App.git
cd Chess-Clock-App
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start Development Server
```bash
# Start interactive Expo menu
npx expo start

# Run in Web browser
npx expo start --web

# Run on Android device/emulator
npx expo run:android
```

---

## 🧪 Testing

The repository features comprehensive automated test suites covering timing engine precision, monotonic drift elimination, delay math, and audio system mechanics.

```bash
# Run all test suites
npm test

# Run timing engine unit tests (15 test suites)
npm run test:engine

# Run audio & settings automated tests (5 test suites)
npm run test:audio

# Run TypeScript type checking
npx tsc --noEmit
```

---

## 🌐 Web Build & Deployment (GitHub Pages)

Export the production-ready static web bundle:

```bash
npx expo export --platform web
```

The output bundle is generated inside `dist/`. The project is configured with `baseUrl: "/Chess-Clock-App/"` in `app.json` for seamless GitHub Pages hosting.

---

## 📱 Building the Android APK

To build a standalone APK locally using Gradle:

```bash
cd android
./gradlew assembleRelease
```

The generated APK will be output to:
`android/app/build/outputs/apk/release/app-release.apk`
