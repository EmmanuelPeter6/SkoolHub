# SkoolHub Stage 12 — Engineer Handoff

## Delivery summary

**Feature:** StudyHub Native Android Screen Study Integration  
**Baseline:** Stage 11 cumulative codebase  
**Frontend:** Existing React 19 / TypeScript / TanStack application preserved  
**New native project:** `android/` (Android Studio / Kotlin / WebView host)  
**Current status:** Native implementation and web bridge authored; Android SDK/Gradle compile and physical-device verification remain outstanding.

Stage 12 adds a real Android application module beside the existing web app. It is not a React-only screen and it is not a finished Play Store release. The Android host loads the existing SkoolHub `/studyhub` route and adds a MediaProjection-based cross-app still-capture path.

## 1. Delivered user experience

1. Learner opens SkoolHub in the native Android WebView and signs in.
2. Learner opens a StudyHub notebook → Add sources → Screen companion.
3. Learner presses **Start Android screen session**.
4. On Android 13+, learner grants notification permission. The app then opens Android's system screen-sharing permission flow.
5. Learner approves capture and selects one app window if the system offers that option; otherwise the system may offer full-display sharing.
6. Learner switches to the target learning app.
7. Learner taps **Capture now** in the ongoing SkoolHub notification.
8. Native service compresses one frame and stores only the latest JPEG in app-private cache.
9. Learner returns to StudyHub, imports the image and asks the AI a question.
10. Learner can stop the session from the StudyHub panel or notification.

This does not yet draw a floating AI chat window over other apps. After capture, the learner must return to StudyHub to import the frame and ask the question.

## 2. Files added or modified

### Android project

- `android/settings.gradle.kts` — plugin and dependency repositories, app module.
- `android/build.gradle.kts` — Android Gradle Plugin 9.4.0.
- `android/gradle.properties` — AndroidX and Gradle settings.
- `android/gradle/wrapper/gradle-wrapper.properties` — Gradle 9.6.0 distribution setting.
- `android/app/build.gradle.kts` — application configuration, API levels, build-time trusted web origin, WebKit dependency.
- `android/app/src/main/AndroidManifest.xml` — internet, foreground-service, MediaProjection service type, notifications, app and service declarations.
- `android/app/src/main/java/com/skoolhub/studyhub/MainActivity.kt` — WebView host, secure origin allowlist, JS messaging, permission lifecycle, user-selected content-URI file chooser, import handoff.
- `android/app/src/main/java/com/skoolhub/studyhub/capture/ScreenCaptureService.kt` — MediaProjection foreground service, notification controls, one-shot capture, stop/resize cleanup.
- `android/app/src/main/java/com/skoolhub/studyhub/capture/ScreenCaptureStore.kt` — one-frame private cache and metadata.
- `android/app/src/main/java/com/skoolhub/studyhub/capture/ScreenFrameEncoder.kt` — downscale and bounded JPEG encoding.
- `android/app/src/main/res/values/styles.xml` — native theme.
- `android/local.properties.example` — trusted origin example; copy to untracked `local.properties` for development.
- `android/README.md` — setup and feature notes.

### Existing web application

- `src/features/studyhub/android-screen-bridge.ts` — typed bridge commands and binary reply handling.
- `src/features/studyhub/android-screen-bridge.test.ts` — bridge status parsing tests.
- `src/features/studyhub/ScreenStudyCompanion.tsx` — Android session controls, capture import, status refresh and error states; existing browser capture/upload fallback remains.
- `src/features/studyhub/notebook.css` — responsive native Android capture panel styles.
- `docs/StudyHub_Native_Android_Screen_Capture_Stage12.md` — feature and platform specification.
- `roadmap.md` — Stage 12 checklist.
- `.gitignore` — excludes local Android properties, Gradle cache and generated build outputs.

## 3. Native architecture

### WebView trust boundary

`MainActivity` reads `skoolhubWebOrigin` from `android/local.properties` through `BuildConfig`. It accepts only a valid HTTPS origin with no path, query, fragment or credentials. The application loads `{origin}/studyhub`.

The native bridge uses AndroidX WebKit `WebViewCompat.addWebMessageListener` with a single exact origin rule. It checks both `isMainFrame` and the callback's source origin before processing messages. It does not use `addJavascriptInterface`. File/content access, mixed content, cleartext traffic and third-party cookies are disabled. Main-frame HTTP(S) links outside the trusted origin are opened externally; non-trusted subframes are blocked.

Accepted commands:

- `start_capture_session`
- `get_capture_status`
- `consume_latest_capture`
- `acknowledge_capture_import`
- `stop_capture_session`
- `open_notification_settings`

