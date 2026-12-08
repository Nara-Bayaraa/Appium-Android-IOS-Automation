# Appium Android + iOS Automation (Swag Labs Mobile)

[![Mobile Automation Tests](https://github.com/Nara-Bayaraa/Appium-Android-IOS-Automation/actions/workflows/mobile-ci.yml/badge.svg)](https://github.com/Nara-Bayaraa/Appium-Android-IOS-Automation/actions/workflows/mobile-ci.yml)

Appium and WebdriverIO test suite for the Swag Labs B2C e-commerce mobile app, on Android and iOS.
Every push and pull request runs the tests on a real Android emulator in GitHub Actions.

---

## At a glance

| | |
|---|---|
| App under test | Sauce Labs Swag Labs mobile app 2.7.1 |
| Platforms | Android 11 (API 30, Pixel 2 emulator), iOS simulator |
| Stack | Appium 3, WebdriverIO 9, Mocha, JavaScript, Node 22 |
| Drivers | UiAutomator2 (Android), XCUITest (iOS) |
| Pattern | Page Object Model |
| Locators | Accessibility IDs (`~test-Username`) |
| CI | GitHub Actions + Android emulator |
| CI run time | About 3 minutes, including emulator boot |

---

## What's covered

| Area | Test | Tag | Platforms |
|------|------|-----|-----------|
| Login | Valid user logs in and lands on Products | `@smoke` | Android (CI + local), iOS (local) |

Coverage is growing. See the roadmap below.

---

## Engineering decisions

**Tests run on a real Android emulator in CI, not only on my laptop.**
The workflow enables KVM hardware acceleration and boots an API 30 emulator with `reactivecircus/android-emulator-runner`. A green badge means the app was installed and the login flow actually ran.

**The app file is not stored in git.**
APK and `.app` files are ignored. CI downloads the pinned Swag Labs 2.7.1 APK from the Sauce Labs release, so the repo stays small and every run tests the same build.

**One shared config, small platform overrides.**
`wdio.shared.conf.js` holds the runner, timeouts, reporter and Appium service. `wdio.android.conf.js` and `wdio.ios.conf.js` only set capabilities, so a change to timeouts or reporting happens in one place.

**Accessibility ID locators.**
The app exposes the same `test-` accessibility IDs on Android and iOS, so one page object works on both platforms. No XPath.

**CI tuned for slow emulators.**
UiAutomator2 server install and ADB timeouts are raised to 120 seconds, and the driver version is pinned to match `package.json`. This removed timeouts that only happen on CI runners.

---

## Project structure

```text
├── .github/workflows/mobile-ci.yml   # CI: emulator, APK download, test run
├── config/
│   ├── wdio.shared.conf.js           # Runner, timeouts, reporter, Appium service
│   ├── wdio.android.conf.js          # Android capabilities
│   └── wdio.ios.conf.js              # iOS capabilities
└── src/
    ├── apps/                         # Local app files (git-ignored)
    ├── pages/                        # Page objects
    └── tests/                        # Test specs
```

---

## Run locally

```bash
npm install
```

Put the Swag Labs app from the [Sauce Labs 2.7.1 release](https://github.com/saucelabs/sample-app-mobile/releases/tag/2.7.1) in `src/apps/`:

- Android: save the APK as `src/apps/SauceLabs.apk`
- iOS: unzip the simulator build into `src/apps/`

Start an Android emulator or iOS simulator, then run:

```bash
npm run test:android    # full Android suite
npm run test:smoke      # @smoke tests only, Android
npm run test:ios        # full iOS suite
```

For iOS, set `appium:udid` in `config/wdio.ios.conf.js` to your simulator's ID.

---

## CI/CD

| Trigger | What runs |
|---------|-----------|
| Push to master | Full Android suite |
| Pull request to master | Full Android suite |
| Manual (Run workflow) | Full Android suite |

---

## Roadmap

- Login negative cases: locked-out user, wrong password, empty fields
- Add to cart, cart and checkout flows
- Test data file for users and products
- iOS run in CI on a macOS runner

---

## Related project

The same Swag Labs app, tested on the web: [Swag-Labs-E2E-Automation-Cypress](https://github.com/Nara-Bayaraa/Swag-Labs-E2E-Automation-Cypress)

---

## Author

Nara Bayaraa, QA Automation Engineer, Chicago, IL

- GitHub: https://github.com/Nara-Bayaraa
- LinkedIn: https://linkedin.com/in/Nara-Bayaraa
- Email: nara.byra@gmail.com