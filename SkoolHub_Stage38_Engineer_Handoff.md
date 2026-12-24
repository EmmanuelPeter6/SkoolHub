# SkoolHub Stage 38 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 38: **StudyHub Source Upload Progress & Failure Recovery (frontend-only)**.

- Baseline project: `SkoolHub_Main_Codebase_StudyHub_Guided_First_Use_Onboarding_Stage37.zip`
- Baseline SHA-256: `0d842478989528664325bb826101d8afdc4621309b0814f60451b4f0cfc74c99`
- Stage 37 inventory: 436 files (489 ZIP entries including directory entries).
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Source_Upload_Progress_and_Failure_Recovery_Stage38.zip`
- Stage 38 supersedes Stage 37 only after the project owner accepts this delivery.
- The full cumulative ZIP is the source-of-truth artifact. This handoff and the feature specification are not patch packages.

The project can be continued by a human engineer, VS Code coding agent, Lovable AI or a combination. Before edits, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage37_StudyHub_Guided_First_Use_Onboarding.md`, `docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md` and this handoff.

## Founder direction — frontend only; backend paused

The founder explicitly directed that current builds remain frontend-only. Do not implement a backend as part of Stage 38 or the next frontend stage. No database tables, schema edits, Supabase migrations, RLS, API handlers, new server functions, cloud storage, cloud persistence, data sync, background jobs or provider secrets are authorised. The Stage 35 authentication/protected-route work remains preserved; it does not make notebook records cloud-backed. Future backend build instructions belong in a clearly separated, future-only engineer guide and must not be treated as approval to implement now.

The overall product priority is to complete the core StudyHub MVP, not to expand the advanced recovery/mastery feature branch. Work on the smallest launch-critical user journey supported by the code audit.

## Product behaviour implemented

### Ordinary Add Sources file uploads

- Adds a queue model for per-file `queued`, `reading`, `saving`, `saved`, `failed`, `skipped` and `cancelled/paused` states.
- Preserves chosen file order, filename, original `File`, byte size, `lastModified`, nested `webkitRelativePath` and stable source ID.
- Uses the existing extraction pipeline and existing image-reading server function; parser/OCR behavior is not changed.
- Reads and saves files sequentially. Each successful file is appended and read back from the existing notebook local store independently, so a later file failure does not undo prior successes.
- Reports an error per failed/skipped file. A read failure can be retried by rerunning extraction. A failed notebook save retains extracted text for a save-only retry while the current page remains mounted.
- Stops at safe file boundaries. A file already in progress finishes; later files become paused/retryable.
- Rechecks available active-source slots before every item. The 20-active-source limit is unchanged. Source-limit skips are retryable after disabling/removing a source; unsupported files are not retryable; empty files require selecting a new non-empty copy.
- Avoids duplicate source records after ambiguous acknowledgement by reusing the stable source ID and checking the exact saved text/enabled state.
- Does not auto-navigate away after a batch. The learner sees results and chooses to return to the notebook after success.
- Manual upload queue/File references are only component memory. If the user refreshes or leaves, completed sources remain saved but pending files/extracted text are lost; the UI tells the learner to reselect unfinished files.

### Folder Intelligence and Google Drive folder import

- Adds per-document import progress/status while preserving existing scan status, nested paths, source groups, file identities, duplicate checks and index metadata.
- Retries failed scan files as a subset using retained `File` references and merges by `indexKey` when present, otherwise relative path. This avoids replacing successful rows and avoids collapsing same-named files that have different index identities.
- Imports one source at a time through the existing notebook callback; each import is read-back verified. A later failure leaves prior successful source records intact.
- Retains stable source IDs for retries within the mounted folder screen. Failed/paused rows stay associated with their file; successful rows are not needlessly reimported.
- Partial source capacity is reported and the allowed portion can be imported first; remaining selected rows can be imported once capacity is freed.
- Existing document-index scan-job persistence/reselection behavior remains. If IndexedDB job persistence fails, the UI explains that reselecting the folder may be needed after interruption.

### Notebook local-store verification

- `updateNotebook()` now returns `boolean` (notebook found and serialized localStorage write/read-back verified). Existing callers may continue ignoring the return value.
- The localStorage key and serialized notebook data format are unchanged.
- Store subscribers are notified only after a verified write.
- The Stage 38 upload flows verify exact source identity/text/enabled state and do not navigate or claim success after a failed write.
- This is not a global transactional persistence rewrite for every existing chat/note/Studio/lecture workflow.

## Files changed

Added:
- `src/features/studyhub/source-upload.ts`
- `src/features/studyhub/source-upload.test.ts`
- `docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md`
- `SkoolHub_Stage38_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/store.ts`
- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/FolderIntelligence.tsx`
- `src/features/studyhub/notebook.css`
- `AGENTS.md`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`
- `README.md`
- `roadmap.md`

No files intentionally removed. Final inventory: 4 new files, 10 modified files, 0 removed files; 440 cumulative files. `package.json`, `bun.lock`, Supabase/auth middleware, server functions, database files, Android sources and CI workflows must remain unchanged.

## Known limitations — do not overclaim

- No backend or cloud persistence is added. Notebooks and their sources remain browser-local as before.
- Manual pending `File` objects are not persisted across refresh/navigation. Saved items survive because they were written to the existing notebook localStorage. The user must reselect pending manual uploads.
- Folder scan resume still depends on the existing IndexedDB job and reselecting the same folder. The stage does not persist file blobs or make the browser regrant file access.
- Folder imports use current folder UI state and stable in-memory import IDs; no cross-device folder import checkpoint is introduced.
- The 20-active-source, 2,000-folder-file, 30 MB folder-file and existing image OCR limits remain intact.
- Successful localStorage read-back is a client-side verification of the serialized notebook record, not a durability guarantee against browser data clearing, profile loss, private browsing or device loss.
- The folder scanner can still encounter IndexedDB unavailability and must show its current warning/reselection fallback.
- No browser E2E or live third-party integration checks have been run in this environment.

