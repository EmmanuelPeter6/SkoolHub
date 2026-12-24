# SkoolHub — Stage 15 Engineer Handoff

**Feature:** StudyHub Android End-to-End Integration & Reliability  
**Baseline:** User-uploaded complete Stage 14 cumulative codebase  
**Source baseline archive:** `SkoolHub_Main_Codebase_StudyHub_Floating_AI_Study_Companion_Stage14.zip`  
**Delivery type:** Complete cumulative source ZIP + engineer handoff  
**Release status:** Reliability hardening source implementation; not APK-built, physical-device tested or release-certified.

## 1. What changed

Stage 15 hardens the Android/WebView screenshot transfer boundary and addresses a frame-replacement race. It adds:

- A version-negotiated, request-correlated `SHB1` binary capture envelope.
- Backward compatibility with Stage 14 raw-JPEG transfers in both directions.
- A single-in-flight guard for screenshot transfers, preventing legacy raw binary bodies from being cross-wired.
- An atomic timestamp + byte snapshot in `ScreenCaptureStore`.
- Expected capture timestamp checks for manual screenshot import and floating AI frame import.
- Timestamp-bound acknowledgements from manual import, web clear and floating-overlay clear, so an old UI frame cannot delete a newer cached capture.
- Explicit retry errors when the frame changed before transfer.
- Frontend regression tests and Android local JVM tests.

No existing project feature or module is intentionally removed.

## 2. Why the changes matter

### Screenshot replacement race

Before Stage 15, the web client could ask for the current capture status, then request the latest frame separately. If another screenshot replaced the cached frame between those operations, the new pixels could be imported with the old timestamp. Floating follow-up history could then be associated with a different screenshot than intended.

Stage 15 now sends the timestamp observed from `get_capture_status` or the incoming floating request with `consume_latest_capture`. `ScreenCaptureStore.readLatestFrameSnapshot` validates that timestamp and reads the file bytes under its synchronized lock. A mismatch fails closed with a retry message.

### Binary response correlation

Stage 14 sends a small JSON acknowledgement and then a raw JPEG `ArrayBuffer`. The raw binary message has no request ID, so a delayed or overlapping response is difficult to correlate. Stage 15 adds an optional envelope with a request ID in the payload itself.

## 3. Binary protocol v1

The web client sends `negotiate_binary_transfer` with `maxVersion: 1`. The native host enables v1 for the loaded page and replies with `transferVersion: 1`. The protocol resets to legacy mode on each WebView page load and must be negotiated again.

The `SHB1` envelope is:

| Offset | Length | Value |
|---:|---:|---|
| 0 | 4 bytes | ASCII `SHB1` magic |
| 4 | 2 bytes | Unsigned big-endian request-ID byte length |
| 6 | 8–100 bytes | Request ID, ASCII `[A-Za-z0-9-]` |
| 6 + ID length | 1–2,100,000 bytes | JPEG payload |

The text acknowledgement includes `payloadType: "binary"`, `mimeType: "image/jpeg"`, `capturedAt`, and `transferVersion`. The payload is independently validated by the frontend decoder. The native encoder refuses malformed IDs, empty images and images above the existing 2.1 MB frame limit.

## 4. Compatibility matrix

| Web client | Native Android host | Expected behaviour |
|---|---|---|
| Stage 15 | Stage 15 | Negotiated v1 envelope and request-ID correlation |
| Stage 14 | Stage 15 | No negotiation; native sends legacy raw JPEG |
| Stage 15 | Stage 14 | Unknown negotiation command falls back to legacy raw JPEG |
| Stage 14 | Stage 14 | Existing raw JPEG behaviour |

The frontend enforces one screenshot binary transfer at a time. That guard is intentional: older Stage 14 raw ArrayBuffers do not carry a request ID. A second screenshot import is rejected while one transfer is pending. If a legacy raw transfer times out before its body arrives, the bridge quarantines another raw screenshot import until the WebView bridge is recreated; otherwise a delayed old body could be mistaken for a newer request. Versioned v1 transfers are self-correlating and do not need this quarantine.

**Compatibility limitation:** Stage 15's timestamp-protected read and acknowledgement require the Stage 15 Android host. A Stage 14 native host ignores the new `capturedAt` command extras and retains its earlier unconditional acknowledgement semantics. The Stage 15 web client still supports Stage 14 raw-JPEG transfer so mixed versions do not break the image transport, but the full timestamp invariant is available only when both sides are Stage 15 or newer.


## 5. Files changed

### Modified

- `android/app/src/main/java/com/skoolhub/studyhub/MainActivity.kt`
- `android/app/src/main/java/com/skoolhub/studyhub/capture/ScreenCaptureStore.kt`
- `android/app/src/main/java/com/skoolhub/studyhub/capture/FloatingCompanionService.kt`
- `android/README.md`
- `roadmap.md`
- `src/features/studyhub/android-screen-bridge.ts`
- `src/features/studyhub/android-screen-bridge.test.ts`
- `src/features/studyhub/ScreenStudyCompanion.tsx`

### Added

- `android/app/src/main/java/com/skoolhub/studyhub/capture/CaptureTransferEnvelope.kt`
- `android/app/src/main/java/com/skoolhub/studyhub/capture/CaptureFrameTimestampPolicy.kt`
- `android/app/src/test/java/com/skoolhub/studyhub/capture/CaptureTransferEnvelopeTest.kt`
- `docs/StudyHub_Android_Reliability_Stage15.md`
- `SkoolHub_Stage15_Engineer_Handoff.md`

The archive root remains `SkoolHub latest15/` for compatibility with the supplied project layout. The supplied Stage 14 archive contained 320 files; all 320 remain present. Stage 15 modifies eight existing files, adds five files, removes none and contains 325 files total.

