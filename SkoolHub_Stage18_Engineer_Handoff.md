# SkoolHub — Stage 18 Engineer Handoff

**Feature:** StudyHub Long-Lecture Recording & Resumable Processing  
**Baseline:** Complete cumulative Stage 17 project ZIP  
**New authoritative delivery:** `SkoolHub_Main_Codebase_StudyHub_Long_Lecture_Recording_Resumable_Processing_Stage18.zip`  
**Delivery type:** Complete cumulative project + Stage 18 specification + platform-independent engineer/AI-agent handoff  
**Backend status:** No backend schema, cloud audio storage or cross-device sync was added.

## 1. Source-of-truth baseline and preservation

Use the complete Stage 18 ZIP as the current cumulative project after the owner accepts it. It was built from:

`SkoolHub_Main_Codebase_Android_Device_Validation_Release_Gates_Stage17.zip`

Stage 17 source SHA-256:

`7a17e8dea997ee5de9604741909f2296a6dc04a6533b32713831131f79742f1f`

The project retains its Lovable/TanStack React architecture, existing StudyHub notebook flows, ExamHub, Marketplace, migrations, Android source, CI, release preflight and previous stage specifications. No existing routes or SQL/Drizzle/Supabase migrations were intentionally deleted or replaced. Review the final file map in this handoff before merging any future work.

## 2. What Stage 18 implements

1. Live browser recordings are divided into separate MediaRecorder segments, normally every five minutes. Recording also rotates when the current segment reaches the 20 MB per-request boundary.
2. Each finalized audio segment is stored as a Blob in IndexedDB before the recorder continues with the next independent segment.
3. Users can upload multiple supported audio files as ordered segments. Each file must be no larger than 20 MB. An oversized single source file still needs to be split into smaller files before upload; automatic media transcoding/splitting is not part of this stage.
4. Transcription is sequential. Each segment's status and returned transcript are saved locally before the next segment is processed.
5. Completed segments are skipped on retry. Failed segments remain available for retry.
6. If the page is reopened during an interrupted recording/transcription, saved segments can be recovered. A segment left `transcribing` is reset to `pending` and can be retried.
7. Successful segment transcripts are combined in original segment order and passed back to the existing editable transcript UI.
8. Existing intelligent notes, evidence-checked lecture analysis, editing and notebook save behaviour remain connected.
9. Saved lecture sessions can be opened, recovered or deleted from the browser.
10. The new AI-agent guide supports VS Code coding agents, Lovable AI and human engineers.

## 3. Technical implementation

### 3.1 Browser storage

IndexedDB database:

`schoolhub.studyhub.lecture-sessions` (version 1)

Object stores:

- `sessions` — title/course/language/context, timestamps, elapsed seconds, segment count and workflow status.
- `segments` — audio Blob, session ID, order, MIME type, file name, size, duration, status and optional transcript/error. Includes indexes for session lookup and session/order uniqueness.

Storage remains on the current browser/device. Browser storage can be cleared, evicted or exhausted. There is no account-level cloud storage, backup or cross-device sync in this stage.

### 3.2 Recording

- `LectureSegmentManager.tsx` captures audio with browser MediaRecorder.
- A new recorder instance is created for each segment so saved parts are independent files.
- Default segment rotation is 300 seconds. Live capture starts a size-triggered rotation at approximately 19 MB to leave a safety margin below the 20 MB server limit; an absolute 20 MB guard remains in place for unusually large browser chunks.
- Each completed segment is committed to IndexedDB before the next recorder instance starts. Start/upload/recovery controls stay locked while a segment is being saved and the next recorder is being prepared.
- Pause/resume retains the current recorder. The rotation timeout accounts for active elapsed capture time.
- If the browser/process is terminated before the current segment is finalized, that in-progress segment may be lost. Previously completed segments are preserved.

### 3.3 Transcription and retry

