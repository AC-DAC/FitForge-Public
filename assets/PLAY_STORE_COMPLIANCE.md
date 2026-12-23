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
| Checked | 6 November 2026, bundle 18 (uploaded 28 June 2026) |
| DEX size | 50.08 MB across 5 files — above the 10 MB floor |
| R8 | Off in bundle 18 (on since bundle 19, below). Bundle metadata shows D8 only, with no mapping file. The Expo 54 template defaults `android.enableMinifyInReleaseBuilds` to false |
| Status | Bundle 18 not compliant. **Bundle 19 (R8): DEX optimisation "High"** (12 December 2026). P90 memory not yet measured |
| Restricted permissions | None from the 29 October 2026 policy announcement. Bundle 18 declares 35 permissions; target SDK 36 |

**Fix plan:**
1. Add `expo-build-properties` and enable minification in `app.config.js` (confirm the option name against the Expo 54 docs).
2. Add keep rules if any library breaks.
3. Build a release and test on a device: Reanimated, camera, notifications, audio.
4. Upload to internal testing and read the optimisation percentages in Play Console.

**R8 enabled — 12 December 2026 (PR #47):** `expo-build-properties` ~1.0.10 with `enableMinifyInReleaseBuilds` and `enableShrinkResourcesInReleaseBuilds` (option names from the installed plugin's types). **Device test, S20 FE (SM-G780G), 12 December 2026, local preview APK:** DEX 50.08 MB (bundle 18) → 15.13 MB in 3 files (−70%; APK vs bundle, so approximate; Play Console gives the official figure). Launch and onboarding, workout and animations, QR import (FF2 code), notifications and audio all pass. Fixes found on the way:
- R8 failed the build on missing classes: `expo-notifications` 55 and `expo-asset` 56 were SDK 55/56 packages on SDK 54. Aligned with `npx expo install` (0.32.17, 12.0.14; `babel-preset-expo` 54).
- Scheduling failed at runtime with `NotSerializableException: org.json.JSONObject`: R8 removed the Serializable hooks expo-notifications uses. Keep rule added in `extraProguardRules`.
- After the alignment, reminders posted to Expo's fallback channel: 0.32 reads `channelId` from the trigger. Set in trigger and content.

**Play Console, bundle 19 (built locally, internal testing, released 12 December 2026 22:01):** DEX code optimisation **High**; obfuscation 93%; optimisation and shrinking percentages "-" (not reported); R8 configuration "-" with "Upgrade to AGP version 9.0 to get the best performance"; total uncompressed DEX 15.1 MB. Size for new installs 31.1 MB (−12.3 MB vs bundle 18), download 17 s (−7 s). 34 permissions (bundle 18: 35), 3 required features (was 4; 4 tablets newly supported, none lost). Memory page size: supports 16 KB.

Reading (inferred): the "High" rating and 93% obfuscation suggest the rule is met; the blank optimisation and shrinking figures look like reporting the current Android Gradle Plugin (8.x, tied to Expo SDK 54) doesn't provide, not a failure. To confirm: the "?" help on those rows, or bundle 18's page for comparison. AGP 9 comes with an Expo SDK upgrade, not separately.

P90 memory: no vitals data yet (internal testing, no installs).

Known before the change (`expo-doctor`, 12 December 2026): `expo-notifications` 55.x on SDK 54 (expected ~0.32), `babel-preset-expo` 13 (expected ~54), duplicate `expo-asset`/`expo-constants`, `yarn` as a dependency. If notifications fail in testing, check this mismatch before adding R8 keep rules.

