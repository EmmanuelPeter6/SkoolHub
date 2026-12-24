# StudyHub Lecture Recording and Intelligent Notes — Stage 1

## Scope

This is an additive feature inside the existing StudyHub **Add Sources** page. The original Upload Files, Scan Folder and Paste Text experiences remain available. A new **Lecture audio** tab supports microphone recording and upload of an existing audio file.

## Student workflow

1. Enter a lecture title, course, expected language and optional technical vocabulary.
2. Either record through the browser microphone or upload an audio file.
3. Pause, resume and stop browser recordings; preview and download the captured audio.
4. Confirm that the student has permission to record and process the lecture.
5. Send the completed audio to the server-side transcription function.
6. Review and edit the returned transcript.
7. Ask StudyHub to create structured notes from the transcript.
8. Edit the generated notes and save the transcript as a notebook Source and the notes as a notebook Note.

## Implementation

- `src/features/studyhub/LectureRecorder.tsx`: browser capture, audio upload, preview, transcript editor, note editor and save flow.
- `src/features/studyhub/lecture-logic.ts`: duration formatting, recording MIME extension mapping and audio validation.
- `src/lib/study.functions.ts`: TanStack server functions for multipart audio transcription and text-based lecture note generation.
- `src/lib/study.server.ts`: server-side Lovable AI Gateway transcription request and source-grounded note-generation prompt.
- `src/features/studyhub/NotebookPages.tsx`: additive tab and notebook persistence integration.
- `src/features/studyhub/notebook.css`: isolated responsive styles.
- `src/test/lecture-logic.test.ts`: utility tests.

## Transcription configuration

The server reads `LOVABLE_API_KEY`; it is never included in the browser bundle. `LOVABLE_AI_GATEWAY_URL` can override the gateway base URL and defaults to `https://ai.gateway.lovable.dev/v1`.

The configured transcription model is `openai/gpt-transcribe` at `/audio/transcriptions`. The request uses JSON output and automatic voice-activity chunking. The selected model and workspace must have transcription access enabled. Requests return a clear configuration or provider error when this is not available.

## Current limits and known gaps

- Audio uploads and completed recordings are limited to 20 MB in this first frontend stage. Browser recording now stops automatically at that cap and retains the captured portion up to the limit.
- The audio is submitted as one completed file; long lectures need shorter recordings until resumable segmented uploads are implemented. The cap prevents an unbounded recording from continuing to accumulate in browser memory.
- `gpt-transcribe` returns transcript text and detected languages, not dependable speaker identities or word-level timestamps. The interface does not invent either.
- Browser echo cancellation, noise suppression and automatic gain control are best-effort input processing, not guaranteed lecturer isolation.
- The current transcription result is editable before notes are generated.
- Note generation uses up to 60,000 transcript characters. The complete transcript is retained as the saved source, subject to browser localStorage capacity.
- The audio blob is held in browser memory only and is not retained in the notebook. The student can download it before leaving the page.
- Generated notes are text; automatic web image selection, timestamped transcript segments and lecturer diarization are not included yet.
- Cloud storage, account-level permissions, retention controls, long-term recording storage and server-side recording/session analytics remain backend work.

## Privacy and safety

- The UI requires the student to confirm permission before sending audio to the configured transcription service.
- Audio is sent from the browser to a TanStack server function and then to the configured AI Gateway. Provider credentials remain server-side.
- The note-generation prompt must not invent quotations, lecturer instructions, exam hints, speaker identities or timestamps. Possible examination emphasis must be supported by the transcript and labelled as uncertain rather than guaranteed.

## Verification status

The feature includes focused utility tests, strict helper type-checking, isolated semantic checks with temporary external-module stubs, and source-level syntax checks. A complete dependency-installed test run, production build, real-device microphone permission test, and live transcription request still need to be run in the target deployment with `LOVABLE_API_KEY` configured.
