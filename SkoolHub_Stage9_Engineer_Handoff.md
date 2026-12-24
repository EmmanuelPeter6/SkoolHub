# SkoolHub Stage 9 — Engineer handoff

## Source of truth

The cumulative Stage 9 ZIP is built from the verified Stage 8 project archive:

`SkoolHub_Main_Codebase_StudyHub_Micro_Quizzes_Stage8.zip`

Use the Stage 9 ZIP as the new authoritative cumulative baseline. It contains the complete project, not a patch. Preserve all previous StudyHub, ExamHub, Marketplace, route and project files. Do not reconstruct the project from an earlier stage.

## Build delivered

**StudyHub Micro-Quiz Performance and Adaptive Revision Integration** connects Stage 8 Learn & Check results to the Student Performance Intelligence and the Stage 7 spaced-repetition engine.

### User experience

1. The learner submits a complete Micro-Quiz checkpoint.
2. The result is saved to the existing Student Performance attempt store and appears in the Learn & Check performance totals and the Structured Question Library's Student Performance history.
3. Each objective answer seeds a separate micro-quiz spaced-repetition schedule. Correct is mapped to `good`; incorrect is mapped to `again`.
4. When due, a review card appears in Learn & Check. The learner opens its disclosure to see the answer, explanation and source evidence, then rates recall as Again, Hard, Good or Easy.
5. The next interval follows the shared Stage 7 scheduler rules.

## Critical integrity boundaries

- Micro-quiz attempts use `origin: "micro_quiz"` and include source/section provenance.
- Micro-quiz question IDs are stable for the same source, checkpoint and normalized prompt.
- Attempt IDs are deterministic from a source key, so mount-time backfill and normal retries are idempotent.
- Micro-quiz questions are **not** imported into `StudyQuestion`, the official Past Question Library, or its answer-validation queue.
- AI-generated micro-quiz answers are not human-confirmed answer keys. They remain learning-only answer aids.
- No topic is inferred from the source title or chapter heading. Micro-quiz responses carry no fabricated topic labels and cannot independently trigger a weak-topic label. They contribute to overall objective accuracy and repeat-mistake tracking.
- The existing question-library adaptive queue excludes micro-quiz schedules. Learn & Check renders its own micro-quiz due-review cards.
- Skipped and incomplete checkpoints do not create scored attempts or adaptive schedules.

## Implementation map

| File | Responsibility |
|---|---|
| `src/features/studyhub/micro-quiz-integration.ts` | Builds micro-quiz performance attempts, stable item IDs, records scheduler outcomes and resolves due cards. |
| `src/features/studyhub/micro-quiz-integration.test.ts` | Tests conversion, stable identity, skipped/incomplete exclusion and integration coverage. |
| `src/features/studyhub/MicroQuizLearning.tsx` | Backfills submitted Stage 8 progress, displays micro-quiz performance and due review cards, captures recall ratings. |
| `src/features/studyhub/micro-quizzes.ts` | Lists stored checkpoint progress and removes review schedules when plans are deleted or evicted. |
| `src/features/studyhub/adaptive-revision.ts` | Extends schedule records with optional source metadata and adds micro-quiz-specific schedule helpers. |
| `src/features/studyhub/question-library.ts` | Adds optional attempt provenance and deterministic idempotent attempt IDs for source-keyed writes. |
| `src/features/studyhub/QuestionLibrary.tsx` | Distinguishes micro-quiz attempts in history and keeps micro schedules out of the legacy question queue. |
| `src/features/studyhub/notebook.css` | Responsive performance and due-review panel styles. |
| `docs/StudyHub_Micro_Quiz_Performance_Adaptive_Revision_Stage9.md` | Feature scope, data rules, limitations and acceptance checklist. |

## Storage and migration

No database migration is required. `StudyQuizAttempt` additions are optional fields, so old attempt records remain readable. Attempts continue to use the existing IndexedDB `attempts` store. Micro-quiz plans/progress and scheduler entries continue to use their existing localStorage keys.

The `StudyReviewSchedule` shape gains optional `sourceType`, `sourceTitle`, `sourcePlanId` and `sourceCheckpointId`. The reader tolerates legacy entries without these fields. Existing review schedules are not reset.

## Verification completed in this environment

- Stage 8 ZIP extracted and all **311 archive entries** were readable before modification.
- Focused strict TypeScript check passed for `question-library.ts`, `adaptive-revision.ts`, `micro-quizzes.ts` and `micro-quiz-integration.ts`, including `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
- Whole-project source syntax scan: **203 TypeScript/TSX files scanned, 0 syntax errors** (excluding declaration files).
- Focused strict TypeScript check passed for the core services and the three new/modified regression test modules, using temporary Vitest type declarations because dependencies are not installed.
- StudyHub stylesheet parsed successfully with PostCSS (**720 top-level rules/at-rules**).
- Focused Node runtime harness: **17 assertions passed**, including idempotent attempt writes, performance attribution, stable question IDs, separate adaptive schedules, due-card lookup and cleanup when a lesson is deleted.
- Source-level regression tests were added for attempt conversion, identity stability, skipped/incomplete exclusion, local persistence, due-review lookup, schedule idempotency and plan cleanup.

## Not run / release blockers

Project `node_modules` are not present in this environment. Therefore the official Vitest runner, full project strict TypeScript check, ESLint, Vite production build, browser/device tests, accessibility audit, live AI gateway tests and authenticated backend/security tests were not run. The focused checks above are not a substitute for those release checks.

## Engineer QA checklist

1. Install dependencies from the committed lockfile and run `npm run test`, `npm run lint` and `npm run build`.
2. Submit a complete micro-quiz checkpoint. Confirm one `origin: "micro_quiz"` attempt is written and the Learn & Check totals update.
3. Refresh and reopen Learn & Check. Confirm Stage 8 completed results backfill once rather than duplicating attempts or scheduler events.
4. Confirm each response is represented with a stable source/checkpoint/question identity. Repeat the same source section in a new plan and confirm repeated-question tracking can recognise matching wording.
5. Confirm correct answers begin with `good`, incorrect answers begin with `again`, and the first due date follows the shared scheduler interval logic.
6. Advance the system clock or use controlled test time to expose due micro-quiz cards. Confirm answer/explanation/evidence must be revealed before rating buttons appear.
7. Exercise Again, Hard, Good and Easy. Confirm the due date and schedule counters update and the card leaves the due queue.
8. Confirm skipped or incomplete checkpoints create no performance record or schedule.
9. Confirm micro-quiz items do not appear as official `StudyQuestion` records, do not confirm answer keys and do not create inferred subject/topic labels.
10. Delete a lesson plan and test plan-cap eviction. Confirm associated micro-quiz progress and schedules are cleaned while historical performance attempts remain available.
11. Confirm Stage 5/7 Structured Question Library analytics and its adaptive review queue still behave as before.
12. Re-run ExamHub, Marketplace and notebook regression checks; no route or existing workflow should be removed.

## Future backend work (not included)

Move learner attempts, review schedules and event history to authenticated server-side APIs with per-user/notebook ownership, concurrency-safe writes, immutable review events, retention policy and cross-device reconciliation. Add server-side validation before relying on any AI-generated answer for official assessment. This stage does not claim account sync or production security.
