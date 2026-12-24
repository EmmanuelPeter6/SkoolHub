# StudyHub Persistent Document Index — Stage 1

Date: 20 December 2026

## Goal

Add a durable, searchable document index to the existing StudyHub Folder Intelligence workflow without replacing the current local-folder scanner, Google Drive picker, AI extraction or notebook source flow.

## Implemented

- Persist extracted document text and metadata in browser IndexedDB, separate from the notebook's localStorage record.
- Store document metadata and extracted text in separate object stores to avoid loading every full document when showing index counts.
- Scope index keys by notebook, provider, source folder and relative file path. Google Drive file IDs are included in the file identity so same-named Drive files do not overwrite one another.
- Keep SHA-256 content hashes, file size and last-modified time; skip document extraction/OCR on a rescan only when all three cache checks match. The weaker non-cryptographic fallback hash is never trusted to reuse cached extraction.
- Persist per-folder scan job progress after each processed file. If a tab closes mid-scan, reselecting the same local folder or Google Drive folder finds the interrupted job and reuses successfully indexed files while continuing to process missing or changed files.
- Search the previously indexed document text across a notebook, returning source path, course/topic/year hints and a supporting text snippet. Search uses a lightweight lexical relevance score that rewards multiple-term and exact-phrase matches; it is not vector/semantic retrieval.
- Prefer a previously indexed non-duplicate record as the canonical document when checking duplicate hashes, so repeated scans do not accidentally classify every copy as a duplicate.
- Trust only 64-character SHA-256 hashes for hash-based cache reuse and deduplication. Weak fallback fingerprints are not accepted as proof that two files are identical; extracted-text comparison remains available as a duplicate hint.
- Reuse a selected indexed document in the current Past Question Finder, AI extraction and notebook-import flows without requiring the original File object to remain in memory.
- Provide a clear-index action scoped to the current notebook. This does not delete notebook sources, notes or original files.
- Enforce local limits of 2,000 indexed documents and 50 MB estimated extracted text per notebook, plus a browser quota safety check.
- Show whether IndexedDB is available; session-memory fallback is labelled as non-persistent.

## Current limitations

- This is persistent browser-local indexing, not cloud indexing. Data is not shared across devices, browsers or family members.
- Browser storage can be cleared by the user or browser. IndexedDB support does not guarantee permanent retention; storage quota and eviction policies vary by browser/device.
- A local folder must be selected again after interruption. Browser security does not expose a stable absolute folder path, so the source identity is based on the selected root label and relative paths.
- A Google Drive folder must be selected and authorised again after interruption. In this stage Drive files are still downloaded before hash comparison; unchanged files skip extraction/OCR but not the Drive download.
- Indexed text is capped at 60,000 characters per source, preserving the current extraction boundary. The folder list preview remains capped at 12,000 characters.
- Search uses local token matching and chunked text windows with simple relevance ranking; it is not semantic/vector search.
- Browser IndexedDB retention is best-effort. The current UI indicates that data is stored in this browser, but it does not request persistent storage permission and cannot guarantee that the browser will retain the index indefinitely.
- Local-folder identity is based on its visible root folder label and relative paths because browsers do not expose a stable absolute local directory path. Two different local folders with the same root label can share a key; file hashes and modification metadata prevent unchanged-text reuse when contents differ, but a source label collision remains possible.
- Removed files are not automatically purged from the index after a scan. This avoids deleting data after partial scans; users can clear the notebook index manually.
- Background processing while the tab is closed, cross-device search, shared indexes, and secure user-level access controls require the backend phase.

## Security and privacy

- No Google access token, OAuth secret or original file blob is stored in IndexedDB.
- Only extracted text, document metadata, content hashes and scan progress are stored locally.
- The existing notice that selected image content can be sent to the StudyHub OCR service remains applicable when a folder is first scanned.
- Clearing a document index removes its stored extracted text as well as metadata for that notebook.

## Future backend design

The cloud implementation should use server-authoritative ownership and row-level security, with tables such as `study_sources`, `study_source_versions`, `study_source_chunks`, `study_source_scan_jobs`, and `study_source_index_events`. It should support resumable server-side ingestion, content-hash deduplication, source version detection, chunk-level retrieval and storage lifecycle controls. Google OAuth refresh tokens must be handled server-side, never placed in browser storage.

## Acceptance checks

- Same file, same content hash, size and modified time: reuse saved extraction.
- Changed hash, size or modified time: re-extract and replace index version.
- Fallback hash: never skip extraction or suppress a file as a duplicate based solely on the weak hash.
- Duplicate re-scan: previously flagged copies never become the canonical duplicate record; at least one original copy remains selectable.
- Interrupted job: retain progress record and resume after reselecting the source folder.
- Search: return document path and a matching text snippet from the selected notebook only.
- Load an indexed result: permit import to notebook or AI Past Question Finder without original File object.
- Clear one notebook's index: preserve all other notebook indexes, notebook sources and notes.

## Hardening pass — 20 December 2026

- Applied the 2,000-document and 50 MB extracted-text caps to both IndexedDB persistence and the temporary in-memory fallback. A browser without IndexedDB no longer bypasses the same safety limits.
- Added a canonical-duplicate rule. Indexed records already marked as duplicates are not used as the canonical match for later scans; this prevents repeat scans from turning both an original and its copy into unselectable duplicates.
- SHA-256 is required for hash-based cache reuse and indexed duplicate matching. Weak fallback fingerprints are never treated as proof of equality. If strong hashing is unavailable, extracted-text comparison is used as a duplicate hint.
- Improved local search scoring so multi-term matches and exact-phrase matches rank above partial matches. Known duplicate copies are excluded from the default library search results to reduce repeated hits.
- Made the pre-scan lookup for interrupted jobs fail safely. An unreadable or unavailable job record no longer prevents the scanner from entering its normal cleanup path.
- Added focused regression coverage for canonical duplicate selection, weak fingerprint handling, multi-term relevance and the in-memory 2,000-document cap.

## Additional verification notes

- The document-index helper passes strict TypeScript checks with `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` enabled.
- The folder scanner component and Google Drive picker pass an isolated semantic TypeScript check using local declaration stubs for the unavailable project dependencies.
- A Node runtime harness passed checks for cache reuse rules, weak-hash rejection, duplicate canonical selection, ranked search, scan-job recovery, notebook-scoped clearing and the 2,000-document memory fallback cap.
- A real browser IndexedDB persistence run was attempted with the available headless Chromium binary but did not complete in this environment. The IndexedDB-backed browser path therefore remains unverified here and must be tested in the deployed browser build.
- The official Vitest, Vite production build and ESLint commands could not start because `vitest`, `vite` and `eslint` are not installed in this extracted environment.
