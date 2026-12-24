# SkoolHub Stage 36 — StudyHub Visual Learning (Frontend Only)

## Delivery and source of truth

- Baseline: `SkoolHub_Main_Codebase_StudyHub_Authentication_and_Protected_Access_Stage35.zip`
- Baseline SHA-256: `10a66340cc70614347fad9f848242866c21c5380305113d4cd2a8c2fa4431265`
- Baseline inventory: 423 files.
- Stage 36 archive: `SkoolHub_Main_Codebase_StudyHub_Visual_Learning_Frontend_Stage36.zip`
- Stage 36 is a complete cumulative archive, not a patch package. Use it as the next source of truth only after the owner accepts it.

Before editing, read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage35_StudyHub_Authentication_and_Protected_Access.md`, `docs/Stage36_StudyHub_Visual_Learning_Frontend.md`, `docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md` and this handoff.

## Founder direction — do not build backend now

The founder explicitly requested **frontend-only development**. Backend development is paused. Stage 36 does not add or change database schema, migrations, RLS, private storage, backend endpoints/server functions, authentication middleware, provider secrets, cloud persistence or cross-device sync. Preserve the existing Stage 35 Supabase email/password authentication and route protection exactly as before.

The separate backend guide is for a future engineer if backend work is not built collaboratively in this project. It is planning documentation only and is not permission to implement the backend. Any backend stage requires the founder's separate approval.

## What was implemented

A reusable `VisualLearningGallery` automatically finds relevant web images for explanatory StudyHub content as the gallery approaches the viewport. It is deliberately used on learning/explanation surfaces rather than active/timed examination screens that should measure unaided responses.

Integrated surfaces:

- notebook AI Chat assistant replies;
- notebook Tutor replies;
- StudyHub Studio tool outputs;
- Lecture Recorder structured lecture analysis and generated notes;
- editable Lecture Study Packs;
- cleaned/organised notes;
- Micro-Quiz checkpoint reading content;
- Cross-Lecture Topic Intelligence revision maps;
- Learning Recovery explanations/examples/practice;
- explanations for repeatedly missed Past Questions;
- screen-study assistant explanations.

The existing lecture-insights Markdown export now uses Wikimedia Commons MediaSearch rather than the previous generic Google Images URL.

## Image provider and request behavior

- Provider: public Wikimedia Commons MediaWiki Action API, queried directly by browser JavaScript. No API key or secret is used.
- API: `https://commons.wikimedia.org/w/api.php` with `action=query`, `generator=search`, namespace 6 (File), `prop=imageinfo`, limited `iiprop` fields, `iiextmetadatafilter`, thumbnail width 720, JSON format and `origin=*`.
- Default limit: two concise concept queries per gallery; eight search pages per API request; six parsed media records per query; default gallery shows up to four images (many dense views cap at three).
- The query builder uses an explicit topic, short generated visual suggestions, content headings/bold concept terms, and then a cleaned short prompt/first useful line as fallback. It does **not** send notebook title, source filename, course name, uploaded file, original audio, full transcript, full source body or the full AI response to Commons. Query terms can still reveal a learning concept; students are warned not to include personal/confidential details in topic labels or prompts.
- Requests are serialized in a shared module-level queue, query results are cached in memory for six hours (maximum 150 keys), and gallery fetches are delayed until within 240px of the viewport and while expanded. Repeated identical queries that wait in the queue reuse the first result.
- Browser requests include `Api-User-Agent: SkoolHubStudyHub/1.0 (mailto:support@schoolhub.ng)`. Update the contact if the published product support address changes.
- HTTP 429/503 are surfaced as friendly errors; `Retry-After` is displayed when provided. There is no aggressive automatic retry loop.
- If no suitable result exists, the gallery offers a manual Commons MediaSearch link. If the API fails, generated text remains intact.

## Licence, source and security rules

Only files with recognizable Public Domain, CC0, CC BY or CC BY-SA metadata are automatically embedded. Unknown, all-rights-reserved, non-commercial (NC), no-derivatives (ND) and missing licence labels are excluded. This is a conservative automatic metadata filter, not legal certification of any individual file.

Every displayed card shows the file title, creator/artist when available (otherwise “Creator not listed”), licence name, licence URL when available, and original Commons file-description page. The thumbnail must be HTTPS and hosted on the exact `upload.wikimedia.org` hostname. The source page must be HTTPS and the exact `commons.wikimedia.org` hostname. The parser requires the Commons File namespace and image media type. Do not trust URLs or licences from model output.

Image binaries are not downloaded, rewritten, transformed, rehosted or persisted. The browser loads the external Commons thumbnail and links to the source page. Images are not offline-ready and are not synced to another device.

## New files

- `src/features/studyhub/visual-learning.ts`
- `src/features/studyhub/VisualLearningGallery.tsx`
- `src/features/studyhub/visual-learning.css`
- `src/features/studyhub/visual-learning.test.ts`
- `docs/Stage36_StudyHub_Visual_Learning_Frontend.md`
- `docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md`
- `SkoolHub_Stage36_Engineer_Handoff.md`

