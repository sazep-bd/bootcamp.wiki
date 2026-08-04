# 16.15 Mobile CI/CD Alternatives

## Beyond EAS

EAS (Section 16.12) is the simplest path for Expo projects, but many companies use other tools — especially teams with bare React Native, larger orgs, or those needing more control over the build pipeline.

> **Video:** [Mobile CI/CD — Fastlane, Bitrise, and More](https://www.youtube.com/watch?v=3rFHzMGol_4) — Reactiive

> **Video:** [Fastlane in 10 Minutes](https://www.youtube.com/watch?v=NrRKCcKzaWw) — Kodeco

---

## The Landscape

| Tool | Type | Cost | Best For |
|------|------|------|----------|
| **EAS** | Cloud (Expo) | Free tier + paid | Expo projects, small teams |
| **Fastlane** | Open source (local/CI) | Free | Any RN project, full control, enterprise |
| **Bitrise** | Cloud CI/CD | Free tier + paid | Mobile-first CI, visual workflows |
| **App Center** | Cloud (Microsoft) | Free tier | Retiring 2025 — migrate away |
| **Codemagic** | Cloud CI/CD | Free tier + paid | Flutter + React Native |
| **GitHub Actions + Fastlane** | Hybrid | Free (Actions) | Teams already on GitHub |
| **Firebase App Distribution** | Distribution only | Free | Android beta distribution |

---

## Fastlane (Industry Standard)

**Fastlane** is the most widely used mobile automation tool. It handles signing, building, testing, screenshots, and store submission via Ruby scripts called "lanes."

> **Official docs:** https://docs.fastlane.tools

> **Video:** [Fastlane for React Native — Full Setup](https://www.youtube.com/watch?v=fYXpPCV2OZ0) — Callstack

### What Fastlane Does

```
Code signing (certificates, provisioning profiles)
    ↓
Build (create .ipa / .aab)
    ↓
Test (run unit/E2E tests)
    ↓
Screenshot (auto-generate App Store screenshots)
    ↓
Upload (TestFlight, Play Store, Firebase)
    ↓
Release (promote to production)
```

### Setup

```bash
# Install (macOS)
brew install fastlane

# Initialize in your RN project
cd ios && fastlane init
cd ../android && fastlane init
```

### iOS Fastfile

**ios/fastlane/Fastfile:**

```ruby
default_platform(:ios)

platform :ios do
  desc "Push a new beta build to TestFlight"
  lane :beta do
    # Auto-manage code signing
    match(type: "appstore")

    # Increment build number
    increment_build_number(
      build_number: latest_testflight_build_number + 1
    )

    # Build the app
    build_app(
      workspace: "MyApp.xcworkspace",
      scheme: "MyApp",
      export_method: "app-store"
    )

    # Upload to TestFlight
    upload_to_testflight(
      skip_waiting_for_build_processing: true
    )

    # Notify Slack
    slack(message: "iOS beta uploaded to TestFlight!")
  end

  desc "Deploy to App Store"
  lane :release do
    match(type: "appstore")
    build_app(workspace: "MyApp.xcworkspace", scheme: "MyApp")
    upload_to_app_store(
      submit_for_review: true,
      automatic_release: true
    )
  end
end
```

### Android Fastfile

**android/fastlane/Fastfile:**

```ruby
default_platform(:android)

platform :android do
  desc "Build and upload to Play Store internal track"
  lane :beta do
    # Build release AAB
    gradle(
      task: "bundle",
      build_type: "Release"
    )

    # Upload to Play Store (internal testing)
    upload_to_play_store(
      track: "internal",
      aab: "app/build/outputs/bundle/release/app-release.aab"
    )

    slack(message: "Android beta uploaded to Play Store internal!")
  end

  desc "Promote internal to production"
  lane :release do
    upload_to_play_store(
      track: "internal",
      track_promote_to: "production"
    )
  end
end
```

### Running Lanes

```bash
# iOS
cd ios && fastlane beta
cd ios && fastlane release

# Android
cd android && fastlane beta
cd android && fastlane release
```

### Code Signing with Match

Fastlane's `match` manages certificates and provisioning profiles in a private Git repo (shared across the team):

```bash
fastlane match init
# Choose: git
# Provide a private repo URL for storing certs

fastlane match appstore   # Generate/fetch App Store certificates
fastlane match development # Generate/fetch dev certificates
```

> **Note:** `match` solves the #1 pain point in iOS development — code signing. Instead of each developer managing their own certificates, the team shares them via an encrypted Git repo. This is how professional teams work.

---

## GitHub Actions + Fastlane

Combine free GitHub Actions runners with Fastlane:

**.github/workflows/ios-beta.yml:**

```yaml
name: iOS Beta

on:
  push:
    branches: [main]

jobs:
  ios-beta:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.2"
          bundler-cache: true
          working-directory: ios

      - name: Install pods
        run: cd ios && pod install

      - name: Build and upload to TestFlight
        run: cd ios && fastlane beta
        env:
          MATCH_GIT_URL: ${{ secrets.MATCH_GIT_URL }}
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          APP_STORE_CONNECT_API_KEY: ${{ secrets.ASC_API_KEY }}
          FASTLANE_APPLE_APPLICATION_SPECIFIC_PASSWORD: ${{ secrets.APPLE_APP_PASSWORD }}
```

**.github/workflows/android-beta.yml:**

```yaml
name: Android Beta

on:
  push:
    branches: [main]

jobs:
  android-beta:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - uses: actions/setup-java@v4
        with:
          distribution: "zulu"
          java-version: "17"

      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.2"
          bundler-cache: true
          working-directory: android

      - name: Decode signing key
        run: echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > android/app/release.keystore

      - name: Build and upload to Play Store
        run: cd android && fastlane beta
        env:
          PLAY_STORE_JSON_KEY: ${{ secrets.PLAY_STORE_JSON_KEY }}
```

> **Note:** GitHub Actions gives you `macos-latest` runners for free (limited minutes for private repos, unlimited for public). This is enough for most teams. For heavy usage, Bitrise or Codemagic have faster macOS machines.

---

## Bitrise (Mobile-First CI)

A visual CI/CD platform designed specifically for mobile apps:

> **Official docs:** https://devcenter.bitrise.io

### Why Teams Choose Bitrise

- Visual workflow editor (drag-and-drop steps)
- Pre-configured steps for React Native, iOS, Android
- Dedicated macOS machines (faster than GitHub Actions)
- Auto-provisioning for iOS code signing
- Built-in crash/test reporting
- Free tier: 1 machine, 300 build minutes/month

### Bitrise Workflow (bitrise.yml)

```yaml
format_version: "11"
workflows:
  deploy-ios:
    steps:
      - git-clone: {}
      - nvm@1:
          inputs:
            - node_version: "20"
      - npm@1:
          inputs:
            - command: ci
      - cocoapods-install@2: {}
      - xcode-archive@4:
          inputs:
            - scheme: MyApp
            - export_method: app-store
      - deploy-to-itunesconnect-deliver@2:
          inputs:
            - submit_for_review: "yes"

  deploy-android:
    steps:
      - git-clone: {}
      - nvm@1:
          inputs:
            - node_version: "20"
      - npm@1:
          inputs:
            - command: ci
      - android-build@1:
          inputs:
            - variant: release
      - google-play-deploy@3:
          inputs:
            - track: internal
```

---

## Codemagic

Cloud CI/CD that supports React Native, Flutter, and native:

> **Official docs:** https://docs.codemagic.io

### Why Teams Choose Codemagic

- Zero-config for Expo and React Native
- Apple M1/M2 machines (fast builds)
- Automatic iOS code signing
- Free tier: 500 build minutes/month
- YAML or visual UI workflow

### codemagic.yaml

```yaml
workflows:
  react-native-ios:
    name: iOS Build
    max_build_duration: 60
    instance_type: mac_mini_m2
    environment:
      node: 20
      xcode: latest
      cocoapods: default
      groups:
        - app_store_credentials
    scripts:
      - name: Install deps
        script: npm ci
      - name: Install pods
        script: cd ios && pod install
      - name: Build iOS
        script: |
          xcodebuild -workspace ios/MyApp.xcworkspace \
            -scheme MyApp -configuration Release \
            -archivePath build/MyApp.xcarchive archive
    artifacts:
      - build/**/*.ipa
    publishing:
      app_store_connect:
        auth: integration
        submit_to_testflight: true

  react-native-android:
    name: Android Build
    instance_type: linux_x2
    environment:
      node: 20
      java: 17
    scripts:
      - name: Install deps
        script: npm ci
      - name: Build Android
        script: cd android && ./gradlew bundleRelease
    artifacts:
      - android/app/build/outputs/**/*.aab
    publishing:
      google_play:
        credentials: $PLAY_STORE_CREDENTIALS
        track: internal
```

---

## Firebase App Distribution (Beta Testing)

Free alternative to TestFlight for distributing beta builds (especially Android):

```bash
npm install -g firebase-tools

# Distribute Android APK
firebase appdistribution:distribute app-release.apk \
  --app YOUR_FIREBASE_APP_ID \
  --groups "beta-testers" \
  --release-notes "Bug fixes and performance improvements"
```

> **Note:** Firebase App Distribution is for **testing only** (not production release). It distributes APKs/IPAs directly to testers without going through the store review process. Useful for QA teams.

---

## Comparison: When to Use What

| Scenario | Recommended Tool |
|----------|-----------------|
| Expo project, small team | **EAS** (simplest, integrated) |
| Bare RN, need full control | **Fastlane + GitHub Actions** |
| Large team, visual workflows | **Bitrise** |
| Multi-platform (Flutter + RN) | **Codemagic** |
| Enterprise with existing CI | **Fastlane + existing CI** (Jenkins, CircleCI) |
| Just distributing betas | **Firebase App Distribution** |
| Budget-conscious | **GitHub Actions + Fastlane** (free for public repos) |

---

## Skills Employers Expect

| Tool | How Common | Job Postings |
|------|-----------|-------------|
| Fastlane | Very common | "Experience with Fastlane" in ~60% of senior RN roles |
| EAS | Growing | Common in Expo-based startups |
| Bitrise | Common | Enterprise mobile teams |
| Codemagic | Growing | Newer teams, Flutter shops branching to RN |
| Code signing knowledge | Essential | Every iOS job requires understanding certs/profiles |

> **Note:** Even if a company uses EAS, understanding Fastlane and code signing fundamentals makes you a stronger candidate. EAS abstracts these away — but when something breaks, you need to understand what's happening underneath.

---

## Summary

- **Fastlane** is the industry standard for mobile CI/CD (open source, works everywhere)
- **GitHub Actions + Fastlane** = free and flexible (most common setup)
- **Bitrise** = mobile-first cloud CI with visual workflows
- **Codemagic** = fast Apple Silicon builds, good Expo/RN support
- **Firebase App Distribution** = free beta distribution
- **Code signing** (certificates, provisioning profiles, `match`) is essential knowledge
- Learn EAS first (quick wins), then Fastlane (industry depth)

---

**Back to:** [Home](Home)
