<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project architecture
- Keep `/` for locally validated access and `/home` for SchoolHub; group feature UI/data under `src/features/<feature>`, place related home-card demos together under `src/features/school-tools` with a focused TanStack leaf route per destination, and share one CBT flow so ExamHub and StudyHub remain consistent without a backend; this preserves clear navigation while keeping related demo logic reusable.

- Keep notebook source import and each Studio tool on dedicated leaf routes; the notebook workspace contains source selection, grounded chat and links to Studio tools so new outputs do not crowd the main view.
- Read public Marketplace data through isolated publishable server clients and RLS, and mutate seller-owned data through the authenticated browser client; this keeps shared links public without exposing owner drafts.
- Store product image paths rather than expiring image URLs, generating signed URLs on reads because public buckets may be blocked by workspace policy.

## Cross-agent implementation rules

For every future feature task, read `docs/AI_Agent_Implementation_Guide.md`, `docs/SkoolHub_Development_Governance.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md` when planning StudyHub work after Stage 34, and the latest stage handoff before editing. This project may be continued by Lovable AI, a VS Code coding agent or a human engineer. Use the latest full cumulative project as the sole source of truth, inspect before editing, preserve every unrelated route and workflow, run available tests and quality gates, and report exactly what was verified. Do not hand-edit Lovable-managed migrations or generated files, expose secrets, or claim deployment/build success without evidence. Android Stage 16/17 device and release validation is deferred, not cancelled.


## StudyHub MVP-first sequencing

The founder has directed that StudyHub work return to core MVP gaps rather than continuing advanced mastery/adaptive enhancements. Stage 35 implemented the first approved account-based slice: Supabase email/password authentication, `/home` and `/studyhub/*` route guards and authenticated StudyHub AI server functions. StudyHub data remains browser-local; no schema/RLS/private storage/cloud sync was implemented. The next task is to prepare a Lovable-ready core notebook/source/chat/note/Studio cloud-persistence and RLS design for founder review before any managed schema changes. Use `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md` and the latest handoff; separate launch blockers from post-MVP enhancements and preserve every feature.

## StudyHub frontend-only and visual-learning direction

The founder has asked that current work remain **frontend-only**; backend implementation is paused. Do not introduce database schema, migrations, RLS, backend functions/endpoints, storage, secrets, cloud persistence or sync unless separately approved. Preserve the existing Stage 35 auth behavior. The Stage 36 visual-learning gallery should appear on generated explanations and study materials, use concise concept-only Commons searches, show title/creator/licence/source attribution and reject unknown/restrictive licences. It must not expose private source documents or full AI responses to the image provider or reveal answers inside formal timed assessments. Read `docs/Stage36_StudyHub_Visual_Learning_Frontend.md` and the future-only `docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md` before modifying this subsystem.

## Stage 38 — source upload reliability (frontend-only)

Read `docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md` and `SkoolHub_Stage38_Engineer_Handoff.md` before editing Add Sources or Folder Intelligence. Keep upload sequential and per-file; keep previously saved sources after a later failure; verify the exact source record was read back before showing success or navigating; use stable source IDs for in-page retry; and recheck the 20-active-source cap before every source. Manual pending `File` objects are page-memory only and must be reselected after refresh/navigation; do not claim that manual upload resumes automatically. Preserve nested folder paths, Google Drive identities, the existing IndexedDB document-index schema/key/job behavior, parser, file-size and scan limits. Current founder direction remains frontend-only and MVP-first: do not add backend, Supabase/schema/migrations/RLS, cloud storage/sync, server functions, new providers/secrets, packages or Android functionality unless separately approved.


## Stage 39 — notebook save reliability and visual study exports
Notebook data remains local-browser-only. All `updateNotebook()` writes return a boolean; the store publishes observable save status so the notebook top bar can distinguish verified local saves from failures. Do not show success when a write returns false. Preserve generated content on screen if saving fails and provide an export/copy route before navigation. Stage 39 adds frontend-only CSV summary tables, self-contained HTML presentation slides, print/Save-as-PDF and Web Share/copy fallback for Studio outputs. Exports must be created locally in the browser and must not send private notebook content to an external export service. No backend, database, cloud persistence, sync, or migrations are part of this stage.

## Stage 40 — StudyHub Complete Learning Output Studio (frontend-only)
Read `docs/Stage40_StudyHub_Complete_Learning_Output_Studio.md` and `SkoolHub_Stage40_Engineer_Handoff.md` before changing learning exports. The Studio export surface has five views: editable export draft, structured table, source-structure flowchart, mind map and slide preview. CSV, SVG, self-contained HTML slide deck, browser print/PDF and native share/clipboard fallback are generated locally. Editing the export draft must never overwrite the original notebook output. Preserve explicit Markdown table columns. When a Markdown table is absent, label the output as a section/key-point outline, not a semantic comparison table. Only show source sequence where numbered/ordered list markers exist; diagram relationships must follow explicit source headings/nested lists and must not invent meaning. HTML/SVG must escape source content. The HTML slide deck is not `.pptx`. Stage 40 is frontend-only; no backend, schema, migrations, RLS, storage, sync, endpoints, secrets, package or Android changes.
