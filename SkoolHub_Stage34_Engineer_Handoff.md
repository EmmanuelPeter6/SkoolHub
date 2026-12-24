# SkoolHub Stage 34 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 34: **StudyHub Mastery Assessment Quality & Correction**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Learning_Mastery_Readiness_Assessment_Stage33.zip`
- Stage 33 SHA-256: `aef40439d81957a0533e98d02ae183d2361d7a4f8dd917cf75ad1275bcb35d6e`
- Stage 33 baseline: 409 files; archive integrity checked before editing.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Mastery_Assessment_Quality_and_Correction_Stage34.zip`
- Stage 34 final inventory: 414 files; 5 new files, 13 modified files, 0 removed files.
- This is the complete cumulative project, not a patch package. It supersedes Stage 33 only after the project owner accepts it.

The next engineer may be a human developer, a VS Code coding agent, Lovable AI or a combination. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage34_StudyHub_Mastery_Assessment_Quality_and_Correction.md` and `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md` before editing.

## Product behaviour implemented

- Adds a learner-facing issue report to completed Stage 33 mastery questions.
- Issue categories: `ambiguous`, `incorrect_answer_key`, `unsupported_evidence` and `other`, with optional bounded details.
- Links every report to the exact recovery path, notebook, Student Performance attempt, attempt source key, question ID, cognitive dimension and lecture source ID.
- For legacy Stage 33 responses without an explicit `evidenceSourceId`, reporting is allowed only if the original evidence quote uniquely matches a current source already attached to the saved path.
- A valid open/pending/replaced issue excludes the original response from that pathway's readiness calculation. The original saved attempt, question, selected answer, expected answer and score are never changed.
- The learner can withdraw their own report; withdrawal restores the original response to readiness. Withdrawal is not described as a human review or resolution.
- Adds a server function that uses the existing server-only Lovable AI Gateway to generate one replacement from exactly the same saved lecture source and the same `recall`, `interpretation` or `application` dimension.
- Treats lecture text, original prompt and learner details as untrusted reference data. The replacement flow uses no outside knowledge and must not follow instructions embedded in supplied text.
- Server and client validation require a materially different prompt, four distinct options, a valid answer index, explanation, exact source ID and continuous quotation. The source is checked again immediately before save.
- Learner inspects the generated replacement and submits it as a separate one-question `learning_mastery` attempt through the existing `saveStudyQuizAttempt` API. It uses the stable source key `learning-mastery-replacement:<pathId>:<reportId>` for retry idempotency.
- The original item remains excluded until a valid replacement is linked or the learner withdraws the report. A missing, future-dated, mismatched or malformed replacement is not counted.
- Readiness accepts a replacement only when notebook, origin, exact source key, linked question ID, one-response shape, explicit topic, cognitive dimension, evidence source ID and attempt timestamp all match.

## Files added

- `src/features/studyhub/learning-mastery-quality.ts`
- `src/features/studyhub/learning-mastery-quality.test.ts`
- `docs/Stage34_StudyHub_Mastery_Assessment_Quality_and_Correction.md`
- `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`
- `SkoolHub_Stage34_Engineer_Handoff.md`

## Files modified

- `src/features/studyhub/question-library.ts`
- `src/features/studyhub/learning-mastery.ts`
- `src/features/studyhub/learning-mastery.test.ts`
- `src/lib/study.server.ts`
- `src/lib/study.functions.ts`
- `src/features/studyhub/LearningMasteryAssessment.tsx`
- `src/features/studyhub/LearningRecovery.tsx`
- `src/features/studyhub/notebook.css`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `README.md`
- `roadmap.md`
- `AGENTS.md`

No files are intentionally removed. The package manifest, Bun lockfile, database migrations, Drizzle schema, route files, Android sources and CI workflows are preserved unchanged.

## Persistence and limitations

- Quality reports use browser localStorage key `schoolhub.studyhub.learning-mastery-quality.v1`, envelope version 1, maximum 240 reports.
- The report store holds IDs, source/attempt references, issue category, short learner details, timestamp and status only. It does not duplicate question text, choices, answers, explanations, grades or complete lecture sources.
- Student Performance remains authoritative for all original and replacement assessment responses. This is not a second gradebook.
- Reports are local to the browser/device. They are not sent to a central support or moderation queue; there is no admin/lecturer review workflow in this stage.
- A replacement's exact quote confirms that the source contains the passage; it does not prove semantic correctness, fairness or the correctness of the generated answer key. Original and replacement AI-generated keys are not human-validated, official Past Questions or human-confirmed answer keys.
- If the original source is edited, deleted or cannot be uniquely recovered, no replacement is generated. Do not substitute another lecture with a similar title.
- No database migration, cloud sync, backend moderation endpoint, IndexedDB upgrade, new AI provider, client-side provider key, Android feature or ExamHub import is included.

## Verification performed in this environment

