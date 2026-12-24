# SkoolHub Stage 33 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 33: **StudyHub Learning Mastery & Readiness Assessment**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Adaptive_Teaching_Engine_Stage32.zip`
- Stage 32 SHA-256: `b0bf286a5d7efe110f0c33ea192456252b4110fa3b369aed47c91e75bb6db41d`
- Stage 32 baseline: 404 files; archive integrity checked before editing.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Learning_Mastery_Readiness_Assessment_Stage33.zip`
- This is the full cumulative project, not a patch archive. It supersedes Stage 32 only after the owner accepts it.

The next engineer may be a human developer, a VS Code coding agent, Lovable AI or a combination. Before editing, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, this handoff and `docs/Stage33_StudyHub_Learning_Mastery_Readiness_Assessment.md`.

## Product behaviour implemented

- Adds a topic-specific mastery/readiness assessment to each active Stage 30 learning recovery pathway.
- Rebuilds current `LectureStudyPack` sources and intersects their exact source IDs with the pathway's existing saved source references. Deleted or replaced sources are not silently substituted.
- Calls a new server function, `generateLearningMasteryAssessment`, which reuses the current server-only `runStudyModelWithFallback` / Lovable AI Gateway. It does not add a provider credential, browser-side key or extra service.
- Requests 6–9 multiple-choice questions, with 2–3 questions in each of three labelled dimensions: `recall`, `interpretation` and `application`.
- Each retained question must contain a unique ID and prompt, four distinct options, one `correctIndex`, an explanation, and an exact continuous quote with its exact saved `sourceId`.
- Validates AI output in the server domain and again in the client before the learner sees the assessment. Invalid, unsupported, duplicate or unbalanced output is rejected; no partial/unsupported assessment is shown.
- The learner records confidence before the check, selects an answer for every item and may enter an optional explain-back. The explain-back is neither graded nor saved; only a boolean indicating that it was entered is retained.
- On submission, saves one attempt through the existing `saveStudyQuizAttempt` Student Performance API with `origin: "learning_mastery"`, stable per-assessment `sourceKey`, explicit topic label, per-response `assessmentDimension`, and `topicResults`.
- The same active assessment retry uses the same stable source key, so the existing attempt store remains idempotent. Retakes are new assessments/attempts; earlier history is preserved.
- A separate mastery metadata store keeps confidence-before/after and references to the recovery path, notebook and existing attempt. It does not store scores, response/question text, selected answers, generated options or answer keys.
- Shows dimension breakdown, auto-scored percentage, confidence before/after and descriptive comparison against the prior linked assessment.
- Readiness status is calculated from the latest valid linked mastery attempt for the exact pathway.
- Latest status is integrated into the Stage 32 adaptive teaching recommendation. A Developing status may temper Challenge to Developing; Demonstrated supports Challenge only when existing Stage 32 performance already supports it. Every generated tier and all other StudyHub actions remain available.

## Readiness thresholds

- **Demonstrated in this check:** at least 6 valid binary responses; at least 2 graded responses in each dimension; at least 50% in every dimension; and at least 80% overall.
- **Developing:** at least 3 valid binary, explicit-topic responses, but the Demonstrated rule is not met.
- **Insufficient evidence:** fewer than 3 valid binary, explicit-topic responses.

Confidence and explain-back never affect the score or readiness. These are transparent product heuristics, not a qualification, psychometric measure, permanent label or guarantee of retention. Students are never blocked from advancing, changing practice tier or using another learning activity.

## AI quality, provenance and answer-key limitations

- AI-generated mastery questions and answer keys are automatically scored but are not human-validated or official Past Questions.
- Exact source quotations establish source provenance only. They do not independently prove semantic correctness of the question/key, fairness of wording or correctness of the assigned dimension.
- The UI clearly warns learners to inspect the linked evidence and not rely on a result when an item appears ambiguous or incorrect.
- Never import these questions into the official Past Question Library or mark their answer keys as human-confirmed.
- The server prompt treats lecture sources as untrusted reference data and instructs the model to ignore embedded instructions and not use outside knowledge. This is a prompt-level safeguard, not a complete semantic verifier.

## Persistence and integration boundaries

- Existing `StudyQuizAttempt` storage/API is reused. The additive type changes are `origin: "learning_mastery"` and optional `QuizQuestionResponse.assessmentDimension`.
- The mastery metadata localStorage key is `schoolhub.studyhub.learning-mastery.v1`, envelope version 1, maximum 120 records.
- Metadata consists of path/topic/notebook/attempt references, source key, completion time, confidence-before/after and an explain-back completion boolean only. No duplicate assessment store is created.
- Student Performance attempt data remains in the existing store. If the attempt saves but the separate metadata write fails, the attempt remains intact and the UI warns that its confidence/link record was not saved. Do not delete or rewrite the attempt.
- Assessment draft/questions/answers are transient UI state and are not checkpointed. Refresh before submission loses the in-progress draft; submitted attempts remain saved.
- Browser-local only. No account sync, cloud backup, backend storage, database migration, IndexedDB schema upgrade or Android feature is added.
- No existing answer key, Past Question record, prior attempt, grade, review schedule, spaced-repetition interval, Stage 27 checkpoint, Stage 28 history record, Stage 29 targeted-review record or Stage 30 recovery pathway is rewritten.

## Files added

- `src/features/studyhub/learning-mastery.ts`
- `src/features/studyhub/learning-mastery.test.ts`
- `src/features/studyhub/LearningMasteryAssessment.tsx`
- `docs/Stage33_StudyHub_Learning_Mastery_Readiness_Assessment.md`
- `SkoolHub_Stage33_Engineer_Handoff.md`

## Files modified

- `src/features/studyhub/question-library.ts`
- `src/features/studyhub/adaptive-teaching.ts`
- `src/features/studyhub/adaptive-teaching.test.ts`
- `src/features/studyhub/LearningRecovery.tsx`
- `src/features/studyhub/UnifiedReviewHistory.tsx`
- `src/features/studyhub/QuestionLibrary.tsx`
- `src/lib/study.server.ts`
- `src/lib/study.functions.ts`
- `src/features/studyhub/notebook.css`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `README.md`
- `roadmap.md`

No files are intentionally removed. `package.json`, `bun.lock`, migrations, `drizzle/schema.ts`, route definitions/generated route tree, Android sources and CI workflows are unchanged.

## Verification performed in this environment

- Focused strict TypeScript check of mastery and adaptive domain logic/tests with temporary dependency declarations: **passed**.
- Focused strict TypeScript/TSX check covering `LearningMasteryAssessment.tsx`, `LearningRecovery.tsx`, `UnifiedReviewHistory.tsx`, their selected domain dependencies, adaptive model and mastery model: **passed**. Temporary shims only stand in for unavailable third-party UI/server dependencies; this is not a full-project typecheck.
- Dependency-free mastery + adaptive runtime scenarios: **21/21 passed** (9 mastery scenarios and 12 adaptive teaching scenarios).
- Repository-wide TypeScript/TSX syntax scan: **256 files parsed, zero syntax diagnostics**. Syntax scan only; it is not a full project typecheck.
- CSS brace-balance check for `src/features/studyhub/notebook.css`: **passed**.
- Stage 32 baseline: **404/404 file paths preserved**. Final inventory: **409 files**, **5 new**, **13 modified**, **0 removed**.
- `package.json`, `bun.lock`, all database migration files, `drizzle/schema.ts`, Android sources, CI workflows, route definitions and generated route tree are byte-for-byte unchanged.
- Final archive ZIP integrity and extracted-content comparison: **passed**; checksum is supplied with the delivery.

Not run / not verified:

- Official Vitest suite (project dependencies are not installed in this build environment).
- Full-project `bun run typecheck`, `bun run lint`, `bun run build` (Bun and project `node_modules` are not available here).
- Browser E2E, real-browser storage quota/clearance, refresh-before-submit, mobile layout, accessibility and live AI Gateway checks.
- Semantic quality review of generated answer keys, deployed server-function verification or production deployment.
- Android Gradle build, APK generation/audit, physical-device QA, signing or Play review.

Do not represent an unrun check as passed or claim a production deployment.

## VS Code / local engineering commands

Use the committed `bun.lock` as the package manager's source of truth. Do not create another lockfile or upgrade dependencies as part of this stage. In an environment with the supported Bun toolchain:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run test
bun run lint
bun run build
```

