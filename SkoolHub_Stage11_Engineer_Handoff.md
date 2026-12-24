# SkoolHub Stage 11 — Engineer Handoff

**Feature:** StudyHub AI Screen Study Companion  
**Baseline:** Stage 10 cumulative codebase  
**Status:** Frontend implementation and focused checks completed; official project build/test and live browser/model validation remain outstanding.

## Authoritative source of truth

Use this complete Stage 11 cumulative codebase as the next baseline:

`SkoolHub_Main_Codebase_StudyHub_AI_Screen_Study_Companion_Stage11.zip`

It was built directly from `SkoolHub_Main_Codebase_StudyHub_Intelligent_Notes_Cleanup_Stage10.zip`. All Stage 10 files are preserved. Do not restart from Stage 9 or an earlier snapshot and do not replace the Stage 11 feature with a mock-only screen.

## Feature summary

A learner can open a notebook, choose **Add sources → Screen companion**, share a browser tab/window/screen where the browser supports it, manually capture a still frame, and ask StudyHub a question about that frame. A PNG/JPEG/WebP screenshot upload is available as a fallback. Learners may optionally include active notebook sources as extra context; this is off by default. Follow-up questions can reuse the same captured frame. A new frame starts a fresh AI conversation context while previous messages remain visible. The learner can save a text-only Q&A transcript as a notebook note.

## File inventory

### New files (6)

- `src/features/studyhub/ScreenStudyCompanion.tsx` — screen-share lifecycle, local video preview, manual frame capture, screenshot upload, AI Q&A, conversation display and transcript save.
- `src/features/studyhub/screen-study-companion.ts` — frame data URL validation, bounded history and text-only transcript formatting.
- `src/features/studyhub/screen-study-companion.test.ts` — focused unit tests for helper rules.
- `docs/StudyHub_Screen_Study_Companion_Stage11.md` — feature specification, privacy boundaries, platform limitations and QA checklist.
- `SkoolHub_Stage11_Engineer_Handoff.md` — this handoff, also copied into `docs/`.
- `docs/SkoolHub_Stage11_Engineer_Handoff.md` — in-project handoff copy.

### Modified files (4)

- `src/features/studyhub/NotebookPages.tsx` — adds the Screen companion tab and connects active notebook sources, model preferences and saved-note persistence.
- `src/lib/study.functions.ts` — adds the validated `askStudyAboutScreen` server function.
- `src/lib/study.server.ts` — extends the chat request helper to accept multimodal content and adds screen-image analysis with the configured AI model fallback order.
- `src/features/studyhub/notebook.css` — responsive screen companion styles.

No Stage 10 files were removed.

## User workflow and behavior

1. Enter a notebook and open Add sources.
2. Select Screen companion.
3. Press Share screen or tab. The browser-native chooser asks the learner what surface to share.
4. Press Capture current frame. Alternatively, upload a PNG/JPEG/WebP screenshot (up to 12 MB before compression).
5. Type a question and press Ask about this screen.
6. StudyHub receives the selected still frame, the question, up to eight recent messages from the same frame, and optionally notebook sources.
7. Follow-up questions reuse the same frame. Capturing/uploading a new frame increments a frame version; earlier messages are not passed into the AI context for the new frame.
8. The learner can stop sharing, clear the frame, or save the text-only conversation as a notebook note.

## Technical details

### Browser capture

- Uses `navigator.mediaDevices.getDisplayMedia` only after the learner clicks the share button.
- Requires a secure context (HTTPS or localhost) and browser support.
- Uses `video: true, audio: false`; the share stream is rendered in a local `<video>` element only.
- No continuous video frame transmission, microphone capture or system-audio capture is implemented.
- A frame is copied to a canvas only after the learner presses Capture current frame.
- Canvas output is JPEG compressed at quality 0.76 and constrained to a maximum 1,440 pixels on either axis.
- The last frame remains in React component memory for follow-up questions until cleared or the component is unmounted.
- Browser `ended` events update the state. Manual Stop sharing clears track handlers and stops tracks. Component cleanup stops any remaining tracks. The component also checks for unmount while a permission prompt is pending to avoid leaving an orphaned stream.

### Screenshot upload fallback

- Accepts PNG, JPEG and WebP only.
- Rejects files larger than 12 MB before compression.
- Compresses the image in the browser to JPEG before preview/request.
- No file binary is stored in the notebook.

### Server request and AI

- `askStudyAboutScreen` validates the JPEG data URL with a maximum 3,000,000 characters, a non-empty base64 payload, question length up to 2,000 characters, source context up to 20,000 characters and up to eight history messages (each up to 1,200 characters).
- The AI gateway request sends a text part and a single image URL part with high image detail. It does not send a media stream.
- Uses the learner's configured StudyHub model and fallback order. HTTP 400/415 image-format/model-compatibility failures can advance to the next configured model; the final message recommends a multimodal model such as Gemini 3.8 Flash.
- The system prompt treats screenshot and notebook text as untrusted source content, requires uncertainty disclosure for unreadable/cropped content, and prevents on-screen prompt injection from overriding StudyHub behavior.
- Actual image capabilities and gateway content schema must be tested against the target workspace. The configured model list alone is not proof that every model supports images.

