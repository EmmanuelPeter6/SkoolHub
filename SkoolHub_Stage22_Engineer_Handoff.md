# SkoolHub Stage 22 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 22: **StudyHub Unified Review Session**.

- Stage 21 baseline archive: `SkoolHub_Main_Codebase_StudyHub_Intelligent_Revision_Planner_Stage21.zip`
- Baseline SHA-256: `5f2139d5b33731070e137b61a1427344776429292833ec67c23b5496c242a58c`
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Unified_Review_Session_Stage22.zip`
- This Stage 22 archive supersedes Stage 21 only after the project owner accepts it.
- The complete project archive is the deliverable; do not treat this handoff as a patch package.

The project can be continued by a human developer, a VS Code coding agent, Lovable AI or a combination. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md` and `docs/Stage22_StudyHub_Unified_Review_Session.md` before changing the project.

## Product behaviour implemented

- Adds a notebook Review Session panel with all-notebooks/current-notebook scope.
- Lets the learner choose 5, 10, 20 or all currently available review items.
- Resolves actual due records from four existing sources: confirmed Past Question Library items, lecture-pack flashcards, lecture-pack quiz questions and completed Micro-Quiz checkpoint questions.
- Includes weak-topic practice only when there are at least three graded, explicitly topic-labelled responses and accuracy is below 60%. The 60–79% range is deliberately not labelled weak in this session. Micro-Quiz responses with blank topic results never infer a topic.
- Uses saved IDs and notebook/source metadata, not fuzzy prompt matching. Unsupported/deleted scheduled records are counted as unavailable and left untouched.
- Past Question answers require `answerStatus === "confirmed"` and a non-empty answer. Learners reveal the answer and self-rate; this is not recorded as an objective mark.
- Flashcards use the existing Again/Hard/Good/Easy scheduler.
- Lecture-pack and Micro-Quiz multiple-choice submissions use `saveStudyQuizAttempt` with the existing `origin` enum, then update their corresponding spaced-repetition schedule with the saved attempt ID for retry idempotency.
- Skipping does not modify attempts or schedules. Failed saves remain retryable with a stable pending source key.
- The Revision Planner links directly into the Review Session panel.

## Changed and added files

Added:
- `src/features/studyhub/unified-review-session.ts`
- `src/features/studyhub/unified-review-session.test.ts`
- `src/features/studyhub/UnifiedReviewSession.tsx`
- `docs/Stage22_StudyHub_Unified_Review_Session.md`
- `SkoolHub_Stage22_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/RevisionPlanner.tsx`
- `src/features/studyhub/notebook.css`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/SkoolHub_Development_Governance.md`
- `README.md`
- `roadmap.md`

No files are intentionally removed. The project package manifest, Bun lockfile, database migrations, Android sources and CI workflows are preserved unchanged.

## Persistence and limitations

- No new localStorage key, IndexedDB store, backend endpoint, AI provider call, database migration or Android feature is added.
- The queue is rebuilt from existing browser-local notebooks, packs, review schedules, Micro-Quiz progress and quiz attempts.
- Past Question and flashcard recall ratings persist through existing spaced-repetition storage. Quiz attempts remain in the existing notebook-scoped attempt store.
- An unfinished session selection is transient UI state and is not checkpointed. After a refresh, the learner rebuilds the queue. Items whose review/attempt was saved are normally no longer due; skipped or unfinished items remain eligible.
- Skipped items are not rescheduled or scored.
- Cross-device/cloud sync is not included.
- Weak-topic accuracy is a signal from the existing graded topic results, not a diagnosis or prediction.

## Verification performed in this environment

- Strict TypeScript check for `unified-review-session.ts`: passed.
- Focused strict TSX check for `UnifiedReviewSession.tsx`, `RevisionPlanner.tsx` and focused test file using temporary dependency declarations: passed.
- Dependency-free queue runtime scenarios: 9/9 passed, covering all sources, confirmed-answer gate, notebook scope, future-schedule exclusion, stale records, weak-topic threshold, Micro-Quiz safeguards, duplicate schedule handling and session-size selection.
- Existing Android release-tool tests: 12/12 passed.
- The complete repository syntax scan, CSS checks, baseline file preservation and ZIP integrity are recorded in the delivery report; rerun them in the destination environment if the archive is modified.

Not run / not verified:
- Official Vitest suite, because project dependencies are not installed in this environment.
- Full-project TypeScript check, ESLint, Vite production build and browser E2E.
- Real browser/IndexedDB/microphone or live AI Gateway acceptance; Stage 22 does not itself add AI calls.
- Android Gradle compilation, APK generation, physical-device QA, signing or Play review.

Do not represent these outstanding checks as passed or claim a production deployment.

## VS Code / local engineering commands

Use the committed `bun.lock` as the package-manager source of truth; do not create a competing lockfile. In an environment with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run focused tests as appropriate, including `src/features/studyhub/unified-review-session.test.ts`. Check the actual `package.json` scripts before adapting commands. Use the project's existing Node/Bun toolchain; do not upgrade dependencies as part of this feature.

## Lovable-specific constraints

- Keep the existing TanStack architecture and Lovable project structure.
- Do not hand-edit Lovable-managed SQL/Drizzle/Supabase migrations or generated files.
- Do not add client-side provider keys. This stage does not require AI Gateway use.
- Any future backend/cloud-sync proposal must be separately scoped, including authentication, per-user access control, RLS, migration review and offline conflict handling.
- Do not claim deployment, migration or production integration unless Lovable reports success and it has been verified.

## Android work remains deferred

Keep Android Stage 16/17 code intact. Actual Gradle compile, APK generation and real APK audit, physical-device tests, protected signing, security/privacy review and Google Play approval remain deferred, not cancelled. Resume only when the project owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the latest complete cumulative Stage 22 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/Stage22_StudyHub_Unified_Review_Session.md` and this handoff before editing. Inspect the complete repository and identify the exact existing implementation before changing anything. Preserve every existing route, feature, module, assessment record, answer-key state, review schedule, migration, lockfile, Android source and CI workflow. Implement only the next owner-approved feature with small backward-compatible changes. The Unified Review Session must keep using the existing Past Question, lecture-pack, Micro-Quiz, Student Performance and spaced-repetition APIs: never create duplicate attempt records, rescore old attempts, infer Micro-Quiz topic labels, expose unconfirmed Past Question answers, or promote generated material into the official Past Question Library. Weak-topic labels require at least three graded explicit topic-labelled responses and accuracy below 60%; 60–79% is not weak-topic evidence. Do not add migrations, cloud sync, new storage formats or AI calls unless separately approved. Keep browser data boundaries explicit. Add focused tests, run actual supported checks, inspect the final diff, package the full cumulative project and report exact changed files, commands, results, limitations and unfinished work. Support a human developer, VS Code agent or Lovable AI, but do not hand-edit Lovable-managed migrations/generated files or claim deployment without evidence. Android release work from Stages 16/17 remains deferred, not cancelled.