The JS side sends small JSON strings. The native app sends a JSON binary-transfer header and then a JPEG `ArrayBuffer` using `JavaScriptReplyProxy.postMessage(byte[])`. The bridge tracks pending request IDs and binary transfer timeouts.

### MediaProjection lifecycle

The user-initiated activity requests Android's screen capture consent. The app then starts a non-exported service with `foregroundServiceType="mediaProjection"`. The service calls `startForeground()` with an ongoing notification before obtaining the MediaProjection instance, registers the stop/resize callback, creates one virtual display and attaches an RGBA ImageReader surface.

Each consent result is used once for one MediaProjection and one `createVirtualDisplay()` call. A new session obtains fresh user consent. Android 14+ may allow a user to select a single app window. `onCapturedContentResize()` updates the existing virtual display and ImageReader surface without creating a second virtual display for the same token.

The ImageReader callback immediately acquires and closes frames. It encodes a frame only while a notification tap has set the one-shot request flag. On stop, system revocation, capture failure, or service destruction, the service releases the display, reader and projection resources.

### Storage and frame handoff

`ScreenCaptureStore` keeps only one JPEG in `cacheDir/studyhub-screen/latest-frame.jpg`, with a 2.1 MB maximum. It writes through a temporary file, then renames. The web page requests the bytes, converts them to a Blob, and calls the existing frame compression/validation path. Only after the webpage has imported the frame successfully does it acknowledge the cache deletion.

An unacknowledged frame remains private and retryable until a new session deletes it or Android cleans the app cache. The imported screenshot is held in the web component's runtime state and sent to the current AI server function only when the learner submits a question. Saved screen-study sessions are text-only; screenshot attachment to saved notes is not part of this stage.

## 4. Permission and privacy boundaries

- `INTERNET`
- `FOREGROUND_SERVICE`
- `FOREGROUND_SERVICE_MEDIA_PROJECTION`
- `POST_NOTIFICATIONS`

No microphone, playback audio, accessibility service, broad storage, overlay, or `SYSTEM_ALERT_WINDOW` permission is requested.

Notification permission and the capture notification channel are required in this version because the notification is the learner's visible capture/stop control while another app is active. If notifications are disabled, the native screen session is not started; the app points the learner to that channel's settings.

MediaProjection is necessarily active locally during the approved session. The app receives pixel frames at ImageReader but does not preserve or transmit them until the learner taps Capture now. No video or audio is uploaded. The latest frame is temporary and app-private; the AI request occurs only after a user question is submitted.

The user must still be warned that the selected app may display private content. Android secure windows and some DRM applications can block or blank capture. Users should select only relevant app content and stop capture when finished.

## 5. Build configuration and setup

- Application ID / namespace: `com.skoolhub.studyhub`
- Android Gradle Plugin: `9.4.0`
- Gradle distribution configured: `9.6.0`
- Compile SDK: `37`
- Target SDK: `36`
- Minimum SDK: `26`
- Java/Kotlin runtime: `17`
- AndroidX WebKit: `1.16.0`