## Modified files

- `AGENTS.md`
- `README.md`
- `docs/AI_Agent_Implementation_Guide.md`
- `docs/SkoolHub_Development_Governance.md`
- `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`
- `roadmap.md`
- `src/features/studyhub/CrossLectureTopicIntelligence.tsx`
- `src/features/studyhub/LearningRecovery.tsx`
- `src/features/studyhub/LectureRecorder.tsx`
- `src/features/studyhub/LectureStudyPack.tsx`
- `src/features/studyhub/MicroQuizLearning.tsx`
- `src/features/studyhub/NoteCleanup.tsx`
- `src/features/studyhub/NotebookPages.tsx`
- `src/features/studyhub/QuestionLibrary.tsx`
- `src/features/studyhub/ScreenStudyCompanion.tsx`
- `src/features/studyhub/lecture-insights.ts`
- `src/test/lecture-insights.test.ts`

## Preservation report

- Baseline files preserved: 423/423.
- Added: 7.
- Modified: 17.
- Removed: 0.
- Total Stage 36 project files: 430.
- `package.json`, `bun.lock`, existing StudyHub server functions, auth middleware, all database/migration files, Drizzle schema, Supabase generated files, Android sources and CI workflows remain unchanged.
- No package/dependency was added.

## Verification performed in this environment

- Strict standalone TypeScript check for `visual-learning.ts`: passed.
- Focused strict TypeScript/TSX check for `VisualLearningGallery.tsx` using temporary ambient shims because repository dependencies are absent: passed.
- Focused strict checks for `visual-learning.test.ts`, `lecture-insights.ts` and `lecture-insights.test.ts` using temporary Vitest declarations: passed.
- Custom Node runtime harness: 26/26 passed. It covered concept-only query extraction/privacy, prompt/content fallback, Commons API parameters, source/thumbnail URL host checks, supported and rejected licences, metadata parsing/attribution, object/array payloads, deduplication, result caps, request queue/cache coalescing, cache bypass, browser client identification and 429 `Retry-After` handling.
- Repository TypeScript/TSX syntax scan: 265 files, zero syntax diagnostics.
- Final archive extraction/integrity and baseline file comparison: passed.

Not run / not verified:

- Official Vitest suite (the project dependencies and Bun are not installed in this environment).
- Full-project TypeScript check, ESLint and Vite production build.
- Real browser acceptance on Lovable preview/production origins, CORS and live Wikimedia image API requests. A direct container request could not resolve `commons.wikimedia.org`; therefore no live API response is claimed.
- Actual visual relevance/content quality, image rendering on physical mobile devices, reduced-motion/accessibility audit, rate limiting under real traffic, or production CSP behavior.
- No deployment was performed.

Before MVP launch, run the commands in the project with Bun installed:

```bash
bun install --frozen-lockfile
bun run typecheck
bun run lint
bun run test
bun run build
```

Check the actual `package.json` scripts before using these commands; do not create another lockfile or upgrade dependencies as part of Stage 36.

## Future backend instructions

Use `docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md` if a future engineer must implement backend support. It includes the authenticated endpoint contract, query validation, provider credential handling, user quotas, caching, RLS/optional metadata persistence, CSP, attribution/licensing rules, rate-limit handling, test matrix and a copy-ready backend prompt. **Do not implement any of it unless separately approved by the founder.**

## Copy-ready prompt for the next frontend coding agent

> Continue SkoolHub from the latest accepted complete Stage 36 ZIP. Read `AGENTS.md`, governance, AI Agent Implementation Guide, StudyHub MVP audit, Stage 35 auth handoff, Stage 36 frontend spec, Stage 36 handoff and the future backend guide. Founder direction: work on the frontend only; backend is paused. Preserve Stage 35 auth and all existing functionality. Do not add database tables, migrations, RLS, server functions/endpoints, provider secrets, private storage, cloud persistence or sync. Keep the VisualLearningGallery on the specified explanatory StudyHub surfaces. Search Wikimedia Commons with concise concept terms only; do not send original uploads, full transcripts, source bodies, notebook titles/filenames or full AI responses. Respect the licence allowlist (Public Domain, CC0, CC BY, CC BY-SA), show creator/licence/source attribution, validate exact HTTPS hosts and keep active/timed exam screens free of images that could reveal answers. Preserve lazy loading, the global serial queue, six-hour bounded cache and 429/503 handling. Add or update frontend tests, run available checks, inspect the final diff, package the complete cumulative codebase and report exactly what passed. The backend guide is documentation only; do not implement it.

## Next recommended MVP work

Stay on core StudyHub frontend readiness. Inspect user-facing onboarding, source-upload progress/errors, notebook empty states, responsive navigation, accessibility, save-failure recovery, quota/error messaging, and end-to-end journeys. Do not automatically return to advanced mastery/recovery feature expansion or begin backend implementation. Recommend one evidence-backed frontend MVP gap at a time.
