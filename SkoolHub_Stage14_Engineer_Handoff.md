# SkoolHub — Stage 14 Engineer Handoff

**Feature:** StudyHub Full Floating AI Android Companion  
**Baseline:** Complete Stage 13 cumulative codebase  
**Delivery type:** Cumulative source code + native Android implementation  
**Release status:** Source implementation ready for engineer validation; not APK-built, device-tested or release-certified.

## 1. What Stage 14 delivers

Stage 13 provided an optional draggable Android overlay that could capture a single screen frame and hand a typed question back to StudyHub. Stage 14 extends that same panel so the learner can receive the completed AI answer inside the floating panel and ask follow-up questions about the same frame.

The native app does **not** create a second AI client. The existing signed-in StudyHub WebView invokes the existing `askStudyAboutScreen` server function. The current server-side model selection, fallback routing, provider credentials and screenshot prompt-injection protections remain the single AI path.

## 2. Learner workflow

1. Sign in to SkoolHub in the native Android WebView and open **StudyHub → Add sources → Screen companion**.
2. Start the existing Android MediaProjection session and accept Android's system consent.
3. Optionally enable the floating companion and approve **Display over other apps**.
4. Open a PDF reader, browser, lecture player or another app.
5. Open the floating panel, capture a still frame, type a question and tap **Ask StudyHub now**.
6. The native service sends a bounded, package-scoped, signature-permission-protected broadcast to `MainActivity`.
7. `MainActivity` queues the request until both the WebView page and React event listener are ready. The listener-ready handshake releases both the Stage 13 legacy prompt queue and the Stage 14 AI request queue.
8. The StudyHub component validates the request ID, question and exact capture timestamp. It transfers the still JPEG through the existing AndroidX WebMessage binary bridge and calls `askStudyAboutScreen` through the authenticated WebView session.
9. The server applies existing AI model selection/fallback. The completed answer returns through the WebView bridge and is shown in the floating native panel.
10. The learner can ask follow-ups using the same frame and recent history, capture a replacement frame, clear the frame or open the full StudyHub conversation.

## 3. Architecture and source-of-truth

### Android native layer

- `FloatingCompanionService.kt` owns the optional floating bubble/panel, question input, answer display, pending request ID, native timeout, visible notification and stop controls.
- `ScreenCaptureService.kt` remains the only MediaProjection capture service. The overlay never reads screen pixels itself.
- `ScreenCaptureStore.kt` retains at most one JPEG in app-private cache, capped at 2.1 MB. A new capture replaces it; explicit clear deletes it.
- `MainActivity.kt` receives internal requests, validates metadata, queues them until WebView/React are ready, forwards native events, and returns bounded AI results to the running floating service.
- The request, cancel and frame-clear broadcasts are package-scoped and protected by the app's signature-level `INTERNAL_BRIDGE` permission on supported older Android versions. Android 13+ dynamic receiver registration uses `RECEIVER_NOT_EXPORTED`.
- The WebView's existing AndroidX `WebMessageListener` remains bound to the exact configured HTTPS origin and main frame. The screenshot bytes are transferred as a binary `ArrayBuffer`, not copied into an Intent or notification extra.

### Web and server layer

- `src/features/studyhub/android-screen-bridge.ts` validates floating AI payloads and bounds answer text.
- `src/features/studyhub/ScreenStudyCompanion.tsx` receives the floating request, verifies that the native cached frame timestamp is still the same, imports the frame, calls the existing server function, updates the StudyHub transcript and returns the answer/error to Android.
- `src/lib/study.functions.ts` exposes the existing validated `askStudyAboutScreen` server function.
- `src/lib/study.server.ts` routes through the existing model selection and fallback logic and treats visible screen content/instructions as untrusted material to analyse, not instructions to obey.
- Notebook source context remains opt-in and defaults off. The native panel does not carry or store AI provider credentials.

## 4. Request/response contract and limits

### Native to WebView

`floating_ai_request` carries a unique request ID, a trimmed question and the native frame's `capturedAt` timestamp. The native input is capped at 1,200 characters; the bridge validates a maximum of 2,000 characters. The Web component requires a positive finite timestamp that matches the currently available native frame.

### WebView to native

`display_floating_ai_result` includes the matching request ID, `success` or `error`, answer/error text, and small model/fallback labels. The displayed answer is capped at 12,000 characters. The full Markdown answer remains in the StudyHub page.

### Timers and conversation

- Web-side request timeout: 65 seconds.
- Native panel recovery timeout: 75 seconds.
- Up to eight recent student/assistant messages may be sent as context for follow-up questions on the same frame.
- A new capture timestamp starts a fresh frame history while older transcript turns remain visible.
- A replacement frame arriving while an AI request is pending invalidates that request's UI handoff and asks the learner to submit again against the new frame.

## 5. Cancellation and stale-result behaviour

When the learner stops/closes the floating service, or its native timeout fires, the service sends a request-ID-bound `ACTION_FLOATING_AI_CANCEL`. `MainActivity` removes the matching queued request and, if the StudyHub page is ready, sends a `floating_ai_cancel` event to the Web component. The matching active UI request is invalidated, the busy state is cleared and any late result is ignored.

A new screenshot arriving while an older request is processing also invalidates the old request. The screenshot clear control in the web UI is disabled while an AI request is active; the native clear control is likewise disabled during processing.

**Important limitation:** a server/provider request that has already been submitted cannot currently be cancelled remotely by Android. Stopping the overlay cancels the UI handoff and ignores late results; it does not guarantee that the server/provider stopped processing the submitted request.

## 6. Privacy and data handling

