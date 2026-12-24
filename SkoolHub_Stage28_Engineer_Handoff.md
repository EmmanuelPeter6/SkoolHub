# SkoolHub Stage 28 — Engineer & AI-Agent Handoff

## 1. Delivery and source of truth

Feature: **StudyHub Review Session History & Insights**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Resumable_Unified_Review_Sessions_Stage27.zip`
- Stage 27 SHA-256: `da3dad58fd9f2ab497d96a29467bfcf4df55017940235048824658ceaeeb21f0`
- Stage 27 archive inventory: 382 files.
- Stage 28 output archive: `SkoolHub_Main_Codebase_StudyHub_Review_Session_History_Insights_Stage28.zip`
- Stage 28 output archive inventory: 387 files (382 baseline files + 3 source/test files + 2 documentation files; no files removed).
- The Stage 28 archive supersedes Stage 27 only after the project owner accepts it.
- Deliver the entire cumulative project ZIP. This is not a patch package.

The working source was extracted from the exact Stage 27 archive and inspected against `SkoolHub_Stage27_Engineer_Handoff.md`. `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage27_StudyHub_Resumable_Unified_Review_Sessions.md`, `UnifiedReviewSession.tsx`, the existing review queue, question/attempt store and notebook integration were read before implementation.

## 2. Implemented behaviour

- Adds a **Review Session History & Insights** panel beneath the existing Unified Review Session.
- Records general/campaign session identity, notebook scope, dates, status and aggregate completed/skipped/unavailable counters.
- Records compact per-item source references and outcomes (`completed`, `skipped`, `unavailable`). Events include notebook ID, source question ID, item kind, source title, explicit topic labels, timestamp and one of an existing Student Performance attempt ID or a recall rating.
- Does not duplicate prompts, answer options, answers, answer keys, scores, explanations or full attempt data.
- Uses the existing Student Performance attempt store as the only source of graded accuracy. The history event joins through `(notebookId, attemptId)`; attempt IDs are not assumed globally unique across notebook stores.
- Recall ratings remain distinct from graded outcomes. Skipped and unavailable items do not count as incorrect.
- Compares the two latest completed sessions with linked graded attempts using saved attempt graded-response counts and accuracy.
- Shows a repeated-difficulty topic only when the topic is explicit in the source/response and evidence (incorrect saved attempt or Again/Hard recall) exists in at least two distinct sessions.
- Shows a repeated missed question only when the exact same saved `(notebookId, questionId)` has an incorrect linked attempt in at least two sessions.
- Includes expandable recent session details, a recent 20-session view, latest 100 events per expanded session and a Markdown snapshot export into the currently open notebook.
- If a Stage 27 checkpoint has no matching Stage 28 history row, safe resume/discard paths backfill the compact history record.

## 3. Persistence and safeguards

- New localStorage key: `schoolhub.studyhub.unified-review-history.v1`.
- Stage 27 checkpoint key/schema is separate and remains unchanged.
- Retention: maximum 80 session rows and 6,000 per-item events across retained history. Old item detail may be pruned; aggregate counters remain and the UI discloses pruned detail.
- Event writes are source-keyed/idempotent. Completed/skipped/restored item detail and its summary counts are written together through `updateUnifiedReviewHistoryWithItems`.
- A history-write failure can show a warning but must not block `saveStudyQuizAttempt`, existing recall schedulers or their idempotency flow.
- Missing notebooks or unreadable linked attempts reduce the available insights. The UI warns rather than treating missing data as a wrong answer or inventing a topic.
- Browser-local only. No cloud sync, account backup, new backend endpoint, database migration, AI call, notification, calendar or Android change.

## 4. Files added

- `src/features/studyhub/unified-review-history.ts` — bounded versioned local history, normalization, upsert/session mutations, attempt joins, insights and Markdown formatter.
- `src/features/studyhub/unified-review-history.test.ts` — focused Vitest coverage for persistence, idempotence, attempt joins, topic thresholds, malformed storage and retention.
- `src/features/studyhub/UnifiedReviewHistory.tsx` — dashboard, comparisons, repeated difficulty, details and note export.
- `docs/Stage28_StudyHub_Review_Session_History_Insights.md` — functional specification, boundaries and acceptance checklist.
- `SkoolHub_Stage28_Engineer_Handoff.md` — this handoff.

## 5. Files modified

- `src/features/studyhub/UnifiedReviewSession.tsx` — record lifecycle transitions and item outcomes; backfill history for safely recovered Stage 27 sessions; render history panel.
- `src/features/studyhub/NotebookPages.tsx` — pass existing notebook note-save callback into review history export.
- `src/features/studyhub/notebook.css` — responsive history/comparison/session-detail styles.
- `README.md` — Stage 28 feature and limitation summary.
- `roadmap.md` — Stage 28 completed scope plus outstanding full-environment QA.
- `docs/SkoolHub_Development_Governance.md` — rules for history provenance, metrics and retention.
- `docs/AI_Agent_Implementation_Guide.md` — Stage 28 current boundaries and agent checks.

No files were removed. The project package manifest, `bun.lock`, SQL/Drizzle migrations, Android source project, CI workflows and existing feature modules are preserved.

## 6. Verification performed

| Check | Result |
|---|---:|
| Stage 27 baseline files preserved | 382/382 |
| Added files | 5 |
| Modified files | 7 |
| Removed files | 0 |
| Focused strict TS/TSX checks with temporary declarations | Passed |
| History runtime scenarios | 8/8 passed |
| Notebook-scoped attempt ID collision scenario | Passed |
| Stage 27 checkpoint regression scenarios | 10/10 passed |
| Android release-tool regression tests | 12/12 passed |
| Repository TS/TSX syntax scan | 245 files, 0 syntax diagnostics |
| CSS delimiter-balance check | Passed |
| Final archive integrity/content checks | See delivery report/final message |

The focused strict check uses temporary local declaration shims because project dependencies are not installed in this environment; it is not a substitute for the full application typecheck or official Vitest. The custom runtime harness is dependency-free and covers the history logic independently.

Not run:
- Official Vitest suite.
- Full-project TypeScript check.
- ESLint.
- Vite production build.
- Browser E2E / real-browser localStorage quota, navigation and mobile acceptance.
- Deployment, backend/cloud-sync or live third-party integration.

Do not claim any of the above as passed. Run them in the destination environment.

## 7. Local engineering commands

Use the committed `bun.lock` as package-manager source of truth. Do not generate a competing package lock. Check `package.json` scripts before running. In a supported Bun environment:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

For Stage 28 focused tests:

```bash
bunx vitest run src/features/studyhub/unified-review-history.test.ts
```

Do not upgrade the framework or dependencies as part of this feature.

## 8. Acceptance test checklist

1. Start a general session, complete a quiz item, and confirm a history event links to the saved Student Performance attempt ID.
2. Start a campaign session, complete a confirmed objective Past Question, and confirm the existing `question_library` attempt remains the grading source.
3. Rate a flashcard and a general Past Question; verify the recall rating is shown separately and not counted in accuracy.
4. Skip an item; verify it is shown as skipped and not incorrect.
5. Pause, resume, complete and discard sessions; verify history statuses and counters update without altering checkpoint/attempt/scheduler semantics.
6. Refresh during a pending attempt; verify Stage 27 retry remains idempotent and the history item points to the one resulting saved attempt.
7. Simulate failure to write the history key; verify the actual attempt or recall save can still complete and a warning is visible.
8. Create two distinct sessions with an incorrect result for the same explicit topic; verify the topic appears only after the second session.
9. Create an Again/Hard flashcard recall in two distinct sessions with explicit topic metadata; verify the topic signal and ensure blank topic labels never appear.
10. Miss the same exact source question in two distinct sessions; verify repeated-miss details. A same-session duplicate or unrelated same-text question from another notebook must not qualify.
11. Create two notebook stores with the same attempt ID; verify attempt lookup and accuracy remain notebook-scoped.
12. Remove a source notebook or attempt; verify a warning and incomplete metrics rather than an invented incorrect result.
13. Reach retention limits; verify item details are pruned transparently and aggregate counts remain.
14. Save a Markdown snapshot; verify it appears in the currently open notebook and remains editable.
15. Run Stage 27 pause/resume regression tests and all previous project acceptance checks.

## 9. VS Code agent / human engineer instructions

- Start from the complete Stage 28 ZIP or the exact accepted Stage 28 branch, not a feature-only folder or an older stage.
- Read `AGENTS.md`, this handoff, `docs/Stage28_StudyHub_Review_Session_History_Insights.md`, `docs/SkoolHub_Development_Governance.md` and `docs/AI_Agent_Implementation_Guide.md` first.
- Inspect the current source before editing. Make minimal backward-compatible changes and preserve all prior stages.
- Use the committed Bun lockfile. Do not hand-merge older zips, replace project architecture, change package versions, or remove Android/CI code.
- Do not copy answer text, answer keys or grades into the new history store. Do not infer topics or count skipped/unavailable/recall-only items as incorrect.
- Add/update focused tests, run all available quality checks, inspect `git diff`, and report exact changed files and unrun checks.

## 10. Lovable AI constraints

- Keep the existing TanStack/React project structure and Lovable project synchronization.
- Do not hand-edit Lovable-managed/generated files or migrations. Stage 28 has no database migration.
- Do not add client-side provider credentials or backend calls. This stage makes no AI call.
- Do not claim deployment or production integration unless Lovable reports success and the result is verified.

## 11. Copy-ready implementation prompt

> Continue the existing SkoolHub project from the accepted complete Stage 28 cumulative archive/branch. Read `AGENTS.md`, `SkoolHub_Stage28_Engineer_Handoff.md`, `docs/Stage28_StudyHub_Review_Session_History_Insights.md`, `docs/SkoolHub_Development_Governance.md` and `docs/AI_Agent_Implementation_Guide.md` before editing. Inspect the complete repository and current source code. Preserve all existing routes, features, assessment attempts, answer-key states, review schedules, migrations, lockfile, Android sources and CI. Stage 28 adds a browser-local review history index only: `schoolhub.studyhub.unified-review-history.v1`. Keep Student Performance attempts and spaced-repetition records authoritative. Store only compact `(notebookId, source questionId, kind, outcome, topic label, attemptId or recallRating)` references; never copy prompts, answers, marks or answer keys. Link accuracy using the exact `(notebookId, attemptId)` pair. Keep self-rated recall separate from objective accuracy; skipped and unavailable items are not incorrect. Require explicit topic labels and evidence across at least two distinct sessions before reporting recurring difficulty. Keep the 80-session/6,000-event retention bounds and disclose pruned details. A history write failure must not block an existing quiz or schedule save. Preserve Stage 27's checkpoint IDs, source revalidation and idempotency semantics. Implement only the next owner-approved scope with small backward-compatible changes, focused tests and explicit browser-local limitations. Do not add cloud sync, migrations, AI calls or Android work unless separately approved. Run supported typecheck/lint/tests/build, inspect the complete diff, package the full cumulative project and report exact commands, results and outstanding checks. Support a human developer, VS Code agent or Lovable AI; never hand-edit Lovable-managed migrations/generated files or claim deployment without evidence.

## 12. Android work remains deferred

Keep Android Stage 16/17 code and workflows intact. Real Gradle compilation, APK generation and audit, physical-device QA, protected signing, security/privacy review and Google Play submission remain deferred, not cancelled. Resume only when the project owner asks.
