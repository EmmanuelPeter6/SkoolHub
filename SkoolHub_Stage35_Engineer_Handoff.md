# SkoolHub Stage 35 — Engineer & AI-Agent Handoff

## Source of truth

- Baseline: `SkoolHub_Main_Codebase_StudyHub_MVP_Audit_Stage34.zip`
- Baseline SHA-256: `f7b952e9b44c60f96a7ca632d13325b17b43a20d9e0080965a8dc41b1420e811`
- Baseline content: 417 files in the Stage 34 MVP audit archive.
- Stage 35 deliverable: `SkoolHub_Main_Codebase_StudyHub_Authentication_and_Protected_Access_Stage35.zip`
- Stage 35 is a cumulative project archive, not a patch package.
- This stage implements **MVP Slice A: real authentication and protected access**. It does not complete account-owned persistence or cross-device sync.

Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage35_StudyHub_Authentication_and_Protected_Access.md` and this handoff before continuing.

## Founder direction

The founder approved moving toward the recommended account-based StudyHub MVP (Option A), while keeping the current implementation bounded. Do not resume the advanced adaptive/mastery feature branch before core MVP requirements are addressed. No database schema, RLS, private storage, local-data migration or cloud-sync changes were approved or implemented in this slice. The next engineer must prepare a concrete Supabase/Lovable data design for review before changing schema.

## Implemented

- Main `/` entry screen uses Supabase email/password sign-up/sign-in.
- Sign-up stores `full_name` in `user_metadata` and sets `/home` as email confirmation callback.
- Forgot Password calls `resetPasswordForEmail` and redirects to `/marketplace/reset-password`.
- Unconfigured social auth options are not presented as working controls.
- Safe internal return-path validation supports resuming a protected path after sign-in.
- `/home` and the `/studyhub` route parent (therefore all nested StudyHub paths) are gated by `supabase.auth.getUser()` via `RequireAuth`.
- Home profile is driven by the current user, and sign-out uses `supabase.auth.signOut()`.
- All 14 `src/lib/study.functions.ts` server functions apply the existing `requireSupabaseAuth` middleware.
- Existing `src/start.ts` has `attachSupabaseAuth` in function middleware, and existing generated `auth-middleware.ts` verifies the bearer JWT with Supabase claims.

## Changed/added files

Added:
- `src/features/auth/use-auth-session.ts`
- `src/features/auth/require-auth.tsx`
- `src/features/auth/return-path.ts`
- `src/features/auth/return-path.test.ts`
- `docs/Stage35_StudyHub_Authentication_and_Protected_Access.md`
- `SkoolHub_Stage35_Engineer_Handoff.md`

Modified:
- `src/routes/index.tsx`
- `src/routes/home.tsx`
- `src/routes/studyhub.tsx`
- `src/routes/marketplace.reset-password.tsx`
- `src/lib/study.functions.ts`
- `src/styles.css`
- `docs/SkoolHub_Development_Governance.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`
- `roadmap.md`
- `README.md`
- `AGENTS.md`
- `docs/StudyHub_Next_Core_MVP_Work_Proposal.md`

Inventory: all 417 baseline files preserved; 6 files added; 13 files modified; 0 files removed; 423 total files.

No application route-tree generated file, package manifest, Bun lockfile, database migration, schema, Android source, CI workflow or generated Supabase auth integration was intentionally modified.

## Critical boundaries

1. **UI auth guard is not server authorization.** Keep the `requireSupabaseAuth` middleware on every StudyHub AI server function and apply equivalent server-side checks to any newly added StudyHub server function.
2. **No account-owned data exists yet.** StudyHub notebook/source/chat/note/output stores remain browser-local. Do not tell users their data syncs across devices or attaches to their login.
3. **No RLS schema is part of Stage 35.** Do not hand-edit Lovable-managed migrations, `drizzle/`, generated Supabase files or secrets. Submit schema changes through Lovable after design review.
4. **AI usage controls remain open.** Authenticated users can still call the authorized StudyHub AI handlers; per-user quotas, rate limits, abuse controls and spend caps are not added in this slice.
5. **Provider settings matter.** Configure email/password auth, email delivery, site URL and allowed redirects in Supabase Auth before launch. Test the exact production and preview origins.
6. **Other feature routes:** `/home` and `/studyhub/*` are protected. Do not imply that all ExamHub, Marketplace or SchoolHub routes have been secured by this change.

## Local engineering commands

The repository uses the committed `bun.lock`. In an environment with Bun and dependencies installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Run `src/features/auth/return-path.test.ts` as part of the Vitest suite. Do not create a competing npm/yarn/pnpm lockfile or upgrade dependencies as part of this stage.

## Live acceptance tests required

1. New email can sign up; confirm email; return to `/home` with a verified session.
2. Duplicate email and wrong password produce clear non-success messages.
3. Existing user signs in and opens `/home` and `/studyhub/`.
4. Signed-out browser direct navigation to `/home`, `/studyhub/`, notebook, add-source and Studio URLs redirects to `/` without rendering protected child UI.
5. After sign-in, saved safe internal return path is restored; external/protocol-relative/backslash values are rejected.
6. Forgot-password email arrives; reset link opens the reset page; password can be changed; old password stops working.
7. Sign-out revokes/clears the Supabase session and protected pages redirect on next navigation/refresh.
8. Invoke each StudyHub AI server function without a bearer token: it must fail authorization. Invoke with an expired/invalid token: it must fail. Invoke with a valid user session: it proceeds to existing validation/handler behavior.
9. Confirm auth events work after page refresh and session refresh.
10. Verify the deployed environment's `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` server values and VITE equivalents match the connected project. Never expose service-role secrets.

## Next recommended MVP slice

Prepare a **Lovable-ready StudyHub Core Notebook Cloud Persistence plan** for founder review:
- notebook ownership and metadata;
- source metadata, extracted text and private original-file storage distinction;
- chat messages, notes and Studio outputs;
- RLS/ownership checks for every read/write;
- indexes, retention and deletion behavior;
- idempotent browser-local import with preview, conflicts, verified receipt and no local deletion on failed sync;
- migration sequencing, backup/rollback and two-user isolation tests.

Implement only after reviewing the schema/RLS/storage proposal. Start with the core notebook journey; migrate advanced learning stores later in explicit slices.

## Copy-ready prompt for the next coding agent

> Continue SkoolHub from the latest complete cumulative Stage 35 archive. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage35_StudyHub_Authentication_and_Protected_Access.md` and `SkoolHub_Stage35_Engineer_Handoff.md`. The founder wants an account-based StudyHub MVP and has directed us away from further advanced feature expansion. Stage 35 adds real Supabase email/password auth, `/home` and `/studyhub/*` UI guards, and `requireSupabaseAuth` on all 14 StudyHub AI server functions. Preserve this. StudyHub data remains browser-local; do not claim account-owned cloud notebooks or cross-device sync. Before changing any Lovable-managed schema, migration, private storage or RLS policy, produce a concrete data model and security plan for founder review; never hand-edit generated/migration files. The next intended slice is core notebook persistence: notebook metadata, source metadata/content and original upload retention, chat, notes and Studio outputs, with user ownership, RLS, private storage, deletion, backup/rollback and two-user isolation. Design idempotent local import with preview/conflict handling and a verified success receipt. Never delete local data on failed remote sync. Keep `LOVABLE_API_KEY` server-side. Keep existing local stores compatible during migration. Implement the smallest bounded increment, add tests, run actual quality gates in an installed environment, inspect the final diff, package the complete cumulative project and report exactly what is implemented, tested, deployed and still pending. Support VS Code agents, Lovable and human developers. Android Stage 16/17 validation remains deferred, not cancelled.

## Verification status

- Focused TypeScript checks for new auth hook, guard, return-path utility and affected UI routes: passed using temporary declarations because repo dependencies are absent.
- Return-path runtime safety checks: 6/6 passed.
- Repository TypeScript/TSX syntax scan: 262 files, zero syntax errors (generated `.d.cts` typings excluded from transpile scan).
- Static scan: 14/14 StudyHub server functions include `requireSupabaseAuth` middleware.
- Official Vitest, full-project typecheck, ESLint, production build, real browser, Supabase live auth/email and live AI function authorization: not run; Bun/dependencies/connected credentials were unavailable.
- No deployment or live account creation is claimed.
