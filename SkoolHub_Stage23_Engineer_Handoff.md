# SkoolHub Stage 23 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 23: **StudyHub Learning Analytics & Goals**.

- Authoritative Stage 22 baseline: `SkoolHub_Main_Codebase_StudyHub_Unified_Review_Session_Stage22.zip`
- Stage 22 SHA-256: `a6dc7d5d32ac99e94cc0d09b7d12545353627be28c832a85b5a54321f3d415a3`
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Learning_Analytics_and_Goals_Stage23.zip`
- Stage 23 supersedes Stage 22 only after the project owner accepts it.
- Deliver the complete cumulative project, not a patch folder.

This project may be continued by a human engineer, a VS Code coding agent or Lovable AI. Before editing, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage22_StudyHub_Unified_Review_Session.md`, `SkoolHub_Stage22_Engineer_Handoff.md` and `docs/Stage23_StudyHub_Learning_Analytics_and_Goals.md`.

## Product behaviour

Adds an Analytics tab to the StudyHub notebook workspace.

The dashboard aggregates:
- saved quiz attempt count;
- graded responses and correct responses;
- overall accuracy from graded responses only;
- current spaced-repetition schedule records with review history;
- currently due and overdue review records;
- active local calendar days and consecutive active-day streak;
- up to 14 days of daily graded-response activity;
- topic performance from explicit saved `topicResults`;
- up to eight recent quiz attempts.

Adds a daily graded-question goal, configurable from 1 to 200 and stored in localStorage key `schoolhub.studyhub.learning-goal.v1`.

## Data integrity and interpretation rules

- Analytics read existing `listStudyQuizAttempts` and `readStudyReviewSchedules` data. Opening the dashboard must not create, alter, rescore or delete assessment attempts or review schedules.
- Overall accuracy is `sum(saved score) / sum(gradedCount)`; pending/ungraded essays do not count as wrong answers.
- Topic accuracy is based only on explicit saved topic result rows. Never infer labels for untagged Micro-Quiz results.
- The daily goal counts graded quiz responses, not flashcard views, reading time, lecture attendance, or unsaved activity.
- “Items with review history” counts current schedule records with `lastReviewedAt`; it is not a count of every historical review event.
- The active-day streak is based on dates with at least one saved quiz attempt. If today has no activity, an unbroken streak may continue from yesterday.
- Do not infer study duration, exam readiness, mastery, or future exam outcomes.
- Keep the local-only boundary visible. There is no cloud analytics or cross-device sync in this stage.

## Changed and added files

Added:
- `src/features/studyhub/learning-analytics.ts`
- `src/features/studyhub/learning-analytics.test.ts`
- `src/features/studyhub/LearningAnalyticsPanel.tsx`
- `docs/Stage23_StudyHub_Learning_Analytics_and_Goals.md`
- `SkoolHub_Stage23_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/notebook.css`
- `README.md`
- `roadmap.md`
- `docs/SkoolHub_Development_Governance.md`

No existing files are intentionally removed. Preserve the Bun lockfile, package manifest, database migrations, Android sources, CI workflows and all existing StudyHub/ExamHub features.

## Verification performed in this environment

- Focused strict TypeScript check for `learning-analytics.ts`: passed.
- TypeScript transpile/syntax diagnostics for all four changed TS/TSX implementation/test files: zero errors.
- Runtime smoke test for aggregation, accuracy, topic performance, due schedules and review-history count: passed.
- Focused Vitest test cases authored in `learning-analytics.test.ts`; official Vitest was not run because dependencies are not installed.
- Full-project typecheck, ESLint, production build and browser UI/E2E were not run.
- No production deployment, cloud sync or Android build is claimed.

## VS Code / local commands

The committed `bun.lock` is the package-manager source of truth. Do not create a second lockfile or upgrade dependencies for this stage.

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run the focused test `src/features/studyhub/learning-analytics.test.ts`. Confirm the actual `package.json` scripts before adapting commands.

## Lovable constraints

- Preserve the TanStack architecture and Lovable project structure.
- Do not hand-edit Lovable-managed SQL/Drizzle/Supabase migrations or generated files.
- No AI Gateway call or backend change is required by this stage.
- Do not put secrets in client code.
- Do not claim a deployment or cloud persistence unless it is actually performed and verified.

## Android remains deferred

Keep Stage 16/17 Android sources and CI intact. Actual Gradle compilation, APK generation and audit, physical-device QA, protected signing, security/privacy review and Google Play approval remain deferred, not cancelled. Resume only when the owner requests it.

## Copy-ready implementation prompt

> Continue SkoolHub from the latest complete cumulative Stage 23 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 22 and Stage 23 feature docs, and the latest engineer handoff before editing. Inspect the repository and current implementation first. Preserve all unrelated routes, modules, assessment records, answer-key states, review schedules, migrations, lockfiles, Android sources and CI workflows. The Stage 23 Analytics dashboard must remain a read-only aggregation of existing saved quiz attempts and spaced-repetition schedules, except for its separately namespaced local daily-goal preference. Count only graded responses in accuracy and daily question-goal progress. Use only explicit saved topic labels; do not infer missing Micro-Quiz topic labels. Do not invent reading time, lecture attendance, session duration, historical review events or exam-readiness claims. Do not change old attempts or review schedules when analytics are opened. Keep local-only persistence boundaries explicit; do not add cloud sync, migrations or AI calls unless separately approved. Make minimal backward-compatible changes, add focused tests, run actual checks, inspect the final diff, package the full cumulative project and report exact files, commands, results and outstanding work. Support a human developer, VS Code agent or Lovable AI; do not hand-edit Lovable-managed migrations/generated files or claim deployment without evidence. Android Stage 16/17 release work remains deferred, not cancelled.