- The existing `transcribeLectureAudio` server function is reused; `study.server.ts` and the 20 MB server validation are unchanged.
- Audio requests continue through the existing server-side Lovable AI Gateway path. No provider secret is introduced into browser code.
- One segment is uploaded at a time. Successful results are written to IndexedDB.
- Pending/failed segments are eligible for retry; completed segments are not retranscribed.
- Combined transcript content includes successful segments, sorted by segment order. Failed parts remain visibly marked in the segment list; their transcript is not fabricated.
- If an in-flight server request completes after the tab closes, its client result may not have been persisted. Reopening can retry that segment and could therefore repeat provider processing/usage. Server-side idempotency would require a separate backend design.

### 3.4 Existing downstream boundaries

- Existing generated notes/lecture analysis continue to receive the first 60,000 transcript characters. The full combined transcript remains editable and savable.
- The current transcription provider does not provide dependable timestamps or speaker labels. This stage does not invent timecodes, speaker names or diarization.
- Audio parts are retained in local browser storage until deleted by the user; they are not automatically attached to notebook storage.

## 4. File-level change map

### Added

- `src/features/studyhub/lecture-sessions.ts` — IndexedDB session and audio-segment persistence, key generation, progress/retry selection and ordered transcript combination.
- `src/features/studyhub/lecture-sessions.test.ts` — focused regression tests for keying, transcript ordering, progress, retries, size limits and segment duration.
- `src/features/studyhub/LectureSegmentManager.tsx` — long recording, automatic rotation, multi-file upload, sequential transcription, retry, saved-session recovery and deletion.
- `docs/Stage18_StudyHub_Long_Lecture_Recording_and_Resumable_Processing.md` — feature contract, storage/interruption boundaries and acceptance criteria.
- `docs/AI_Agent_Implementation_Guide.md` — cross-platform instructions and copy-ready agent prompt.
- `SkoolHub_Stage18_Engineer_Handoff.md` — this file.

### Modified

- `src/features/studyhub/LectureRecorder.tsx` — uses the new segment manager; existing transcript, intelligent notes, insights and notebook-save sections remain in place.
- `src/features/studyhub/lecture-logic.ts` — changes the file-size validation wording to the per-segment boundary.
- `src/features/studyhub/notebook.css` — adds segmented-audio and saved-session styling.
- `AGENTS.md` — adds universal agent/human engineer rules outside the Lovable-managed block.
- `docs/SkoolHub_Development_Governance.md` — records Stage 18 scope and AI-agent handoff requirements.
- `README.md` — documents the Stage 18 feature and engineering references.
- `roadmap.md` — marks Stage 18 source changes as complete and keeps real browser/full-toolchain checks outstanding.

No unrelated feature or existing migration was intentionally changed.

## 5. Verification performed in this environment

- Stage 17 baseline ZIP was present and readable; its SHA-256 is recorded above.
- TypeScript/TSX syntax parser scanned **219** source files with no syntax diagnostics.
- Focused strict TypeScript checking of the changed lecture components, storage module, logic and new tests passed using temporary declarations for unavailable project dependencies. This is a targeted source check, not the full project typecheck.
- Focused Node runtime smoke checks passed **7/7** for stable segment keys, ordered transcript combination, retry selection, progress calculation, 20 MB boundary, five-minute segment policy and existing lecture validation compatibility.
- The full repository `tsc --noEmit` could not start because the environment does not contain the project's installed `vite/client` and `vitest/globals` type packages.
- The repository `node_modules` directory is absent. Official Vitest, ESLint, production Vite build and the real project-wide typecheck were not run.
- A headless Chromium attempt to exercise real IndexedDB timed out in this container. Therefore, actual browser IndexedDB persistence, MediaRecorder rotation, microphone behaviour, refresh recovery and live transcription are not claimed as browser-tested.
- No Lovable deployment, actual AI transcription request, Android Gradle compile, APK generation, physical-device validation, signing or Play review was performed.

## 6. Required engineer verification

Use the package manager associated with the committed `bun.lock`; do not create a competing lockfile.

```bash
bun install --frozen-lockfile
bun run test
bun run typecheck
bun run lint
bun run build
```

Relevant focused test:

```bash
bunx vitest run src/test/lecture-logic.test.ts src/test/lecture-insights.test.ts src/features/studyhub/lecture-sessions.test.ts
```

Do not claim a test passed until the command completes successfully.

### Browser acceptance checklist

