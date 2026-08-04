# 16.12 CI/CD with EAS

Building and distributing mobile apps is complex — you need Xcode for iOS, Android Studio for Android, signing certificates, provisioning profiles, and store submissions. EAS (Expo Application Services) handles all of this in the cloud, so you can build, submit, and update your app without a Mac. In this lesson, we'll set up a complete CI/CD pipeline.

## 📺 Recommended Videos

- [EAS Build and Submit — Expo official](https://www.youtube.com/watch?v=id0Im72UN6w)

---

## What is EAS?

EAS is a set of cloud services from Expo:

| Service | What it Does |
|---------|-------------|
| **EAS Build** | Builds your iOS/Android binaries in the cloud |
| **EAS Submit** | Submits builds to App Store / Play Store |
| **EAS Update** | Push JavaScript/asset updates OTA (no store review) |
| **EAS Metadata** | Manage store listings programmatically |

---

## Setup

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to your Expo account
eas login

# Configure EAS in your project
eas build:configure
```

This creates an `eas.json` configuration file:

```json
// eas.json
{
  "cli": {
    "version": ">= 7.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "simulator": true
      }
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "your@email.com",
        "ascAppId": "1234567890",
        "appleTeamId": "TEAM_ID"
      },
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json",
        "track": "internal"
      }
    }
  }
}
```

---

## Build Profiles

### Development Build

For testing native modules during development (replaces Expo Go with a custom client):

```bash
# iOS simulator build
eas build --profile development --platform ios

# Android APK for device testing
eas build --profile development --platform android
```

### Preview Build

For sharing with testers/stakeholders via internal distribution:

```bash
# Build for internal testers (both platforms)
eas build --profile preview --platform all

# Generates:
# - iOS: .ipa file (install via QR code on device)
# - Android: .apk file (direct install)
```

### Production Build

For app store submission:

```bash
# Production build
eas build --profile production --platform all

# This generates:
# - iOS: .ipa (signed with distribution certificate)
# - Android: .aab (Android App Bundle for Play Store)
```

---

## EAS Build Configuration (Advanced)

```json
// eas.json — full configuration
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": {
        "API_URL": "https://api-dev.myapp.com"
      },
      "ios": {
        "simulator": true,
        "resourceClass": "m-medium"
      },
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleDebug"
      }
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview",
      "env": {
        "API_URL": "https://api-staging.myapp.com"
      },
      "ios": {
        "resourceClass": "m-medium"
      }
    },
    "production": {
      "channel": "production",
      "autoIncrement": true,
      "env": {
        "API_URL": "https://api.myapp.com"
      },
      "ios": {
        "resourceClass": "large"
      },
      "android": {
        "buildType": "app-bundle"
      }
    }
  }
}
```

---

## EAS Submit

Automatically submit builds to the App Store and Play Store:

```bash
# Submit the latest production build to both stores
eas submit --platform all --profile production

# Submit a specific build
eas submit --platform ios --id BUILD_ID

# Or configure auto-submit after build
eas build --profile production --platform all --auto-submit
```

---

## EAS Update (OTA Updates)

Push JavaScript and asset changes without going through store review. Users get the update next time they open the app.

```bash
# Publish an update to the preview channel
eas update --branch preview --message "Fix login bug"

# Publish to production
eas update --branch production --message "v1.2.1 hotfix"
```

### How It Works

1. User opens app
2. App checks for updates on its configured channel
3. If update exists, downloads in background
4. Next app launch uses the new bundle

```typescript
// app.json — configure updates
{
  "expo": {
    "updates": {
      "url": "https://u.expo.dev/YOUR_PROJECT_ID",
      "fallbackToCacheTimeout": 0
    },
    "runtimeVersion": {
      "policy": "appVersion"
    }
  }
}
```

### Check for Updates Programmatically

```typescript
// hooks/useAppUpdate.ts
import * as Updates from 'expo-updates';
import { useEffect } from 'react';
import { Alert } from 'react-native';

export function useAppUpdate() {
  useEffect(() => {
    async function checkForUpdate() {
      if (__DEV__) return; // Skip in development

      try {
        const update = await Updates.checkForUpdateAsync();

        if (update.isAvailable) {
          await Updates.fetchUpdateAsync();

          Alert.alert(
            'Update Available',
            'A new version has been downloaded. Restart to apply?',
            [
              { text: 'Later', style: 'cancel' },
              {
                text: 'Restart',
                onPress: () => Updates.reloadAsync(),
              },
            ]
          );
        }
      } catch (error) {
        console.log('Error checking for updates:', error);
      }
    }

    checkForUpdate();
  }, []);
}
```

---

## GitHub Actions Integration

Automate builds on every push/PR:

```yaml
# .github/workflows/eas-build.yml
name: EAS Build

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Setup EAS
        uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Run tests
        run: npm test

      - name: Run lint
        run: npm run lint

      # Preview build on PR
      - name: Build Preview (PR)
        if: github.event_name == 'pull_request'
        run: eas build --profile preview --platform all --non-interactive

      # Production build + submit on main
      - name: Build Production (main)
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        run: eas build --profile production --platform all --non-interactive --auto-submit
```

### OTA Update on Merge

```yaml
# .github/workflows/eas-update.yml
name: EAS Update

on:
  push:
    branches: [main]
    paths-ignore:
      - '*.md'
      - 'eas.json'

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - uses: expo/expo-github-action@v8
        with:
          eas-version: latest
          token: ${{ secrets.EXPO_TOKEN }}

      - name: Publish OTA Update
        run: eas update --branch production --message "${{ github.event.head_commit.message }}"
```

---

## Environment Variables with EAS

```bash
# Set secrets (not stored in code)
eas secret:create --scope project --name API_KEY --value "your-api-key"
eas secret:create --scope project --name SENTRY_DSN --value "https://..."

# List secrets
eas secret:list
```

```typescript
// Access in your app via app.config.ts
import { ExpoConfig } from 'expo/config';

export default (): ExpoConfig => ({
  name: 'My App',
  slug: 'my-app',
  extra: {
    apiUrl: process.env.API_URL ?? 'https://api.myapp.com',
  },
});
```

---

## Complete CI/CD Pipeline

```
Developer pushes code
        │
        ▼
┌─────────────────┐
│  GitHub Actions  │
│  - Lint          │
│  - Test          │
│  - Type check    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
  PR        Main branch
    │         │
    ▼         ▼
Preview    Production
 Build       Build
    │         │
    ▼         ▼
Internal   EAS Submit
Testers    (App Store +
            Play Store)
              │
              ▼
         OTA Updates
        (JS-only fixes)
```

---

## Summary

- **EAS Build** compiles your app in the cloud — no need for local Xcode/Android Studio
- **EAS Submit** automatically submits to App Store and Google Play
- **EAS Update** pushes JavaScript changes OTA without store review (hotfixes in minutes)
- Use **build profiles** (development, preview, production) for different environments
- **GitHub Actions** integration automates the entire pipeline on push/PR
- Store secrets with `eas secret:create` — never commit API keys to git
- `autoIncrement: true` handles version bumping automatically
- The free EAS tier gives 30 builds/month — enough for most indie developers

---

**Next:** [16.13 Publishing to App Stores →](16-13-Publishing-to-App-Stores)
