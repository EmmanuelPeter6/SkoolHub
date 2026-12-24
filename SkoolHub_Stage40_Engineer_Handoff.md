# SkoolHub Stage 40 — Engineer & AI-Agent Handoff
## Complete Learning Output & Export Studio (frontend-only)

### Source of truth
- Baseline: `SkoolHub_Main_Codebase_StudyHub_Notebook_Save_Reliability_and_Visual_Study_Exports_Stage39.zip`
- Stage 39 SHA-256: `b9118f42e9671a929a551dae98419fbca0b8a06388fb95de935a2338ef0f0f0b`
- Stage 40 cumulative archive: `SkoolHub_Main_Codebase_StudyHub_Complete_Learning_Output_Studio_Stage40.zip`
- Use the complete cumulative archive as the source of truth. Do not merge old archives manually.

### Founder direction
The founder requested continued frontend-only work. Backend is paused. Keep the project MVP-first. Do not add backend code, database schema, migrations, RLS, server endpoints/functions, private storage, cloud persistence, sync, provider credentials, packages or Android functionality. Preserve existing Supabase auth exactly as Stage 35 implemented it; do not confuse authentication with cloud notebook storage.

### What changed
The workspace follows the visual organisation of the founder's supplied examples: a handwritten structured outline and a colourful concept-classification slide. Keep strong labels, clear groupings and visible hierarchy; do not assume those example facts apply to other content.
The Stage 39 `StudySummaryExport` surface has been expanded into a five-view Learning Output Studio:
- Edit content: editable title and source text, local draft only.
- Study table: preserve explicit Markdown tables; otherwise produce a clearly labelled section/key-point outline.
- Flowchart: display explicit hierarchy; only label sequential steps as ordered when the source contains ordered list markers.
- Mind map: render explicit heading and nested-list structure.
- Slides: preview a point at a time with previous/next navigation.

Download/share options:
- CSV structured table with spreadsheet-formula prefix neutralisation.
- SVG relationship diagram.
- Self-contained HTML slide deck (not a native `.pptx`).
- Browser print / Save as PDF.
- Native Web Share of the selected CSV/SVG/HTML file when supported, with text/clipboard fallback.

All processing occurs client-side from content already present in the Studio page. HTML/SVG strings are escaped. Existing Stage 36 visual learning attribution rules remain unchanged.

### Files
Added:
- `src/features/studyhub/study-output-studio.ts`
- `src/features/studyhub/study-output-studio.test.ts`
- `docs/Stage40_StudyHub_Complete_Learning_Output_Studio.md`
- `SkoolHub_Stage40_Engineer_Handoff.md`

Modified:
- `src/features/studyhub/StudySummaryExport.tsx`
- `src/features/studyhub/notebook.css`
- `AGENTS.md`
- `README.md`
- `roadmap.md`

### Important behavior and boundaries
- The editor is a local export draft. It does not write back to the original saved Studio output/notebook.
- Existing Markdown tables retain their source-defined columns/rows. If there is no explicit table, the app builds a two-column section/key-point outline; do not label this as a verified semantic comparison.
- Diagram edges follow explicit heading/list nesting. Do not invent scientific or causal relationships.
- Ordered list numbering is required before calling a source a sequence.
- Existing generated mind-map, flashcard, quiz and audio-overview JSON formats are adapted for exports.
- Parser bounds: up to 80 points/table rows and 40 HTML slides.
- HTML presentation is a self-contained browser deck. It is not a `.pptx`; use print-to-PDF when a portable PDF is needed.
- No images are fetched by the export workspace. If source text includes licensed Stage 36 visuals, do not strip source/creator/licence attribution in any future export extension.
- Do not introduce teaching visuals into timed assessments.

### Preservation
Preserve all 443 Stage 39 files. Do not change Studio AI generation prompts, `updateNotebook()` persistence, source limits, auth middleware, AI server functions, local storage semantics, schema/migrations, `package.json`, `bun.lock`, Android source or CI workflows. No dependency was added.

### Verification performed / outstanding
Focused tests were authored at `src/features/studyhub/study-output-studio.test.ts` (8 Vitest cases). A dependency-free runtime harness passed 11/11 scenarios; focused strict TypeScript checking passed for the Stage 40 utility, test and UI modules using temporary declarations; a repository syntax scan found zero TS/TSX diagnostics across 270 files. The official Vitest runner was not available. This environment lacks `node_modules` and Bun, so official Vitest, full TypeScript project check, ESLint, Vite build and browser acceptance are outstanding. Do not claim them as passed without running them.

Required browser acceptance:
1. Edit title/text and verify all previews update.
2. Parse a Markdown table and verify all rows/headers survive CSV export.
3. Paste a structured handwritten-outline transcription and verify mind-map hierarchy.
4. Verify unordered bullets do not become a sequence flowchart.
5. Verify numbered steps are marked as ordered.
6. Try `<script>`, quotes, ampersands, commas and line breaks; verify HTML/SVG/CSV escaping and spreadsheet-formula prefix neutralisation.
7. Download/open the SVG and offline HTML slide deck.
8. Print to PDF, native-share on supported mobile browsers and clipboard fallback elsewhere.
9. Verify edits in the export workspace never mutate the saved Studio output.
10. Run Stage 39 local save-failure and Stage 38 source upload regressions.
11. Verify native file sharing of CSV/SVG/HTML where the browser supports `navigator.canShare({ files })`, and verify clipboard fallback.

### VS Code commands
Use the committed Bun lockfile and actual package scripts:
```bash
bun install --frozen-lockfile
bun run test -- src/features/studyhub/study-output-studio.test.ts
bun run typecheck
bun run lint
bun run test
bun run build
```
Do not upgrade dependencies as part of Stage 40.

### Lovable constraints
Do not hand-edit Lovable-managed migrations or generated files. This stage requires no AI Gateway or backend call. Do not claim deployment unless Lovable reports success and the deployed app is checked.

### Copy-ready implementation prompt
> Continue SkoolHub from the Stage 40 cumulative project. Read `AGENTS.md`, `docs/SkoolHub_Development_Governance.md`, `docs/AI_Agent_Implementation_Guide.md`, `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, `docs/Stage39_Notebook_Save_Reliability_and_Visual_Study_Exports.md`, `docs/Stage40_StudyHub_Complete_Learning_Output_Studio.md` and this handoff. Preserve all existing modules and keep the project frontend-only. Maintain the editable local export draft and five view types (edit, table, flowchart, mind map, slides). Do not invent comparison values, order or relationships unsupported by source structure. Keep HTML/SVG escaping, CSV quoting and formula-prefix neutralisation, offline HTML slides, print/PDF and share fallback. Do not update original notebook data from export edits. Do not add backend, schema, migrations, RLS, storage, endpoints, secrets, packages or Android work. Run the available tests and complete the browser acceptance list. Report exact changed files, checks actually run and remaining limitations, then package the entire cumulative project and update the handoff.