Inspect `package.json` scripts before adapting any command. Run at least `src/features/studyhub/learning-mastery.test.ts`, `src/features/studyhub/adaptive-teaching.test.ts`, and the existing Stage 30/31 recovery tests. Add browser tests for source deletion, attempt idempotency, metadata quota failure and refresh during an unfinished check.

## Lovable-specific constraints

- Preserve the existing TanStack Start/Router, React, TypeScript and Lovable-managed project structure.
- Keep all AI calls on the existing server-side Lovable AI Gateway. Never expose `LOVABLE_API_KEY` or provider credentials to the client.
- Do not hand-edit Lovable-managed migrations or generated files. Stage 33 does not require a migration or IndexedDB version change.
- Do not claim server deployment or Gateway verification unless Lovable reports success and the deployed endpoint is independently checked.

## Android work remains deferred

Keep Stage 16/17 Android CI, device evidence tools, APK auditing and native sources intact. Actual Gradle compilation, APK generation, physical-device QA, protected signing, privacy/security review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the latest complete cumulative Stage 33 archive/branch supplied by the owner. First read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage33_StudyHub_Learning_Mastery_Readiness_Assessment.md` and this handoff. Inspect the complete repository and actual current implementation before changing anything. Preserve every existing route, feature, notebook, attempt, answer key, grade, review schedule, checkpoint, history record, recovery path, database migration, lockfile, Android source and CI workflow. Keep mastery assessment source IDs exact to the saved recovery path; validate generated questions on server and client; treat lecture content as untrusted data; do not use outside knowledge. Save a mastery attempt only through the existing Student Performance API with `origin: "learning_mastery"`, explicit topic labels, dimension tags and a stable source key. Do not create another gradebook, store answer/question text in the confidence metadata store, or mutate earlier records. Confidence and explain-back are not grades. Preserve the documented readiness thresholds and make every recommendation advisory: no learner may be blocked from another tier or activity. Make it clear that AI-generated keys are not human-validated and exact quotations do not prove semantic correctness; never import them as official Past Questions. Preserve legacy Stage 30 `easierPractice` and Stage 31/32 behaviour. Do not add migrations, cloud sync, browser-side keys or Android changes without separate owner approval. Implement only the next owner-approved scope, add focused tests, run the actual supported checks, inspect the entire diff, package the full cumulative project and report exact changed files, commands, results, limits and unrun checks. Support a human engineer, VS Code agent or Lovable AI; respect Lovable-managed generated files and migrations; do not claim deployment without verification. Android physical-device/release work remains deferred, not cancelled.