- The learner must explicitly start MediaProjection and optionally grant overlay permission.
- Only a manually requested single still frame is handed to AI after the learner taps **Ask StudyHub now**.
- No continuous screenshot transmission, video recording, microphone capture, app-playback audio, Accessibility Service, or screen-text scraping is added.
- At most one still frame is kept in app-private cache. It remains available for same-frame follow-ups until replaced or cleared; a new screen session clears the old frame according to the existing capture-store lifecycle.
- The saved StudyHub transcript contains written Q&A only; screenshots are not added to the transcript.
- The signed-in WebView and network connection must remain available. The floating panel is not a standalone native AI client.
- The Android overlay still uses the existing `SYSTEM_ALERT_WINDOW` permission and Android `specialUse` foreground service. Google Play eligibility/review is not implied by this code.

## 7. Files changed in Stage 14

### Modified files

1. `android/README.md` — documents direct floating answer/follow-up flow, cache behaviour and limitations.
2. `android/app/src/main/AndroidManifest.xml` — adds the signature-level internal bridge permission and its use.
3. `android/app/src/main/java/com/skoolhub/studyhub/MainActivity.kt` — native AI request/result/cancel/frame-clear routing, listener-ready handshake and legacy prompt queue retry.
4. `android/app/src/main/java/com/skoolhub/studyhub/capture/FloatingCompanionService.kt` — question/answer UI, same-frame status, loading/error state, timeout, cancellation and replacement-frame invalidation.
5. `roadmap.md` — Stage 14 scope and outstanding release gates.
6. `src/features/studyhub/ScreenStudyCompanion.tsx` — native request processing, same-frame history, answer return, frame-clear sync and cancellation handling.
7. `src/features/studyhub/android-screen-bridge.ts` — floating request validation, prompt/answer limits and payload-aware bridge commands.
8. `src/features/studyhub/android-screen-bridge.test.ts` — request parser and answer length tests.

### New file

- `docs/StudyHub_Floating_AI_Android_Companion_Stage14.md` — technical design and device QA checklist.

A copy of this handoff is also included at the root of the cumulative ZIP.

## 8. Verification actually completed

- Stage 13 extracted baseline had 318 files. All 318 are preserved; eight existing files were modified; two Stage 14 documents were added (the technical specification and this standalone handoff); no existing file was removed.
- TypeScript parser scan: 212 TS/TSX files, zero syntax diagnostics.
- Focused strict TypeScript checks passed for `android-screen-bridge.ts` and `screen-study-companion.ts`; the bridge test file also passed a focused type-check with a temporary local Vitest declaration stub.
- Direct custom bridge runtime checks: 12/12 passed.
- Direct custom frame/history checks: 6/6 passed.
- Android/AI integration static assertions: 27/27 passed, covering trust boundary, listener-ready ordering, legacy prompt compatibility, cancellation, frame replacement, timestamp matching, server reuse, limits and privacy.
- Android XML files: 2 parsed successfully.
- Kotlin parser check reported zero syntax diagnostics. The Kotlin compile command did not complete because Android SDK/API classpath dependencies were absent; this must not be called a successful Android compile.
- Full TypeScript project check could not initialise because `vite/client` and `vitest/globals` type definitions were not installed.

## 9. Checks not completed — mandatory before release

- Full official Vitest suite, ESLint, complete application TypeScript check, Vite production build and browser end-to-end testing.
- Android Gradle compilation, APK generation, Gradle unit tests/lint and Kotlin compiler validation against a real Android SDK.
- Physical Android testing of MediaProjection, floating overlay, keyboard/IME, Activity lifecycle, native answer display, follow-up history, cancellation, timeout, replacement-frame handling, WebView background execution and file picker.
- Real signed-in WebView session, real multimodal AI provider request/fallback, model compatibility and server error behaviour.
- Privacy/security review and Google Play `specialUse` foreground-service eligibility/declaration.

The environment used for this source build has no project `node_modules`, no Android SDK/`android.jar`, no installed Gradle executable, and no Gradle wrapper scripts/JAR. The ZIP is a source deliverable; it is not an installable APK.

## 10. Engineer setup and next steps

1. Extract the cumulative project and inspect the Stage 14 scope in `docs/StudyHub_Floating_AI_Android_Companion_Stage14.md`.
2. Use the trusted Android build environment with JDK 17, Android SDK 37 and Gradle 9.6.0. Generate the official wrapper with a trusted Gradle installation; do not download or insert an unverified wrapper JAR.
3. Create `android/local.properties` with the machine's SDK path and the real exact HTTPS origin, for example:
   ```properties
   sdk.dir=/absolute/path/to/Android/Sdk
   skoolhubWebOrigin=https://your-real-skoolhub-domain.example
   ```
   Do not use a wildcard, local placeholder or an origin outside the production/staging allowlist. Do not commit machine-specific `local.properties`.
4. Run `./gradlew :app:assembleDebug :app:test :app:lint` (or the Windows wrapper equivalent). Resolve all native compiler and lint issues.
5. In the web project, install from the committed lockfile with the project's supported package manager, then run `npm run test`, `npm run lint`, the complete TypeScript check and `npm run build`.
6. Test the full sequence on Android 13, 14, 15 and the newest supported API on Pixel, Samsung and Xiaomi/Redmi devices. Include signed-in and expired sessions, network loss, delayed AI response, native stop, system process recreation, permission denial/revocation, new capture during an active AI request and frame clear.
7. Verify answer and follow-up history are tied to the same `capturedAt` timestamp, the `floating_ai_listener_ready` handshake releases both old prompt and new AI request queues, and no late result can reopen or update a stopped overlay.
8. Complete Google Play `specialUse` service review, privacy disclosure and security/product sign-off before publication.

**Do not report Stage 14 as production-ready or distribute an APK until the outstanding Android, web, AI, privacy and Play release checks have passed.**
