# SkoolHub — Stage 17 Engineer Handoff

**Feature:** Android Device Validation and Release Gates  
**Baseline:** Uploaded cumulative Stage 16 codebase  
**Delivery:** Cumulative project ZIP + APK audit/device report tooling + engineer handoff  
**Release status:** Source-level validation tools delivered; no Android APK build, physical-device test, production signing or Play approval is claimed.

## 1. What Stage 17 adds

Stage 16 prepared CI and local Android builds. Stage 17 adds verification of the actual merged APK manifest after compilation, a privacy-conscious ADB device/install report, regression tests for the validation tooling, and CI retention of the generated APKs and audit reports.

## 2. Files added

1. `scripts/android_release_tools.py` — shared Python parsers and merged-manifest audit rules.
2. `scripts/android-apk-audit.py` — inspects an APK with Android SDK `apkanalyzer`.
3. `scripts/android-device-report.py` — collects device/install metadata and writes a manual test checklist.
4. `scripts/test_android_release_tools.py` — 12 dependency-free Python regression tests.
5. `docs/Stage17_Android_Device_Validation_and_Release_Gates.md` — technical specification and release gates.
6. `SkoolHub_Stage17_Engineer_Handoff.md` — this handoff.

## 3. Existing files modified

- `.github/workflows/skoolhub-quality-gates.yml` — runs validator unit tests, audits debug/unsigned-release APK manifests and retains APKs/audit reports with test/lint reports.
- `scripts/android-release-preflight.sh` — runs the Python regression suite and audits both APKs after Gradle tasks succeed.
- `android/README.md` — documents the audit and device report commands.
- `.gitignore` — excludes Python bytecode and generated local device reports.
- `roadmap.md` — records Stage 17 scope and outstanding work.

No existing feature files were intentionally removed.

## 4. Commands for the engineer

### Run source validator tests

```bash
python3 -m unittest discover -s scripts -p 'test_android_release_tools.py' -v
```

### Audit built APK manifests

```bash
python3 scripts/android-apk-audit.py --apk android/app/build/outputs/apk/debug/app-debug.apk
python3 scripts/android-apk-audit.py --apk android/app/build/outputs/apk/release/app-release-unsigned.apk
```

Android SDK command-line tools must provide `apkanalyzer` on PATH. Audit output can be written using `--json-out PATH`. The audit checks package ID, min/target SDK, permission boundary, backup/cleartext, exported components, launcher activity and both foreground services. It rejects a set of unapproved sensitive permissions. Google Play policy approval is not inferred.

### Collect a physical-device report

```bash
python3 scripts/android-device-report.py
# If several devices are attached:
python3 scripts/android-device-report.py --serial DEVICE_SERIAL
```

Requires an authorized ADB device. Writes `artifacts/android-device-validation/device-report.json` and `device-validation-checklist.md`. It records device and app-install metadata only; it does not collect raw logs, screenshots, screen contents, accounts, auth tokens or ADB serials. The checklist begins **NOT RECORDED**; a human must perform the scenarios.

### Run the complete local preflight

```bash
scripts/android-release-preflight.sh --check-only
scripts/android-release-preflight.sh
```

The full script requires the pinned JDK/Gradle/SDK and a real HTTPS origin, builds the APKs, checks expected paths and audits both merged manifests. It still produces an unsigned release APK; it does not sign the application.

## 5. CI outputs

The Android workflow now uploads debug and unsigned release APKs plus Android test/lint reports and JSON manifest audit results. These are CI validation artifacts only. The unsigned release APK is not distributable as a production app.

## 6. Verification actually completed in this environment

- Stage 16 source archive integrity passed before extraction.
- Python regression suite: **12/12 passed**.
- Valid SkoolHub manifest fixture passed.
- Manifest fixtures with backup enabled, cleartext enabled, unapproved `RECORD_AUDIO`, exported floating service, missing special-use subtype and malformed XML were rejected as expected.
- ADB device list parsing, unauthorized/connected state distinction and package metadata parsing passed.

Not completed here: Android SDK/Gradle execution, APK generation, `apkanalyzer` against a real APK, GitHub Actions execution, physical ADB device connection, Pixel/Samsung/Xiaomi testing, official web Vitest/ESLint/typecheck/build, real AI round-trip test, signing, Play review or release approval.

## 7. Important release boundaries

- A manifest audit is static inspection; it cannot establish runtime behavior.
- ADB metadata is not proof that manual acceptance tests passed.
- `specialUse` manifest metadata does not guarantee Google Play eligibility.
- The CI release APK is unsigned. Never commit keystores or signing passwords.
- The native floating service and MediaProjection workflow must be tested on physical OEM devices, not inferred from emulator or source checks.

## 8. Required next actions

1. Run the Stage 16/17 GitHub workflow against the actual committed dependency lockfile.
2. Run local Android preflight on a trusted JDK 17 / Gradle 9.6.0 / SDK 37 machine with the real staging origin.
3. Confirm the produced debug and unsigned release APKs pass the merged-manifest audit.
4. Install on physical API 33–37 devices across Pixel, Samsung and Xiaomi/Redmi families; complete the generated checklist, attach evidence, file defects and retest fixes.
5. Complete privacy/security review, Google Play `specialUse` policy review, protected release signing and release approval.

**Stage 17 is an improved release-validation source baseline, not a certified or production-ready Android release.**
