# SkoolHub Stage 32 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 32: **StudyHub Adaptive Teaching Engine**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Learning_Recovery_Feedback_and_Personalisation_Stage31.zip`
- Stage 31 SHA-256: `1fc89598c6bba32dd85cdacbe581e735456278c7d890e636ba4c4cab2510352c`
- Stage 31 baseline: 400 files; ZIP integrity checked before editing.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Adaptive_Teaching_Engine_Stage32.zip`
- Stage 32 supersedes Stage 31 only after the project owner accepts it. It is the complete cumulative project, not a patch archive.

This project may be continued by a human developer, a VS Code coding agent, Lovable AI or a combination. Before editing, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 30/31/32 feature specifications and the corresponding handoffs.

## Product behaviour implemented

- Adds an `adaptive-teaching.ts` decision model that selects a teaching route from the existing Stage 30 binary topic-performance measurement and Stage 31's safe intervention preference.
- The recommended intervention order changes by readiness: Foundation → simplified, original, examples, practice; Developing → examples, simplified, practice, original; Challenge → practice, examples, original, simplified.
- The current next suggestion is the first available route step not present in the saved Stage 30 `completedSteps` checklist. All available steps remain accessible; the route is advisory.
- A safe Stage 31 preferred intervention may move to the beginning of the route. It is not used when there are at least three follow-up binary grades and accuracy is below 60% or the existing before/after comparison is `lower`.
- The performance band needs at least three saved binary topic responses after pathway creation before moving above Foundation:
  - below 60%, or a `lower` comparison: Foundation / High support;
  - 60–79%: Developing / Guided support;
  - at least 80% with no `lower` comparison: Challenge / Independent practice.
- If the requested tier is not available, the plan falls back only to a lower tier that exists. It never invents a missing tier. If no tier exists, it labels the route source-limited and keeps available explanation/example steps.
- Foundation remains Stage 30's existing `easierPractice` array. New generated plans may additionally include up to three Developing items (`practiceLevels.developing`) and up to three Challenge items (`practiceLevels.challenge`).
- Students may choose any practice tier that was actually generated and retained. Foundation hints appear immediately; Developing/Challenge hints are shown on request. Selected tier and hint/answer reveal state are transient UI state.
- The existing AI generation server function/prompt now requests three possible practice levels. It still uses the existing server-only `runStudyModelWithFallback`/Lovable AI Gateway; there is no additional call per practice step.
- Every retained practice item in every tier must cite an exact continuous quote from the exact saved source ID. Invalid/unsupported Developing or Challenge items are filtered. An invalid simplified explanation still rejects the content plan.

## Evidence, thresholds and limitations

- The adaptive model does not recalculate grades. It consumes `measureLearningRecoveryProgress`, which uses the existing `countTopicPerformance` rules: exact normalized explicit topic labels, captured notebook IDs, `(notebookId, attemptId)` de-duplication, `topicResults` precedence, binary correct/incorrect only, exclusion of manual rubric marks/recall ratings/unlabelled Micro-Quiz records, and invalid/future timestamp rejection.
- Fewer than three follow-up binary graded responses always leaves the route at Foundation, regardless of the raw percentage.
- A `lower` comparison returns the route to Foundation even if follow-up accuracy is otherwise at least 80%.
- These thresholds are transparent product heuristics. They are not calibrated psychometric difficulty, a mastery certificate, a guarantee of future performance or evidence that an intervention caused a score change.
- Higher tiers are generated only when the saved source can support them. Exact quotation validation is a provenance check, not a semantic verifier of every generated answer, task complexity or difficulty label. The learner should compare generated content with the linked source.
- If older Stage 30 content has no `practiceLevels`, it remains readable; Foundation practice remains available through `easierPractice`. It is not automatically regenerated.

## Persistence and integration boundaries

- Existing localStorage key remains `schoolhub.studyhub.learning-recovery-paths.v1`; envelope version remains `1`; maximum saved paths remains `30`.
- `practiceLevels` is optional in the content type. No migration, new localStorage key, IndexedDB store or content rewrite is added.
- Generated practice and tier selection never write to Student Performance, Past Question Library, attempts, answer keys, review history or spaced-repetition schedules. They remain self-study material.
- The current selected tier and hint/answer reveal states are not checkpointed. A refresh returns to the current evidence-recommended tier and resets reveals.
- Stage 31 feedback remains separate from binary performance; it changes route ordering only when Stage 31's current preference safeguards return a suggested starting intervention.
- Existing Stage 29 targeted review remains the official/source-backed revisit entry point. Stage 27 checkpoint and Stage 28 review-history schemas and keys remain unchanged.
- No database migration, backend persistence, cloud sync, notification, calendar or Android feature is added.

## Files added

- `src/features/studyhub/adaptive-teaching.ts`
- `src/features/studyhub/adaptive-teaching.test.ts`
- `docs/Stage32_StudyHub_Adaptive_Teaching_Engine.md`
- `SkoolHub_Stage32_Engineer_Handoff.md`

## Files modified

- `src/features/studyhub/learning-recovery.ts`
- `src/features/studyhub/learning-recovery.test.ts`
- `src/features/studyhub/LearningRecovery.tsx`
- `src/lib/study.server.ts`
- `src/features/studyhub/notebook.css`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `README.md`
- `roadmap.md`

No files are intentionally removed. `package.json`, `bun.lock`, database migrations, Drizzle schema, Android sources, CI workflows, routes and generated route tree are unchanged.

## Verification actually performed

- Focused strict TypeScript check using a temporary tsconfig/declaration shims for dependencies unavailable in this environment: **passed**. It covers the new adaptive model/tests, learning-recovery domain/tests, Stage 31 feedback domain/tests, `LearningRecovery.tsx`, Review History integration and relevant types. It is not a full-project typecheck.
- Stage 32 dependency-free adaptive runtime harness: **12/12 scenarios passed** (12 individual PASS assertions): minimum-sample default, below-60% Foundation, 60–79% Developing, >=80% Challenge, declining-performance override, safe-preference ordering, missing Challenge fallback, missing-content handling, next-step order, exact tier selection, invalid Challenge evidence filtering and legacy content validation.
- Stage 31 feedback runtime regression, executed against Stage 32 source: **11/11 scenarios passed**.
- Stage 30 recovery runtime regression, executed against Stage 32 source: **10/10 scenarios passed**.
- Repository TypeScript/TSX syntax scan: **253 files, zero parser diagnostics**. Syntax-only; not a full typecheck.
- CSS brace-balance check: **passed**. No browser visual/CSS engine test was available.
- All **400** Stage 31 baseline files are preserved. Final Stage 32 package contains **404 files**: 4 added, 9 modified, 0 removed. ZIP integrity and extracted-content matching passed.

Not run / not verified:

- Official Vitest suite (project dependencies are not installed here).
- Full-project `bun run typecheck`, `bun run lint` and `bun run build` (Bun and `node_modules` are unavailable).
- Browser E2E, real desktop/mobile visual acceptance, localStorage quota/clearance and refresh behaviour.
- Live AI Gateway output quality, semantic review of generated answers, production deployment or Android Gradle/APK/device/signing/Play checks.

Do not represent any unrun check as passed or claim deployment.

## VS Code / local engineering commands

Use committed `bun.lock` as the package-manager source of truth. Do not create a competing lockfile or upgrade dependencies as part of this stage. In an environment with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run test
bun run lint
bun run build
```

