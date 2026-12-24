# SkoolHub — StudyHub MVP Audit & Next-Work Handoff

## Source of truth

- Audited baseline: `SkoolHub_Main_Codebase_StudyHub_Mastery_Assessment_Quality_and_Correction_Stage34.zip`
- Baseline SHA-256: `2d4ff4d0802fe20f3cf812ffc8a7e13c9f75938b70d04340641b6a1769d848cb`
- This audit adds documentation only. It does not change application source code or implement Stage 35.
- Read the full audit in `docs/StudyHub_MVP_Gap_Audit_Stage34.md` and the proposal in `docs/StudyHub_Next_Core_MVP_Work_Proposal.md`.

## Owner direction

The founder asked to return attention to the core StudyHub MVP and not continue adding advanced adjacent features before launch. Do not automatically implement another recovery, mastery, analytics or adaptive-learning enhancement. The next implementation requires approval of the account model and backend scope.

## Main audit finding

The app already has substantial notebook, ingestion, lecture, Study AI, Micro-Quiz, Past Question, marking, review and recovery code. The most important MVP blocker is not a missing learning widget: the main sign-in page is still a preview, StudyHub routes are not guarded, StudyHub data is device-local, StudyHub AI handlers do not validate the caller's auth identity, and live integrations/browser journeys have not been end-to-end verified.

## Highest-priority evidence

- `src/routes/index.tsx:123-127` — main form submit directly navigates to `/home`.
- `src/routes/index.tsx:252-255` — sign-up explicitly says it does not create/save an account.
- `src/routes/index.tsx:266-297` — visible social buttons show preview-only disconnected messages.
- `src/features/marketplace/AuthForm.tsx` — existing real Supabase email/password and Lovable OAuth implementation; Marketplace-only usage.
- `src/routes/home.tsx:401-411` — hard-coded profile and navigation-only sign-out.
- `src/features/studyhub/store.ts` — notebook/source/chat/note/output persistence is a single browser-localStorage key; save failure result is not returned through update/create APIs.
- `src/features/studyhub/document-index.ts`, `lecture-sessions.ts`, `question-library.ts`, `micro-quizzes.ts` — additional browser IndexedDB/localStorage stores.
- `drizzle/schema.ts` is intentionally blank; `drizzle/migrations/` contains only the Marketplace migration.
- `src/lib/study.functions.ts` — StudyHub server functions have input validation but do not enforce a signed-in caller in their handlers.
- `src/start.ts` attaches a bearer token when present; token forwarding alone does not enforce authorization.

## Required actions before coding

1. Present the full audit and Stage 35 proposal to the owner.
2. Ask whether the first MVP is account-based/cross-device or intentionally single-device/local-first.
3. Obtain explicit approval for Supabase schema, private storage and RLS work if account-based.
4. Only then scope one bounded implementation slice and update acceptance criteria.

## Lovable / VS Code / human engineer rules

- Use the complete Stage 34 project as the baseline; never rebuild from a patch or subset.
- Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, this handoff and the full MVP audit before editing.
- Preserve all StudyHub features, ExamHub, Marketplace, routes, data contracts, Android source and CI.
- Do not hand-edit Lovable-managed `drizzle/` or Supabase migration/generated files. Submit schema/RLS/storage design to Lovable for review/application.
- Keep `LOVABLE_API_KEY` server-side. Do not expose provider secrets to the browser.
- Do not claim auth, data sync, RLS, builds or deployment are complete without live evidence.
- Run the official test/typecheck/lint/build scripts and real-browser two-user tests in a dependency-installed environment.

## Environment observations from audit

- `package.json` uses the committed `bun.lock`; scripts: `test`, `typecheck`, `lint`, `build`.
- The audited container had Node v22.16.0 but no Bun and no `node_modules`. Official Vitest, full typecheck, lint and build were not run.
- The repository has 28 focused StudyHub test files, but no Playwright/Cypress dependency is declared in `package.json`.

## Next decision

Approval is requested for **StudyHub Account & Data Foundation** (real authentication, protected routes, authenticated AI handlers, user-owned notebook persistence with RLS, and a safe idempotent import from existing local notebook data), or confirmation that the MVP should instead be explicitly local-first with export/backup and no account-sign-in claims.
