# SkoolHub Stage 27 — Engineer & AI-Agent Handoff

## 1. Delivery and source of truth

Stage 27: **StudyHub Resumable Unified Review Sessions**.

- Accepted baseline supplied for this build: `SkoolHub_Main_Codebase_StudyHub_Campaign_Aware_Review_Sessions_Stage26.zip`
- Stage 26 baseline SHA-256: `9e3a54ca7b55893a3e12d3b8b501dde285cc5c688da7d7c902a4bdeda009c2bd`
- Stage 26 archive entries: 378
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Resumable_Unified_Review_Sessions_Stage27.zip`
- Stage 27 archive supersedes Stage 26 only after the project owner accepts it.
- The complete project ZIP is the deliverable. This handoff is documentation, not a patch package.

The engineer may be a human developer, a VS Code coding agent, Lovable AI or a combination. Before editing, inspect `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage22_StudyHub_Unified_Review_Session.md`, `docs/Stage26_StudyHub_Campaign_Aware_Review_Sessions.md`, `docs/Stage27_StudyHub_Resumable_Unified_Review_Sessions.md` and this handoff.

## 2. Product behaviour implemented

- Adds one active browser-local checkpoint using key `schoolhub.studyhub.unified-review-session.v1`.
- Stores a versioned, bounded snapshot of session metadata and exact source references, not a copied question bank: session mode, captured notebook IDs, campaign identity/target when relevant, remaining item IDs/kinds/question IDs, cursor, counts, reveal state, selected option or written-answer draft, feedback and any pending write action. The reference ceiling is 5,000; larger selections are rejected for checkpointing rather than silently truncated, while the review may continue with a visible warning.
- Adds **Pause & exit**, **Resume session** and **Discard** controls. A saved checkpoint blocks a new session until resumed or explicitly discarded.
- Rehydrates from the current notebook, Past Question, lecture-pack and Micro-Quiz records. It revalidates exact IDs, notebook scope, campaign target and current queue eligibility. It never recreates deleted content from checkpoint text.
- Missing/deleted or no-longer-due non-pending items are counted unavailable/skipped without changing their source attempts or review schedules. A pending action whose source cannot be revalidated blocks resume and retains the checkpoint.
- A campaign checkpoint resumes only if the saved campaign still exists with the same target type, normalized target label and notebook ID scope. It cannot silently switch to a different campaign.
- Before an objective attempt write, stores a deterministic review-cycle source key, the chosen answer and original completion timestamp. If a prior attempt already exists for that key, retry reuses it only when the attempt origin, question identity/text/type, selected answer, correct answer and explicit topic labels still match the current source. A mismatch preserves the attempt and blocks an unsafe overwrite/regrade.
- Objective completion is treated as fully applied only when both the exact saved attempt and its spaced-repetition schedule marker match. A partially completed write can therefore be retried without duplicate attempts or schedule changes.
- Recall actions carry a stable action ID. Existing Past Question and lecture flashcard schedule records persist `lastProcessedActionId`; replaying an already-applied recall returns the existing schedule rather than incrementing `totalReviews` twice.
- Skip synchronously writes the next cursor and skipped count before the React view advances. Skip does not create a Student Performance attempt or change a schedule. A pending action cannot be skipped accidentally.
- Normal completion removes the checkpoint. Pause preserves it. Explicit discard removes only checkpoint data. If a write was pending, discard first warns the learner that an attempt and schedule may be partially saved and may need manual inspection.
- Malformed/unreadable checkpoint JSON is removed only from the checkpoint key; unrelated browser storage remains untouched.
- Existing campaign-specific marking remains intact: only confirmed objective Past Questions in campaign mode are graded. General Past Question review remains confirmed-answer reveal plus self-rating. Lecture-pack and Micro-Quiz attempts retain their existing origins and are not promoted to official Past Question answer keys.

## 3. Changed and added files

Added:
- `src/features/studyhub/unified-review-session-checkpoint.ts`
- `src/features/studyhub/unified-review-session-checkpoint.test.ts`
- `docs/Stage27_StudyHub_Resumable_Unified_Review_Sessions.md`
- `SkoolHub_Stage27_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/UnifiedReviewSession.tsx`
- `src/features/studyhub/adaptive-revision.ts`
- `src/features/studyhub/adaptive-revision.test.ts`
- `src/features/studyhub/notebook.css`
- `README.md`
- `roadmap.md`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/Stage22_StudyHub_Unified_Review_Session.md` (annotated to point to the later Stage 27 extension)

No files were intentionally removed. Final package inventory must be confirmed against the delivered ZIP. Package manifests, `bun.lock`, database migrations, Android sources and CI workflows are preserved unchanged.

## 4. Persistence, retry and safety boundaries