AGP 9.4.0 officially supports API 37 and requires Gradle 9.6.0 and JDK 17. See [AGP 9.4.0 compatibility](https://developer.android.com/build/releases/agp-9-4-0-release-notes).

### Configure the origin

Create `android/local.properties` (never commit it):

```properties
skoolhubWebOrigin=https://YOUR-REAL-SKOOLHUB-ORIGIN
```

The app must be configured with the real HTTPS origin used by the SkoolHub deployment. A wildcard is not permitted. Without a valid origin, the activity shows setup instructions and does not register the bridge.

### Gradle wrapper caveat

The build environment used for this stage has no Gradle installation. Therefore this deliverable contains `gradle-wrapper.properties` but does not contain generated `gradlew`, `gradlew.bat` or `gradle-wrapper.jar`. Before CI or command-line builds, the engineer should use a trusted local Gradle 9.6.0 installation to run:

```bash
cd android
gradle wrapper --gradle-version 9.6.0 --distribution-type bin
```

Verify the generated wrapper JAR and configured distribution before committing them. Do not download an unverified wrapper binary from a mirror. A full Android build is not claimed by this delivery.

## 6. Verification performed in this build environment

The following checks are appropriate to the available tools and were run for Stage 12:

- Stage 11 cumulative file preservation audit: **298/298 prior files preserved**, with zero missing baseline files; 18 new files and 5 modified files.
- Focused strict TypeScript check for `android-screen-bridge.ts` and its focused test declaration: passed.
- Whole-project TypeScript/TSX syntax transpilation scan: **215 files, 0 syntax diagnostics**.
- Native WebView upload chooser is included alongside screen capture. It honours each existing file input's `accept` and multi-select request, returns distinct user-selected `content://` URIs with a provider MIME type, rejects `file://` and app-owned authorities, and caps each selection at 100 items. This is statically inspected but still requires device QA for images, PDF, Office documents, audio, CSV and JSON uploads with `allowContentAccess=false`.
- Focused runtime bridge harness using a mocked WebView bridge: **9 assertions passed**, covering availability, valid/invalid status, serialized commands, JSON replies, binary ArrayBuffer replies, native errors and events.
- Android manifest and style XML parsing: passed.
- Static Android source/security/lifecycle assertions: **30 passed**, including MediaProjection foreground-service declarations, exact WebView origin allowlist, binary bridge path, one-shot frame gating, frame-size/storage limits, notification controls and file chooser URI rules.
- Kotlin parser check: no parser/syntax diagnostics. A full Kotlin compile could not resolve Android/AndroidX symbols because the Android SDK and Gradle dependencies are absent.
- StudyHub CSS parsed with PostCSS: **890 rules and 3,100 declarations**, no parse errors.
- Final cumulative ZIP integrity and archive-vs-working-tree manifest verification: passed.

Not performed: Android Gradle compilation, Kotlin type resolution against Android SDK, official Vitest, full frontend build, ESLint, browser automation, physical-device testing, live AI request, Play policy review. The container has no Android SDK, no Gradle installation and no installed project `node_modules`. Kotlin compilation against Android APIs is therefore not possible here. These are release blockers until verified by the engineering team.

## 7. Required engineer QA checklist

### Android build and device tests

- [ ] Generate and verify official Gradle wrapper files.
- [ ] Configure real staging origin in untracked `local.properties`.
- [ ] Sync, compile and run Android app on API 33, API 34+, API 35+, and current release devices.
- [ ] Verify notification permission allow and deny flows; disabled app/channel notifications must block session startup with actionable guidance.
- [ ] Verify screen capture consent allow/cancel and fresh consent each time a new session starts.
- [ ] Verify selected-app and full-display flows where OS/device supports them.
- [ ] Verify notification Capture now action with PDF reader, browser, video player and another app.
- [ ] Verify successful import, cache acknowledgement/deletion, retry after import failure, and replacement by the next session.
- [ ] Verify Stop button, app stop, Android system status-chip stop, device lock, process death, and notification removal.
- [ ] Verify orientation change and app-window resize callbacks.
- [ ] Test large and dense content; check JPEG dimensions, <=2.1 MB limit and memory behavior on a low-memory device.
- [ ] Confirm secure/DRM windows may refuse capture and no attempt is made to bypass those protections.

### Web/native bridge and AI tests
- [ ] Test native WebView uploads for screenshot images, PDFs, Word/PowerPoint documents, audio recordings, CSV and JSON. Confirm the native chooser honours each web input's accepted MIME types and multi-select setting, returns only user-selected `content://` URIs with a MIME type, rejects file URIs/app-owned authorities, and allows up to 100 selected items.
- [ ] Verify file uploads work with WebView `allowContentAccess=false`; do not enable broad content access without a separate security review.

- [ ] Confirm only configured HTTPS origin receives the bridge.
- [ ] Reject untrusted origins, subframes and malformed commands.
- [ ] Test native string replies and binary JPEG reply on supported Android System WebView versions.
- [ ] Test request timeout, double-tap/repeated start, app background/foreground, activity recreation and service status reconciliation.
- [ ] Verify one screenshot from the native path is compressed/validated correctly by existing StudyHub code.
- [ ] Verify capture/import alone does not call the AI endpoint; only a submitted question sends the frame.
- [ ] Verify AI context resets on a new frame and prior conversation text is not supplied as context for that frame.
- [ ] Review sign-in, cookie persistence, logout and session expiry in the WebView. Do not assume Chrome cookies are shared with the app WebView.

### Release and policy

- [ ] Add the actual SkoolHub app icon, package signing, versioning and Play App Signing configuration.
- [ ] Complete foreground-service declarations and Play Console disclosures required for MediaProjection use.
- [ ] Publish an accurate privacy policy describing screen capture, AI image submission, provider processing/retention and deletion.
- [ ] Review third-party AI provider retention and data processing terms.
- [ ] Run accessibility, screen-reader, contrast and notification action checks.
- [ ] Complete security review and release sign-off before external distribution.

## 8. Recommended next product stage

After the native capture implementation has been compiled and proven on real devices, separately scope a floating Study Companion overlay or bubble. Do not add accessibility or broad overlay privileges by default. First decide whether a notification/deep-link return flow is sufficient for the learning use case and evaluate Android policy, battery usage, privacy and accessibility implications.
