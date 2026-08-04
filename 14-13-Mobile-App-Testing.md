# 14.13 Mobile App Testing

## Why Mobile Testing?

Many QA automation roles require testing mobile apps alongside web. The same company shipping a React website also ships iOS and Android apps — and they need automated tests for both.

> **Video:** [Appium Tutorial for Beginners — Full Course](https://www.youtube.com/watch?v=5D2Nmzp6GRc) — SDET-QA

> **Video:** [Maestro — Mobile E2E Testing Made Simple](https://www.youtube.com/watch?v=r-L80sFbnrQ) — Maestro Official

> **Video:** [Mobile Testing Strategy — What to Automate](https://www.youtube.com/watch?v=VCPAtR6pXaI) — Ministry of Testing

---

## The Mobile Testing Landscape

| Tool | Platform | Language | Best For |
|------|----------|----------|----------|
| **Appium** | iOS + Android + Web | Any (JS, Java, Python) | Industry standard, most job postings |
| **Maestro** | iOS + Android | YAML (no code) | Simple flows, fast setup, startups |
| **Detox** | React Native (iOS + Android) | JavaScript | RN teams (gray-box testing) |
| **XCUITest** | iOS only | Swift | Native iOS teams |
| **Espresso** | Android only | Kotlin/Java | Native Android teams |
| **BrowserStack** | Cloud device farm | Any | Real device testing at scale |
| **Sauce Labs** | Cloud device farm | Any | Enterprise CI integration |

**For your career:** Learn **Appium** (required in ~70% of mobile QA job postings) + **Maestro** (modern, growing fast).

---

## Appium (Industry Standard)

### What is Appium?

Appium is an open-source automation framework that lets you test mobile apps (iOS, Android, mobile web) using the WebDriver protocol — the same protocol Selenium uses for web.

> **Official docs:** https://appium.io/docs/en/latest/

> **Note:** Appium is to mobile what Selenium is to web — it's been the standard since 2013. While newer tools (Maestro) are simpler, Appium is what enterprise companies use and what job postings require.

### How It Works

```
Your Test Script (JavaScript)
    ↓
Appium Server (translates commands)
    ↓
Platform Driver (XCUITest for iOS, UiAutomator2 for Android)
    ↓
Device/Simulator (runs the actual app)
```

### Setup

```bash
# Install Appium
npm install -g appium

# Install drivers
appium driver install uiautomator2   # Android
appium driver install xcuitest       # iOS

# Start Appium server
appium
# Server running on http://127.0.0.1:4723
```

### Setup for JavaScript (WebDriverIO)

```bash
mkdir mobile-tests && cd mobile-tests
npm init -y
npm install -D webdriverio @wdio/cli @wdio/appium-service @wdio/mocha-framework @wdio/spec-reporter
npx wdio config
```

**wdio.conf.js:**

```javascript
export const config = {
  runner: "local",
  specs: ["./tests/**/*.spec.js"],
  framework: "mocha",
  reporters: ["spec"],
  services: ["appium"],

  capabilities: [{
    platformName: "Android",
    "appium:deviceName": "Pixel_7_API_34",
    "appium:app": "./app/my-app.apk",
    "appium:automationName": "UiAutomator2",
  }],

  // For iOS:
  // capabilities: [{
  //   platformName: "iOS",
  //   "appium:deviceName": "iPhone 15",
  //   "appium:app": "./app/my-app.app",
  //   "appium:automationName": "XCUITest",
  // }],
};
```

### Writing Appium Tests

**tests/login.spec.js:**

```javascript
describe("Login Flow", () => {
  it("should login with valid credentials", async () => {
    // Find elements (similar to Playwright/Selenium)
    const emailInput = await $("~email-input");  // accessibility id
    const passwordInput = await $("~password-input");
    const loginButton = await $("~login-button");

    // Interact
    await emailInput.setValue("alice@test.com");
    await passwordInput.setValue("password123");
    await loginButton.click();

    // Assert
    const welcomeText = await $("~welcome-message");
    await expect(welcomeText).toHaveText("Welcome, Alice!");
  });

  it("should show error for invalid credentials", async () => {
    const emailInput = await $("~email-input");
    const passwordInput = await $("~password-input");
    const loginButton = await $("~login-button");

    await emailInput.setValue("wrong@test.com");
    await passwordInput.setValue("badpassword");
    await loginButton.click();

    const errorMessage = await $("~error-message");
    await expect(errorMessage).toBeDisplayed();
    await expect(errorMessage).toHaveText("Invalid credentials");
  });
});
```

### Finding Elements (Locator Strategies)

```javascript
// Accessibility ID (BEST — works cross-platform)
const element = await $("~login-button");

// XPath (fragile but flexible)
const element = await $("//android.widget.Button[@text='Login']");

// Class name
const element = await $("android.widget.EditText");

// Resource ID (Android)
const element = await $("id:com.myapp:id/login_btn");

// iOS predicate
const element = await $("-ios predicate string:name == 'Login'");

// iOS class chain
const element = await $("-ios class chain:**/XCUIElementTypeButton[`name == 'Login'`]");
```

> **Best practice:** Use accessibility IDs (`testID` in React Native, `accessibilityIdentifier` in iOS, `content-description` in Android). They're stable across platforms and layouts.

### Page Object Model (Same Pattern as Playwright)

**pages/LoginPage.js:**

```javascript
class LoginPage {
  get emailInput() { return $("~email-input"); }
  get passwordInput() { return $("~password-input"); }
  get loginButton() { return $("~login-button"); }
  get errorMessage() { return $("~error-message"); }

  async login(email, password) {
    await this.emailInput.setValue(email);
    await this.passwordInput.setValue(password);
    await this.loginButton.click();
  }

  async expectError(message) {
    await expect(this.errorMessage).toHaveText(message);
  }
}

export default new LoginPage();
```

**Usage:**

```javascript
import loginPage from "../pages/LoginPage.js";

it("should login successfully", async () => {
  await loginPage.login("alice@test.com", "password123");
  // Assert next screen...
});
```

### Running Tests

```bash
# Start Appium server (in one terminal)
appium

# Run tests (in another terminal)
npx wdio run wdio.conf.js

# Run specific test
npx wdio run wdio.conf.js --spec tests/login.spec.js
```

---

## Maestro (Modern Alternative)

Maestro uses YAML flows — no programming language needed. Tests read like plain English.

> **Official docs:** https://maestro.mobile.dev

### Setup

```bash
# macOS
curl -Ls "https://get.maestro.mobile.dev" | bash

# Verify
maestro --version
```

### Writing Flows (YAML)

**flows/login.yaml:**

```yaml
appId: com.myapp
---
- launchApp

- tapOn: "Email"
- inputText: "alice@test.com"

- tapOn: "Password"
- inputText: "password123"

- tapOn: "Login"

- assertVisible: "Welcome, Alice!"
```

**flows/add-task.yaml:**

```yaml
appId: com.myapp
---
- launchApp

- tapOn: "Add Task"
- inputText: "Buy groceries"
- tapOn: "Save"

- assertVisible: "Buy groceries"

- longPressOn: "Buy groceries"
- tapOn: "Delete"

- assertNotVisible: "Buy groceries"
```

**flows/navigation.yaml:**

```yaml
appId: com.myapp
---
- launchApp

- tapOn: "Settings"
- assertVisible: "Account"
- assertVisible: "Notifications"
- assertVisible: "Privacy"

- tapOn: "Notifications"
- assertVisible: "Push Notifications"

- toggleSwitch:
    id: "push-toggle"

- back
- assertVisible: "Settings"
```

### Running Maestro

```bash
# Run a single flow
maestro test flows/login.yaml

# Run all flows in a folder
maestro test flows/

# Record screen while testing
maestro test flows/login.yaml --format junit --output report.xml

# Studio (visual test builder)
maestro studio
```

### Maestro Studio (Visual Builder)

```bash
maestro studio
```

Opens a browser UI where you can:
- See the app screen live
- Click elements to generate selectors
- Build flows visually
- Export to YAML

### Why Maestro is Growing

| Feature | Appium | Maestro |
|---------|--------|---------|
| Setup time | Hours (drivers, Appium server) | Minutes (one install) |
| Test language | JavaScript/Java/Python | YAML (no code) |
| Speed | Slow (WebDriver protocol) | Fast (direct device control) |
| Stability | Flaky (timing issues common) | Stable (built-in waits) |
| Learning curve | High | Very low |
| CI integration | Complex | Simple (`maestro test`) |
| Job postings | ~70% of mobile QA roles | Growing (~20% and rising) |

> **Career advice:** Learn both. Appium gets you hired (it's on every job posting). Maestro makes you productive (you'll actually enjoy writing tests).

---

## Cloud Device Farms

Test on real devices without buying them:

### BrowserStack

> **Official docs:** https://www.browserstack.com/app-automate

```javascript
// wdio.conf.js — run Appium tests on BrowserStack
capabilities: [{
  "bstack:options": {
    userName: process.env.BROWSERSTACK_USERNAME,
    accessKey: process.env.BROWSERSTACK_ACCESS_KEY,
    deviceName: "Samsung Galaxy S23",
    os_version: "13.0",
    app: "bs://app-hash-from-upload",
  },
}]
```

```bash
# Upload app to BrowserStack
curl -u "user:key" -X POST "https://api-cloud.browserstack.com/app-automate/upload" \
  -F "file=@app-release.apk"
```

### Sauce Labs

> **Official docs:** https://docs.saucelabs.com/mobile-apps/

Similar concept — upload APK/IPA, run tests on cloud devices.

### Firebase Test Lab (Free Tier)

> **Official docs:** https://firebase.google.com/docs/test-lab

```bash
# Run Maestro on Firebase Test Lab
gcloud firebase test android run \
  --type instrumentation \
  --app app-release.apk \
  --device model=Pixel6,version=33
```

### When to Use Device Farms

| Scenario | Use |
|----------|-----|
| Local development | Simulator/emulator (free, fast) |
| CI pipeline (basic) | Emulator on GitHub Actions |
| Pre-release testing | BrowserStack / Sauce Labs (real devices) |
| Coverage across many devices | Device farm (20+ device matrix) |

---

## CI Pipeline for Mobile Tests

### GitHub Actions + Maestro

```yaml
name: Mobile E2E Tests

on: [push, pull_request]

jobs:
  android-e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Maestro
        run: curl -Ls "https://get.maestro.mobile.dev" | bash

      - name: Setup Android Emulator
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          script: |
            maestro test flows/ --format junit --output results.xml

      - name: Upload results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: maestro-results
          path: results.xml
```

### GitHub Actions + Appium

```yaml
name: Appium Tests

on: [push]

jobs:
  appium-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci

      - name: Start Appium
        run: |
          npm install -g appium
          appium driver install uiautomator2
          appium &

      - name: Setup Android Emulator
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 34
          script: npx wdio run wdio.conf.js

      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: appium-results
          path: reports/
```

---

## What to Learn (Priority Order)

1. **Maestro** (start here — productive in 30 minutes)
2. **Appium + WebDriverIO** (job readiness — most postings require it)
3. **BrowserStack/Sauce Labs** (cloud device testing — for CI)
4. **Detox** (only if you join a React Native team)

---

## Practice Exercises

1. Install Maestro and write 3 flows against a demo app:
   - Download: https://maestro.mobile.dev/getting-started/installing-maestro
   - Use the Maestro sample app or any public app

2. Set up Appium + WebDriverIO with an Android emulator:
   - Write a login test with Page Object Model
   - Run it from the command line

3. Run Maestro tests in GitHub Actions with the Android emulator action

---

## Summary

- **Appium** = industry standard (WebDriver protocol, cross-platform, job requirement)
- **Maestro** = modern alternative (YAML, fast, stable, growing adoption)
- **Device farms** (BrowserStack, Sauce Labs) = real device testing at scale
- Use **accessibility IDs** as locators (stable across platforms)
- **Page Object Model** works the same as Playwright (separation of concerns)
- CI: GitHub Actions + Android emulator + Maestro/Appium
- Learn both Appium (for interviews) and Maestro (for productivity)

---

**Back to:** [14.12 Project: Full Test Suite](14-12-Project-Full-Test-Suite)
