# SkoolHub — Stage 16 Engineer Handoff

**Feature:** Android Device Validation & APK Release Preparation  
**Baseline:** User-uploaded cumulative Stage 15 codebase  
**Delivery type:** Complete cumulative source ZIP + engineer handoff  
**Release status:** CI and local build-preparation source added; no CI execution, APK build, physical-device validation or Play certification claimed.

## 1. Stage 16 summary

Stage 16 prepares SkoolHub for repeatable web and Android validation. It does not add another user-facing StudyHub feature and does not claim a physical-device test has been run.

### Added

- `.github/workflows/skoolhub-quality-gates.yml` — web quality and Android build jobs.
- `scripts/android-release-preflight.sh` — local JDK/Gradle/SDK/origin validation and Android build runner.
- `docs/Stage16_Android_Device_Validation_and_Release_Preparation.md` — physical-device matrix and release gates.
- `SkoolHub_Stage16_Engineer_Handoff.md` — this handoff.

### Modified

- `package.json` — added `typecheck: tsc --noEmit`.
- `android/README.md` — added Stage 16 CI/preflight/release notes.
- `roadmap.md` — recorded Stage 16 deliverables and outstanding release work.

No existing application feature was removed.

## 2. Toolchain compatibility

The repository already pins Android Gradle Plugin 9.4.0, Gradle 9.6.0, SDK Platform 37, Build Tools 37.0.0 and Java 17. These are consistent with the official Android AGP 9.4.0 compatibility requirements. The web CI uses Bun 1.5.0 and `bun ci` to enforce the committed `bun.lock`.

References:
- https://developer.android.com/build/releases/agp-9-4-0-release-notes
- https://developer.android.com/build/releases/about-agp
- https://bun.sh/docs/pm/lockfile
- https://bun.sh/docs/pm/cli/install

## 3. Files changed

### New files

1. `.github/workflows/skoolhub-quality-gates.yml`
2. `scripts/android-release-preflight.sh`
3. `docs/Stage16_Android_Device_Validation_and_Release_Preparation.md`
4. `SkoolHub_Stage16_Engineer_Handoff.md`

### Modified files

1. `package.json`
2. `android/README.md`
3. `roadmap.md`

Expected delta from Stage 15: four additions, four modifications, zero removals.

## 4. How to run

### CI

Push the project to a GitHub repository and enable Actions. The workflow runs automatically on push and pull request, or can be started through `workflow_dispatch`.

The web job performs:

```bash
bun ci
bun run test
bun run lint
bun run typecheck
bun run build
```

The Android job installs JDK 17, Android Platform 37 and Build Tools 37.0.0, provisions Gradle 9.6.0, then runs:

```bash
gradle --no-daemon --stacktrace \
  :app:test \
  :app:lint \
  :app:assembleDebug \
  :app:assembleRelease
```

CI writes `https://ci.invalid` into its temporary Android local configuration. This placeholder is for compilation only and is not a usable deployment origin. CI does not sign or publish a production APK.

### Local Android build

1. Install JDK 17, Gradle 9.6.0, Android SDK Platform 37 and Build Tools 37.0.0.
2. Copy `android/local.properties.example` to `android/local.properties`.
3. Set `sdk.dir` and the exact real HTTPS `skoolhubWebOrigin`.
4. Run:

```bash
scripts/android-release-preflight.sh --check-only
scripts/android-release-preflight.sh
```

The preflight validates environment configuration and then runs Android unit tests, lint, debug APK assembly and unsigned release APK assembly. It verifies the expected output files.

## 5. Signing and production boundary

The source project has no production keystore or signing configuration. The local script does not sign builds. `assembleDebug` is for development; `assembleRelease` is expected to produce an unsigned release APK. Production signing must be performed by protected CI secrets or a managed signing service. Never commit a keystore or its credentials.

No APK is included in this source delivery because the Android SDK and Gradle are not installed in the build environment.

## 6. Physical device matrix

Use the full matrix in `docs/Stage16_Android_Device_Validation_and_Release_Preparation.md`. At minimum test API 33, 34 and 35 on Pixel/Samsung/Xiaomi or Redmi families, plus supported API 36 and 37 devices when available. Record physical-device evidence and retest failures; emulator results alone are insufficient.

The full checklist includes MediaProjection permissions, notification controls, overlays, app lifecycle, keyboard, rotation, WebView reload, SHB1 transfers, stale-frame protection, AI answer/follow-up, cancellation, network loss, file picker and screenshot cache privacy.

## 7. Verification actually completed in this delivery

The Stage 15 archive passed ZIP integrity validation before extraction. Stage 16 source files were added to the extracted cumulative project. Local static checks are reported in the delivery summary and must not be confused with the GitHub CI workflow executing.

Not completed here:

- GitHub Actions run.
- Bun dependency install, official Vitest, ESLint, complete TypeScript project check or Vite production build.
- Android SDK install, Gradle configuration, Android official tests/lint or APK assembly.
- Physical Android testing on Pixel, Samsung, Xiaomi or Redmi.
- Signed-in real AI and provider-fallback testing.
- Production signing, privacy/security sign-off or Google Play approval.

## 8. Next engineer actions

1. Commit the Stage 16 files and push to the team's GitHub repository.
2. Run the workflow and fix every web/Android failure; do not bypass failing jobs to create a release label.
3. Configure a real staging origin and run the local preflight on a trusted Android build machine.
4. Complete API/OEM device matrix and attach screenshots/logs for all failures and retests.
5. Complete privacy/security review, Play foreground-service eligibility review, protected signing and release approval.

**Stage 16 is a release-preparation source delivery, not an APK-ready or production-certified release.**
