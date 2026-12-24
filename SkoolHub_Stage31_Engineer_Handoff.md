# SkoolHub Stage 31 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 31: **StudyHub Learning Recovery Feedback & Personalisation**.

- Authoritative input archive: `SkoolHub_Main_Codebase_StudyHub_Intelligent_Learning_Recovery_Stage30.zip`
- Stage 30 SHA-256: `fb2324371352f39e531813fb44bf1490a9c7b0ae86ebffb2be4d4cc5e16e4803`
- Stage 30 archive: 396 files; ZIP integrity checked before changes.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Learning_Recovery_Feedback_and_Personalisation_Stage31.zip`
- Stage 31 archive supersedes Stage 30 only after the project owner accepts it.
- The ZIP is the complete cumulative project, not a patch package.

The project can be continued by a human developer, VS Code coding agent, Lovable AI or a combination. Before editing, read:

1. `AGENTS.md`
2. `docs/SkoolHub_Development_Governance.md`
3. `docs/AI_Agent_Implementation_Guide.md`
4. `docs/Stage30_StudyHub_Intelligent_Learning_Recovery.md`
5. `docs/Stage31_StudyHub_Learning_Recovery_Feedback_and_Personalisation.md`
6. This handoff and the Stage 30 handoff.

## Product behaviour implemented

- Adds feedback controls to each available Stage 30 intervention: original lecture explanation, simplified explanation, worked examples and easier practice.
- Learners can select `Helpful`, `Somewhat` or `Not yet`; changing a rating replaces the previous rating for the same pathway/intervention pair.
- Derives a preferred starting intervention only when the intervention has ratings across at least two distinct recovery paths, its mean feedback score is at least 0.65 (`Helpful=1`, `Somewhat=0.5`, `Not yet=0`) and no other eligible intervention is within 0.05 of its score.
- Highlights the preferred intervention in existing recovery pathways; no intervention is hidden and no generated content is changed.
- Computes a distinct observational performance signal using saved binary topic-labelled Student Performance attempts before/at-or-after the feedback timestamp.
- Requires at least three binary graded responses in both the before and after windows. Uses the existing `countTopicPerformance` contract, including exact topic matching, topic summary precedence, notebook scope, `(notebookId, attemptId)` deduplication, and invalid/future timestamp exclusion.
- Deduplicates repeated outcome windows for the same exact normalized topic plus sorted notebook-ID scope, selecting the latest rating for that scope/intervention.
- If at least two distinct measurable topic/notebook scopes average at least five percentage points lower after ratings, Stage 31 suppresses the preferred-start highlight and displays the mixed feedback/performance signal.
- When performance samples are insufficient, the preference is explicitly labelled as self-reported only.

## Feedback data model and persistence

- New browser-local storage key: `schoolhub.studyhub.learning-recovery-feedback.v1`.
- Envelope version: `1`; maximum retained rows: `300`.
- One row per `(pathId, intervention)`; repeated clicks replace the row and do not create extra votes.
- Stores only ID, path ID, exact topic, captured notebook IDs, intervention, rating and timestamp. No free-text, prompts, question text, answer keys, attempt payloads or grades are stored in the feedback key.
- Feedback remains available for archived pathways; this lets the learner's self-reported preference persist across later recovery pathways.
- If storage is unavailable, quota-limited or cleared, feedback/personalisation degrades gracefully. Existing recovery pathways, Student Performance, review history and spaced-repetition schedules remain untouched.

## Performance signal safeguards

- Each feedback record defines its own measurement timestamp. Baseline uses existing attempts strictly before that time; follow-up uses attempts at/after that time and no later than `now`.
- The existing shared `countTopicPerformance` function is the only source of accuracy counts. Do not fork its topic-matching or grading rules.
- Attempts with any `topicResults` rows use only matching topic summary rows; no response-topic fallback is allowed if summary rows exist but omit the topic.
- Only binary correct/incorrect contributes to accuracy. Manual rubric marks and self-rated recall are excluded. Unlabelled Micro-Quiz attempts do not count.
- Require three binary responses per period for each measurable scope. Invalid/future attempt timestamps are ignored.
- For one intervention, repeated ratings on different path IDs but the same exact normalized topic and sorted notebook-ID set do not count as separate performance scopes; the latest rating is used for that comparison.
- `higher`, `similar` and `lower` describe temporal association only. Do not claim the intervention caused a score change or guarantees learning improvement.
- If the preference and performance signals conflict (at least two measurable scopes and average delta <= -5 percentage points), do not automatically highlight that intervention as the next starting point.

## Integration and preservation boundaries

- Stage 31 modifies only the Stage 30 `LearningRecovery` UI to collect feedback and display preference/performance context.
- It does not modify Stage 30 pathway records, completed-step checklists, generated content, source validation, server function or AI Gateway request.
- It adds no AI request, no client/provider secret, no new question bank, gradebook, Student Performance attempt, answer-key state, review-history event, spaced-repetition schedule update or official assessment.
- No database migration, Drizzle/Supabase schema change, RLS policy, backend persistence, cloud sync, cross-device profile, notification, calendar or Android feature is added.
- The feedback store is separate from `schoolhub.studyhub.learning-recovery-paths.v1`; do not merge the two keys or change Stage 27 checkpoint/Stage 28 history formats.

## Files added

- `src/features/studyhub/learning-recovery-feedback.ts`
- `src/features/studyhub/learning-recovery-feedback.test.ts`
- `docs/Stage31_StudyHub_Learning_Recovery_Feedback_and_Personalisation.md`
- `SkoolHub_Stage31_Engineer_Handoff.md`

## Files modified

- `src/features/studyhub/LearningRecovery.tsx`
- `src/features/studyhub/notebook.css`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `README.md`
- `roadmap.md`

No files are intentionally removed. The package manifest, Bun lockfile, database migrations, Android sources, CI workflows, routes and generated route tree remain unchanged.

## Verification actually performed in this environment

- Focused strict TypeScript check using temporary declaration shims for dependencies not installed in this environment, with strict mode, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`: **passed** for the recovery model, feedback model/tests, recovery component and related history/source types. This is not a full repository typecheck.
- Dependency-free Stage 31 runtime harness: **10/10 scenarios passed** (15 assertions). Covers storage/upsert, invalid row rejection, minimum-sample preference, tie handling, binary before/after measurement, positive outcome signal, repeated negative signal suppression, future attempts, duplicate-scope deduplication and retention cap.
- Existing Stage 30 learning-recovery runtime regression harness, re-run against the Stage 31 project's compiled Stage 30 model: **10/10 passed**.
- Repository TypeScript/TSX parser scan: **251 files, zero syntax diagnostics** (syntax-only; not a typecheck).
- CSS brace-balance check: **passed**.
- Stage 30 baseline preservation: **396/396 files present**; **6 modified** and **3 added before this handoff file**; no removed files. Package manifest, Bun lockfile, Drizzle schema, server entry and generated route tree were byte-for-byte unchanged. After adding this handoff, the final archive contains 400 files.
- Final package inventory: 400 project files; all 396 Stage 30 baseline files preserved, 6 files modified, 4 files added and 0 files removed. ZIP integrity and extracted-content matching passed. The archive SHA-256 is supplied in the owner-facing delivery.