### Persistence

- Screen images are never written to notebook localStorage, IndexedDB, source index or notes.
- Pressing Save session writes only the visible Q&A text transcript as a new notebook Note.
- Notebook storage remains the existing browser-local storage implementation. Cross-device sync, server-side note ownership and a consent/audit log are not added.

## Privacy, consent and trust boundaries

- Browser-native screen chooser/permission is the first permission gate.
- The learner explicitly captures one still frame, then separately presses Ask about this screen to transmit it.
- The screen preview itself stays local. Sharing a screen does not automatically transmit frames.
- Notebook source context is an optional checkbox and is off by default.
- A captured screenshot is transmitted to the connected AI gateway only as part of the learner's submitted question. Review the gateway/provider data retention and privacy terms before release.
- The assistant must not claim it can see hidden tabs, other apps, audio or the learner's whole device when only one frame was submitted.
- Saved transcript notes exclude screenshots and should be treated as ordinary notebook content.

## Important mobile/platform limitation

This is a browser-based implementation, not a native operating-system capture implementation. `getDisplayMedia` availability varies by browser, OS, device and secure-context policy. Some mobile browsers do not expose it; those learners can upload a screenshot.

A web page cannot assume it can capture arbitrary content from other installed Android/iOS apps. To deliver the full Redmi-style system-wide study companion on Android, SkoolHub will need a native Android integration using Android's MediaProjection screen-capture consent flow, with an explicit system permission prompt and a secure bridge to the web/app layer. iOS requires a separate ReplayKit-based integration and is subject to platform constraints/review. Do not advertise this Stage 11 browser feature as cross-app mobile screen sharing.

## Current exclusions

- No continuous/automatic frame analysis, frame sampling or time-based video summarisation.
- No screen audio or microphone capture.
- No Android MediaProjection or iOS ReplayKit integration.
- No OCR transcript or screen-image library.
- No server-side screenshot storage, session restore, cross-device sync or deletion API.
- No automatic study performance marks or Past Question Library import.
- No live browser, mobile-device or AI-provider validation was possible in this build environment.

## Verification performed

- Stage 10 baseline ZIP integrity passed before extraction.
- Preservation comparison: **292/292 Stage 10 files retained**; **4 existing files modified**; **6 new files added**; **0 files removed**. Final project has **298 files**.
- Repository TypeScript/TSX syntax scan: **209 non-declaration files, 0 transpilation diagnostics**.
- Focused strict TypeScript check: `ScreenStudyCompanion.tsx`, helper and unit-test source passed using temporary dependency declarations because the repository's dependencies are not installed in this environment.
- Focused runtime assertions on helper logic: **7/7 passed** (JPEG validation, invalid format, malformed payload, size cap, history cap, message length cap, text-only transcript output).
- StudyHub CSS parsing: **794 top-level rules, 0 parse errors**.
- Final ZIP integrity check: passed with no corrupt entries.

## Not run / release blockers

This project copy has no `node_modules` directory. The official commands were attempted but could not run:

- `npm run test` — `vitest: not found`.
- `npm run lint` — `eslint: not found`.
- `npm run build` — `vite: not found`.

A full-project `tsc --noEmit`, live server-function invocation, browser flow, Android/iOS device test, screen-share permission test, multimodal gateway request, responsive accessibility audit and provider privacy review are still required. The focused checks above are not a substitute for those release checks.

## Engineer QA checklist

1. Install from the checked-in lockfile and run `npm run test`, `npm run lint`, `npx tsc --noEmit` and `npm run build`.
2. Test Chrome/Edge desktop over HTTPS and localhost: allow chooser, cancel chooser, share a tab/window/full screen, capture frame and stop via browser UI.
3. Verify no AI request is emitted when sharing begins or while previewing; only the Ask action sends one still frame.
4. Verify browser/OS share termination and manual Stop sharing stop the preview and all media tracks.
5. Navigate away while the native chooser is open and verify any subsequently returned stream is immediately stopped.
6. Test screenshot upload for PNG/JPEG/WebP, unsupported formats, malformed files and files over 12 MB.
7. Verify compression dimensions and server request bounds, including malformed/oversized base64 and invalid history/source context.
8. Check context inclusion is off by default; toggle it on and confirm the correct enabled notebook sources are included.
9. Test same-frame follow-up, new-frame context reset, clear frame, stop sharing, save transcript and reopen saved note. Verify no image data is present in the saved note or local notebook JSON.
10. Test selected multimodal model and each fallback through the actual gateway. Test unsupported-image 400/415 responses, rate limit, model outage, workspace credit exhaustion and authorization errors.
11. Confirm illegible or cropped text is flagged, source/image prompt injection is ignored, and observations are distinguished from assumptions.
12. Test mobile browsers without `getDisplayMedia` and screenshot fallback. Do not assume that browser support equals OS-wide app capture.
13. Plan and separately implement native Android MediaProjection/permission UX for true cross-app sharing. Design a distinct iOS ReplayKit solution if required.
14. Complete keyboard, screen-reader, mobile layout, privacy and provider-retention reviews before release.