1. Confirm the browser grants microphone access on HTTPS/localhost and that denial produces a clear explanation.
2. Record for longer than five minutes and verify the first segment is written to IndexedDB before the next segment starts.
3. Pause before the five-minute boundary, resume, and verify the rotation delay accounts for time already recorded.
4. Stop a segment and verify the saved Blob plays and downloads independently.
5. Exercise the 20 MB size rotation guard without submitting an oversized file to the server function.
6. Close/reload after at least one segment has been persisted. Reopen the saved session and confirm the completed segment remains playable.
7. Close/reload during an in-flight transcription and confirm the segment returns to pending for retry.
8. Transcribe a multi-segment session and verify strictly sequential requests, ordered transcript assembly and per-segment result persistence.
9. Force one segment to fail. Verify other segments complete, the failed segment is visible and retry does not resend already completed segments.
10. Verify a partial recording interruption warns that the in-progress segment may be missing.
11. Verify upload of multiple supported files, rejection of unsupported/empty/oversized files and the 20 MB per-file limit.
12. Verify consent is required before microphone capture and transcription requests.
13. Verify the combined transcript remains editable and the existing notes, lecture analysis and notebook save actions still work.
14. Delete a saved session and verify both its metadata and every associated audio segment are removed from IndexedDB.
15. Test browser storage quota errors, private-browsing restrictions and storage-disabled behaviour on supported browsers.

### Lovable-specific verification

1. Confirm Lovable accepts the Stage 18 source changes without replacing generated files or unrelated TanStack routes.
2. Keep `LOVABLE_API_KEY` server-only and reuse the existing `transcribeLectureAudio` server function.
3. No database migration is expected. Do not add/edit `drizzle/` or `supabase/migrations/` for this browser-local stage.
4. Verify browser/server serialization of FormData containing File objects in the actual Lovable runtime.
5. Run a real approved transcription request and verify each individual audio segment remains below the server limit.
6. Do not claim production deployment until Lovable reports success and the live feature is tested.

## 7. Copy-ready VS Code / Lovable / AI-agent prompt

> Continue the existing SkoolHub project from the complete Stage 18 cumulative source. Read `AGENTS.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/SkoolHub_Development_Governance.md`, this Stage 18 handoff and the Stage 18 technical specification before editing. Inspect the actual repository and current branch first. Preserve every existing route, feature, migration, storage format and user workflow. Do not replace the TanStack architecture or reconstruct the project from partial files. Validate the Stage 18 lecture implementation in the real target environment: complete the official frontend tests, strict typecheck, lint and production build; then test IndexedDB persistence, MediaRecorder five-minute/20 MB rotation, browser interruption recovery, retry semantics, ordered transcript assembly, consent and actual sequential Lovable AI Gateway transcription. Fix defects with small, backward-compatible changes and add regression tests. Do not claim browser, build, deployment or live AI success without test evidence. Do not hand-edit Lovable-managed migrations/generated files or expose secrets. Report every changed file, commands/results, known limitations and all checks still outstanding. Android Stage 16/17 device validation and APK release work is deferred, not cancelled; preserve the Android project untouched unless the owner explicitly resumes that work.

## 8. Android work remains deferred — not cancelled

Stages 16 and 17 added Android CI, release preflight, APK manifest audit and an ADB evidence collector. Actual Gradle builds, real APK audits, physical-device tests across Pixel/Samsung/Xiaomi/Redmi devices, protected signing, Google Play `specialUse` review, privacy/security review and release approval remain outstanding. Keep all Android files and workflows intact while continuing web product features. Resume Android validation only when the owner is ready.

## 9. Deferred product/backend work

- Authenticated cloud storage, quota controls, retention, deletion and cross-device session sync.
- Finer-grained partial-segment autosave before a MediaRecorder segment finalizes.
- Native Android long-lecture capture/background recording.
- Automatic splitting/transcoding of oversized uploaded audio files.
- Provider support for dependable timestamped transcripts and diarization.
- Server-side transcription idempotency so interrupted client requests cannot accidentally repeat provider usage.

These items are not part of Stage 18 and must be approved/scoped separately before implementation.