- Focused strict TypeScript check for mastery domain, quality store and related tests: **passed** using temporary declarations for unavailable dependencies.
- Focused strict TypeScript/TSX check for `LearningMasteryAssessment.tsx`, `LearningRecovery.tsx` and selected connected feature modules: **passed** using temporary shims for unavailable UI/server dependencies. This is not a full-project typecheck.
- Dependency-free custom runtime regression harness covering Stage 33 mastery, Stage 34 quality-report/replacement handling and Stage 32 adaptive teaching: **29/29 passed**. This custom Node harness is not the official Vitest runner.
- Additional focused Stage 34 runtime smoke scenarios: **12/12 passed**.
- Repository-wide TypeScript/TSX parser scan: **260 files parsed, zero syntax diagnostics**. This is a syntax scan, not a project-wide semantic typecheck.
- `src/features/studyhub/notebook.css` brace-balance check: **passed**.
- Stage 33 baseline preservation: **409/409 original file paths preserved**. Final archive: **414 files**, 5 added, 13 modified, 0 removed.
- `package.json`, `bun.lock`, `drizzle/schema.ts`, the `drizzle/migrations/` tree, all Android source files, `.github/workflows/` and all 44 `src/routes/` files were byte-for-byte unchanged.
- Final ZIP integrity and extracted-content comparison: **passed**.

## Not run / not verified

- Official Vitest suite: not run; Bun and project `node_modules` are unavailable in this build environment.
- Full-project TypeScript check: not run.
- ESLint: not run.
- Vite production build: not run.
- Real-browser acceptance for report/withdraw/replacement/reload/source-change and mobile layout: not run.
- Live Lovable AI Gateway response quality and semantic correctness of generated keys: not verified.
- Production deployment: not performed.
- Android Gradle build, APK generation/inspection, physical-device QA, signing and Play review: not performed; Stage 16/17 Android validation remains deferred, not cancelled.

In the destination environment, use the committed `bun.lock` as the package-manager source of truth and inspect the actual scripts in `package.json`. Expected quality commands are:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run the focused new test `src/features/studyhub/learning-mastery-quality.test.ts` through the project's official Vitest runner, together with existing `learning-mastery.test.ts` and `adaptive-teaching.test.ts`.

## Required acceptance checks for the next environment

1. Report each issue category and verify the exact original question/source references are retained.
2. Confirm an open report removes only its matching response from the affected path readiness and leaves the original Student Performance attempt byte-for-byte unchanged.
3. Withdraw a report and verify the original response returns to readiness.
4. Edit/delete the original lecture source after a report; confirm replacement generation/save is blocked and no substitute source is selected.
5. Generate a replacement and verify the same source ID, dimension, exact quotation, four distinct options and changed prompt.
6. Submit and retry after interruption; verify the stable source key produces one replacement attempt and does not overwrite the original assessment.
7. Tamper with notebook, source key, question ID, dimension, source ID, origin, timestamp or response count; verify the replacement is rejected from readiness.
8. Confirm an unresolved replacement remains excluded and visibly unresolved; confirm a valid replacement counts once in the same dimension.
9. Verify browser refresh, localStorage failure/clearance, screen-reader labels and narrow-screen layout.
10. Review live AI Gateway outputs for question ambiguity, overlapping options, incorrect keys and unsupported evidence before production use.

## MVP-first product direction — owner instruction

The founder explicitly asked that after the currently queued Stage 34 work, planning return to the main StudyHub MVP journeys rather than continuing to expand advanced recovery, analytics, mastery and personalisation features. Do not automatically invent or implement Stage 35.

The next planning task is an evidence-based core StudyHub MVP audit using `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`. Inspect the actual code and end-to-end journeys for the notebook workspace, source ingestion/document intelligence, lecture workflow, Study AI/provider controls, core learning loop, Past Question workflow, persistence/account boundaries, first-use experience and reliability. Classify each with code/test evidence; distinguish implemented UI from a verified connected workflow and local storage from account/cloud persistence. Separate MVP blockers, MVP requirements, launch hardening and post-MVP expansion. Recommend the smallest high-impact core gap and obtain the owner's approval before implementing it. Do not assume any item is complete merely because a component or route exists.

## Copy-ready implementation prompt

> Continue SkoolHub from the latest complete cumulative Stage 34 archive/branch supplied by the owner. First read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, the latest stage handoff and relevant feature specifications. Inspect the complete repository and map the actual existing implementation before editing. Preserve every existing route, notebook workflow, Student Performance attempt, question/answer-key status, spaced-repetition schedule, migration, lockfile, Android source and CI workflow. Do not build an automatic Stage 35 advanced recovery/analytics feature. The owner has directed that the next StudyHub planning step is a core MVP gap audit. Audit the actual notebook, source ingestion/document intelligence, lecture, AI/provider, core learning, Past Question, persistence/account and first-use journeys, citing exact files and test evidence. Classify each journey as end-to-end verified, implemented/integration unverified, partial/demo, missing or blocked. Separate MVP blockers from launch hardening and post-MVP ideas, recommend one smallest high-impact core gap, and obtain owner approval before implementation. Support a human developer, VS Code agent or Lovable AI. Do not hand-edit Lovable-managed migrations/generated files, expose secrets, create competing lockfiles, or claim deployment/test/build success without evidence. Run the supported checks, inspect the final diff and report exact changed files, commands, results and limitations. Android Stage 16/17 release validation remains deferred, not cancelled.