- The checkpoint is browser-local `localStorage`, not cloud sync, account backup or cross-device recovery. Browser storage clearing, private-session expiry, profile changes or device loss can remove it.
- Only one active checkpoint per browser profile is supported. A learner must resume or discard it before creating another session.
- The checkpoint contains answer draft text/selected options. It is not a secure secret store; never write passwords, API keys, access tokens or other credentials into it.
- Existing Student Performance attempts remain in the existing attempt store (IndexedDB where available); spaced-repetition schedules remain in their existing browser-local store. The checkpoint is not a new attempt or question store.
- When browser storage is unavailable, the review can continue but the UI warns that refresh/exit recovery is not guaranteed.
- A pending objective action with no matching attempt may safely create the deterministic attempt on retry. A matching saved attempt is reused only after its response still matches the current source. A source mismatch blocks instead of silently regrading.
- For objective recovery, the attempt and schedule marker must both match before resume counts the action as completed. A saved attempt without a schedule marker remains pending and is retried through the existing scheduler API.
- For recall recovery, only `lastProcessedActionId` on the exact notebook/question schedule proves the action was already applied.
- A pending action whose source was removed or invalidated may require the learner to inspect existing records or explicitly discard the checkpoint. Discard cannot roll back a saved attempt or schedule and warns about that boundary.
- Future-scheduled materials are not pulled forward. Campaign identity/scope is revalidated. Skipped items remain ungraded and unscheduled.
- No database migration, new backend endpoint, AI provider call, cloud sync, notification/calendar integration or Android change is included.

## 5. Focused verification completed in this environment

- Focused strict TypeScript/TSX check using a temporary shim config: passed (`tsc -p /mnt/data/stage26-tsconfig.json --pretty false`). This is a focused check of the changed component, helper and selected tests, not the full repository typecheck.
- Dependency-free Stage 27 runtime harness: **10/10** scenarios passed, including checkpoint round-trip, malformed JSON cleanup, unknown-version rejection, oversized queue rejection without silent truncation, cursor/count bounds, Past Question recall retry, flashcard recall retry, pending recall marker detection, objective attempt+schedule marker detection and checkpoint-only discard.
- Stage 26 campaign queue regression harness: **11/11** scenarios passed.
- Existing Android release-tool Python regression tests: **12/12** passed (`python3 scripts/test_android_release_tools.py`). This is a regression check only; no Android build/device test was performed.
- TypeScript/TSX parser scan: **242 files, zero syntax diagnostics**.
- CSS delimiter/structure sanity check: passed.
- Stage 26 baseline file preservation, source archive integrity and final Stage 27 archive integrity are checked during packaging.

## 6. Not run / not verified

- Official Vitest suite (project dependencies are not installed here).
- Full-project TypeScript check, ESLint and Vite production build.
- Real-browser acceptance across refresh/close/reopen, localStorage quota/privacy modes, IndexedDB persistence and interrupted asynchronous writes.
- Multi-tab race behaviour. The current design supports one active checkpoint but does not implement cross-tab locking.
- Android Gradle compilation, APK generation/audit on a real APK, physical-device QA, signing or Play review.
- Production deployment, account sync or cloud persistence.

Do not describe these as passed or claim the feature is production-deployed.

## 7. VS Code / local engineering commands

Use the committed `bun.lock` as the package-manager source of truth; do not introduce npm/yarn/pnpm lockfiles or upgrade dependencies as part of this feature. In an environment with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Verify the actual `package.json` scripts before adapting commands. The checked-in scripts currently identify `typecheck`, `lint`, `test` and `build`. Run the focused checkpoint and adaptive-revision tests as part of the official Vitest suite. Inspect the final diff and run the Android regression test only as an unchanged-project check; Android release work is not part of this stage.

## 8. Lovable-specific constraints

- Keep the existing React/TanStack/Lovable project architecture and its current Supabase integration boundaries.
- Do not hand-edit Lovable-managed SQL/Drizzle/Supabase migrations or generated files.
- Do not add client-side provider keys or bypass existing server functions.
- Stage 27 requires no backend call or database change. Do not introduce cloud sync or migrations without separate owner approval, including authentication, per-user access control, RLS, conflict handling and review of an approved migration.
- Do not claim a deployment, migration or production integration unless Lovable reports success and it is independently verified.

## 9. Android work remains deferred

Preserve all Android Stage 12–17 project files and CI workflows. Actual Gradle compilation, APK generation and merged-manifest inspection on a built APK, physical-device validation, protected signing, privacy/security review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## 10. Copy-ready implementation prompt

> Continue SkoolHub from the latest complete cumulative Stage 27 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 27 feature specification and this handoff before editing. Inspect the actual repository and map the existing implementation before changing files. Preserve every route, feature, assessment record, answer-key state, Student Performance attempt, spaced-repetition schedule, database migration, lockfile, Android source and CI workflow. Keep the one-checkpoint design browser-local unless the owner separately approves backend sync. Rehydrate session items only from current saved source IDs and revalidate notebook/campaign scope and schedule eligibility. Never recreate a deleted item from cached prompt text, pull a future review forward, grade an ordinary Past Question in general mode, expose an unconfirmed answer, infer missing topic labels, duplicate an attempt or apply a recall rating twice. Pending objective retries must reuse a stable source key and original completion timestamp, verify a matching saved attempt against the current source before reuse, and finish the existing scheduler update idempotently. Pending recall retries must use `lastProcessedActionId`. Keep skip as a no-write action and persist its cursor before advancing. If a pending action cannot be revalidated, retain the checkpoint and explain the recovery boundary; do not guess or overwrite. Add focused tests, run the actual supported checks, inspect the final diff, package the complete cumulative project and report exact changed files, commands, results, limitations and unfinished work. Support a human developer, VS Code AI agent or Lovable AI without changing Lovable-managed generated files. Android release work from Stages 16/17 remains deferred, not cancelled.

