# SkoolHub Stage 30 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 30: **StudyHub Intelligent Learning Recovery**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Targeted_Topic_Revisit_Sessions_Stage29.zip`
- Stage 29 SHA-256: `daa09981b5e9051c331d558a982846a20a656b58f852f44f8a0b2c175f6c2006`
- Stage 29 archive: 391 entries; ZIP integrity check passed before changes.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Intelligent_Learning_Recovery_Stage30.zip`
- This complete Stage 30 archive is the proposed next baseline; it supersedes Stage 29 only after the project owner accepts it.
- The ZIP is the complete project, not a patch archive.

The project may be continued by a human developer, VS Code coding agent, Lovable AI or a combination. Before editing, read:

1. `AGENTS.md`
2. `docs/SkoolHub_Development_Governance.md`
3. `docs/AI_Agent_Implementation_Guide.md`
4. `docs/Stage30_StudyHub_Intelligent_Learning_Recovery.md`
5. This handoff and the Stage 29 handoff for source/queue/history/checkpoint contracts.

## Product behaviour implemented

- Adds an Intelligent Learning Recovery section to the existing Review Session History workspace.
- Uses Stage 28 repeated-difficulty topic insights, up to eight at a time.
- Creates a pathway only when one or more saved Lecture Study Pack topic groups in the affected notebook scope have the exact explicit topic label.
- Uses the saved lecture overview, flashcard content/evidence and lecture question/explanation/evidence as bounded source material.
- Calls a new TanStack server function, `generateLearningRecoveryPlan`, which invokes the existing server-side `runStudyModelWithFallback`/Lovable AI Gateway. No client-side AI key was added.
- Displays the original saved topic overview, a simplified explanation, source-supported worked examples when possible, easier self-study practice when possible, and a button to launch the existing Stage 29 targeted topic revisit.
- Stores pathway checklist/archive state locally, supports archive/restore and can reveal/hide easier practice answers.
- Tracks completed targeted topic revisit sessions from existing Stage 28 history and compares existing binary graded topic performance before/after pathway creation when both windows have at least three graded responses.

## Critical source and AI safeguards

- Topic selection uses the existing exact label normalizer only (Unicode NFKC, trim/collapse whitespace and case folding). No semantic aliases, fuzzy topic matching, question prompt inference or title guessing.
- Only saved lecture-pack topic groups with an exact label match in the selected notebook scope are provided as AI source material.
- AI source text is untrusted reference data. The server instructions explicitly tell the model to ignore embedded instructions and use no outside facts.
- The simplified explanation must cite an exact continuous quote from one of the supplied source IDs; otherwise the complete plan is rejected.
- Worked examples and easier practice are individually filtered unless their source IDs/quotes validate. If evidence is insufficient, omit those items rather than invent them.
- Exact quote validation establishes source provenance for the quote, not semantic correctness of every paraphrase. Do not claim hallucination-proof outputs. Learners should compare cited passages with the saved lecture source.
- If no matching saved Lecture Study Pack exists, do not fall back to general model knowledge. Show the no-source message.
- The existing `LOVABLE_API_KEY` remains server-only. Never expose it in browser code, environment examples, logs or handoff samples.

## Performance measurement contracts

- Baseline is calculated from existing saved Student Performance attempts with `completedAt` strictly before pathway `createdAt`.
- Follow-up uses the same explicit topic label and captured notebook IDs at/after pathway creation.
- Deduplicate using `(notebookId, attemptId)`; invalid/future timestamps are excluded.
- Existing `topicResults` rows take precedence over response topics. Do not fall back to responses if summary rows are present but do not include the target topic.
- Only binary correct/incorrect responses contribute to accuracy. Manual rubric marks and recall ratings are excluded. In topic summary rows, binary denominator is `min(graded, correct + incorrect)`.
- Require at least three binary graded responses in both baseline and follow-up windows. Difference of at least five percentage points is labelled higher/lower; smaller difference is similar. This is temporal association only, not proof of causation.
- Completed targeted sessions are counted separately from graded performance, by exact topic target and overlapping notebook scope.

## Persistence and integration boundaries

- New browser-local storage key: `schoolhub.studyhub.learning-recovery-paths.v1` (version 1; maximum 30 paths).
- Pathway data includes exact lecture source references, bounded original overview, validated generated explanation/examples/practice, baseline count and step/archive state.
- No second question bank, answer key store, gradebook, Student Performance store, spaced-repetition scheduler or review-history store is created.
- Generated easier practice is not an official assessment: do not save it to Student Performance, Past Question Library or spaced repetition.
- “Retry original difficult topic” calls the existing Stage 29 targeted revisit callback. Preserve Stage 29 source filtering, Stage 27 checkpoint behavior, Stage 28 history and existing idempotency markers.
- No migration, DB schema, Supabase/RLS change, cloud sync, cross-device store, notification, calendar or Android source is added.
- Browser-local storage may be cleared, quota-limited or unavailable; read/write failures must remain non-fatal and must not alter assessment records.

## Files added

- `src/features/studyhub/learning-recovery.ts`
- `src/features/studyhub/learning-recovery.test.ts`
- `src/features/studyhub/LearningRecovery.tsx`
- `docs/Stage30_StudyHub_Intelligent_Learning_Recovery.md`
- `SkoolHub_Stage30_Engineer_Handoff.md`

## Files modified

- `src/features/studyhub/UnifiedReviewHistory.tsx`
- `src/features/studyhub/notebook.css`
- `src/lib/study.server.ts`
- `src/lib/study.functions.ts`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `README.md`
- `roadmap.md`

No files are intentionally removed. The package manifest, Bun lockfile, existing database migrations, Android sources and CI workflow files are not part of the Stage 30 feature scope and must remain preserved.

## Verification actually performed

- Focused strict TypeScript check for `learning-recovery.ts`, `learning-recovery.test.ts`, `LearningRecovery.tsx`, `UnifiedReviewHistory.tsx` and the focused related source graph: **passed** using temporary type declarations for unavailable UI/server boundary packages. This is not a full-project typecheck.
- Dependency-free learning recovery runtime scenarios: **10/10 passed**. Scenarios cover exact source matching, invalid evidence rejection, filtering unsupported examples, topic summary precedence, manual-mark exclusion, per-notebook attempt deduplication, baseline/follow-up windows, future timestamps, local persistence, minimum sample sizes and invalid evidence references.
- Repository-wide TypeScript/TSX parser scan: 250 files, zero syntax errors (syntax-only parser scan; not a full typecheck).
- ZIP archive inventory/integrity and preservation checks: record final values in the delivery report once package creation completes.

Not run / not verified in this environment:

- Official Vitest suite (project dependencies are not installed).
- Full-project `bun run typecheck`, `bun run lint` or `bun run build`.
- Browser E2E, IndexedDB/localStorage quota and mobile layout acceptance.
- Live Lovable AI Gateway request, deployed server function, production deployment or real-world semantic quality validation.
- Android Gradle build, APK creation, physical-device QA, protected signing or Play review.

Do not represent any unrun check as passed or claim production deployment.

## VS Code / local commands

Use committed `bun.lock` as the package-manager source of truth; do not create another lockfile or upgrade dependencies as part of this feature. In an environment with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Inspect `package.json` before adapting commands. Run the focused `learning-recovery.test.ts` through the project's configured Vitest command after dependencies are installed. Check for regressions in the existing Unified Review History, Stage 27 checkpoint and Stage 29 targeted-review tests.

## Lovable-specific constraints

- Preserve the current TanStack Start/Router, React, TypeScript and Lovable project architecture.
- Keep AI requests in the existing TanStack server-function path and existing `runStudyModelWithFallback`/Lovable AI Gateway. Do not move the provider key to the client.
- Do not hand-edit Lovable-managed migrations/generated files or alter Supabase/Drizzle policies. Stage 30 requires no schema change.
- Do not claim that the AI Gateway function is live/deployed until Lovable deployment succeeds and an authenticated end-to-end request is verified.
- If a future engineer proposes cloud pathways, auth or sync, scope per-user access control, RLS, migration review, offline conflict handling, retention and deletion separately.

## Android remains deferred

Keep Android Stage 16/17 CI, device evidence, APK audit and native sources intact. Actual Gradle compile, APK generation, physical-device tests, signing, privacy/security review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the complete Stage 30 cumulative archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 29 and Stage 30 feature documents, and both stage handoffs before editing. Inspect the entire repository and exact existing contracts first. Preserve all routes, modules, notebooks, question records, answer-key states, Student Performance attempts, spaced-repetition schedules, Stage 27 resume checkpoints, Stage 28 history, Stage 29 targeted review, migrations, Bun lockfile, Android sources and CI. Treat Stage 30 Learning Recovery as an additive, browser-local feature. Reuse only exact saved Lecture Study Pack topic groups in the explicitly selected notebook scope; never infer aliases or topics from prompts. Keep AI on the existing server-side Lovable Gateway and treat source text as untrusted data. Require exact continuous source quotations for every retained generated intervention; reject unsupported explanation output and omit unsupported examples/practice. Generated practice must remain self-study only and must never be submitted as a grade, imported as Past Questions, or scheduled for spaced repetition. Performance comparisons must use exact topic labels, existing Student Performance records, `(notebookId, attemptId)` deduplication, topicResults precedence, binary-only accuracy and at least three graded responses in each period; never imply causation. Launch original-topic review through Stage 29's existing callback, preserving Stage 27 checkpoint/idempotency and Stage 28 history. Do not add migrations, cloud sync, new attempt stores, notifications, Android behavior or provider secrets to the client without separate approval. Add tests, run actual supported checks, inspect the final diff, package the complete cumulative project and report exact changed paths, commands, results, limitations and unrun checks. Support VS Code agents, Lovable AI and human developers without replacing the project architecture or hand-editing managed migrations/generated files.
