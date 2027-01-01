# FitForge (Public)

A personal workout tracking app for Android, built with React Native and Expo.

FitForge was born out of a simple frustration — keeping track of workout programs across pen and paper, notes apps, and spreadsheets was messy and unreliable. FitForge is a focused, privacy-first alternative: no ads, no account required, all data stays on your device.

Currently in closed testing on the Google Play Store.

---

## Become a Tester:
1) Sign up on this Google Form: https://docs.google.com/forms/d/e/1FAIpQLSd_p-KJLYu-1epsBpEU0PpgoCVXB74wv0tWOJTQ4OygKZBhTQ/viewform?usp=send_form
2) I’ll add you to the Closed Testing list.
3) You’ll get access to FitForge via the Google Play Store.

Note: You’ll need a Gmail account to participate. Your email will only be used for app access!

Thanks for supporting a hobby project! 😄

---

## Screenshots 

| Home | Workout Session | Finish Screen |
|------|----------------|---------------|
| ![Home](assets/screenshots/fitforge-phone-screenshots-01.png) | ![Session](assets/screenshots/fitforge-phone-screenshots-02.png) | ![Finish](assets/screenshots/fitforge-phone-screenshots-03.png) |

| Pre-made Workouts | Stats & Calendar | Insights |
|-------------------|-----------------|---------|
| ![Premade](assets/screenshots/fitforge-phone-screenshots-04.png) | ![Stats](assets/screenshots/fitforge-phone-screenshots-05.png) | ![Insights](assets/screenshots/fitforge-phone-screenshots-06.png) |

---

## Features

**Workout Management**
- Create custom workout programs with exercises, sets, reps, weight, and rest timers
- Organise workouts into folders
- Every edit keeps the version before it (the last 20), to look up and restore
- Pre-made workouts included for quick starts

**Active Session**
- Guided workout session mode — one exercise at a time, set tracking
- Timed exercise support with configurable break times
- Skip exercise, quit session options

**Notes & Sharing**
- Attach personal notes, reference links, and an image gallery to any workout
- Share workouts via QR code

**Stats & Insights**
- Calendar view (week, month, year, all-time)
- Stats summary — total activities, workout vs sport breakdown, did-not-finish tracking
- Insights — preferred exercises ranked by frequency, preferred days and times
- Logs both gym workouts and sports/physical activities

**Reminders**
- Configurable workout reminders with day-of-week and time selection
- Says when Android may deliver them late, and opens the setting that fixes it

**Privacy**
- No ads
- No account or sign-in required
- All data stored locally on device
- Back up to a file and restore it on another phone, note photos included

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React Native (Expo) |
| Build | EAS Build, local (`--local`) for test APKs and release AABs; the cloud tag pipeline is a fallback^ |
| Distribution | Google Play Store (Android only) |
| CI/CD | GitHub Actions: PR checks (Jest + bundle check). Releases are built locally and uploaded to the internal track by hand; the tag → EAS cloud build → internal track workflow is kept as a fallback |
| Git hooks | Lefthook (shared baseline) — gitleaks secret scanning, private-terms check, secret-file block, build number auto-increment; ESLint; full-history gitleaks scan before push |
| Testing | Jest — unit tests for the logic in `src/utils`, screen tests for what gets stored, and one that opens the real navigation |
| i18n | Custom i18n — en-AU, en-GB, en-US |
| Design | Custom design system inspired by Material Design |

^FitForge started with iOS in mind. Once the Apple Developer Program cost ruled out iOS distribution, I dropped to Android-only and EAS became the obvious choice — purpose-built for Expo, handles Play Store submission. Builds started in its cloud and moved to the Mac in December 2026: faster, and no build quota spent.

---

## CI/CD Pipeline

**Pull requests** — `.github/workflows/ci.yml` runs on every PR (including Dependabot's) and push to `main`: ESLint (real mistakes, controls TalkBack can't name, pop-ups Android's back button can't close), Jest unit tests, then `expo export --platform android`, which bundles the app the way a release build does, so an update that breaks the bundle fails before release.

**Releases** — `.github/workflows/android-release.yml`. The fallback route; releases are normally built locally and uploaded by hand. Three-job chain on version tag push (`v*`):

```
test → build → submit
```

- **test** — runs Jest unit test suite
- **build** — EAS Build cloud build targeting production profile, produces `.aab` artifact
- **submit** — submits to Play Store internal track via EAS Submit using Google Service Account (least-privilege permissions)

Actions pinned to immutable commit SHAs. `permissions: contents: read` set at workflow level. Secret scanning via `gitleaks` in CI on every push and PR, on every commit (Lefthook pre-commit) and across the full history before every push; the hooks come from the shared [repo-baseline](https://github.com/AC-DAC/repo-baseline).

---

## Dependency Security

Defined in `.github/workflows/security-audit.yml` — runs on every pull request, weekly (Monday cron), and on demand.

- **Audit gate** — `scripts/audit-with-allowlist.js` runs `npm audit` and fails on any high/critical advisory not in its allowlist
- **Allowlist** — only for advisories with no usable fix yet; each entry records why it's tolerable and a review-by date. Entries that stop appearing in the audit are flagged as stale so they get removed
- **Fix before allowlist** — when a patched release exists, transitive dependencies are pinned via `overrides` in `package.json` rather than allowlisted
- **Dependabot** — weekly npm and GitHub Actions updates; Expo/React Native packages are excluded and upgraded together with the Expo SDK

Kept separate from the release workflow on purpose: a newly published third-party advisory should flag a PR, not block a tagged release.

---

## Project Structure

```
├── .github/workflows/     # GitHub Actions: PR checks, secret scan, security audit, release pipeline
├── assets/                # App icons, splash screen, sounds
├── scripts/               # Build number auto-increment, npm audit allowlist gate
├── src/
│   ├── components/        # Shared UI components
│   │   └── design-system/ # Button, Typography, TimeField, DonutChart, etc.
│   ├── constants/         # App constants, version
│   ├── context/           # React context (ThemeContext)
│   ├── hooks/             # Custom hooks
│   ├── i18n/              # Internationalisation (en-AU, en-GB, en-US)
│   ├── navigation/        # React Navigation root navigator, and its test
│   ├── screens/           # App screens
│   │   └── __tests__/     # Screen tests
│   ├── theme/             # Colors, typography, spacing, shape
│   └── utils/
│       └── __tests__/     # Jest unit tests
├── App.js                 # Entry point
├── app.config.js          # Expo config
├── eas.json               # EAS Build profiles
├── lefthook.yml           # Git hooks config
├── PLAY_STORE_COMPLIANCE.md    # Play policy checks
└── FITFORGE_PRIVACY_POLICY.md  # Also published from ac-dac.github.io
```

---

## Testing

```bash
npm test
```

Jest unit tests in `src/utils/__tests__/`: storage, workout data, share codes, dates, note photos, translations, reminder scheduling and unit conversion. `src/screens/__tests__/` renders whole screens with the phone parts replaced, and `src/navigation/__tests__/` opens the real navigator.

---

## Status

| Item | Status |
|------|--------|
| Android build | ✅ Stable |
| Play Store | 🟡 Closed testing |
| iOS | Tested and working — not released (Apple Developer Program fee not justified for a hobby app) |
| Play Store compliance | ✅ Current requirements met · ✅ February 2027 code-optimisation rule met: 80%, 25% needed · 🟡 P90 memory not yet measured — see [PLAY_STORE_COMPLIANCE.md](assets/PLAY_STORE_COMPLIANCE.md) |

---

*Built by Alex Chuc*