## Verification performed in this environment

- Focused strict TypeScript check: passed for `source-upload.ts`, its focused test file, existing `store.ts`, `folder-intelligence.ts`, `source-limits.ts` using the temporary declaration shim in the analysis harness.
- Focused upload runtime scenarios: 11/11 passed (input ordering/validation, empty-file replacement rule, nested relative path, retryable filtering, progress summary, per-file partial success, save-only retry, cancellation boundary, live source-limit check, continue after read failure, source/import integration assertion).
- Notebook-store persistence smoke checks: 4/4 passed (read-back on success, quota failure, old record preserved after failure, missing notebook handling).
- Repository TypeScript/TSX syntax parser scan: 267 files, zero syntax diagnostics.
- The Stage 37 source archive integrity was checked before work; final archive preservation/content/integrity must be verified after packaging.

Not run / not verified:
- Official Vitest suite (Bun and `node_modules` unavailable in this environment).
- Full-project typecheck, ESLint, Vite production build.
- Real-browser upload/refresh/quota/folder/Google Drive/IndexedDB and accessibility tests.
- Live image OCR server function or authenticated provider verification.

Do not present focused runtime checks as the official Vitest suite, and do not claim the full app typecheck/build/browser QA passed.

## VS Code / local engineering commands

Use the committed `bun.lock` as package-manager source of truth; do not create another lockfile or upgrade dependencies during this stage. With the supported Bun version available:

```bash
bun install --frozen-lockfile
bun run test -- src/features/studyhub/source-upload.test.ts
bun run typecheck
bun run lint
bun run test
bun run build
```

Check the actual `package.json` scripts before adapting command syntax. Run the complete existing suite in addition to the focused test.

## Lovable-specific constraints

- Keep the existing TanStack Start/Router and Lovable-managed project structure.
- Do not edit Lovable-generated auth or server-function files for this frontend stage.
- Do not add server endpoints, Supabase schema, migrations, RLS, buckets, secrets or AI Gateway changes.
- If future work is explicitly authorised to add backend persistence, prepare a separate reviewed schema/security proposal first; let Lovable manage generated migrations/types and verify its reported result. Do not hand-edit generated artifacts.
- Do not claim deployment unless Lovable reports success and the deployed app is verified.

## Manual acceptance checklist

1. Upload multiple valid PDFs, DOCX, PPTX, TXT, MD and supported images. Confirm each file receives its own queued/reading/saving/saved status.
2. Mix supported and unsupported files and an empty file. Confirm unsupported is not retried, and an empty file requires a new selection.
3. Include one unreadable/corrupt supported file between two valid files. Confirm valid files still save and the failed file alone can be retried.
4. Simulate localStorage quota/security failure after extraction. Confirm save failure remains visible, the page does not navigate, and retry does not re-extract while in-page extracted text remains available.
5. Free a source slot and retry source-limit items. Confirm the limit never exceeds 20 enabled sources.
6. Stop in the middle of a batch. Confirm current item reaches a terminal state and remaining items are paused.
7. Refresh with pending manual files. Confirm already saved sources remain and pending files are accurately described as needing reselection.
8. Scan nested folders with duplicate filenames in different subfolders; verify full relative paths remain distinct.
9. Retry only failed folder scan files; verify already-indexed successes are reused when fingerprints match.
10. Import selected folder contents with partial capacity and forced write failure; verify per-file status and retained prior successes.
11. Test Google Drive folder selection, repeated IDs, duplicates, unreadable files and browser/API errors.
12. Disable/fail IndexedDB and confirm folder scan checkpoint warning is clear.
13. Test the upload report on narrow screens, keyboard navigation and screen readers.
14. Confirm existing onboarding, auth, visual learning, folder indexing, past-question extraction, notes, Chat and Studio still work.
15. Confirm no backend, database, auth middleware, server-function, package, lockfile, Android or CI files changed.

## Copy-ready AI-agent implementation prompt

> Continue SkoolHub from the owner's latest complete Stage 38 cumulative ZIP/branch. The current founder instruction is frontend-only; backend development is paused. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the StudyHub MVP gap audit, the Stage 37 and Stage 38 specs, and this handoff before editing. Inspect the complete actual repository and use the latest complete ZIP as the source of truth. Preserve all existing StudyHub, ExamHub, Marketplace, authentication, visual-learning, Android and CI behaviour. Keep source upload on the existing parsers, notebook store and document index. The Stage 38 queue is page-memory only for pending manual files; do not claim refresh recovery for those File objects. Preserve exact nested paths, source IDs, source limits and IndexedDB scan-job schema. A failed save must never be reported as success; retry must not create duplicate source IDs or re-extract text when a verified save-only retry is possible. Do not add backend/cloud sync, Supabase changes, DB schema/migrations/RLS, endpoints, storage buckets, secrets, providers, packages or new dependencies unless the owner separately authorises a backend phase. Implement only the next approved core StudyHub MVP requirement. Add focused tests, run actual official checks supported by the installed toolchain, inspect the final diff and verify the full cumulative archive. Report exact added/modified/removed paths, commands/results, test limitations and any outstanding work. Support VS Code agent, Lovable AI and human engineer workflows, but do not claim deployment without evidence.
