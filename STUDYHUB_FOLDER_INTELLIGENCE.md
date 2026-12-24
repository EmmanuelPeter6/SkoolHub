# StudyHub Folder Intelligence — Frontend Stage 1

> Historical baseline record. The later Google Drive and Persistent Document Index stages supersede the original temporary in-memory scan limitation described below. See `STUDYHUB_PERSISTENT_DOCUMENT_INDEX_STAGE_1.md` for the current local-index behavior.

## Purpose

Add whole-folder discovery to the existing StudyHub Add Sources experience without replacing the current notebook workspace, Upload Files flow, Paste Text flow, Sources panel, Chat panel, Studio tools, or saved notes.

## What changed

- Added a **Scan folder** tab alongside the existing Upload files and Paste text tabs.
- Folder selection uses the browser's directory input capability and includes nested folders when the browser exposes `webkitdirectory`.
- Supported folder file types: PDF, DOCX, PPTX, TXT, MD, PNG, JPG/JPEG, WEBP and GIF.
- Scans up to 2,000 supported files in one browser session, with progress and a stop control.
- Extracts a compact first-pass text index, detects years, and applies question-paper heuristics to identify likely past-question files.
- Detects exact duplicates using file SHA-256 where available and exact normalized extracted text. Older notebook sources without hashes are also checked by extracted text.
- Provides a local search across file paths, names and the compact extracted-text index.
- Lets students select filtered results or likely question documents.
- Lets students import selected files into the existing notebook, respecting the current 20-active-source AI request limit and the existing 60,000-character source limit.
- Adds AI-assisted question extraction by course, topic, year range and additional instructions. Selected files are re-read, split into small batches, and sent through the existing StudyHub AI server function.
- Saves extracted question collections as notebook notes, rather than adding another source and risking the current source-count limit.
- Adds unit tests for folder helper functions and extends source metadata with optional file hash/path/folder fields. Existing stored notebooks remain compatible because those fields are optional.

## Current frontend limits

These are deliberate first-stage guardrails, not claims of unlimited indexing:

- Maximum 2,000 supported files per scan.
- Maximum 30 MB per non-image file; 5 MB per image due to the current image-reading server function's data URL limit. OCR is capped at 50 images per folder scan to avoid an uncontrolled number of AI calls.
- First-pass local search index is limited to 12,000 extracted characters per file to control browser memory.
- Selected files are re-read for import or AI analysis; extraction remains bounded by the existing 60,000-character file extractor.
- A single AI run can review up to 100 selected files in batches of 10. Each AI request remains within the current 20-source schema and 150,000-character combined context ceiling by using excerpts of up to 13,000 characters per document.
- Folder scan state is kept in page memory. It is not cloud-synchronised, persisted, resumable after refresh, or processed in the background. Folder selection is enabled only when the browser exposes directory-selection support; otherwise the existing Upload Files tab remains available.
- Duplicate checking is exact-file/exact-extracted-text matching, not fuzzy semantic similarity detection.
- Google Drive Picker/API integration is not included in this stage.

## Privacy and data flow

- Document text extraction for PDF/DOCX/PPTX/TXT/MD is performed in the browser using the existing extraction libraries.
- Image OCR sends the selected image to the existing StudyHub image-reading server function.
- AI question extraction sends selected document excerpts to the existing StudyHub AI server function.
- The folder contents are not uploaded wholesale to cloud storage by this frontend stage.

## Files changed

- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/FolderIntelligence.tsx` (new)
- `src/features/studyhub/folder-intelligence.ts` (new)
- `src/features/studyhub/extract.ts`
- `src/features/studyhub/store.ts`
- `src/features/studyhub/notebook.css`
- `src/test/folder-intelligence.test.ts` (new)

## Verification

- Archive integrity verified before editing.
- TypeScript syntax parsing performed on changed TS/TSX files.
- Folder helper strict TypeScript check passed. An isolated strict semantic typecheck of the folder component, store and extractor passed using temporary stubs for uninstalled app dependencies; this is not a substitute for the full application typecheck.
- Direct runtime assertions passed for supported file types, unsupported legacy DOC exclusion, year detection, question-file scoring, AI excerpt size and relevance, duplicate normalization, and configured limits.
- The full Vitest suite, full-project TypeScript check, ESLint, production build and real browser folder-picker/AI integration tests were not run because this extracted project does not contain `node_modules`. A direct `tsc --noEmit` attempt stopped because `vite/client` and `vitest/globals` type packages are not installed.