Not run / not verified:

- Official Vitest suite (project dependencies are not installed).
- Full-project `bun run typecheck`, `bun run lint` and `bun run build` (Bun and `node_modules` are unavailable here).
- Browser E2E, localStorage quota/clearance, refresh, multi-tab or mobile-layout acceptance.
- Production deployment, authenticated cloud sync or Android Gradle/APK/device/signing/Play checks.

Do not represent any unrun check as passed or claim production deployment.

## VS Code / local commands

Use committed `bun.lock` as the package-manager source of truth; do not create another lockfile or upgrade dependencies as part of this stage. In an environment with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run test
bun run lint
bun run build
```

Inspect `package.json` before adapting commands. Run the focused `src/features/studyhub/learning-recovery-feedback.test.ts` along with existing `learning-recovery.test.ts`. Add browser acceptance for rating replacement, feedback persistence on refresh, storage failures, archive/restore, multiple tabs and mobile layout.

## Lovable-specific constraints

- Preserve the existing TanStack Start/Router, React, TypeScript and Lovable project structure.
- Stage 31 makes no AI Gateway call and needs no server function or provider key.
- Do not hand-edit Lovable-managed migrations/generated files or change Supabase/Drizzle policies.
- Do not claim deployment, cloud sync or cross-device persistence.

## Android remains deferred

Keep Stage 16/17 Android CI, device evidence, APK auditing and native sources intact. Actual Gradle compile, APK generation, physical-device tests, protected signing, privacy/security review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the complete Stage 31 cumulative archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 30 and Stage 31 feature documents and both handoffs before editing. Inspect the full repository and actual current implementation first. Preserve every earlier route, module, migration, lockfile, answer-key state, Student Performance attempt, spaced-repetition schedule, Stage 27 resume checkpoint, Stage 28 session history, Stage 29 targeted review, Stage 30 source-grounded recovery behavior, Android source and CI workflow. Keep Stage 31 feedback in its own browser-local versioned store. Keep one replaceable rating per `(pathId, intervention)`; require at least two distinct paths, score >=0.65 and no near tie before showing a preference. Do not count feedback as a grade. Use only the existing binary `countTopicPerformance` logic for separate before/after signals, exact topics and captured notebook scope, topic-summary precedence, notebook+attempt deduplication and >=3 graded responses in each window. Do not use manual rubric marks, recall ratings or unlabelled Micro-Quiz data. Deduplicate repeated outcome scope comparisons, do not claim causation and suppress preferred-start highlighting when at least two measurable scopes average <= -5 percentage points. Keep every intervention available. Do not modify Stage 30 content/path records, assessments, grades, schedules, AI requests, server functions or provider keys. Do not add a migration, backend, cloud sync, notification, Android feature or new lockfile without separate approval. Add focused tests, run actual supported checks, inspect the final diff, package the complete cumulative project and report exact changed paths, commands, results, limitations and unrun checks. Support VS Code agents, Lovable AI and human engineers without replacing the existing architecture or hand-editing managed migrations/generated files.
