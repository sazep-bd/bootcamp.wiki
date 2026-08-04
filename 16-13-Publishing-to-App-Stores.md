# 16.13 Publishing to App Stores

Getting your app on the App Store and Google Play is the final step to reaching users. The process involves developer accounts, signing certificates, store metadata, and navigating review processes. With EAS handling the technical complexity, we'll focus on what you need to know to publish successfully.

## 📺 Recommended Videos

- [Publish React Native App to App Store — Simon Grimm](https://www.youtube.com/watch?v=LE4Mgkrf7Sk)

---

## Apple Developer Program (iOS)

### Requirements

- **Cost**: $99/year (individual or organization)
- **Apple ID**: Must have 2FA enabled
- **Enrollment**: Takes 24-48 hours for approval

### Sign Up

1. Go to [developer.apple.com/programs](https://developer.apple.com/programs)
2. Enroll as Individual or Organization
3. Pay $99/year
4. Wait for approval email

### Provisioning Profiles and Certificates

EAS handles this automatically! When you run `eas build`, it:
1. Creates a Distribution Certificate
2. Creates a Provisioning Profile
3. Signs your app binary
4. Stores credentials securely in your Expo account

```bash
# EAS manages credentials automatically
eas build --platform ios --profile production

# Or manage manually if needed
eas credentials --platform ios
```

---

## App Store Connect Setup

### Create Your App

1. Go to [appstoreconnect.apple.com](https://appstoreconnect.apple.com)
2. Click "My Apps" → "+" → "New App"
3. Fill in:
   - **Platform**: iOS
   - **Name**: Your app name (unique on the App Store)
   - **Primary language**: English
   - **Bundle ID**: Select the one matching your app (e.g., `com.yourname.myapp`)
   - **SKU**: A unique identifier (e.g., `myapp-001`)

### App Metadata Required

| Field | Requirements |
|-------|-------------|
| App Name | Max 30 characters |
| Subtitle | Max 30 characters |
| Description | Up to 4000 characters |
| Keywords | Max 100 characters total, comma-separated |
| Screenshots | 6.7" (iPhone 15 Pro Max), 6.5" (iPhone 14 Plus), 5.5" (iPhone 8 Plus) |
| App Icon | 1024x1024 px, no alpha channel |
| Privacy Policy URL | Required — must be publicly accessible |
| Support URL | Required |
| Category | Primary + optional secondary |
| Age Rating | Fill out the questionnaire |

### Screenshots

```bash
# Required sizes (at minimum):
# 6.7" Display: 1290 x 2796 px (iPhone 15 Pro Max)
# 6.5" Display: 1284 x 2778 px (iPhone 14 Plus)
# Optional:
# 5.5" Display: 1242 x 2208 px (iPhone 8 Plus)
# iPad Pro 12.9": 2048 x 2732 px

# Tip: Use tools like "Screenshots Pro" or Figma to create marketing screenshots
# Show your app on device mockups with captions
```

---

## Google Play Console (Android)

### Requirements

- **Cost**: $25 one-time fee
- **Google Account**: Any Google account
- **ID Verification**: Required for new accounts

### Sign Up

1. Go to [play.google.com/console](https://play.google.com/console)
2. Pay $25 one-time registration fee
3. Complete identity verification (takes 2-5 days)

### Signing Keys

Google Play uses **App Signing by Google Play** — Google manages your signing key:

```bash
# EAS configures this automatically
eas build --platform android --profile production

# EAS uploads your app signed with an upload key
# Google then re-signs it with the app signing key
```

### Create Your App

1. Go to Play Console → "Create app"
2. Fill in app name, language, type (app/game), free/paid
3. Complete the **Setup checklist**:
   - App content (privacy policy, ads declaration, content rating)
   - Store listing (title, description, screenshots)
   - Main store listing
   - Content rating questionnaire

### Store Listing Metadata

| Field | Requirements |
|-------|-------------|
| App name | Max 30 characters |
| Short description | Max 80 characters |
| Full description | Max 4000 characters |
| Screenshots | Min 2, max 8 per device type. Min 320px, max 3840px per side |
| Feature graphic | 1024 x 500 px |
| App icon | 512 x 512 px |
| Privacy Policy | URL required |

---

## Privacy Policy

Both stores require a privacy policy URL. It must cover:
- What data you collect
- How you use the data
- Third-party services (analytics, ads)
- User rights (data deletion requests)
- Contact information

```markdown
# Free privacy policy generators:
# - https://app-privacy-policy-generator.firebaseapp.com/
# - https://www.termsfeed.com/privacy-policy-generator/
# Host it on your website or GitHub Pages
```

---

## App Versioning

```json
// app.json
{
  "expo": {
    "version": "1.2.0",        // User-visible version string
    "ios": {
      "buildNumber": "15"      // Incrementing build number (auto with EAS)
    },
    "android": {
      "versionCode": 15        // Incrementing integer (auto with EAS)
    }
  }
}
```

```json
// eas.json — auto-increment build numbers
{
  "build": {
    "production": {
      "autoIncrement": true
    }
  }
}
```

### Versioning Strategy

```
1.0.0 — Initial release
1.0.1 — Bug fix (OTA update, no store submission needed)
1.1.0 — New feature
2.0.0 — Major redesign or breaking changes
```

---

## Submitting to Stores

### Submit with EAS

```bash
# Build and auto-submit
eas build --profile production --platform all --auto-submit

# Or submit an existing build
eas submit --platform ios --latest
eas submit --platform android --latest
```

### iOS Submission Flow

1. Build completes → EAS uploads to App Store Connect
2. App appears in "TestFlight" tab (processing takes 5-30 minutes)
3. Once processed, submit for review from "App Store" tab
4. Apple reviews (typically 24-48 hours)
5. Approved → goes live (or scheduled)

### Android Submission Flow

1. Build completes → EAS uploads to Play Console
2. App appears in chosen track (internal/closed/open/production)
3. For production: submit for review
4. Google reviews (typically 1-7 days for first submission)
5. Approved → rolling out

---

## TestFlight (iOS Beta Testing)

TestFlight allows you to distribute beta builds to testers before App Store release.

### Internal Testing (up to 100 testers)
- Team members in App Store Connect
- No review needed
- Builds available instantly after processing

### External Testing (up to 10,000 testers)
- Anyone with an email invite
- Requires Beta App Review (usually quick, < 24 hours)
- Can use a public link

```bash
# Submit build for TestFlight
eas submit --platform ios --profile production

# Then in App Store Connect:
# 1. Go to TestFlight tab
# 2. Select your build
# 3. Add internal/external testers
# 4. Testers get notified to download via TestFlight app
```

---

## Internal Testing Track (Android Beta)

```bash
# Submit to internal track (up to 100 testers, no review)
eas submit --platform android --profile production
```

```json
// eas.json — submit to internal track
{
  "submit": {
    "production": {
      "android": {
        "track": "internal",
        "serviceAccountKeyPath": "./google-service-account.json"
      }
    }
  }
}
```

### Android Testing Tracks

| Track | Testers | Review Required | Purpose |
|-------|---------|----------------|---------|
| Internal | 100 | No | Dev team testing |
| Closed | 2000 | No | QA / beta testers |
| Open | Unlimited | Yes | Public beta |
| Production | Everyone | Yes | Live release |

---

## Common Rejection Reasons

### Apple App Store

1. **Crashes/bugs** — Test thoroughly on real devices
2. **Incomplete information** — Fill in all metadata fields
3. **Privacy violations** — Declare all data collection, add App Tracking Transparency
4. **Guideline 4.3 (Spam)** — App must provide unique value, not duplicate others
5. **Login required without demo** — Provide a demo account in review notes
6. **Placeholder content** — No Lorem ipsum, all content must be real

### Google Play Store

1. **Deceptive behavior** — App must do what it says
2. **Privacy policy missing** — Always include one
3. **Target audience** — Correct content rating
4. **Permissions** — Only request permissions you actually use
5. **Data safety form** — Must accurately declare data handling

### Tips to Avoid Rejection

```typescript
// 1. Always provide demo credentials in review notes
// "Demo Account: eve.holt@reqres.in / password123"

// 2. Add App Tracking Transparency (iOS 14.5+)
// app.json:
{
  "expo": {
    "plugins": [
      [
        "expo-tracking-transparency",
        {
          "userTrackingPermission": "This identifier will be used to deliver personalized ads to you."
        }
      ]
    ]
  }
}

// 3. Handle "no network" gracefully — don't crash
// 4. Support all screen sizes (especially iPad if you support it)
// 5. Respect the platform's UI guidelines (no custom back button on iOS, etc.)
```

---

## Submission Checklist

```markdown
## Pre-submission Checklist

### Technical
- [ ] App runs without crashes on real devices
- [ ] All features work on iOS AND Android
- [ ] Handles no network gracefully
- [ ] Handles all permissions (granted + denied)
- [ ] No console.log in production build
- [ ] Proper error boundaries

### Store Metadata
- [ ] App icon (1024x1024 iOS, 512x512 Android)
- [ ] Screenshots for all required device sizes
- [ ] App description (compelling, keyword-rich)
- [ ] Privacy policy URL (publicly accessible)
- [ ] Support URL or email
- [ ] Content rating questionnaire completed

### Legal
- [ ] Terms of service (if applicable)
- [ ] GDPR compliance (if serving EU users)
- [ ] COPPA compliance (if children might use it)
- [ ] Licensing for all third-party assets

### Apple Specific
- [ ] App Tracking Transparency implemented
- [ ] Demo account in review notes
- [ ] No private API usage
- [ ] iPad support (or explicitly opt out)

### Google Specific
- [ ] Data safety form completed
- [ ] Target API level meets requirements
- [ ] 64-bit support included
- [ ] Feature graphic (1024x500)
```

---

## Summary

- Apple Developer Program costs **$99/year**; Google Play Console is **$25 one-time**
- EAS handles certificates, signing keys, and provisioning profiles automatically
- Prepare all metadata upfront: screenshots, descriptions, privacy policy, icons
- Use **TestFlight** (iOS) and **Internal Testing Track** (Android) for beta distribution
- Apple review takes 24-48 hours; Google takes 1-7 days for first submission
- Most rejections are due to crashes, missing privacy info, or incomplete metadata
- Use **EAS auto-submit** to streamline the build → submit → review pipeline
- Semantic versioning (1.0.0) for user-visible versions, auto-increment for build numbers

---

**Next:** [16.14 Project: Full Mobile App →](16-14-Project-Full-Mobile-App)
