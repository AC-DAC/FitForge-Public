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

## App Quality: Code Optimisation — February 2027

Google requires at least 25% optimisation, obfuscation and shrinking for apps with more than 10 MB of DEX code, from February 2027 (exact day not published). Failing can reduce visibility and publishing capabilities. See [Play Console Help](https://support.google.com/googleplay/android-developer/answer/17492799).

| Item | Detail |
|------|--------|
| Checked | 6 November 2026, bundle 18 (uploaded 28 June 2026) |
| DEX size | 50.08 MB across 5 files — above the 10 MB floor |
| R8 | Off. Bundle metadata shows D8 only, with no mapping file. The Expo 54 template defaults `android.enableMinifyInReleaseBuilds` to false |
| Status | Not compliant as built. Fix deferred |
| Restricted permissions | None from the 29 October 2026 policy announcement. Bundle 18 declares 35 permissions; target SDK 36 |

**Fix plan:**
1. Add `expo-build-properties` and enable minification in `app.config.js` (confirm the option name against the Expo 54 docs).
2. Add keep rules if any library breaks.
3. Build a release and test on a device: Reanimated, camera, notifications, audio.
4. Upload to internal testing and read the optimisation percentages in Play Console.
