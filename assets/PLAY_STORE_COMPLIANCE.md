# Play Store Compliance

Records of Google Play Store compliance checks, app signing verification, and policy reviews for FitForge (`com.acdac.fitforgemobile`).

---

## Android Developer Verification — April 2026

| Item | Detail |
|------|--------|
| Verification trigger | Automatic registration by Google Play App Signing |
| App signing key | Verified — fingerprint on record |
| CI debug APK | Not distributed publicly — no additional keys to register |
| Policy compliance | No issues — app requests no location or contacts permissions |
| September 2026 deadline | Fully met, no further action required |

---

## Trader Status Declaration — November 2026

| Item | Detail |
|------|--------|
| Declared | 6 November 2026, Play Console → Account details → About you |
| Status | Non-trader |
| Basis | Free app with no billing or ads; closed testing targets Australia only; no production access |
| Google deadline | 1 February 2027 — met |
| Review trigger | Update the declaration before monetising, or if status changes. Reassess before launching in the EEA or UK |

---

## App Quality: Code Optimisation and Memory — 15 February 2027

Google requires at least 25% optimisation, obfuscation and shrinking for apps with more than 10 MB of DEX code. **Enforcement starts 15 February 2027** (Google Play email, 10 December 2026): reduced visibility, update limits or paused installs. The same email adds **P90 memory limits** (anonymous RSS + swap, including bitmaps), read in Play Console → Android vitals. See [Play Console Help](https://support.google.com/googleplay/android-developer/answer/17492799).

| Item | Detail |
|------|--------|
| Status | **R8 on since bundle 19; not yet confirmed as met.** Play rates DEX optimisation "High" and obfuscation 93%, but shows "-" for optimisation and shrinking |
| Current bundle | 20, built locally, closed testing since 30 December 2026. The figures below are bundle 19's (12 December 2026) |
| DEX size | 15.1 MB uncompressed (bundle 18: 50.08 MB) — still above the 10 MB floor, so the rule applies |
| Install size | 31.1 MB for new installs (−12.3 MB vs bundle 18), download 17 s (−7 s) |
| Permissions | 34 (bundle 18: 35); none restricted by the 29 October 2026 policy announcement. Target SDK 36 |
| Devices | 3 required features (was 4): 4 tablets newly supported, none lost. Supports 16 KB memory pages |
| P90 memory | Not measured: no vitals data on 12 December 2026 (internal testing, no installs) |
| Next | Expo SDK upgrade (brings AGP 9), early February 2027, before enforcement starts |

**Reading (inferred):** the "High" rating and 93% obfuscation suggest the rule is met. The blank figures look like reporting the current Android Gradle Plugin (8.x, tied to Expo SDK 54) doesn't provide: Play's R8 configuration row says "Upgrade to AGP version 9.0 to get the best performance". To confirm: the "?" help on those rows, or bundle 18's page for comparison.

### Record: R8 enabled, 12 December 2026 (PR #47)

Bundle 18 (uploaded 28 June 2026, checked 6 November 2026) was not compliant: R8 off, because the Expo 54 template defaults `android.enableMinifyInReleaseBuilds` to false.

Enabled through `expo-build-properties` with `enableMinifyInReleaseBuilds` and `enableShrinkResourcesInReleaseBuilds`. Tested on an S20 FE (SM-G780G) with a local preview APK: launch and onboarding, workout and animations, QR import (FF2 code), notifications and audio all pass. Fixes found on the way:

- R8 failed the build on missing classes: `expo-notifications` 55 and `expo-asset` 56 were SDK 55/56 packages on SDK 54. Aligned with `npx expo install` (0.32.17, 12.0.14; `babel-preset-expo` 54).
- Scheduling failed at runtime with `NotSerializableException: org.json.JSONObject`: R8 removed the Serializable hooks expo-notifications uses. Keep rule added in `extraProguardRules`.
- After the alignment, reminders posted to Expo's fallback channel: 0.32 reads `channelId` from the trigger. Set in trigger and content.