Inspect `package.json` before adapting commands. Run at least `src/features/studyhub/adaptive-teaching.test.ts`, `src/features/studyhub/learning-recovery.test.ts`, `src/features/studyhub/learning-recovery-feedback.test.ts` and Stage 27–30 regression tests.

## Lovable-specific constraints

- Keep the existing TanStack Start/Router, React, TypeScript and Lovable project structure.
- Keep model calls on the existing server-side Lovable AI Gateway. Never expose `LOVABLE_API_KEY` or provider credentials to the browser.
- Do not hand-edit Lovable-managed migrations/generated files. Stage 32 requires no database change.
- No live Gateway request or deployment was performed in this package build; verify the actual deployed server function before production use.

## Android remains deferred

Keep Stage 16/17 Android CI, device evidence, APK auditing and native sources intact. Actual Gradle compile, APK generation, physical-device QA, protected signing, privacy/security review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the complete cumulative Stage 32 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, Stage 30/31/32 feature specifications and the latest handoffs before editing. Inspect the complete repository and actual current implementation first. Preserve every prior route/module, Stage 27 checkpoint, Stage 28 review history, Stage 29 targeted review, Stage 30 recovery paths/content, Stage 31 feedback, attempts, answer keys, grades, spaced-repetition schedules, migrations, lockfile, Android sources and CI workflows. Keep adaptive teaching as a small, backward-compatible extension of the Stage 30 pathway. `easierPractice` remains the Foundation tier; optional `practiceLevels.developing` and `.challenge` must pass exact source-ID/quotation validation. Reuse existing binary exact-topic Student Performance measurement; do not create another grade classifier or count feedback, self-rated recall, manual grades or unlabelled data. Require three follow-up graded responses before moving above Foundation; retain the below-60/lower, 60–79 and >=80 thresholds as documented product heuristics. Never synthesize a missing tier or treat a generated exercise as an official assessment. Preserve Stage 30 key/version and legacy paths. Keep AI on the current server-side Lovable Gateway and do not add a client key. Add focused tests, run actual supported checks, inspect the full diff, package the complete cumulative project and report exact files, commands, results, limits and unrun checks. Support VS Code agents, Lovable AI and human developers without replacing the architecture or hand-editing managed migrations/generated files. Android physical-device/release validation remains deferred, not cancelled.
