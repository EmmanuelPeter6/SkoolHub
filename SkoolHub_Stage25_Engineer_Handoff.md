# SkoolHub Stage 25 — Engineer & AI-Agent Handoff

## Delivery and source of truth

Stage 25: **StudyHub Custom Revision Campaigns**.

- Authoritative baseline: `SkoolHub_Main_Codebase_StudyHub_Weekly_Progress_Reports_Milestones_Stage24.zip`
- Stage 24 baseline SHA-256: `adf2ef8ce64ac8170c8756e50cb6ff48a3f9a4ba3f7505c4499504b6351c5615`
- Stage 24 baseline archive: 371 entries, ZIP integrity check passed.
- New cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Custom_Revision_Campaigns_Stage25.zip`
- Stage 25 archive supersedes Stage 24 as the next baseline only after the owner accepts it.
- The deliverable is the complete cumulative project, not a patch-only archive.

Use the latest complete archive/branch supplied by the owner. Do not rebuild from Stage 22/23 or manually merge older feature folders. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 23 and Stage 24 specifications, `docs/Stage25_StudyHub_Custom_Revision_Campaigns.md`, and this handoff before editing.

The project may be continued by a human developer, VS Code coding agent, Lovable AI or a combination.

## Product behaviour implemented

- Adds a **Campaigns** tab to the existing StudyHub notebook workspace.
- Campaign creation fields: title, target type (`topic` or `course`), existing saved target label, notebook scope (all currently available notebooks or current notebook), graded-response target (1–10,000), and deadline.
- Topic target options are taken from explicit saved topic-result labels, response topic tags and Past Question topic tags. Course options come from saved Past Question `course` metadata. No labels are inferred from prompt text, notebook names or source titles.
- Captures the chosen notebook IDs at campaign creation. New notebooks are not silently added to campaigns that already exist.
- Saves campaign definitions to browser localStorage under `schoolhub.studyhub.revision-campaigns.v1`; maximum 50 campaign records.
- Calculates progress from saved quiz attempts completed at or after the campaign's `createdAt`, within the captured notebook scope. Future-dated attempts, invalid timestamps and duplicate `(notebookId, attemptId)` rows are ignored.
- Topic campaigns use an exact normalized target row from `attempt.topicResults` whenever the attempt has any topic summary rows. Response topic tags are used as a fallback only when the attempt has no topic summary rows at all.
- Course campaigns use response question IDs to resolve a `StudyQuestion` in the same notebook, then compare its saved `course` metadata. Generated lecture-pack/Micro-Quiz responses without an exact Past Question record link are intentionally not attributed to a course.
- Manually graded written responses count toward practice volume when `manualGrade` is present. Accuracy uses only responses with a boolean `isCorrect` value; manual criterion marks are never converted to binary accuracy.
- Derives active, overdue, completed-on-time, completed-late and archived status. The attempt that first crosses the graded-response target supplies the completion timestamp.
- Supports archiving/restoring. Permanent delete is allowed only after archive and requires UI confirmation.
- Saves an editable Markdown point-in-time report into the notebook currently open, using the existing note store.

## Important matching and measurement rules

- Topic labels are Unicode-normalized, trimmed, repeated whitespace collapsed and matched case-insensitively. This is formatting normalization, not semantic matching, aliases or AI inference.
- If an attempt has at least one `topicResults` row but none for the requested topic, do not count response tags for that attempt. This prevents contradictory aggregate/response metadata from being combined.
- Course attribution requires exact `(notebookId, questionId)` linkage. Do not use fuzzy question-text matching, attempt title or notebook title to infer a course.
- Course targets therefore intentionally omit unlinked lecture-pack and Micro-Quiz question records. Do not broaden this without a separate approved metadata design.
- Practice target counts graded response volume, including a saved manual rubric grade. Binary accuracy excludes responses without boolean correctness.
- Campaign start is creation time. Previous history does not count; campaign notebook scope is a creation-time snapshot.
- Deadlines use local calendar dates. An achieved target after its deadline is `completed-late`; an unachieved campaign after the deadline is `overdue`.
- No study duration, attendance, reading, time spent, flashcard-only exposure or ungraded activity is measured.

## Changed and added files

Added:
- `src/features/studyhub/revision-campaigns.ts`
- `src/features/studyhub/revision-campaigns.test.ts`
- `src/features/studyhub/RevisionCampaigns.tsx`
- `docs/Stage25_StudyHub_Custom_Revision_Campaigns.md`
- `SkoolHub_Stage25_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/notebook.css`
- `README.md`
- `roadmap.md`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`

No files are intentionally removed. The package manifest, committed `bun.lock`, SQL/Drizzle migrations, Android sources and CI workflows are preserved.

## Persistence, limitations and security

