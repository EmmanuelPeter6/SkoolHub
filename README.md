# Outside In Project Studio

/skill:migrate-external-project Source: code archive. Migrate the attached project into Lovable.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/15deec26-50b7-425a-86b7-e4eac26f0a82).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```


## Native Android application

The initial native Android host and screen-capture implementation is in [`android/`](android/). See [`android/README.md`](android/README.md) for origin configuration and device setup, and [`docs/SkoolHub_Stage12_Engineer_Handoff.md`](docs/SkoolHub_Stage12_Engineer_Handoff.md) for the full engineer checklist. The Android project has not yet been compiled or device-tested in the build environment; complete the handoff QA before distributing it.

## Stage 16 — Android release preparation

The repository now includes GitHub Actions quality gates and a local Android release preflight. See [`docs/Stage16_Android_Device_Validation_and_Release_Preparation.md`](docs/Stage16_Android_Device_Validation_and_Release_Preparation.md) and [`SkoolHub_Stage16_Engineer_Handoff.md`](SkoolHub_Stage16_Engineer_Handoff.md). The workflow and scripts prepare validation; they do not replace physical-device QA, production signing or Google Play review.

## Stage 18 — StudyHub long lectures

Lecture recording now uses recoverable audio segments saved in this browser's IndexedDB. See [`docs/Stage18_StudyHub_Long_Lecture_Recording_and_Resumable_Processing.md`](docs/Stage18_StudyHub_Long_Lecture_Recording_and_Resumable_Processing.md), [`SkoolHub_Stage18_Engineer_Handoff.md`](SkoolHub_Stage18_Engineer_Handoff.md) and [`docs/AI_Agent_Implementation_Guide.md`](docs/AI_Agent_Implementation_Guide.md). Segments are still transcribed through the existing server function with a 20 MB per-request limit; this does not add cloud audio storage or cross-device sync.

## Stage 19 — Lecture-to-Study Pack

StudyHub can create editable topic-based flashcards and transcript-grounded quizzes from the corrected lecture transcript. Quiz attempts feed Student Performance as a distinct lecture-learning activity, and recall uses the existing spaced-repetition engine without promoting generated content into official Past Question records. See [`docs/Stage19_StudyHub_Lecture_to_Study_Pack.md`](docs/Stage19_StudyHub_Lecture_to_Study_Pack.md) and [`SkoolHub_Stage19_Engineer_Handoff.md`](SkoolHub_Stage19_Engineer_Handoff.md). Interactive packs and review progress remain browser-local.


## Stage 20 — Cross-Lecture Topic Intelligence

StudyHub can compare saved lecture transcripts across notebooks on the same browser, group recurring concepts, consolidate source-grounded explanations and show single-lecture coverage signals. Each retained topic includes quotes checked against the exact lecture source. Topic maps are saved locally and can be exported as editable Markdown into a notebook. This is not a syllabus-completeness or student-mastery assessment and does not add cloud sync. See [`docs/Stage20_Cross_Lecture_Topic_Intelligence.md`](docs/Stage20_Cross_Lecture_Topic_Intelligence.md) and [`SkoolHub_Stage20_Engineer_Handoff.md`](SkoolHub_Stage20_Engineer_Handoff.md).

## Stage 21 — StudyHub Intelligent Revision Planner

StudyHub can now turn saved cross-lecture topic maps into a prioritised revision plan. It connects validated lecture excerpts to explicit topic-labelled graded results, saved review schedules, lecture-pack flashcards/quizzes and existing Past Question Library material. It deliberately does not infer topic scores from Micro-Quiz attempts whose topic labels are blank, and it does not call a single-lecture coverage signal a student weakness. Daily completion checkmarks and interactive planning remain browser-local; plans can be saved as editable Markdown notes. See [`docs/Stage21_StudyHub_Intelligent_Revision_Planner.md`](docs/Stage21_StudyHub_Intelligent_Revision_Planner.md), [`SkoolHub_Stage21_Engineer_Handoff.md`](SkoolHub_Stage21_Engineer_Handoff.md) and [`docs/AI_Agent_Implementation_Guide.md`](docs/AI_Agent_Implementation_Guide.md).


## Stage 22 — StudyHub Unified Review Session

StudyHub now offers one guided session across due confirmed Past Question Library items, lecture-pack flashcards, lecture-pack quizzes and completed Micro-Quiz checkpoints. It preserves the existing assessment and spaced-repetition stores, requires at least three explicitly topic-labelled graded responses with accuracy below 60% before calling a topic weak, and never infers topic labels from Micro-Quiz results. In the original Stage 22 implementation, session selections were transient; Stage 27 extends this workflow with a separate versioned browser-local resume checkpoint while saved attempts and schedules remain in their existing stores. See [`docs/Stage22_StudyHub_Unified_Review_Session.md`](docs/Stage22_StudyHub_Unified_Review_Session.md), [`SkoolHub_Stage22_Engineer_Handoff.md`](SkoolHub_Stage22_Engineer_Handoff.md) and [`docs/AI_Agent_Implementation_Guide.md`](docs/AI_Agent_Implementation_Guide.md).


## Latest StudyHub build
Stage 23 adds browser-local Learning Analytics & Goals. See `docs/Stage23_StudyHub_Learning_Analytics_and_Goals.md` and `SkoolHub_Stage23_Engineer_Handoff.md`.


## StudyHub Stage 24 — Weekly Progress Reports & Milestones
The notebook workspace includes local weekly reports comparing the current week with the two latest completed Monday–Sunday weeks, plus topic comparison signals and milestones derived from saved quiz attempts. Reports use explicit graded and topic-labelled records only. They do not measure reading time, lecture attendance or exam readiness. See `docs/Stage24_StudyHub_Weekly_Progress_Reports_and_Milestones.md`.

## Stage 25 — StudyHub Custom Revision Campaigns
Learners can create browser-local revision campaigns around an existing saved course or topic label, choose the notebook scope, set a graded-response target and deadline, and track matching saved assessments. Topic targets require explicit saved topic evidence; course targets require an exact response question-ID link to a saved Past Question record in the same notebook. Manual rubric grades count toward practice volume but are excluded from binary accuracy. Campaign reports can be saved as editable Markdown notes. Campaigns do not alter quiz history or schedules and are not cloud-synchronised. See [`docs/Stage25_StudyHub_Custom_Revision_Campaigns.md`](docs/Stage25_StudyHub_Custom_Revision_Campaigns.md) and [`SkoolHub_Stage25_Engineer_Handoff.md`](SkoolHub_Stage25_Engineer_Handoff.md).

## Stage 26 — Campaign-Aware Review Sessions

Learners can launch a Unified Review Session for a selected Stage 25 revision campaign. Topic and course items are matched only from explicit saved metadata within the campaign's captured notebooks; future-scheduled material is not pulled forward, and unlabelled Micro-Quiz items are not guessed into a campaign. Confirmed objective Past Questions can be graded in campaign mode using existing marking rules, while recall ratings and flashcards continue through the existing scheduler without falsely advancing the graded-response target. Campaign queues and session selections remain browser-local and transient. See [`docs/Stage26_StudyHub_Campaign_Aware_Review_Sessions.md`](docs/Stage26_StudyHub_Campaign_Aware_Review_Sessions.md) and [`SkoolHub_Stage26_Engineer_Handoff.md`](SkoolHub_Stage26_Engineer_Handoff.md).

## Stage 27 — StudyHub Resumable Unified Review Sessions

Unified Review Sessions can now be paused and resumed after refresh or leaving the notebook. A browser-local checkpoint keeps the exact session item IDs, cursor, campaign identity, current answer draft and pending save action. Resume revalidates sources and schedules before restoring; missing or no-longer-due material is not recreated. Attempt and recall retries reuse stable idempotency markers so interruption does not double-grade or double-schedule. Only one active checkpoint is supported per browser profile; no cloud sync is included. See [`docs/Stage27_StudyHub_Resumable_Unified_Review_Sessions.md`](docs/Stage27_StudyHub_Resumable_Unified_Review_Sessions.md) and [`SkoolHub_Stage27_Engineer_Handoff.md`](SkoolHub_Stage27_Engineer_Handoff.md).

## Stage 28 — StudyHub Review Session History & Insights

Unified Review Sessions now keep a browser-local history of session status and compact per-item outcomes. The history links to existing Student Performance attempts for graded accuracy, keeps recall ratings separate, and surfaces repeated topic/question difficulty only when it is supported across distinct sessions. It stores source references rather than duplicate prompts, answer keys or grades, retains up to 80 sessions and 6,000 item events, and can export an editable Markdown snapshot into the current notebook. Older question-level detail may be pruned while session totals remain. This is not cloud sync, an official audit ledger or a duplicate gradebook. See [`docs/Stage28_StudyHub_Review_Session_History_Insights.md`](docs/Stage28_StudyHub_Review_Session_History_Insights.md) and [`SkoolHub_Stage28_Engineer_Handoff.md`](SkoolHub_Stage28_Engineer_Handoff.md).


## Stage 29 — StudyHub Targeted Topic Revisit Sessions

Students can launch a focused revisit from repeated-difficulty topics or repeatedly missed source questions in Review History. Topic selection uses explicit saved Past Question labels and lecture-pack topic titles; exact-question selection uses the notebook/kind/question ID reference. Only currently due or never-scheduled eligible sources are offered, future schedules are not pulled forward, and unlabelled Micro-Quiz items are not assigned topics. Targeted Past Questions remain self-rated rather than inheriting campaign-only automatic marking. The target descriptor reuses the existing browser-local resume checkpoint and review-history records; no second gradebook, cloud sync, migration or Android feature is added. See [`docs/Stage29_StudyHub_Targeted_Topic_Revisit_Sessions.md`](docs/Stage29_StudyHub_Targeted_Topic_Revisit_Sessions.md) and [`SkoolHub_Stage29_Engineer_Handoff.md`](SkoolHub_Stage29_Engineer_Handoff.md).


## Stage 30 — StudyHub Intelligent Learning Recovery

StudyHub can respond to repeated topic difficulty with a different learning sequence: return to the original saved lecture-pack topic overview, study a simplified explanation, review worked examples when the source supports them, try easier self-study practice and then launch the existing targeted topic revisit. AI uses the existing server-side Lovable Gateway and only exact-label saved lecture-pack sources from the affected notebook scope. Each retained intervention must show an exact source quotation; unsupported examples/practice are omitted. Before/after progress uses existing binary graded records and is shown only with at least three responses in each period; it is not a causal claim. Pathways are browser-local and generated practice never changes grades or review schedules. See [`docs/Stage30_StudyHub_Intelligent_Learning_Recovery.md`](docs/Stage30_StudyHub_Intelligent_Learning_Recovery.md) and [`SkoolHub_Stage30_Engineer_Handoff.md`](SkoolHub_Stage30_Engineer_Handoff.md).

## Stage 31 — StudyHub Learning Recovery Feedback & Personalisation

Learners can rate each available recovery intervention as Helpful, Somewhat or Not yet. StudyHub remembers the latest rating per pathway/intervention in a separate browser-local store and highlights a preferred starting approach only after repeated feedback across distinct pathways. Existing binary topic-grade results are presented as a separate observational signal; when repeated post-rating outcomes conflict with the preference, StudyHub avoids automatically prioritising that approach. Feedback is never counted as a grade and does not change the Stage 30 pathway, Student Performance or review schedules. See [`docs/Stage31_StudyHub_Learning_Recovery_Feedback_and_Personalisation.md`](docs/Stage31_StudyHub_Learning_Recovery_Feedback_and_Personalisation.md) and [`SkoolHub_Stage31_Engineer_Handoff.md`](SkoolHub_Stage31_Engineer_Handoff.md).

## Stage 32 — StudyHub Adaptive Teaching Engine

StudyHub now adapts the order of recovery interventions using existing binary topic-performance evidence and the separately recorded Stage 31 learning preference. Saved lecture sources may support Foundation, Developing and Challenge practice tiers; the system selects a recommended tier only after at least three graded topic responses, and falls back only to tiers that were actually generated and passed exact-source quotation validation. Legacy Stage 30 `easierPractice` remains the Foundation tier and older paths without additional tiers remain valid. The sequence is advisory, every available intervention remains accessible, and generated practice never becomes an official assessment or changes grades/review schedules. The accuracy bands are teaching heuristics, not mastery certification or calibrated difficulty. See [`docs/Stage32_StudyHub_Adaptive_Teaching_Engine.md`](docs/Stage32_StudyHub_Adaptive_Teaching_Engine.md) and [`SkoolHub_Stage32_Engineer_Handoff.md`](SkoolHub_Stage32_Engineer_Handoff.md).

## Stage 33 — StudyHub Learning Mastery & Readiness Assessment

Each active Intelligent Learning Recovery pathway can now launch a source-grounded assessment across recall, interpretation and application. Its AI-generated multiple-choice attempt is saved through the existing Student Performance store with explicit topic and dimension evidence; a separate browser-local store keeps confidence ratings and links only. Demonstrated readiness requires at least six binary responses, at least two in every dimension, 50% in each dimension and 80% overall. Confidence is not graded, and the result never blocks a learner from continuing or choosing another tier. AI answer keys are not human-validated; exact quotations verify provenance, not semantic correctness. The assessment is not an official Past Question paper. Active drafts are not resumable and the feature is not cloud-synchronised. See [`docs/Stage33_StudyHub_Learning_Mastery_Readiness_Assessment.md`](docs/Stage33_StudyHub_Learning_Mastery_Readiness_Assessment.md) and [`SkoolHub_Stage33_Engineer_Handoff.md`](SkoolHub_Stage33_Engineer_Handoff.md).


## Stage 34 — StudyHub Mastery Assessment Quality & Correction

Learners can report ambiguous, incorrectly keyed or unsupported AI-generated mastery questions. Valid reports exclude the disputed response from that pathway's readiness calculation without editing the original Student Performance attempt. When the same exact lecture source remains available, the learner can submit a source-grounded replacement in the same cognitive dimension as a separate idempotent `learning_mastery` attempt. Reports and metadata remain browser-local; there is no human moderation queue, cloud sync or migration. AI-generated replacement answer keys remain unverified. See [`docs/Stage34_StudyHub_Mastery_Assessment_Quality_and_Correction.md`](docs/Stage34_StudyHub_Mastery_Assessment_Quality_and_Correction.md) and [`SkoolHub_Stage34_Engineer_Handoff.md`](SkoolHub_Stage34_Engineer_Handoff.md).

## StudyHub MVP focus

The founder has directed that, after the Stage 34 work already in hand, planning returns to the main StudyHub MVP journeys rather than continuing to expand the advanced recovery/personalisation branch. The next planning task is an evidence-based audit of the existing notebook, source ingestion, lecture, AI/provider, core learning, Past Question, persistence and first-use journeys. It must identify actual gaps before another feature is proposed. See [`docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`](docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md).


## StudyHub MVP — Stage 35 Authentication & Protected Access

The main sign-in screen now uses Supabase email/password sign-up/sign-in, email confirmation guidance and password reset. `/home` and `/studyhub/*` require a verified Supabase user, the home profile/sign-out use the current account, and every StudyHub AI server function checks the bearer token with existing Supabase auth middleware. Configure email/password Auth, confirmation delivery and production/preview redirect URLs in Supabase before live use. **StudyHub notebooks, sources, chats, notes, Studio outputs and learning history are still browser-local; Stage 35 does not add cloud sync or account-owned storage.** Database schema/RLS/private storage and local-data import remain the next reviewed MVP slices. See [`docs/Stage35_StudyHub_Authentication_and_Protected_Access.md`](docs/Stage35_StudyHub_Authentication_and_Protected_Access.md) and [`SkoolHub_Stage35_Engineer_Handoff.md`](SkoolHub_Stage35_Engineer_Handoff.md).

## Stage 36 — StudyHub Visual Learning (frontend only)

Generated StudyHub explanations and study materials can now include relevant web visuals from Wikimedia Commons. The frontend extracts short concept terms, loads a small number of results lazily, and shows creator/licence/source attribution; only supported Public Domain, CC0, CC BY and CC BY-SA assets are embedded automatically. Source documents and full AI responses are not sent to the image provider. The feature remains browser-only and does not add backend functions, migrations, storage or cloud sync. See [`docs/Stage36_StudyHub_Visual_Learning_Frontend.md`](docs/Stage36_StudyHub_Visual_Learning_Frontend.md), [`docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md`](docs/StudyHub_Backend_Implementation_Guide_For_Visual_Learning.md) and [`SkoolHub_Stage36_Engineer_Handoff.md`](SkoolHub_Stage36_Engineer_Handoff.md).

## Latest StudyHub frontend MVP work — Stage 37

StudyHub now includes a guided three-step first-use notebook flow: create a notebook, add readable study material and start learning. Progress is derived from existing local notebook records, first-notebook creation is verified before navigation, and the interface clearly states that notebooks remain browser-local rather than account-synced. No backend or database work was added. See `docs/Stage37_StudyHub_Guided_First_Use_Onboarding.md` and `SkoolHub_Stage37_Engineer_Handoff.md`.

## Stage 38 — StudyHub Source Upload Progress & Failure Recovery (frontend-only)

The Add Sources file picker now processes files one at a time and shows each file's queued, reading, saving, saved, failed, skipped or paused state. Successful sources remain saved when another file fails. The learner can retry failed reads, retry only the local save when extraction already succeeded, or free an active source slot and retry capacity-limited files. Folder Intelligence/Drive import reports each file's scan/import status and retries failed subsets while preserving successful/indexed documents and nested paths. The existing 20-active-source limit, folder limits, parsers and IndexedDB document index are unchanged. Notebook writes are read-back verified before upload success/navigation. Pending manual `File` objects remain in page memory only and must be reselected after refresh/navigation; folder resume continues to rely on the existing IndexedDB job and reselecting the same folder. This is frontend-only: there is no backend, cloud sync or migration. See [`docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md`](docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md) and [`SkoolHub_Stage38_Engineer_Handoff.md`](SkoolHub_Stage38_Engineer_Handoff.md).

### Stage 38 MVP reliability update

Stage 38 closes the first source-ingestion reliability slice. Ordinary file imports now show per-file progress, preserve successful items after partial failure, support in-page retry and stop at safe file boundaries. Folder/Drive import shows per-document scan/import results and retries failed subsets while preserving indexed successes and relative paths. Notebook local writes are read-back verified before source upload reports success. Pending manual files are not persisted across refresh; the learner must reselect them. This remains frontend-only and does not create cloud storage. The next core MVP gap is save-failure feedback for the other notebook mutations (notes, chat, Studio outputs and lecture-related saves), followed by full browser/device and official build verification.

### StudyHub Learning Output Studio — Stage 40
StudyHub Studio outputs can now be edited in a local export workspace and previewed as structured tables, source-grounded flowcharts, mind maps and presentation slides. Learners can download CSV, SVG and self-contained offline HTML slides, print/save as PDF and use the native share or clipboard fallback. Existing explicit Markdown tables are preserved; otherwise StudyHub creates a clearly labelled section/key-point outline. Diagrams reflect source headings and nested lists rather than inferred relationships. Editing the export draft does not overwrite the original notebook output. This remains frontend-only; no cloud storage, sync or backend changes were added. See `docs/Stage40_StudyHub_Complete_Learning_Output_Studio.md` and `SkoolHub_Stage40_Engineer_Handoff.md`.
