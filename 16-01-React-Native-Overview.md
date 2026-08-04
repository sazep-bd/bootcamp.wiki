# 16.1 React Native Overview

React Native lets you build truly native mobile apps for iOS and Android using JavaScript and React. Instead of rendering to the DOM, React Native renders to native platform views — giving you the performance and feel of a native app with the developer experience of React. In this lesson, we'll set up our development environment and understand where React Native fits in the mobile development landscape.

## 📺 Recommended Videos

- [React Native in 100 Seconds — Fireship](https://www.youtube.com/watch?v=gvkqT_Uoahw)
- [React Native Tutorial for Beginners — Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9ixPU-QkScoRBVxtPPzVjrQ)

---

## What is React Native?

React Native is a framework created by Meta (Facebook) that allows you to build mobile applications using React. Your JavaScript code communicates with native platform APIs through a bridge (or the new architecture's JSI), resulting in real native UI components — not web views.

```typescript
// A simple React Native component
import { View, Text, StyleSheet } from 'react-native';

export default function App(): JSX.Element {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Hello, React Native!</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
  },
});
```

---

## Expo vs Bare Workflow

| Feature | Expo (Recommended) | Bare Workflow |
|---------|-------------------|---------------|
| Setup | `npx create-expo-app` | `npx react-native init` |
| Native modules | Pre-configured | Manual linking |
| OTA updates | Built-in (EAS Update) | Manual setup |
| Build | Cloud builds (EAS) | Local Xcode/Android Studio |
| Ejecting | Can eject anytime | Already bare |
| Learning curve | Lower | Higher |

**We recommend Expo** for this track. It handles the complexity of native tooling and lets you focus on building your app. You can always eject later if needed.

---

## React Native vs Flutter vs Native

| Criteria | React Native | Flutter | Native (Swift/Kotlin) |
|----------|-------------|---------|----------------------|
| Language | TypeScript/JavaScript | Dart | Swift / Kotlin |
| UI | Native components | Custom rendered (Skia) | Platform native |
| Hot reload | Yes | Yes | Limited |
| Community | Massive (React ecosystem) | Growing fast | Platform-specific |
| Performance | Near-native | Near-native | Best |
| Code sharing | With React web apps | Limited | None |
| Job market | Very strong | Growing | Always in demand |

---

## Career Path and Salary

React Native developers are in high demand because companies want cross-platform solutions that share code between iOS, Android, and sometimes web:

- **Junior RN Developer**: $60K–$90K
- **Mid-level RN Developer**: $90K–$140K
- **Senior RN Developer**: $140K–$200K+
- **Freelance/Contract**: $80–$150/hour

Companies using React Native: Meta, Microsoft, Shopify, Discord, Bloomberg, Coinbase.

---

## Setting Up Your Environment

### Install Expo CLI and Create Your First App

```bash
# Create a new Expo app with TypeScript template
npx create-expo-app@latest my-first-app --template blank-typescript

# Navigate into the project
cd my-first-app

# Start the development server
npx expo start
```

### Install Expo Go on Your Phone

1. Download **Expo Go** from the App Store (iOS) or Play Store (Android)
2. Scan the QR code shown in your terminal
3. Your app runs on your physical device instantly

### Running on Simulators/Emulators

```bash
# Start the dev server
npx expo start

# Press 'i' for iOS Simulator (macOS only, requires Xcode)
# Press 'a' for Android Emulator (requires Android Studio)
# Press 'w' for web browser
# Scan QR with Expo Go for physical device
```

---

## Project Structure

```
my-first-app/
├── app/                    # App directory (file-based routing with Expo Router)
│   ├── _layout.tsx         # Root layout
│   ├── index.tsx           # Home screen (/)
│   └── about.tsx           # About screen (/about)
├── assets/                 # Images, fonts, etc.
│   ├── images/
│   └── fonts/
├── components/             # Reusable components
│   └── Button.tsx
├── constants/              # App constants (colors, config)
│   └── Colors.ts
├── hooks/                  # Custom hooks
│   └── useColorScheme.ts
├── app.json                # Expo configuration
├── babel.config.js         # Babel configuration
├── tsconfig.json           # TypeScript configuration
├── package.json            # Dependencies
└── README.md
```

### app.json — Expo Configuration

```json
{
  "expo": {
    "name": "my-first-app",
    "slug": "my-first-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "splash": {
      "image": "./assets/images/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.yourname.myfirstapp"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourname.myfirstapp"
    }
  }
}
```

---

## Running on Different Platforms

### iOS Simulator (macOS only)

```bash
# Install Xcode from Mac App Store
# Open Xcode > Settings > Platforms > Download iOS Simulator

# Then in your project:
npx expo start --ios
```

### Android Emulator

```bash
# Install Android Studio
# Open Android Studio > Virtual Device Manager > Create Device
# Select a device (e.g., Pixel 7) and download a system image

# Then in your project:
npx expo start --android
```

### Physical Device with Expo Go

```bash
# Start dev server
npx expo start

# On your phone:
# 1. Open Expo Go app
# 2. Scan the QR code from terminal
# 3. App loads on your device!
```

### Development Build (for native modules)

```bash
# For features not in Expo Go, create a development build
npx expo install expo-dev-client
npx expo run:ios    # or run:android
```

---

## Your First Component

```typescript
// app/index.tsx
import { View, Text, StyleSheet, Image } from 'react-native';

export default function HomeScreen(): JSX.Element {
  return (
    <View style={styles.container}>
      <Image
        source={{ uri: 'https://reactnative.dev/img/tiny_logo.png' }}
        style={styles.logo}
      />
      <Text style={styles.title}>Welcome to React Native!</Text>
      <Text style={styles.subtitle}>
        Edit app/index.tsx to get started
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#f5f5f5',
  },
  logo: {
    width: 100,
    height: 100,
    marginBottom: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#333',
  },
  subtitle: {
    fontSize: 16,
    color: '#666',
    marginTop: 8,
  },
});
```

---

## Summary

- React Native builds truly native apps using React and JavaScript/TypeScript
- **Expo** is the recommended way to start — it abstracts away native tooling complexity
- React Native renders native views, not web views — performance is near-native
- The job market for RN developers is strong with high salaries
- You can test on physical devices instantly with Expo Go
- The project structure is similar to a React web app with platform-specific additions

---

**Next:** [16.2 Core Components →](16-02-Core-Components)