- Campaign definitions are browser-local in `schoolhub.studyhub.revision-campaigns.v1` (maximum 50). Saved assessment attempts and Past Question metadata remain in their existing stores.
- No database migration, backend endpoint, AI Gateway call, notification, calendar event, cloud sync or cross-device sync is added.
- Campaign records capture notebook IDs, not full notebook content or copied question answers.
- The campaign feature only reads assessment history. Do not change grades, answer keys, quiz attempts, review schedules or question records from this panel.
- Campaign target labels are derived from existing saved metadata. If a target option is not available in the chosen scope, the learner must first create/import relevant material or a saved assessment with explicit labels.
- If browser storage is cleared or a source notebook is deleted, campaign definitions/progress may disappear or become incomplete. No server backup is provided.
- The currently open notebook receives a Markdown snapshot only when the learner clicks Save report; the snapshot is not a live synchronized report.

## Verification performed in this environment

- Stage 24 baseline ZIP: 371 entries; `ZipFile.testzip()` passed; SHA-256 matches the value above.
- Preserved all 371 Stage 24 entries. Stage 25 adds five files and modifies six; no files are intentionally removed. Expected Stage 25 total: 376 entries.
- Focused strict TypeScript check for `revision-campaigns.ts` passed with `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitReturns` and `noPropertyAccessFromIndexSignature`.
- Focused strict TSX check for `RevisionCampaigns.tsx` and its local imports passed with temporary ambient shims for unavailable React/UI dependency declarations. This is not a replacement for the installed project dependency typecheck.
- Focused TypeScript check for the Stage 25 test file passed with a temporary Vitest declaration shim.
- Dependency-free runtime smoke suite: 14/14 scenarios passed, covering target discovery, create/validation, archive/restore/delete, exact topic attribution, response-tag fallback, course question-ID linkage, same-notebook mapping, binary-accuracy handling for topic summaries and manual grades, duplicate/old/future/out-of-scope attempt exclusion, completion/late/overdue status and malformed local data.
- TypeScript transpile/syntax diagnostics for the four changed TypeScript/TSX files returned zero diagnostics.
- CSS brace/structure check, final archive ZIP integrity and exact file preservation are included in the delivery verification.

Not run / not verified:
- Official Vitest suite (Bun/Vitest dependencies are not installed in this environment).
- Full-project typecheck, ESLint and Vite production build.
- Real browser UI, responsive layout, localStorage quota and cross-tab acceptance tests.
- Production deployment, cloud persistence, account sync or notifications.
- Android Gradle build, APK generation, APK audit against a real APK, physical-device QA, signing or Play review.

Do not represent outstanding checks as passed or claim deployment.

## VS Code / local engineer commands

The committed `bun.lock` is authoritative. Use the existing Bun toolchain; do not add npm/yarn/pnpm lockfiles or upgrade dependencies as part of this feature.

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run `src/features/studyhub/revision-campaigns.test.ts` in the official Vitest suite. Add browser acceptance tests for storage quota failure, refresh/reload, all-notebook/current-notebook scope, deleted notebooks, mobile navigation, exact topic and course matching, attempt deduplication, and Markdown snapshot saving.

## Lovable-specific constraints

- Keep the current TanStack Start/Router architecture and Lovable project structure.
- Do not hand-edit `supabase/migrations/`, `drizzle/` or generated Lovable files.
- Do not add client-side provider keys or move AI calls to the browser. Stage 25 does not need an AI Gateway request.
- Any later cloud-sync/backend proposal must be separately scoped for authentication, per-user access control, RLS, migration review, offline conflict resolution and account deletion/export.
- Do not claim Lovable deployment, migration or production integration without a successful tool/editor result and verification.
- Preserve published Git history; do not force-push, rebase/amend/squash published commits.

## Android remains deferred

Keep Android Stage 16/17 sources and CI intact. Actual Gradle compilation, APK generation/audit, physical-device QA, protected signing, security/privacy review and Google Play approval remain deferred, not cancelled. Resume only when the owner asks.

## Copy-ready implementation prompt

> Continue the existing SkoolHub project from the complete cumulative Stage 25 archive/branch supplied by the owner. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the Stage 23/24/25 specifications and this handoff before editing. Inspect the complete repository and identify current APIs before making changes. Preserve all Stage 1–25 features, routes, notebook records, quiz attempts, answer-key states, review schedules, migrations, lockfiles, Android sources and CI workflows. Keep custom revision campaigns in the existing browser-local campaign store unless the owner approves a separately designed backend. Topic campaigns must use explicit saved topic evidence; when an attempt has topic summary rows, use only the matching summary row and do not fall back if the requested topic is absent. Course campaigns must resolve exact `(notebookId, questionId)` links to saved Past Question records and the stored course metadata. Do not fuzzy-match by prompt/title, infer labels from text, count attempts from before campaign creation, include future-dated rows, double-count duplicate attempt IDs, treat manual grades as binary accuracy, or modify saved assessment history. Implement only the next explicitly approved feature with minimal backward-compatible changes. Add focused tests, run actual supported quality gates, inspect the final diff, package the full cumulative project and report changed files, exact commands/results, limitations and remaining checks. Support a human developer, VS Code agent or Lovable AI; do not hand-edit Lovable-managed migrations/generated files or claim deployment without evidence. Android Stage 16/17 physical-device and release validation remains deferred, not cancelled.
