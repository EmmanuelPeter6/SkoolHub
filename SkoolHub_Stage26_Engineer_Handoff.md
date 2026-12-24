# SkoolHub Stage 26 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 26: **StudyHub Campaign-Aware Review Sessions**.

- Stage 25 baseline archive: `SkoolHub_Main_Codebase_StudyHub_Custom_Revision_Campaigns_Stage25.zip`
- Stage 25 baseline SHA-256: `7000d56803a3033092eb145ecc10dc411c62fbf5e30c0adeae0a5e12eb3950ce`
- Stage 25 baseline inventory: 376 files.
- Stage 26 complete cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Campaign_Aware_Review_Sessions_Stage26.zip`
- This archive supersedes Stage 25 only after the project owner accepts it. It is a complete project archive, not a patch package. The Stage 26 package contains 378 files: all 376 Stage 25 files retained, two new documentation files added, nine existing files modified and no files removed.

The project may be continued by a human developer, a VS Code agent, Lovable AI or a combination. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage25_StudyHub_Custom_Revision_Campaigns.md`, `docs/Stage26_StudyHub_Campaign_Aware_Review_Sessions.md` and this handoff before editing.

## Product behaviour implemented

- Adds an active Stage 25 campaign selector and campaign progress summary inside the existing Unified Review Session panel.
- A selected campaign loads only the notebook IDs captured when that campaign was created. Notebooks added later do not silently join; deleted/unavailable notebooks are not replaced with another notebook.
- Reuses due Unified Review records that match the campaign's exact target and captured notebook scope.
- Adds never-scheduled confirmed Past Question records that exactly match the saved target.
- Topic campaigns can also add never-scheduled lecture-pack flashcards and lecture-pack quiz questions whose saved topic title matches the target exactly.
- Course campaigns include saved Past Question Library records only, and only when the saved `StudyQuestion.course` field matches. A lecture-pack course string, title, source, question prompt or Micro-Quiz heading is not a course link.
- Target normalization is limited to Unicode NFKC normalization, trimming/collapsing whitespace and case folding. No semantic aliases, fuzzy title/prompt matching or AI inference are added.
- Micro-Quiz records are excluded from campaign queues because their current metadata does not provide a verified topic or course relationship. Their ordinary non-campaign Unified Review flow remains unchanged.
- Existing future-scheduled records are not pulled forward. Any existing schedule for a source prevents it from being re-added as new material. Matching due records are reused once with their existing scheduler metadata.
- New items receive virtual in-memory schedules for queue display. Persistent schedules are created or updated only when the learner uses the existing review functions.
- Past Questions are eligible only when `answerStatus === "confirmed"` and `answer` is non-empty.
- In campaign sessions only, confirmed multiple-choice and short-answer Past Questions can be graded through the existing `gradeStudyQuestion` implementation. Multiple-choice uses its existing answer/option matching; short-answer requires exact normalized wording. Essay/structured questions remain self-rated recall and are not automatically graded.
- Campaign Past Question attempts use the exact saved question ID, explicit saved topic labels, `question_library` origin, existing `saveStudyQuizAttempt`, a stable retry source key, and the existing `recordStudyQuestionReview` path with the saved attempt ID.
- Lecture-pack quiz questions continue through the existing `lecture_study_pack` attempt origin and `recordLectureStudyQuestionReview` path. Micro-Quiz attempts retain their existing origin and behaviour outside campaign sessions.
- Flashcard ratings and self-rated Past Question recall update spaced repetition but do not increase a campaign's graded-response target. Only saved graded responses counted by Stage 25's `buildRevisionCampaignProgress` advance the target.
- Skipping does not record an attempt or alter a schedule. Failed writes remain retryable with the stable pending source key; schedule updates use the saved attempt ID to avoid duplicate scheduler processing.
- After saved objective campaign attempts and when leaving a campaign session, campaign progress/queue is refreshed from saved records.
- Standard non-campaign Unified Review behaviour remains unchanged.

## Changed and added files

