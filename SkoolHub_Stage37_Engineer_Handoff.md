# SkoolHub Stage 37 — Engineer & AI-Agent Handoff

## Delivery and source of truth

- Baseline: `SkoolHub_Main_Codebase_StudyHub_Visual_Learning_Frontend_Stage36.zip`
- Stage 36 archive SHA-256: `17446b399963e6a2e2c376a62092b9d5301c2c972f1292844fd8c89498179147`
- Stage 36 baseline inventory: 430 files.
- Stage 37 archive: `SkoolHub_Main_Codebase_StudyHub_Guided_First_Use_Onboarding_Stage37.zip`
- Stage 37 is a complete cumulative archive, not a patch. Use it as the next source of truth after owner acceptance.

Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage36_StudyHub_Visual_Learning_Frontend.md`, `docs/Stage37_StudyHub_Guided_First_Use_Onboarding.md` and this handoff before editing.

## Founder direction

- Focus on completing the core StudyHub MVP, not expanding the advanced adaptive/mastery/recovery roadmap.
- Current implementation work is **frontend-only**. Backend implementation is paused.
- Do not add/change Supabase schema, migrations, RLS, storage buckets, server functions/endpoints, secrets, cloud persistence or sync unless separately approved.
- Preserve Stage 35 real Supabase authentication and protected routes exactly as delivered.
- Keep Stage 36 Wikimedia visual-learning behavior and licence/privacy restrictions.
- The future-only backend guide remains documentation, not implementation permission.

## What Stage 37 implements

- Adds a three-step Getting Started panel to the existing `/studyhub` notebook list.
- Derives progress from actual local notebooks: notebook exists, readable source exists, and learner activity exists.
- Offers a named first-notebook creation form and verifies the newly created ID is readable through `readNotebooks()` before navigating to Add Sources.
- Shows a targeted Add Sources introduction for an empty first notebook.
- Handles the initial `useNotebooks()` loading state explicitly.
- Explains that notebooks and learning activity are browser-local, not in the Supabase account, not synced across devices and potentially visible to other people using the same browser profile.
- Uses existing Chat prompt starters and existing Studio tools rather than creating another teaching/chat system.

## New files

- `src/features/studyhub/getting-started.ts`
- `src/features/studyhub/getting-started.test.ts`
- `src/features/studyhub/StudyHubGettingStarted.tsx`
- `src/features/studyhub/getting-started.css`
- `docs/Stage37_StudyHub_Guided_First_Use_Onboarding.md`
- `SkoolHub_Stage37_Engineer_Handoff.md`

## Modified files

- `src/features/studyhub/NotebookPages.tsx`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`
- `docs/StudyHub_Next_Core_MVP_Work_Proposal.md`
- `README.md`
- `roadmap.md`

## Progress and data rules

- No second onboarding persistence store is introduced. Progress is derived from the current local notebook records.
- A notebook is present if the notebook list contains a record.
- Study material is present only if at least one source has non-whitespace extracted text.
- Learning activity is present only if a non-empty learner chat message, saved note text or Studio output exists.
- The target notebook for source import is chosen from actual notebook records; the learning CTA prefers a notebook with readable study source material.
- The order of next actions is create notebook → add source → start learning. Existing later evidence never changes or invents an earlier source.
- Creation is read-verified before navigation. This does not solve persistence failures for every other update path.
- Empty storage must not be mistaken for “cloud account has no data”; StudyHub is still local-only at this stage.

## Preservation and non-goals

- No change to `package.json`, `bun.lock`, dependencies or scripts.
- No change to Supabase auth, route guards, auth middleware or server functions.
- No database/migration/RLS/storage changes and no cloud notebook sync.
- No change to lecture ingestion, source parser, AI provider contracts, assessment attempts, answer keys, review schedules, Android or CI.
- No new generated/sample notebook content is inserted.
- Stage 36 image gallery remains on educational explanation surfaces only; it is not added to formal/timed exams.

## Verification performed in this environment

- Strict TypeScript check for `getting-started.ts`: passed.
- Focused strict TypeScript check for getting-started domain, component and test file using temporary ambient declarations for unavailable packages: passed.
- Custom runtime harness: 13/13 passed, including no notebooks, create next step, blank source, readable source, learner chat, assistant-only/empty chat, saved notes, saved outputs, deleted-source/later-activity evidence, multi-notebook selection and target selection.
- Repository TypeScript/TSX syntax scan: 265 files, zero parse diagnostics.
- CSS structural checks: 55 balanced blocks; mobile breakpoint, reduced-motion fallback and collapsed-guide hidden state present.
- Baseline reconciliation: all 430 Stage 36 files preserved; 6 new files, 7 modified files, 0 removed; package manifest, lockfile, auth middleware, StudyHub server functions, database/migration files, Android and CI files unchanged.
- Final archive ZIP integrity and extracted content comparison: passed (436 entries).

Not run / not verified:

- Official Vitest suite (Bun and project dependencies are not installed in this environment).
- Full-project `typecheck`, ESLint and Vite production build.
- Real-browser acceptance on desktop/mobile, screen-reader/keyboard audit or Supabase connected-project integration.
- Storage-quota browser reproduction and full save-failure handling for all notebook mutations.
- No deployment was performed.

With Bun installed in the destination project, inspect `package.json` scripts and run:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Do not add or regenerate a competing lockfile, upgrade packages, or claim these commands passed unless actually run.

## Next recommended frontend-only task

**Stage 38 — Source Upload Progress & Failure Recovery.** Inspect `AddSourcePage.onFiles`, folder ingestion and `updateNotebook` save behavior. Implement per-file statuses, partial-success reporting, retry-failed-only, unsupported/empty-file guidance, cancellation where safe, local write verification before navigation and no lost successes. Preserve nested-folder identity, source limits, parser behavior, file ordering and document-index references. No backend, cloud storage or migration.

## Copy-ready prompt for the next engineer/agent

> Continue SkoolHub from the latest accepted complete Stage 37 cumulative archive. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, the current StudyHub MVP focus audit, the latest stage specification and handoff before editing. Founder direction: frontend-only, finish core StudyHub MVP and pause backend work. Preserve Stage 35 Supabase authentication/route guards and Stage 36 visual-learning licensing/privacy rules. The Stage 37 onboarding derives completion from existing local notebook records and must not be replaced by a duplicate tutorial store. Do not claim notebooks are cloud-synced or account-private: they remain in this browser profile. Implement only the next owner-approved core frontend gap (recommended: source-upload progress and partial-failure recovery). Do not edit migrations, add schema/RLS/storage/endpoints/secrets or sync. Preserve all unrelated StudyHub, ExamHub, Marketplace and Android files. Add focused tests, run supported checks, inspect the final diff, package the full cumulative project and report exact changed files, test evidence, limitations and outstanding launch checks. Support VS Code agents, Lovable AI and human developers without hand-editing Lovable-managed/generated files.
