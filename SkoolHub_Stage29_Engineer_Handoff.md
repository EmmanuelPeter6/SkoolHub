# SkoolHub Stage 29 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 29: **StudyHub Targeted Topic Revisit Sessions**.

- Stage 28 baseline archive: `SkoolHub_Main_Codebase_StudyHub_Review_Session_History_Insights_Stage28.zip`
- Stage 28 baseline SHA-256: `1f0eda0170bfb65c1bc16e0cb96bb4ea5770ef632ca435b677f0050ffa6fb30e`
- Stage 28 archive inventory: 387 files under `SkoolHub latest15/`.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Targeted_Topic_Revisit_Sessions_Stage29.zip`
- Stage 29 supersedes Stage 28 only after the project owner accepts it.
- This is a complete cumulative project archive, not a patch bundle.

The source archive was opened and tested as a valid ZIP. Its 387-file inventory was compared against the extracted Stage 29 working tree: all 387 baseline paths are present, with no missing baseline files. The five? No—Stage 29 adds four files total (feature helper, focused test, stage documentation and this handoff) and makes scoped modifications to existing files. See the packaged archive inventory for exact counts.

The project may be continued by a human engineer, VS Code coding agent, Lovable AI or a combination. Before editing, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage28_StudyHub_Review_Session_History_Insights.md` and `docs/Stage29_StudyHub_Targeted_Topic_Revisit_Sessions.md`.

## Product behavior implemented

- Adds **Revisit topic** actions to repeated-difficulty topic insights in Unified Review History.
- Adds **Revisit question** actions to repeated-miss insights for an exact saved source.
- Adds `targeted` as a third Unified Review mode alongside existing `general` and `campaign` modes.
- Builds a targeted queue from currently saved sources; it does not retrieve question content from history text.
- Topic targeting uses explicit Past Question topic labels and saved lecture-pack topic titles, normalized only for Unicode compatibility, whitespace and case.
- Topic targeting can include matching currently due content and never-scheduled confirmed Past Questions/lecture-pack flashcards/quizzes through virtual in-memory schedules.
- Topic targeting excludes Micro-Quiz sources because they do not carry verified topic attribution.
- Exact-question targeting requires the precise `(notebookId, kind, questionId)` reference. A due Micro-Quiz source may be selected this way without a topic label.
- Future-scheduled sources are never pulled forward. Existing schedules suppress unscheduled recreation, even if the matching source would otherwise qualify.
- Unscheduled Past Questions require `answerStatus === "confirmed"` and a non-empty answer.
- Targeted Past Questions remain self-rated. The campaign-only objective auto-marking gate is not enabled in targeted mode.
- Target descriptors are persisted in the existing Stage 27 checkpoint and Stage 28 history stores, and validated on read/resume.
- The Review Session resume path rebuilds targeted queue contents from current sources and applies the existing source/due revalidation rules.
- Existing assessment origins, attempt-save API, scheduler APIs, idempotency keys and pending-write protections are reused.

## Architecture and changed files

Added:
- `src/features/studyhub/targeted-review-session.ts`
- `src/features/studyhub/targeted-review-session.test.ts`
- `docs/Stage29_StudyHub_Targeted_Topic_Revisit_Sessions.md`
- `SkoolHub_Stage29_Engineer_Handoff.md`

Modified implementation/test/UI files:
- `src/features/studyhub/unified-review-session.ts`
- `src/features/studyhub/unified-review-history.ts`
- `src/features/studyhub/UnifiedReviewHistory.tsx`
- `src/features/studyhub/unified-review-session-checkpoint.ts`
- `src/features/studyhub/UnifiedReviewSession.tsx`
- `src/features/studyhub/unified-review-session-checkpoint.test.ts`
- `src/features/studyhub/unified-review-history.test.ts`
- `src/features/studyhub/notebook.css`

Project documentation also updates `README.md`, `roadmap.md`, `docs/SkoolHub_Development_Governance.md` and `docs/AI_Agent_Implementation_Guide.md`.

No files are intentionally removed. Package manifest, Bun lockfile, existing database migrations, Android sources and CI workflows remain intact.

## Storage and safety rules

- No new localStorage key/store is added. Target descriptors are part of the existing `schoolhub.studyhub.unified-review-session.v1` checkpoint and `schoolhub.studyhub.unified-review-history.v1` history records.
- Do not copy question text, options, correct answers, answer keys, scores or full attempts into history/checkpoint storage.
- Reuse the existing `(notebookId, attemptId)` join discipline. Attempt IDs are not assumed globally unique.
- Never use fuzzy question matching, inferred topic tags, prompt parsing or semantic topic aliases.
- Never put future-scheduled items in a targeted queue. If a matching saved source has a schedule that is not due, leave it alone.
- Never select an unconfirmed/empty-key Past Question as a new unscheduled item.
- Do not enable campaign-only objective Past Question marking for a targeted session. Targeted Past Questions stay in self-rated recall mode.
- Preserve Stage 27 stable pending action keys and schedule `lastProcessedActionId` / `lastProcessedAttemptId` protections. Retry must not double-grade or double-schedule.
- Skip remains a no-grade/no-schedule operation. A pending write must remain protected by existing Stage 27 behavior.
- Browser-local storage only; no cloud sync or cross-device resume is claimed.