Added:
- `docs/Stage26_StudyHub_Campaign_Aware_Review_Sessions.md`
- `SkoolHub_Stage26_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/unified-review-session.ts`
- `src/features/studyhub/unified-review-session.test.ts`
- `src/features/studyhub/UnifiedReviewSession.tsx`
- `src/features/studyhub/revision-campaigns.ts` (exports the same normalization used by the Stage 25 campaign model)
- `src/features/studyhub/notebook.css`
- `README.md`
- `roadmap.md`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`

No files are intentionally removed. Package manifests, `bun.lock`, database migrations, Android source files and CI workflows are preserved from Stage 25.

## Persistence and limitations

- No new localStorage key, IndexedDB store, backend endpoint, AI provider call, schema migration, cloud sync, calendar integration, notification delivery or Android feature is added.
- Campaign definitions remain in `schoolhub.studyhub.revision-campaigns.v1`; attempts and schedules continue to use their established stores.
- Campaign queues are derived from currently available saved notebooks, questions, lecture packs, schedules and attempts. Unfinished session selection is transient UI state and is not checkpointed.
- Future-scheduled materials are intentionally unavailable until due. This avoids bypassing spaced-repetition timing even when a campaign target matches.
- Course campaigns cannot yet map generated lecture-pack or Micro-Quiz material to a course. A separate, validated course-link data model would be required before that is safe.
- Micro-Quiz campaign attribution remains unavailable until the source record has explicit, trustworthy target metadata.
- Flashcards and self-rated recall are useful campaign practice but are not graded responses and therefore do not move the campaign's graded-response target.
- All relevant records remain browser-local; no account-level backup or cross-device sync is included.

## Verification performed in this environment

- Stage 25 archive SHA-256 verified against its handoff; archive integrity passed; 376 baseline files extracted.
- Stage 25 file-preservation comparison: all 376 baseline paths are present in the Stage 26 project; no baseline file was removed.
- Focused strict TypeScript check for `unified-review-session.ts` and `revision-campaigns.ts`: passed.
- Focused strict TSX/test check for `UnifiedReviewSession.tsx` and the updated review test file using temporary ambient declarations for unavailable React/router/UI/Vitest dependencies: passed. This is a focused check, not the full application typecheck.
- Campaign queue runtime smoke scenarios: 11/11 passed. Scenarios cover exact topic/course matching, normalization boundaries, captured notebook scope, due/future/unscheduled items, duplicates, confirmed answer gates, Micro-Quiz exclusions and session-size selection.
- TypeScript/TSX source parse scan: 236 files, zero syntax diagnostics.
- `notebook.css` brace/comment/string structure check: passed.
- Final archive integrity and project content comparison: rerun on the deliverable before release.

Not run / not verified:
- Official Vitest suite, because project dependencies are not installed in this environment.
- Full-project TypeScript check, ESLint, Vite production build and browser end-to-end tests.
- Real-browser acceptance of IndexedDB/local storage interactions, campaign creation-to-review navigation, objective attempt persistence, retries, refresh recovery and mobile layout.
- Android Gradle compilation, APK generation, physical-device QA, signing or Play review.

Do not represent these outstanding checks as passed or claim a production deployment.

## VS Code / local engineering commands

Use the committed `bun.lock` as the package-manager source of truth; do not create a competing lockfile. With Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Check the current `package.json` scripts before adapting commands. Use the committed Node/Bun toolchain. Do not upgrade dependencies as part of this feature. Run the focused test `src/features/studyhub/unified-review-session.test.ts` and the complete suite in the destination environment.

## Lovable-specific constraints

- Keep the existing TanStack architecture and Lovable project structure.
- Do not hand-edit Lovable-managed `supabase/migrations/`, `drizzle/` migrations or generated files.
- Do not add client-side provider keys. Stage 26 does not need the AI Gateway.
- Any future backend/cloud-sync proposal must be separately scoped, including authentication, per-user access control, RLS, migration review and offline conflict handling.
- Do not claim deployment, migration or production integration unless Lovable reports success and it has been independently verified.

## Android work remains deferred

Keep Android Stage 16/17 code intact. Actual Gradle compilation, APK generation and audit, physical-device tests, protected signing, security/privacy review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the latest complete cumulative Stage 26 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 25 and Stage 26 feature specifications, and this handoff before editing. Inspect the repository and exact existing code paths before proposing changes. Preserve every existing route, feature, module, assessment record, answer-key status, review schedule, migration, lockfile, Android source and CI workflow. Make only owner-approved, backward-compatible changes.
>
> For campaign-aware review, use the existing Stage 25 campaign storage and `buildRevisionCampaignProgress`, the existing Unified Review queue, `gradeStudyQuestion`, `saveStudyQuizAttempt`, and established spaced-repetition functions. Use only captured campaign notebook IDs. Topic and course matches must use the explicit saved metadata rules in the Stage 26 spec; do not fuzzy-match prompts/titles, infer Micro-Quiz topics or map generated material to a course without a separately approved data model. Never pull a future-scheduled item forward, duplicate an existing schedule, expose an unconfirmed Past Question answer, or auto-grade an essay/structured response. Keep Past Question attempt IDs/origins/topics exact, lecture quiz origins unchanged, and retry/schedule writes idempotent. Flashcard/self-rated recall does not advance a graded-response campaign target. Skipping must not save or reschedule. Preserve standard non-campaign Unified Review behaviour.
>
> Do not add migrations, cloud sync, new stores, AI calls, reminders, calendar functions or Android changes unless separately approved. Do not hand-edit Lovable-managed files or put secrets in the client. Add focused tests, run supported quality checks, inspect the complete diff, package the entire cumulative project and report exact changed files, commands, results, limitations and unfinished work. Support a human developer, VS Code coding agent or Lovable AI without replacing the current architecture.
