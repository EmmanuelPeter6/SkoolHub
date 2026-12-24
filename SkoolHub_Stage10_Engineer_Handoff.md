# SkoolHub Stage 10 — Engineer Handoff

## Authoritative source of truth

The Stage 10 cumulative project is built from:

`SkoolHub_Main_Codebase_StudyHub_Micro_Quiz_Performance_Adaptive_Revision_Stage9.zip`

The Stage 10 ZIP contains the full project plus the additive implementation described below. Use Stage 10 as the next authoritative baseline. Do not rebuild from Stage 8, Stage 7 or an earlier project snapshot. Preserve all existing StudyHub, ExamHub, Challenge Arena, Marketplace, routing, authentication and governance files.

## Delivery

**Feature:** StudyHub Intelligent Notes Cleanup & Structuring.

Adds a new **Clean up notes** tab to StudyHub → Add Sources. Students can paste rough notes or upload supported documents/images. StudyHub extracts text, lets the learner correct it, then produces source-grounded organised study notes with an editable result and preview. Saving creates two separate notebook records: an extracted source-text Source and an editable organised Note.

## What changed

### New files

- `src/features/studyhub/NoteCleanup.tsx`
- `src/features/studyhub/note-cleanup.ts`
- `src/features/studyhub/note-cleanup.test.ts`
- `docs/StudyHub_Intelligent_Notes_Cleanup_Stage10.md`
- `SkoolHub_Stage10_Engineer_Handoff.md` (also copied to `docs/` in the ZIP)

Six new files are added in total, including the handoff copy.

### Modified files

- `src/features/studyhub/NotebookPages.tsx` — new Add Sources tab and persistence wiring.
- `src/lib/study.functions.ts` — input-validated `cleanStudyNotes` server function.
- `src/lib/study.server.ts` — source-faithful JSON generation, schema validation, evidence filtering and model routing.
- `src/features/studyhub/notebook.css` — responsive cleanup workspace, editor, preview and warning styles.

No prior project files are intentionally removed.

## How the implementation works

1. The component accepts pasted text or one file. Supported formats: image, text/Markdown, selectable-text PDF, DOCX and PPTX.
2. It calls the existing `extractFileTextWithLocations` utility, which preserves PDF page, DOCX paragraph and PPTX slide labels where supported. Image files use the existing `readImageText` server function.
3. The extracted text remains editable before the AI request.
4. The selected mode is either `faithful` (default) or `student_friendly`.
5. `cleanStudyNotes` validates the request and calls `cleanAndStructureStudyNotes` server-side using existing StudyHub model preferences and fallback routing.
6. The model must return structured JSON. Zod validates every field and the maximum array/field sizes.
7. `validateCleanedStudyNotes` checks exact source excerpts for overview content, every concept core idea, each concept point, terms, process statements and every process step, review passages and revision prompts. It normalises Unicode/case/punctuation/whitespace but requires the excerpt to be contiguous in the source. Unverified entries are removed; if too little evidence remains, the request fails.
8. `cleanedStudyNotesToMarkdown` builds an editable document with evidence excerpts and an explicit review section.
9. Saving stores the extracted text as a notebook Source and the edited organised Markdown as a Note using the existing local notebook store.

## Important data and trust boundaries

- No AI-generated notes are imported as official Past Question Library questions or verified answer keys.
- No topic weakness, exam prediction or assessment mark is inferred from this workflow.
- The model must ignore instructions embedded in uploaded notes and use the notes only as source content.
- Unclear handwriting, uncertain OCR, incomplete equations and layout ambiguity should be flagged rather than guessed. Exact quote matching provides traceability but is not a semantic proof that every AI paraphrase is correct; learners must review the result.
- Uploaded binary files/images are not stored by this frontend stage. Only extracted text is saved into the notebook. Learners must retain the original file for visual comparison.
- A scanned PDF without a selectable text layer is not OCR-rendered yet. The user receives a clear prompt to upload pages as images or paste an OCR transcript.
- Local notebook persistence remains browser localStorage; no cloud sync or account-level data isolation is added here.

## File and text limits

- Image file: 5 MB maximum.
- Any supported file: 15 MB maximum.
- Extracted/model input: 50,000 characters maximum.
- Images use the existing image-to-text route; the server's data URL schema currently caps at 8,000,000 characters.
- One file per cleanup action in this stage.

## Verification performed in this environment

- Stage 9 baseline archive: ZIP test passed before extraction; **286 archive entries** extracted.
- Whole source syntax scan after Stage 10 changes: **206 TS/TSX files, zero syntax diagnostics** using TypeScript transpilation.
- Focused strict TypeScript check: `note-cleanup.ts` and `note-cleanup.test.ts` passed using a temporary Vitest type declaration because dependencies are not installed.
- Focused runtime assertions: **6 passed**, covering exact-source matching, invalid evidence rejection, per-step process evidence, Markdown formatting and review passage rendering.
- Final archive verification: all 286 Stage 9 files are present in Stage 10; 4 existing files are modified; 6 files are added; 0 files are removed. The completed Stage 10 ZIP passes `ZipFile.testzip()` with no corrupt entries.

## Not run / required before release

The project has no installed `node_modules` in this environment. The official commands were attempted and each was unavailable: `npm run test` → `vitest: not found`; `npm run lint` → `eslint: not found`; `npm run build` → `vite: not found`. A full-project TypeScript check, actual browser flow, responsive/device tests, live image OCR/model calls, security checks and accessibility audit were not run. Do not treat the focused syntax/runtime checks as release approval.

## Engineer QA checklist

1. Install dependencies using the checked-in lockfile and run `npm run test`, `npm run lint`, `npx tsc --noEmit` and `npm run build`.
2. Exercise the new Clean up notes tab in a browser.
3. Test paste, JPG/PNG handwriting scan, searchable PDF, DOCX, PPTX and oversized/empty files.
4. Verify scanned PDF without selectable text produces the documented message.
5. Test both wording modes with the same source.
6. Inspect exact source evidence for overview, concepts, points, definitions, process and every process step.
7. Verify unsupported source quotes are filtered and the UI reports omissions.
8. Verify unclear passages are listed for human review without AI guessing.
9. Edit output, save, reopen notebook and compare the extracted Source and organised Note.
10. Re-run regression flows for Lecture Recorder, Folder Intelligence, Micro-Quizzes, adaptive revision, question library, ExamHub, Challenge Arena and Marketplace.
11. Run mobile accessibility checks, keyboard navigation and screen-reader checks.

## Recommended backend work later

Private original-file storage, server-side extraction/OCR with provenance, account-owned note persistence, job history/versioning, deletion/retention, multi-file processing, collaborative editing and cross-device sync remain separate backend stages.