## Verification performed in this environment

- Focused strict TypeScript/TSX check: `tsc -p /mnt/data/stage29-tsconfig.json` — passed. This check uses temporary declaration shims because project dependencies are not installed here; it is not a full-project typecheck.
- Focused helper compile: `tsc -p /mnt/data/stage29-runtime-tsconfig.json` — passed.
- Targeted queue runtime scenarios: 8/8 passed, covering exact topic match, notebook scope, due/future schedules, confirmed answer key gate, Micro-Quiz attribution, exact question identity, kind mismatch and cross-notebook mismatch.
- Browser-storage/history/checkpoint runtime scenarios: 3/3 passed, covering targeted history descriptor persistence, targeted checkpoint round-trip/scope rejection, and explicit notebook scope on topic insights.
- The updated focused tests are included in the package; official Vitest has not been run in this environment.
- Stage 28 ZIP integrity was checked before extraction; final Stage 29 archive integrity and exact content matching are checked by the build report/delivery process.

Not run / not verified:
- Official Vitest suite because Bun and project `node_modules` are not available in this environment.
- Full-project TypeScript semantic typecheck, ESLint and Vite production build.
- Browser E2E, actual localStorage quota behavior, multi-tab behavior, and physical mobile acceptance.
- Android Gradle build, APK generation/audit, physical-device tests, signing or Play Store review.
- Production deployment or cloud sync.

## Local/VS Code commands

Use the committed `bun.lock` as the package-manager source of truth. Do not add a competing lockfile or upgrade dependencies as part of Stage 29.

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Relevant focused tests include:

```bash
bunx vitest run src/features/studyhub/targeted-review-session.test.ts src/features/studyhub/unified-review-session-checkpoint.test.ts src/features/studyhub/unified-review-history.test.ts
```

Verify actual scripts in `package.json` before running. Browser QA should exercise:
- Start a topic revisit from repeated difficulty insight.
- Start exact-question revisit from repeated-miss insight.
- Verify exact topic/notebook/kind/question matching.
- Verify future schedules and unconfirmed keys are excluded.
- Verify targeted Past Questions remain self-rated, not campaign auto-marked.
- Pause/refresh/resume targeted session and interrupt objective/recall save operations.
- Verify no duplicate attempt/schedule updates after retry.
- Verify skip, finish, history and notebook report behavior.
- Test unavailable/deleted notebook/source, blocked/quota localStorage, narrow/mobile viewport and multiple tabs.

## Lovable-specific constraints

- Keep the existing TanStack/React project architecture and Lovable project structure.
- Do not hand-edit Lovable-managed `supabase/migrations/`, `drizzle/` or generated files.
- Stage 29 does not require database, migration, backend, AI Gateway or secret changes. Do not add them speculatively.
- Do not expose provider keys or secrets in browser code.
- Do not claim deployment or migrations were applied unless Lovable reports success and the resulting project is verified.

## Android work remains deferred

Keep Android Stage 16/17 source, workflows and release scripts intact. Android Gradle compilation, APK generation and audit, physical-device QA, protected signing, security/privacy review and Google Play approval remain deferred, not cancelled. Resume only when the project owner explicitly asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the latest complete cumulative Stage 29 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 28 documentation/handoff and `docs/Stage29_StudyHub_Targeted_Topic_Revisit_Sessions.md` before editing. Inspect the repository and current implementation before making changes. Preserve every existing route, module, Stage 1–28 feature, assessment attempt, confirmed/unconfirmed answer-key state, spaced-repetition schedule, Stage 27 checkpoint, Stage 28 history record, migration, lockfile, Android source and CI workflow. Build only owner-approved follow-on scope. Targeted revisits must use exact notebook-scoped source references and explicit saved topic labels only; never infer topics from prompts or use fuzzy source matching. Never pull future-scheduled material forward or recreate a scheduled source as new. Unscheduled Past Questions require a confirmed non-empty answer key, but targeted Past Questions remain self-rated and must not inherit campaign-only auto-marking. Reuse existing attempt origins, attempt APIs, schedule APIs and idempotency markers. Preserve checkpoint revalidation and write-recovery safety. Do not create a second gradebook or duplicate prompts/answers/grades in history. Keep storage browser-local unless separately approved. Make small backward-compatible changes, add focused tests, run actual supported checks, inspect the final diff, package the full cumulative project, and report exact changed files, test commands/results, limitations and unfinished work. Support a VS Code agent, Lovable AI or human engineer, but do not hand-edit Lovable-managed files or claim deployment without evidence. Android Stage 16/17 release work remains deferred, not cancelled.
