# SkoolHub Stage 24 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 24: **StudyHub Weekly Progress Reports & Learning Milestones**.

- Intended baseline: the owner's Stage 23 cumulative project, `SkoolHub_Main_Codebase_StudyHub_Learning_Analytics_and_Goals_Stage23.zip`.
- The uploaded Stage 23 ZIP in this working session was truncated (1.5 MB) and did not contain a readable ZIP central directory. It was not used as a ZIP extraction source.
- To avoid falling back to Stage 22, the available Stage 23 working tree was verified against the intact Stage 22 archive: all 361 Stage 22 files were present; all five Stage 23 additions and five modified files matched the Stage 23 handoff/change map. The resulting Stage 23 tree contained 366 files.
- Stage 24 was built from that reconciled 366-file Stage 23 tree. The new Stage 24 ZIP is the complete cumulative delivery and should become the next baseline only after owner acceptance.
- The Stage 23 incomplete ZIP should not be used by an engineer as the source archive. Use the newly delivered Stage 24 complete ZIP.

The project may be continued by a human engineer, a VS Code coding agent, Lovable AI or a combination. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 23 specification and this handoff before editing.

## Product behaviour implemented

- Adds a **Weekly Report** tab to the existing StudyHub notebook workspace. The Stage 23 Analytics tab remains separate and intact.
- Aggregates existing saved quiz attempts from all notebooks currently available in this browser.
- Shows the current local week from Monday through today, plus the two most recent completed Monday–Sunday weeks.
- Compares the latest completed week with the previous completed week for attempt count, graded-response count, accuracy and quiz-activity days.
- Shows daily graded-response counts for the current week.
- Shows days meeting the currently configured Stage 23 daily graded-question goal.
- Shows same-label topic comparison signals only if the exact explicitly stored label has at least three graded responses in each completed week.
- Derives milestones from saved attempts: first graded quiz; 100, 500, 1,000 and 2,500 graded responses; 7, 30 and 100 quiz-activity days; 3, 7, 14 and 30 consecutive quiz-activity days.
- Saves a point-in-time editable Markdown report snapshot into the notebook currently open, using the existing notebook store.

## Data integrity and interpretation rules

- Calendar periods use the browser's local time zone. Weeks start Monday and end Sunday. Current week is Monday through today; both comparison periods are complete weeks.
- Quiz activity day means a saved quiz attempt exists on that local date. It does not prove the learner read, attended a lecture or spent a particular amount of time studying. An attempt with zero graded responses can establish a quiz-activity day but contributes zero to graded goals and accuracy.
- Accuracy is calculated from saved graded response totals only. Pending essays/manual grades are not counted as incorrect.
- Topic comparison uses only exact explicit `topicResults` labels (trimmed). Do not infer labels from question text, quiz titles, source titles or Micro-Quiz sections. Each week must have at least three graded responses for the same label. UI language describes an observed accuracy comparison, not mastery or a guaranteed improvement.
- The current daily goal is applied to historical days. Stage 23 stores only the current value, not the history of goal changes; the UI and Markdown state this limitation.
- Review count means current schedule records whose latest `lastReviewedAt` falls in the period. It is not a full review-event count: a schedule stores only its latest timestamp and may have been reviewed multiple times.
- Milestones are recalculated from currently available local attempts. They are not separately persisted, synced or guaranteed to remain if source notebooks/attempts are deleted.
- Do not infer study duration, reading time, lecture attendance, mastery, exam readiness or future exam results.
- Report generation is read-only. Snapshot saving adds a notebook note but must not modify attempts, answer keys, marks or spaced-repetition schedules.

## Added files

- `src/features/studyhub/weekly-progress.ts`
- `src/features/studyhub/weekly-progress.test.ts`
- `src/features/studyhub/WeeklyProgressReports.tsx`
- `docs/Stage24_StudyHub_Weekly_Progress_Reports_and_Milestones.md`
- `SkoolHub_Stage24_Engineer_Handoff.md`

## Modified files

- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/notebook.css`
- `README.md`
- `roadmap.md`
- `docs/SkoolHub_Development_Governance.md`

No package manifest, Bun lockfile, database migration, Android source, CI workflow or existing assessment module was intentionally changed or removed.

## Acceptance criteria

1. Week calculation is local Monday–Sunday and works across month/year boundaries and daylight-saving transitions.
2. Current-week-to-date is distinct from the two completed comparison weeks.
3. Invalid completion timestamps are excluded; duplicate `(notebookId, attemptId)` rows are counted once.
4. Accuracy and daily question goals use graded responses only; a zero-graded saved attempt may still count as quiz activity.
5. Topic comparisons require at least three explicitly labelled graded responses in both weeks and use the same exact label.
6. Milestone unlock dates are derived deterministically from saved local calendar dates and cumulative graded response totals.
7. Saving a Markdown snapshot creates one note and does not alter quiz attempts, answer-key status or review schedules.
8. Existing Stage 1–23 features, routes, data stores, assessment semantics and Android project remain intact.

## Verification performed in this environment

- Stage 23 source reconciliation: 361/361 Stage 22 files present; five Stage 23 additions and five modified files matched the Stage 23 handoff; 366 Stage 23 files total before Stage 24.
- Focused strict TypeScript check for `weekly-progress.ts`: passed with strict mode, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes` and `noImplicitReturns`.
- Focused TSX typecheck for `WeeklyProgressReports.tsx`: passed using temporary ambient shims for unavailable React, icon and Button package declarations. This is not a substitute for the complete installed-dependency typecheck.
- TypeScript transpile/syntax diagnostics for all four changed TypeScript/TSX source and test files: zero errors.
- Dependency-free runtime scenarios: 9/9 passed, covering local week boundaries, year rollover, graded-only goals/accuracy, topic sample gates, schedule timestamp semantics, milestone thresholds, deduplication, invalid goal fallback and Markdown output.
- Separate America/New_York daylight-saving/local-calendar boundary scenario: passed.
- CSS basic brace/selector structural check: passed.
- A focused run with `noPropertyAccessFromIndexSignature` also surfaced pre-existing TS4111 property-access diagnostics in the imported Stage 23 `adaptive-revision.ts`; that unrelated file was not modified. The complete project typecheck remains unverified.
- Official Vitest, full project typecheck, ESLint, Vite production build and browser acceptance were not run because Bun and project `node_modules` are not available in this environment.
- No deployment, migration, cloud sync or Android build is claimed.

## VS Code / local engineer commands

The committed `bun.lock` is authoritative. Use the project's existing package manager and do not create a second lockfile or upgrade dependencies as part of this stage.

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run the focused test `src/features/studyhub/weekly-progress.test.ts`. Confirm current `package.json` scripts before adapting commands.

## Lovable-specific constraints

- Preserve the existing TanStack Start/Router architecture and Lovable-managed project structure.
- Do not hand-edit Lovable-managed SQL/Drizzle/Supabase migrations or generated files.
- Stage 24 requires no AI Gateway request, provider secret, endpoint or migration.
- Do not claim deployment, migration or cloud persistence unless Lovable reports success and it is verified.

## Android remains deferred

Keep Stages 16/17 Android sources and CI intact. Actual Gradle compilation, APK generation/audit, physical-device QA, protected signing, privacy/security review and Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the complete cumulative Stage 24 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 23 and Stage 24 feature specifications, and the latest engineer handoff before editing. Inspect the full repository and current implementation first. Preserve all routes, StudyHub/ExamHub features, existing assessment attempts, answer-key states, review schedules, notebook data, migrations, lockfiles, Android sources and CI workflows. Keep Weekly Progress Reports read-only over the existing saved quiz attempts and schedules, apart from saving an explicitly requested Markdown snapshot through the current notebook note store. Use local Monday–Sunday weeks; current week-to-date must not be compared as though it were a completed week. Count only graded responses for accuracy and daily goals; count quiz activity days only as dates with saved quiz attempts. Use only exact explicit topic labels and at least three graded responses in each completed week. Do not infer study time, lecture attendance, mastery, exam readiness, unrecorded review events or historic daily-goal settings. Milestones must be derived from saved records and must not modify assessment history. Do not add migrations, cloud sync, new storage formats, AI calls or Android changes unless the owner separately approves them. Make minimal backward-compatible changes, add focused tests, run supported quality checks, review the full diff and package the complete cumulative project. Report exact files, commands, actual results, limitations and outstanding work. Support human developers, VS Code agents and Lovable AI, but never hand-edit Lovable-managed migrations/generated files or claim a deployment without evidence. Android release work from Stages 16/17 remains deferred, not cancelled.