## 6. Automated coverage added

### Frontend regression tests

The bridge test file contains 18 test cases in total (including the Stage 14 baseline tests and Stage 15 additions). Stage 15 adds coverage for the following paths:

- Parse a valid v1 envelope and return only the JPEG bytes.
- Reject malformed headers, invalid request IDs and oversized payloads.
- Correlate a versioned response with the ID embedded in the binary payload.
- Preserve Stage 14 raw JPEG compatibility.
- Reject a second transfer while a binary import is already pending.
- Quarantine legacy raw transport after an unidentified timeout; allow a safe retry after a bridge replacement/reload.
- Exercise both successful v1 negotiation and Stage 14 unknown-command fallback.

### Android local JVM tests

- Validate `SHB1` magic, two-byte length, request ID and unmodified JPEG bytes.
- Reject invalid IDs.
- Reject empty and oversized frame payloads.
- Verify exact timestamp matching and legacy no-timestamp compatibility for the shared frame policy.

These tests have been added as source. Do not report them as officially executed until `bun run test` (or the organisation-approved equivalent) and `./gradlew :app:test` are run in the configured build environment.

## 7. Engineer setup

### Android

1. Use JDK 17, Android SDK Platform 37 and a trusted Gradle 9.6.0 installation.
2. Generate the official Gradle wrapper with the trusted installation. Verify the wrapper scripts and JAR; do not download or insert an unverified wrapper JAR.
3. Create the uncommitted `android/local.properties` file with the actual SDK location and exact HTTPS origin:
   ```properties
   sdk.dir=/absolute/path/to/Android/Sdk
   skoolhubWebOrigin=https://your-real-skoolhub-domain.example
   ```
4. Run:
   ```bash
   ./gradlew :app:test :app:assembleDebug :app:lint
   ```
5. Resolve Android/Kotlin compilation, resource, manifest and lint issues before device distribution.

### Web

The project contains `bun.lock`. Install dependencies using the project's supported Bun version and committed lockfile, then run the official test, lint, full TypeScript and production build commands. The package scripts include `test`, `lint` and `build`; confirm the organisation's approved runtime and CI configuration before running them.

## 8. Mandatory E2E acceptance plan

Test at minimum on Android 13, 14, 15 and the newest supported API across Pixel, Samsung and Xiaomi/Redmi devices.

1. Start MediaProjection and capture a frame from another app.
2. Confirm the screen frame is cached privately and its timestamp is non-zero.
3. Trigger manual import and verify the exact same timestamp is passed to `consume_latest_capture`.
4. Replace the frame after reading status but before the transfer; confirm the earlier timestamp is rejected and the newer pixels are not mislabelled.
5. Complete a normal v1 transfer; verify the envelope request ID and returned JPEG bytes.
6. Test the Stage 14 raw fallback with a host/client pair that does not negotiate v1.
7. Trigger a second screenshot import while the first transfer is pending; verify the second is rejected without changing the first response.
8. Reload/navigate the WebView before, during and after negotiation; verify the protocol resets and is re-negotiated for the new page.
9. Stop MediaProjection, revoke permissions, rotate/resize, background/foreground, recreate Activity/process and check recovery messaging.
10. Replace the cached frame after the original image is transferred but before its acknowledgement; confirm the older acknowledgement does not delete the newer frame. Repeat using the web Clear screenshot action and the floating-panel Clear frame action.
11. Test legacy raw-transfer timeout quarantine and verify the delayed old raw binary cannot be assigned to a later import. Confirm WebView reload safely resets the transport.
12. Test floating capture, AI answer, same-frame follow-up, replacement frame, cancel, 65/75-second timeout path, session expiry and network loss.
13. Verify no stale or mismatched frame can enter the AI request and that screenshot data remains out of shared storage.
14. Complete actual signed-in multimodal AI/provider-fallback testing, privacy/security review and Google Play `specialUse` foreground-service review.

## 9. Verification boundary

The uploaded Stage 14 archive passed ZIP integrity validation and was extracted as the modification baseline. Stage 15 changes are source-level additions. The following focused checks were run in this environment:

- Strict TypeScript check passed for `android-screen-bridge.ts` and its test file using a temporary minimal Vitest type declaration (not the official Vitest runner).
- TypeScript/TSX syntax scan: 215 files, zero transpile diagnostics.
- Focused custom bridge runtime checks: 12/12 passed, covering valid/malformed envelopes, protocol negotiation/fallback, Stage 14 raw transfer, request correlation, concurrency gating and timeout quarantine.
- The Android local test source (five test methods) was compiled and invoked through a lightweight JUnit-compatible harness: 5/5 passed. This is not an official Gradle/JUnit execution.
- Pure Kotlin helper smoke checks: 7/7 passed.
- Android XML parsing: two files, zero errors.
- CSS parsing: eight files, 2,391 qualified rules, zero parse errors.
- Source contract assertions: host negotiation/envelope, atomic timestamp snapshot, timestamp-aware acknowledgement, frontend negotiation/quarantine and handoff boundary checks passed.

In the current environment, the project dependency directory, Android SDK/`android.jar`, Android Gradle wrapper scripts/JAR and Gradle executable are not present. Therefore the following remain unverified:

- Official Vitest suite and frontend integration tests.
- Full application TypeScript check, ESLint and Vite production build.
- Android Gradle/Kotlin compilation, official Android local JVM test execution and APK generation.
- APK generation, installation and physical-device behaviour.
- Real signed-in WebView AI traffic and provider fallback.
- Google Play policy/release acceptance.

Do not call this APK-ready, production-ready or device-tested. Use the acceptance plan above before release.
