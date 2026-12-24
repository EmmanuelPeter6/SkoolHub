# SchoolHub frontend roadmap

- [x] Replace the root placeholder with responsive sign-in/sign-up and a looping feature showcase.
- [x] Build the responsive dashboard with working search, navigation, overlays, cards, parallax testimonials, and dynamic footer year.
- [x] Add route metadata and a route test for both pages.
- [x] Verify the signup-to-home flow and key interactions on mobile and desktop; review preview diagnostics.
- [x] Commit the completed changes.
- [x] Review the uploaded ExamHub references and apply their clean, light, blue-led direction.
- [x] Fix strict TypeScript index-signature access in the saved-question parser.
- [x] Add SchoolHub entry points and dedicated ExamHub flows, including All Exams, JAMB, mock exams, question practice, saved questions, challenges, and Create & Share.
- [x] Build the StudyHub workspace with Learning Inputs, the Learning Room, Output Studio, and evidence-based demo recommendations.
- [x] Add reusable CBT behavior, route metadata, and tests for the new destinations.
- [x] Verify the main StudyHub and ExamHub flows across mobile and desktop, review diagnostics, and commit the finished work.
- [x] Build the frontend-only Marketplace Skills page, connect its home tile and search, and add local browse, contact, and offer flows.
- [x] Verify Marketplace search, filters, listing details, offer validation, mobile/desktop layouts, tests, and preview diagnostics; then commit.
- [x] Build the ten remaining SchoolHub feature-card destinations: Virtual Lab, Videos, Personal Tutor, Live Class, Confident Speaker, Connect, Inspiration, News, Scholarships, and Games.
- [ ] Verify their navigation, interactions, metadata and layouts across mobile and desktop.

## First three features refresh
- [x] Finish minimal ExamHub exam selection and verify subject-to-results flow.
- [x] Finish notebook-based StudyHub, separate source/tool pages and verify source-grounded AI.
- [x] Build campus Marketplace, seller dashboard, public product/store links and verify shared listings.
- [ ] Verify three-column mobile home cards and inspiration quotes, run tests and save changes.

- [ ] Match Jetmav pixel-for-pixel after the user supplies its actual reference screens.

## JAMB preparation refinement
- [x] Route the JAMB entry point to the dedicated JAMB Preparation landing page.
- [x] Make the JAMB mock subject combination controlled, compulsory-English-aware, and limited to four supported sample subjects.
- [x] Filter JAMB question practice by the selected subject and optional topic; avoid presenting illustrative samples as historical year papers.
- [x] Replace fabricated JAMB progress figures with metrics calculated from completed local mock and practice attempts.
- [ ] Install project dependencies and run the complete TypeScript, lint, Vitest, and production-build checks.


## Question Vault refinement
- [x] Upgrade saved-question records with review counters, correct/incorrect history, and manual mastery status while preserving existing browser data.
- [x] Add default and user-created collections, duplicate-name validation, moving questions, and safe deletion back to Unsorted.
- [x] Add saved/bookmarked/needs-review/mastered views, full-text search, filters, sorting, and collection counts.
- [x] Add filtered saved-question CBT practice and record completed answers against saved-question review history.
- [x] Add storage-focused tests for legacy records, collections, bookmarking, deletion, review tracking, and malformed data.
- [ ] Install dependencies and run the full Vitest suite, lint, TypeScript type-check, and production build.

## Exam History refinement
- [x] Unify general examination attempts, AI mock exams, JAMB mock/practice, Question Vault practice, and Challenge Arena results in one ExamHub history view.
- [x] Preserve readable legacy history records and merge older JAMB progress records without duplicating IDs.
- [x] Capture elapsed time and question-level answer snapshots for new CBT attempts.
- [x] Add history summary metrics, search, attempt-type filters, chronological sorting, and expandable answer/explanation review.
- [x] Add focused history storage tests for new records, duplicate prevention, legacy JAMB records, malformed data, and duration formatting.
- [ ] Install dependencies and run the complete Vitest suite, lint, TypeScript type-check, and production build.

## Exam Analytics refinement
- [x] Add a unified analytics view using completed ExamHub history across general exams, JAMB, AI mock, Question Vault practice, and Challenge Arena.
- [x] Calculate weighted overall accuracy, weekly activity, study streak, average recorded session time, and recent performance trend from actual saved attempts.
- [x] Derive subject and topic breakdowns only from question-level answer snapshots; exclude old aggregate-only records from those breakdowns.
- [x] Add revision priorities with minimum sample thresholds and transparent explanations about data coverage.
- [x] Add the Exam Analytics route, ExamHub navigation links, and focused analytics calculation tests.
- [ ] Install dependencies and run the complete Vitest suite, lint, TypeScript type-check, and production build.



## ExamHub comprehensive frontend audit — 18 December 2026
- [x] Restore the intended ExamHub landing page and four primary destinations: Create & Share, Take an Exam, Practice Exam, and Challenge Arena.
- [x] Keep JAMB as a separate preparation destination while preserving the nine non-JAMB All Exams categories.
- [x] Fix general practice so exam category, subject, and topic determine the sample question set; prevent empty practice sessions.
- [x] Remove unsupported historical-year presentation from sample-only exam selection.
- [x] Ensure Challenge Arena question snapshots carry the selected subject into History and Analytics.
- [x] Confirm CBT save/bookmark feedback against actual browser-storage results and improve answer review.
- [x] Make JAMB-specific progress and unified history writes independent.
- [x] Separate unanswered from incorrect analytics counts and weight History's overall accuracy by question count.
- [x] Freeze the selected Question Vault question set for the duration of a revision CBT.
- [x] Audit 75 literal internal links against 40 declared routes; no unmatched destinations found.
- [x] Add focused bank-selection and navigation tests.
- [ ] Install dependencies and run the complete Vitest suite, ESLint, TypeScript semantic type-check, and production build.
- [ ] Implement real Create & Share question persistence, import/generation, publication, access codes, and participant results.
- [ ] Connect a verified question bank, account-based storage, live Challenge Arena services, and real AI/file processing.


## Create & Share frontend build — 18 December 2026
- [x] Replace the placeholder question counter with a real question editor for multiple-choice, true/false, short-answer, and essay items.
- [x] Add question validation, editing, deletion, reordering, per-question points, subject/topic tags, answer keys, and explanations/marking guides.
- [x] Add CSV and JSON question imports with quoted-CSV parsing, row-level validation feedback, a 5 MB file limit, and a 500-question import cap.
- [x] Add a downloadable CSV import template.
- [x] Persist drafts and published examinations in a versioned browser-storage collection with malformed-record filtering and storage-failure handling.
- [x] Add examination settings for duration, attempts, access mode, question/option shuffling, sequential navigation, templates, and answer release.
- [x] Add a student-facing preview that supports all four question formats and hides answer keys.
- [x] Publish local examinations with unique invitation codes; add code lookup, share-text copying, and examination management.
- [x] Add edit, archive, delete, preview, search, status filters, and use-template actions.
- [x] Add focused tests for persistence, code lookup, status management, CSV/JSON parsing, question types, and malformed imports.
- [ ] Install dependencies and run the complete Vitest suite, ESLint, application TypeScript check, and production build.
- [ ] Build the backend API, account ownership, cross-device participant joining, secure access enforcement, attempt limits, submissions, answer release, and results management.

## Create & Share participant workflow — 18 December 2026
- [x] Add participant identity entry and invitation-code join flow for locally published examinations.
- [x] Start, resume and persist timed participant attempts with per-question answer autosave and optional sequential navigation.
- [x] Apply examination question and option shuffling to a saved attempt snapshot.
- [x] Submit attempts, auto-mark multiple-choice/true-false/short-answer questions, and keep essay points provisional until manual review.
- [x] Add creator-controlled participant score visibility and answer-release settings to examination configuration.
- [x] Add participant submission results and a creator submissions dashboard with per-attempt answer review and manual essay grading.
- [x] Enforce configured attempt limits per participant email in the current browser profile and report local storage limitations.
- [x] Add participant attempt storage and focused tests for start/resume, answer persistence, scoring, essay grading, attempt limits, and malformed storage.
- [x] Integrate submitted Create & Share attempts into unified Exam History with question-type-aware answer records, stable upsert IDs, answer-release and result-visibility safeguards, and essay re-grading updates.
- [ ] Install dependencies and run full Vitest, ESLint, application TypeScript check, browser testing, and production build.
- [ ] Replace browser-local codes and attempts with authenticated server-side exams, participant identity, access policies, secure answer keys, timing, grading, and cross-device results.


## Create & Share → Exam History and Analytics integration — 18 December 2026
- [x] Sync submitted participant attempts into unified Exam History; skip in-progress attempts.
- [x] Use stable history IDs so re-syncing and essay re-grading update an existing record instead of duplicating it.
- [x] Preserve all four question types, subject/topic tags, elapsed time, and earned/possible marks.
- [x] Exclude pending essay attempts from final score analytics until manual marking is complete.
- [x] Honour creator-only result visibility and withhold expected answers/explanations until allowed.
- [x] Include Create & Share scores in weighted overall, subject, topic, mode and trend analytics when results are finalised.
- [x] Sync prior submitted local attempts when the History or Analytics page opens.
- [x] Treat imported legacy JAMB aggregate records as completed score records for overall analytics.
- [x] Add focused integration tests and document local-preview security boundaries.
- [ ] Install dependencies and run the complete Vitest suite, ESLint, full application TypeScript check, browser tests, and production build.
- [ ] Replace local storage with authenticated server-side identity, storage, result permissions, secure answer-release logic and cross-device synchronisation.

## Create & Share end-to-end frontend verification — 18 December 2026
- [x] Add an integrated publish → invitation-code lookup → participant attempt → submission → creator review → Exam History → Analytics test.
- [x] Verify all four question types, objective marking, provisional essay scoring, manual essay grading, and stable History updates.
- [x] Verify creator-only results remain withheld from participant History and score Analytics.
- [x] Explicitly test and document that a second browser profile cannot retrieve a locally published examination because browser storage is isolated.
- [x] Record production security and cross-profile blockers in `CREATE_SHARE_END_TO_END_TEST_REPORT.md`.
- [x] Run 26 direct runtime assertions, strict TypeScript checks for core integration modules, and whole-project TS/TSX syntax parsing.
- [ ] Install project dependencies and run full Vitest, ESLint, full application type-check, real browser E2E, and Vite production build.
- [ ] Implement authenticated backend storage and server-enforced exam/participant workflow before claiming cross-device or production readiness.


## ExamHub four-card frontend regression audit — 19 December 2026
- [x] Verify the four primary cards and preserve the earlier `/examhub/all-exams` directory URL as a compatibility alias.
- [x] Verify all ten practice exam configurations, both CBT modes, JAMB Progress merging, and the History / Analytics data paths.
- [x] Verify local Create & Share and Take an Exam flows, invitation-code eligibility, participant attempts, result visibility, and essay-grading history updates.
- [x] Verify Challenge Arena local creation, joining, result recording, leaderboard data, and History / Analytics integration.
- [x] Fix Analytics so older completed history items without a status field continue contributing to score and trend metrics.
- [x] Correct the four-card desktop grid to avoid an orphaned fourth card.
- [x] Run 71 focused ExamHub tests through an isolated local harness, strict core/test TypeScript compilation with local dependency declarations, TS/TSX syntax parsing, route registry checks, static link checks, and CSS parsing.
- [ ] Install project dependencies and run official Vitest, ESLint, full application TypeScript check, production build, and real browser tests.
- [ ] Replace local preview storage and client-side enforcement with authenticated backend services and secure server-side exam workflows.

## StudyHub Micro-Quiz Performance and Adaptive Revision — Stage 9
- [x] Save submitted micro-quiz checkpoints to the existing Student Performance attempt store with explicit source provenance.
- [x] Backfill completed Stage 8 sessions and use stable IDs/source keys to prevent duplicate performance attempts and review events.
- [x] Feed correct/incorrect outcomes into a separate micro-quiz spaced-repetition schedule.
- [x] Add due micro-quiz review cards with answer/evidence reveal and Again / Hard / Good / Easy ratings.
- [x] Keep AI-generated micro-quiz items separate from official Past Question Library records and human-confirmed answer keys.
- [x] Clean up micro-quiz schedules when sessions are deleted or evicted.
- [ ] Install dependencies and run official Vitest, full TypeScript checking, ESLint, production build and browser/device acceptance tests.
- [ ] Implement authenticated cloud persistence and cross-device reconciliation in a separately scoped backend stage.


## StudyHub Native Android Screen Capture — Stage 12
- [x] Add a dedicated Android Studio app project beside the React/TanStack web application.
- [x] Configure a build-time exact HTTPS origin and a WebView host for the existing `/studyhub` route.
- [x] Add an origin-allowlisted AndroidX WebMessageListener bridge; reject non-main-frame and non-trusted-origin messages.
- [x] Add the Android MediaProjection foreground service with visible Capture now and Stop notification actions.
- [x] Add one-shot capture, downscaling, JPEG size limits, app-private cache, binary bridge transfer and explicit import acknowledgement.
- [x] Integrate native session controls and import status into the StudyHub Screen Study Companion while retaining browser screenshot fallback.
- [x] Document Android consent, foreground service, privacy boundaries, setup and physical-device QA requirements.
- [ ] Build and test the Android app in Android Studio on physical Android 13, 14, 15 and newer supported devices.
- [ ] Verify authentication/session behavior in the WebView, actual multimodal AI submission and OEM notification/battery behavior.
- [ ] Consider a floating AI chat overlay as a separate feature only after UX, security and Android policy review.


## StudyHub Native Android Screen Study Integration — Stage 12
- [x] Add a standalone Android/Kotlin WebView host for the existing StudyHub route.
- [x] Add exact HTTPS origin validation and an AndroidX WebMessageListener allowlisted to the trusted origin and main frame.
- [x] Add MediaProjection consent flow, mediaProjection foreground service, persistent notification capture/stop controls and safe session cleanup.
- [x] Add one-shot still-frame capture, downscaled JPEG encoding, one-frame app-private cache, binary ArrayBuffer transfer and import acknowledgement.
- [x] Connect native capture controls to the existing Screen Study Companion while preserving browser share and screenshot-upload fallbacks.
- [x] Add Stage 12 technical specification and engineer handoff with Android setup, privacy boundaries and device QA.
- [x] Correct duplicate permission-flow starts, stale session preference reconciliation, channel-specific notification settings and ByteBuffer offset handling.
- [ ] Generate and verify official Gradle wrapper scripts/JAR using a trusted Gradle 9.6.0 installation.
- [ ] Compile the Android project with Android SDK 37 and resolve all Android/Kotlin compile warnings and errors.
- [ ] Run official Vitest, ESLint and full frontend production build after installing the project dependencies.
- [ ] Perform physical-device testing across Android API levels, OEMs, secure-window behavior, resize callbacks and notification permission cases.
- [ ] Verify WebView authentication, real multimodal AI gateway submission, provider retention and Play Console declarations before release.


## StudyHub Floating Android Study Companion — Stage 13
- [x] Add an opt-in draggable Android overlay bubble and compact native panel above other apps.
- [x] Add app-specific Display over other apps permission flow and explicit start/stop controls.
- [x] Declare the Android 14+ `specialUse` foreground service type and manifest subtype for the optional persistent overlay service.
- [x] Reuse the existing MediaProjection service for one-shot capture; hide the overlay while the screenshot is captured.
- [x] Preserve typed questions across capture and send a bounded question payload back to the existing StudyHub WebView.
- [x] Import the captured image and prefill the prompt in the existing Screen Study Companion without calling AI until the learner submits.
- [x] Add status/permission parsing, React controls, technical specification and engineer QA checklist.
- [x] Stop the floating foreground service and remove its notification when the Activity resumes after overlay permission is revoked.
- [ ] Compile Android with the configured SDK/Gradle/JDK and generate/verify the official Gradle wrapper.
- [ ] Test overlay, keyboard, drag bounds, permission revocation, notification behavior and Activity handoff on Android 13–latest physical devices and multiple OEMs.
- [ ] Review Google Play special-use foreground-service eligibility/declaration and privacy disclosure; approval is not guaranteed.
- [ ] Run official frontend Vitest, ESLint, full TypeScript checks, production build and browser/device acceptance tests.
- [x] Stage 14 extends the native overlay with a returned AI answer and same-frame follow-up workflow through StudyHub’s authenticated AI path.

## StudyHub Full Floating AI Android Companion — Stage 14
- [x] Extend the Stage 13 floating overlay from capture/question handoff to a native floating answer and follow-up panel.
- [x] Route user-submitted floating questions through the existing signed-in StudyHub WebView and server-side `askStudyAboutScreen` function; keep provider credentials off Android.
- [x] Add exact capture-timestamp matching, same-frame follow-up history, new-frame history reset, bounded prompts/answers, request IDs, loading/error feedback and client/native timeout recovery.
- [x] Add a WebView listener-ready handshake for Stage 13 and Stage 14 message queues, signature-protected in-app broadcast permission for Android versions before API 33, explicit frame clearing, request-ID-bound cancellation and late-result rejection.
- [x] Keep the native one-frame cache available for follow-ups until replaced or explicitly cleared; propagate floating cache clear to the web component.
- [ ] Install dependencies and run the complete frontend Vitest suite, strict TypeScript, ESLint, production build and browser E2E.
- [ ] Generate and verify the Gradle wrapper in a trusted Android build environment; run Android Gradle assemble/test/lint and compile all Kotlin sources.
- [ ] Complete physical-device QA for in-overlay AI answer, follow-ups, timeout/error paths, frame clear, Activity recreation, permission denial and OEM background handling.
- [ ] Complete Google Play `specialUse` service review, privacy disclosure, security review and release sign-off.

## StudyHub Android End-to-End Reliability — Stage 15
- [x] Use the uploaded Stage 14 cumulative codebase as the authoritative baseline; preserve all existing project files.
- [x] Add a version-negotiated, request-correlated `SHB1` binary envelope so screenshot ArrayBuffers can be matched to their request IDs.
- [x] Preserve backward compatibility: Stage 14 web clients that do not negotiate v1 continue receiving raw JPEGs from the new Android host; Stage 15 web clients also accept Stage 14 raw-JPEG responses.
- [x] Add one-at-a-time screenshot-transfer gating for the legacy raw-binary path; reject overlapping requests instead of risking cross-wiring.
- [x] Add an atomic timestamp-and-file snapshot read and pass the expected `capturedAt` from both manual import and floating AI handoff.
- [x] Return a clear retry error when the latest frame timestamp changes before transfer.
- [x] Add frontend regression tests and Android local JVM tests for the transfer envelope and failure cases.
- [x] Document the protocol, compatibility matrix, timestamp invariant and device acceptance checklist.
- [ ] Run the official Vitest suite, full TypeScript project check, ESLint, Vite production build and browser E2E in an environment with the committed dependencies installed.
- [ ] Generate and verify Gradle wrapper scripts/JAR using a trusted Gradle 9.6.0 installation; run `:app:test`, `:app:assembleDebug` and `:app:lint` with JDK 17 and Android SDK 37.
- [ ] Execute end-to-end physical-device scenarios on Android 13, 14, 15 and the newest supported API across Pixel, Samsung and Xiaomi/Redmi devices.
- [ ] Verify projection stop/revocation, process recreation, screen resize, WebView reload, slow/failed network, session expiry, AI timeout/cancellation, overlay keyboard/IME and Play policy/security sign-off.

## Android Device Validation & APK Release Preparation — Stage 16 — 23 December 2026
- [x] Add GitHub Actions web quality gates for lockfile-frozen install, Vitest, ESLint, full TypeScript checking and production build.
- [x] Add Android CI build gates for Android local JVM tests, lint, debug APK compilation and unsigned release APK compilation using JDK 17, AGP 9.4.0, Gradle 9.6.0, SDK Platform 37 and Build Tools 37.0.0.
- [x] Add `typecheck` package script using `tsc --noEmit`.
- [x] Add local Android preflight script that checks toolchain, SDK packages and rejects placeholder/non-HTTPS WebView origins before building.
- [x] Document the CI-only origin, unsigned APK boundary, secure production signing requirements and device-test evidence requirements.
- [x] Add physical-device validation matrix for Android API 33–37 and Pixel, Samsung, Xiaomi/Redmi families.
- [ ] Run the GitHub Actions workflow and fix all official frontend/Android test, lint, type-check and build failures.
- [ ] Run the local preflight with the real staging/production origin; generate and verify Android APK outputs.
- [ ] Complete physical-device tests for MediaProjection, overlays, notification controls, WebView transfer correlation, stale-frame protection, AI requests, lifecycle and file uploads.
- [ ] Configure protected production signing, complete privacy/security and Google Play `specialUse` review, and approve release evidence.

## Android Device Validation & Release Gates — Stage 17 — 23 December 2026
- [x] Add merged-APK manifest audit tooling using Android SDK `apkanalyzer`.
- [x] Enforce expected application ID and SDK levels, required permissions, no unapproved sensitive permissions, disabled backup/cleartext, exported-component constraints and foreground-service declarations.
- [x] Add privacy-conscious ADB device/install evidence collector with a human-completed acceptance checklist.
- [x] Add dependency-free Python regression tests for valid/invalid APK manifest fixtures, ADB device parsing and package metadata parsing.
- [x] Extend Android CI to audit debug and unsigned release APKs and retain APK/audit/test/lint artifacts.
- [x] Extend local Android preflight to run validator tests and audit both generated APKs.
- [ ] Run GitHub Actions and the local preflight using the pinned Android toolchain and verify real APK audit results.
- [ ] Complete physical-device acceptance on Pixel, Samsung and Xiaomi/Redmi devices, capture evidence and fix/retest actual defects.
- [ ] Complete privacy/security and Play special-use foreground-service review, configure protected production signing, and obtain release sign-off.

## StudyHub Long-Lecture Recording & Resumable Processing — Stage 18 — 23 December 2026
- [x] Replace the single-file recording path with independent five-minute MediaRecorder segments and a 20 MB per-segment size guard.
- [x] Persist completed recording/upload segments and their transcription state in browser IndexedDB.
- [x] Support multi-file audio upload with ordered segment metadata.
- [x] Transcribe segments sequentially, store per-segment transcripts, combine successful transcripts in source order, and retry failed/interrupted segments without retranscribing completed segments.
- [x] Add saved-session recovery, delete controls and explicit browser-local storage/interruption notices.
- [x] Preserve editable transcript, intelligent notes, validated lecture insights and notebook save workflow.
- [x] Add focused segment ordering, retry selection, progress and per-file size-boundary regression tests.
- [ ] Install dependencies and run the official Vitest suite, ESLint, complete TypeScript check and Vite production build.
- [ ] Perform browser acceptance tests for five-minute rotation, size rotation, permission denial, stop/pause/resume, refresh recovery, quota failure and real sequential transcription.
- [ ] Scope authenticated cloud persistence, finer-grained in-progress capture recovery and native Android long-lecture recording separately if desired.

## StudyHub Lecture-to-Study Pack — Stage 19 — 23 December 2026
- [x] Add a Lecture-to-Study Pack panel after the corrected lecture transcript.
- [x] Generate editable topic groups, flashcards and four-option quizzes through the existing Lovable AI Gateway/server function.
- [x] Validate every generated flashcard/question against an exact quote from its transcript chunk; reject unsupported output and report partial chunk failures.
- [x] Save and reopen packs in browser-local storage, detect transcript changes, and export a Markdown snapshot as an editable notebook note.
- [x] Connect submitted quizzes to Student Performance with a `lecture_study_pack` origin while keeping them outside the official Past Question Library and answer-key confirmation workflow.
- [x] Connect flashcard and quiz outcomes to the existing Again/Hard/Good/Easy spaced-repetition engine with provenance and idempotent quiz schedule writes.
- [ ] Install dependencies and run the official Vitest suite, ESLint, complete TypeScript check and Vite production build.
- [ ] Run browser acceptance tests for AI generation, evidence filtering, editing, local persistence, quiz submission, Student Performance refresh and spaced-review recovery.
- [ ] Scope authenticated cloud sync, a unified all-source due-review queue and optional export/import/backup separately.


## StudyHub Cross-Lecture Topic Intelligence — Stage 20 — 24 December 2026
- [x] Add a notebook Topic Map panel that can select two to eight saved lecture transcripts across the browser's notebooks.
- [x] Add AI-assisted topic grouping and synthesis through the existing server-side StudyHub model fallback / Lovable AI Gateway path.
- [x] Validate every returned evidence quote against the exact source ID and the transcript text supplied for that source.
- [x] Derive recurring versus single-source coverage from distinct validated source references, not model assertions.
- [x] Show source-specific contributions, comparisons where supported, exact lecture excerpts, and links to the notebook that owns each source.
- [x] Save maps locally and export a Markdown snapshot into the currently open notebook.
- [x] Add focused tests for source collection, fingerprints, evidence rejection, coverage derivation, local persistence and Markdown export.
- [ ] Install dependencies and run the complete Vitest suite, ESLint, full TypeScript check and Vite production build.
- [ ] Perform browser acceptance tests with at least two notebooks, overlapping concepts, single-source topics, inaccurate model citations, source edits, storage quota errors and Markdown export.
- [ ] Consider cross-device sync, direct source-panel deep links and global cross-notebook revision scheduling as separate future stages.

## StudyHub Intelligent Revision Planner — Stage 21 — 24 December 2026
- [x] Add a notebook Revision Plan tab with all-notebooks and current-notebook scopes.
- [x] Revalidate stored Stage 20 topic maps against current lecture source IDs and fingerprints before planning.
- [x] Merge recurring concepts through the existing conservative topic taxonomy and retain validated evidence links.
- [x] Aggregate only explicit topic-labelled, graded Student Performance results; require at least three graded responses for the strongest low-performance priority.
- [x] Keep Micro-Quiz results with blank topic labels out of topic accuracy; associate only their source-level activity/reviews to an exact notebook/source title.
- [x] Connect topic-labelled spaced-repetition schedules, lecture-pack flashcards/questions and existing saved Past Question Library records without changing answer-key statuses.
- [x] Add daily completion state, Markdown notebook snapshot export and responsive navigation.
- [x] Add focused tests for concept merging, sample thresholds, Micro-Quiz boundaries, due reviews, practice inventory and local-day completion.
- [ ] Install dependencies and run the official Vitest suite, ESLint, complete TypeScript check and Vite production build.
- [ ] Run real-browser acceptance checks for all-notebook aggregation, source edits/deletion, daily completion reset, localStorage quota failure, notebook deep-links and mobile layout.
- [ ] Scope cloud sync, notifications, calendar integration and a unified all-source review queue separately if approved.


## StudyHub Unified Review Session — Stage 22 — 24 December 2026
- [x] Add a notebook Review Session panel and Revision Planner entry point.
- [x] Combine due confirmed Past Question Library items, lecture flashcards, lecture-pack quiz questions and completed Micro-Quiz checkpoint questions using exact source identities.
- [x] Add all-notebook/current-notebook scope and 5/10/20/all session lengths.
- [x] Apply weak-topic practice only after at least three graded, explicitly topic-labelled responses and accuracy below 60%; do not infer topic results from Micro-Quiz records.
- [x] Save objective lecture-pack and Micro-Quiz answers through existing Student Performance APIs with idempotent schedule writes; preserve self-rated recall for Past Questions/flashcards.
- [x] Leave skipped items unchanged and report stale/unavailable due records without deleting them.
- [x] Add focused tests for source resolution, confirmed-answer gate, notebook scope, future schedules, stale materials, threshold safeguards, deduplication and session sizing.
- [ ] Install dependencies and run the official Vitest suite, ESLint, full project typecheck and production build.
- [ ] Run browser acceptance checks for all four sources, failed save/retry idempotency, scope changes, storage errors, refresh recovery behaviour and mobile layout.
- [ ] Consider persisting session checkpoints, cloud sync, notifications and cross-device review queues separately if approved.


## Stage 23 — StudyHub Learning Analytics & Goals
Completed in the frontend scope: transparent metrics from saved graded quiz attempts and spaced-repetition schedules, topic performance from explicit topic labels, local daily graded-question goal, recent activity and clear limits on what is measured. Cloud analytics, time tracking and Android release work remain deferred.


## StudyHub Weekly Progress Reports & Learning Milestones — Stage 24 — 24 December 2026
- [x] Add a Weekly Report tab to the notebook workspace without replacing Stage 23 Analytics.
- [x] Compare current week-to-date with the latest two completed Monday–Sunday local weeks.
- [x] Compare graded response volume, graded accuracy and quiz activity days between completed weeks.
- [x] Show current-goal days and a day-by-day graded-response view, with the historical goal-setting limitation disclosed.
- [x] Compare exact explicit topic labels only when each compared week has at least three graded responses for that label.
- [x] Derive graded-response, quiz-activity-day and consecutive-activity-day milestones from saved records.
- [x] Save a point-in-time editable Markdown report snapshot through the existing notebook store.
- [ ] Install dependencies and run official Vitest, full-project TypeScript, ESLint and Vite production build.
- [ ] Run browser acceptance tests for week/year boundaries, DST transitions, goal changes, partial notebook read failures, mobile layout and snapshot saving.
- [ ] Consider notification delivery, historical goal-setting records, cloud sync and a true review-event log separately if approved.

## StudyHub Custom Revision Campaigns — Stage 25 — 24 December 2026
- [x] Add a notebook Campaigns tab for learner-defined revision targets and deadlines.
- [x] Support topic and course campaigns using labels from existing saved StudyHub metadata.
- [x] Support all-current-notebooks or current-notebook scope, captured at campaign creation.
- [x] Track graded responses after campaign creation from saved assessments without mutating quiz history.
- [x] Require explicit topic evidence; attribute course responses only through exact question-ID and same-notebook Past Question records.
- [x] Count manual grades toward practice volume while keeping them out of binary accuracy.
- [x] Add active, overdue, completed-on-time, completed-late, archive, restore and archived-delete states.
- [x] Save editable Markdown campaign snapshots into the existing notebook note store.
- [x] Add focused campaign validation and progress tests.
- [ ] Install dependencies and run official Vitest, complete typecheck, ESLint and Vite production build.
- [ ] Run browser acceptance for localStorage quota failures, persistence after refresh, scope changes, deleted notebooks, exact topic/course matching and mobile layout.
- [ ] Consider historical campaign exports, course mapping for generated lecture/Micro-Quiz content, notifications and account sync as separately scoped work.

## StudyHub Campaign-Aware Review Sessions — Stage 26 — 24 December 2026
- [x] Add an active Stage 25 campaign selector to the existing Unified Review Session panel.
- [x] Load only the notebook IDs captured in the selected campaign.
- [x] Build exact topic and course campaign queues from existing due items and eligible never-scheduled content.
- [x] Exclude future-scheduled items, unsupported/stale source records, unconfirmed Past Questions and unlabelled Micro-Quiz attribution.
- [x] Add campaign-mode grading for confirmed multiple-choice and short-answer Past Questions using the existing answer validation rules.
- [x] Preserve existing lecture quiz attempt origins, saved-attempt idempotency and spaced-repetition schedulers.
- [x] Keep recall ratings and flashcard reviews outside graded-response campaign goal counts.
- [x] Add focused queue tests and runtime scenarios for exact matching, scope, schedules, duplicates and attribution safeguards.
- [ ] Install dependencies and run official Vitest, full-project TypeScript, ESLint and Vite production build.
- [ ] Run browser acceptance for campaign selection, save/retry idempotency, schedule updates, progress refresh, deleted notebooks, refresh recovery and mobile layout.
- [ ] Consider cross-device campaign sync, generated-content course mapping, persisted session checkpoints, reminders and calendar integration only as separately approved work.

## StudyHub Resumable Unified Review Sessions — Stage 27 — 24 December 2026
- [x] Add a versioned browser-local checkpoint for one active Unified Review Session.
- [x] Persist exact selected item IDs, captured notebook scope, campaign identity, cursor and completed/skipped progress.
- [x] Persist current reveal state, selected option/typed answer, feedback and pending save intent.
- [x] Add Pause & exit, Resume session and explicit Discard controls; block a second session until the saved one is resolved.
- [x] Revalidate saved campaign identity, source IDs and due eligibility before resuming; never recreate deleted source content or pull future schedules forward.
- [x] Retry objective saves with their stable source key and original timestamp; verify attempt/scheduler markers before counting an interrupted write complete.
- [x] Add idempotent recall-action markers to Past Question and lecture-flashcard schedules so retries do not increment review counts twice.
- [x] Keep skip as a no-write action and prevent skipping while a save is pending.
- [x] Add checkpoint validation, serialization and scheduler idempotency tests.
- [ ] Install Bun dependencies and run official Vitest, complete project typecheck, ESLint and Vite production build.
- [ ] Run browser acceptance for refresh during each write phase, localStorage quota/clearance, deleted sources/notebooks, campaign edits, multiple tabs and mobile layout.
- [ ] Scope cloud sync, cross-device session continuation and multi-session history separately if approved.

## StudyHub Review Session History & Insights — Stage 28 — 24 December 2026
- [x] Add a separate versioned browser-local session-history store; preserve the Stage 27 resume checkpoint schema/key.
- [x] Record general/campaign session metadata and per-item completed, skipped and unavailable outcomes using compact source references.
- [x] Link existing Student Performance attempts by exact notebook ID and attempt ID; do not copy grades, answer keys or question content.
- [x] Keep Past Question/flashcard recall ratings separate from objective accuracy; skipped and unavailable items are excluded from incorrect-answer metrics.
- [x] Compare the latest two completed sessions with linked graded attempts.
- [x] Surface repeated topic difficulty only with explicit topic labels and evidence across at least two distinct sessions; require the same exact source question in at least two sessions for repeated-miss insights.
- [x] Add expandable session details and Markdown snapshot export into the current notebook.
- [x] Bound history to 80 sessions and 6,000 item events, preserving summary counts and disclosing pruned detail.
- [x] Add focused tests for storage safety, idempotent events, attempt linkage, notebook-scoped IDs, multi-session evidence and retention.
- [ ] Install Bun dependencies and run official Vitest, full-project TypeScript, ESLint and Vite production build.
- [ ] Run real-browser acceptance for quota/storage failures, session lifecycle, refresh recovery, notebook deletion, mobile layout and Markdown snapshot saving.
- [ ] Consider authenticated cloud backup, cross-device history, CSV export or a privacy/retention control separately if approved.


## StudyHub Targeted Topic Revisit Sessions — Stage 29 — 24 December 2026
- [x] Add targeted topic revisit actions from Stage 28 repeated-difficulty insights.
- [x] Add exact-question revisit actions from repeated-miss insights using notebook/kind/question ID identity.
- [x] Build target-scoped queues from current saved Past Question and lecture-pack sources, reusing due items and safely offering eligible never-scheduled content.
- [x] Exclude future-scheduled sources, unconfirmed unscheduled Past Questions, and topic-unattributed Micro-Quiz records.
- [x] Preserve targeted mode in existing Stage 27 checkpoint and Stage 28 history data; revalidate sources on resume.
- [x] Keep targeted Past Questions self-rated and preserve existing attempt/scheduler idempotency behavior.
- [x] Add focused queue, history and checkpoint tests; document exact matching, data boundaries and handoff guidance.
- [ ] Install Bun dependencies and run official Vitest, full-project TypeScript, ESLint and Vite production build.
- [ ] Run real-browser acceptance for targeted launch, exact identity, refresh recovery, pending write retries, unavailable sources, localStorage quota, mobile layout and multiple tabs.
- [ ] Consider cloud sync, generated-content topic linking, recommendations or notifications only as separately approved work.


## StudyHub Intelligent Learning Recovery — Stage 30 — 24 December 2026
- [x] Add an Intelligent Learning Recovery section to Review Session History using existing repeated-difficulty topic insights.
- [x] Require an exact explicit topic match to saved Lecture Study Pack topic groups within the affected notebook scope; do not infer aliases or use prompt/title matching.
- [x] Send bounded saved overview, flashcard and lecture-quiz evidence to the existing server-side Lovable AI Gateway; treat source text as untrusted reference data.
- [x] Generate a simplified explanation with exact source quotation validation; filter unsupported worked examples/easier practice rather than inventing them.
- [x] Add original-source review, simplified explanation, supported worked examples, easier self-study practice, checklist, archive/restore and existing Stage 29 targeted revisit.
- [x] Store up to 30 pathway definitions/checklists in a separate browser-local versioned store; do not create a gradebook, question bank or scheduler.
- [x] Compare exact-topic binary graded responses before/after pathway creation with notebook+attempt deduplication, topic-summary precedence and a minimum of three responses per period.
- [x] Add focused runtime and strict TypeScript checks for source matching, evidence, attribution, persistence and measurement.
- [ ] Install Bun dependencies and run official Vitest, full-project typecheck, ESLint and Vite production build.
- [ ] Run browser acceptance for AI errors, source prompt-injection handling, localStorage quota/clearance, exact topic selection, archive/restore, mobile layout and launch/resume of targeted review.
- [ ] Verify live Lovable AI Gateway configuration and deployed server-function request before production release.
- [ ] Consider pathway sync, reminders, direct transcript anchors or generated-question assessment only as separately approved work.

## StudyHub Learning Recovery Feedback & Personalisation — Stage 31 — 24 December 2026
- [x] Add per-pathway/intervention Helpful, Somewhat and Not yet feedback with editable one-vote-per-path/step semantics.
- [x] Keep feedback in a separate bounded browser-local store; do not write grades, question content, free-text or scheduler data into it.
- [x] Derive a preferred intervention only after two separate pathways, a feedback score >= 0.65 and no close tie.
- [x] Reuse exact-topic binary Student Performance measurements before/after a rating with existing topicResults precedence, notebook+attempt deduplication and >=3 grades per window.
- [x] Present feedback preference separately from observed performance; suppress preferred-start highlighting when repeated measured outcomes conflict.
- [x] Keep all learning interventions available and preserve Stage 30 source/AI evidence, pathway/checklist, attempts and spaced-repetition behavior.
- [x] Add focused feedback/personalisation tests and update governance, AI-agent guide, README and roadmap.
- [ ] Install Bun dependencies and run official Vitest, full-project TypeScript, ESLint and Vite production build.
- [ ] Run browser acceptance for rating replacement, localStorage quota/clearance, refresh, archived pathways, multiple tabs and narrow mobile layout.
- [ ] Review the privacy/retention UX and consider authenticated cloud sync only as separately approved work.

## StudyHub Adaptive Teaching Engine — Stage 32 — 24 December 2026
- [x] Add an adaptive teaching model that builds a recommended recovery-step order from existing topic performance and the safe Stage 31 intervention preference.
- [x] Require at least three saved binary graded follow-up responses before moving above Foundation; keep below-60% or lower-than-baseline results at Foundation.
- [x] Recommend Developing at 60–79% accuracy and Challenge at >=80% when the comparison is not lower.
- [x] Extend source-grounded AI recovery output with optional Developing and Challenge practice tiers while retaining the existing easierPractice Foundation tier.
- [x] Validate every retained higher-tier exercise against an exact saved lecture source ID and continuous quotation; omit unsupported tiers/items.
- [x] Keep Stage 30 storage key/version and legacy paths compatible; add no new attempt, grade, scheduler, migration or cloud store.
- [x] Add adaptive model tests, legacy-content validation coverage and runtime regressions for Stages 30/31.
- [ ] Install Bun dependencies and run official Vitest, full-project typecheck, ESLint and Vite production build.
- [ ] Run browser acceptance for each performance band, fallback when a tier is absent, student-selected tier changes, hints, source validation, localStorage quota/clearance and mobile layout.
- [ ] Verify live Lovable AI Gateway output quality and check challenge answer validity with representative saved source packs before production release.
- [ ] Consider teacher-configurable tier thresholds, richer mastery evidence or analytics only as separately approved work.

## StudyHub Learning Mastery & Readiness Assessment — Stage 33 — 24 December 2026
- [x] Add topic-specific readiness assessments to active Stage 30 learning recovery pathways using current, exact saved Lecture Study Pack source IDs.
- [x] Generate 6–9 multiple-choice questions with 2–3 each across recall, interpretation and application; validate four distinct options, unique prompts/IDs, dimensions and exact source quotations on server and client.
- [x] Save submitted results via the existing Student Performance store with `learning_mastery` origin, explicit topic labels, per-response dimension and stable source-key idempotency.
- [x] Add a separate browser-local mastery metadata store containing only confidence values, pathway/notebook/attempt references and an explain-back completion flag; do not duplicate grades, questions, answers or explain-back text.
- [x] Keep confidence and explain-back separate from scoring; show before/after confidence and previous assessment comparison descriptively.
- [x] Apply a transparent readiness rule: >=6 binary responses, >=2 per dimension, >=50% in each dimension and >=80% overall for Demonstrated; >=3 for Developing; otherwise Insufficient evidence.
- [x] Integrate latest assessment status with Stage 32 recommendation without blocking the learner, changing low-performance safeguards or removing any available tier.
- [x] Preserve old recovery paths, answer-key states, previous attempts, schedules, database migrations, lockfile, Android source and CI workflows.
- [x] Add focused domain/adaptive tests and document AI answer-key, provenance, local-storage, draft-refresh and confidence limitations.
- [ ] Install Bun dependencies and run official Vitest, full-project TypeScript, ESLint and production build.
- [ ] Run browser acceptance for assessment generation, source refresh/deletion, confidence, save/retry, failed metadata write, refresh during draft, mobile layout and Student Performance integration.
- [ ] Verify live Lovable AI Gateway response quality, semantic answer-key correctness and generated dimension assignment using representative saved lecture sources before production use.
- [ ] Consider teacher-authored rubrics, manual question verification, report-question flow, resumable mastery drafts or cloud sync only as separately approved work.


## StudyHub Mastery Assessment Quality & Correction — Stage 34 — 24 December 2026
- [x] Let learners report ambiguous, incorrect-answer-key, unsupported-evidence or other issues against an exact completed mastery response.
- [x] Store bounded report metadata and stable source/attempt references separately from Student Performance; do not duplicate question text, answers or grades.
- [x] Exclude valid open/pending/replaced disputed original responses from the affected pathway's readiness calculation without editing the original attempt.
- [x] Allow learner withdrawal to restore the original response; keep withdrawal distinct from human moderation or external resolution.
- [x] Generate one replacement only from the exact original saved lecture source and same cognitive dimension through the existing server-only AI Gateway.
- [x] Validate the replacement on server and client, revalidate the current source immediately before save, and store it as a separate idempotent `learning_mastery` attempt.
- [x] Require exact notebook, source key, report question ID, explicit topic, dimension, source ID and one-response linkage before a replacement can count toward readiness.
- [x] Preserve all original grades, question records, answer-key states, schedules, routes, migrations, lockfile, Android sources and CI workflows.
- [x] Update governance and agent instructions with the founder's direction to return to core StudyHub MVP work after this in-hand stage.
- [ ] Install Bun dependencies and run the official Vitest suite, full-project typecheck, ESLint and production build.
- [ ] Run browser acceptance for issue reporting/withdrawal, source edits/deletion, replacement generation, interrupted save/retry, readiness recalculation and narrow-screen layout.
- [ ] Verify live Lovable AI Gateway output quality and semantic answer-key correctness; exact evidence quotations do not prove key correctness.

## Founder direction — return to core StudyHub MVP after Stage 34

The founder has asked that the project finish the already queued Stage 34 assessment-quality work, then stop expanding adjacent advanced learning-recovery, analytics, mastery and personalisation features until after the MVP launch unless explicitly reprioritised. The next planning activity is the evidence-based core StudyHub audit in `docs/StudyHub_MVP_Focus_and_Next_Gap_Audit.md`, not an automatically proposed Stage 35. Inspect the actual routes, modules, persistence, integrations and end-to-end journeys; classify them with evidence; identify the smallest high-impact MVP blockers; separate launch hardening from post-MVP expansion; and obtain approval for one core gap before implementation. Do not claim MVP or production readiness without the required runnable-app, build, browser, security and integration evidence.

## StudyHub MVP Gap Audit — Stage 34 baseline — 24 December 2026
- [x] Audit actual StudyHub routes, notebook workspace, source ingestion, lecture workflow, AI Gateway/model controls, core learning loop, Past Question workflow, persistence/account boundaries and first-use experience.
- [x] Classify implemented versus local-only, integration-unverified, partial/demo and blocked journeys with repository evidence in `docs/StudyHub_MVP_Gap_Audit_Stage34.md`.
- [x] Record the next core MVP proposal in `docs/StudyHub_Next_Core_MVP_Work_Proposal.md`.
- [x] Founder direction: account-based StudyHub MVP (Option A) approved for staged delivery.
- [x] Implement the bounded authentication/protected-access slice in Stage 35.
- [ ] Design user-owned notebook persistence, private storage and RLS for founder review; only then ask Lovable to apply managed schema changes.
- [ ] Do not automatically extend the advanced recovery, analytics, mastery or adaptive-teaching roadmap before the core MVP foundation is complete.


## Stage 35 — StudyHub Authentication & Protected Access (MVP Slice A)

- [x] Replace the root sign-in/sign-up preview submit with Supabase email/password authentication.
- [x] Store the sign-up full name as Supabase `full_name` user metadata and support confirmation email redirect.
- [x] Connect Forgot Password to Supabase Auth and the existing reset-password page.
- [x] Remove unconfigured social providers from the active auth choices.
- [x] Add same-origin safe return-path validation after authentication.
- [x] Protect `/home` and all nested `/studyhub/*` routes with a verified user session.
- [x] Show the active Supabase user in the home profile and call real Supabase sign-out.
- [x] Apply the existing `requireSupabaseAuth` middleware to all 14 StudyHub AI server functions.
- [ ] Configure/test production Supabase email settings, confirmation/reset delivery and redirect allowlists.
- [ ] Run real-browser auth flows and direct unauthenticated server-function rejection tests.
- [ ] Run official Vitest, complete typecheck, lint and production build in an installed environment.
- [ ] Design and implement account-owned notebook/source/chat/note/Studio persistence with reviewed RLS/private storage.
- [ ] Implement idempotent local-to-account import and verified success receipt without deleting the local source copy on failure.
- [ ] Add per-user AI quota/rate limiting and account usage controls.

Stage 35 is only the authentication/protected-access slice. Existing StudyHub learning data remains browser-local; this stage does not deliver account-owned data or cross-device sync. No schema, migration, RLS, storage, import or Android change was made. See `docs/Stage35_StudyHub_Authentication_and_Protected_Access.md` and `SkoolHub_Stage35_Engineer_Handoff.md`.

## Stage 36 — StudyHub Visual Learning (frontend-only) — 24 December 2026
- [x] Add a reusable web-image gallery to generated StudyHub explanations and core study materials.
- [x] Query Wikimedia Commons with concise educational concepts only; do not transmit documents, transcripts, full AI outputs, private notebook titles or source filenames.
- [x] Validate image/source HTTPS hosts and allowlist Public Domain, CC0, CC BY and CC BY-SA metadata; display title, creator, licence and original source attribution.
- [x] Add serial API requests, bounded result/query counts, six-hour in-memory cache, viewport-lazy search, no-result/error fallback and a refresh control.
- [x] Keep formal/timed exam-taking screens free of teaching visuals that could expose answers.
- [x] Keep the entire implementation frontend-only; no schema, migration, RLS, server endpoint, secret, private storage or cloud sync.
- [x] Add a future-only backend implementation guide for a later engineer; it does not authorize backend work now.
- [ ] Install Bun dependencies and run official Vitest, full-project typecheck, ESLint and Vite production build.
- [ ] Run browser acceptance against the real Commons API on Lovable preview and production origins; verify CORS, image loads, licensing attribution, 429/503 handling, viewport lazy loading and mobile accessibility.
- [ ] Review content-query privacy and support contact configuration before public release.

## Founder direction after Stage 36
Stay on the StudyHub MVP frontend and its launch-critical usability/reliability gaps. Do not automatically continue the advanced mastery/recovery feature branch or begin backend work. The separate backend implementation guide is informational only until the founder explicitly approves a backend phase.

## Stage 37 — StudyHub Guided First-Use Onboarding (frontend-only)
- [x] Add a three-step notebook onboarding panel based on existing local records.
- [x] Add first-notebook naming and read-back verification before navigation.
- [x] Add an explicit empty Add Sources guide and a local-data/privacy disclosure.
- [x] Add a loading state while local notebooks are read.
- [x] Preserve existing auth, notebooks, sources, Chat, Studio, visual learning and all prior modules.
- [ ] Run official Vitest, full typecheck, ESLint and production build in an installed environment.
- [ ] Run real-browser first-use acceptance on desktop and mobile, including keyboard/screen-reader checks.

## Next core frontend MVP task — Stage 38 proposal
**Source Upload Progress & Failure Recovery:** per-file statuses, partial successes, retry-failed-only, unsupported/empty-file guidance, and verify local source writes before navigation. Keep parser behavior, source limits, folder paths and document-index behavior. No backend/cloud storage/schema work.

## Stage 38 — StudyHub Source Upload Progress & Failure Recovery (frontend-only)
- [x] Add a reusable per-file state model for ordinary multi-file uploads: queued, reading, saving, saved, failed, skipped and cancelled/paused.
- [x] Keep successful imports when another file fails; write and verify each notebook source independently.
- [x] Retry failed reads, retry save-only failures using retained extracted text, and retry source-limit skips after capacity is freed.
- [x] Keep unsupported/empty file handling explicit; require a fresh non-empty file for zero-byte input.
- [x] Stop at safe file boundaries and disclose that pending manual file references are not persisted across refresh/navigation.
- [x] Add per-document folder import status, failed-subset retry and successful item preservation for existing Folder Intelligence/Drive flows.
- [x] Preserve folder paths/index identity, source cap, parser, file-size and scan limits, IndexedDB schema/job format, package/lockfile, backend/auth, Android and CI assets.
- [x] Verify local notebook writes by read-back and prevent upload success/navigation after a failed write.
- [ ] Run official Vitest, full-project typecheck, ESLint and production build in an environment with Bun dependencies installed.
- [ ] Run real-browser upload/folder/Drive acceptance, including IndexedDB failure, localStorage quota, refresh/reselection and mobile accessibility.

The founder's current instruction remains frontend-only and MVP-first. Manual pending file objects are page-memory only; saved items persist in the existing browser-local notebook store. No schema, migration, RLS, storage bucket, endpoint, cloud sync, new package or Android feature is part of Stage 38. See `docs/Stage38_StudyHub_Source_Upload_Progress_and_Failure_Recovery.md` and `SkoolHub_Stage38_Engineer_Handoff.md`.


## Stage 39 — Notebook save reliability and portable visual study exports
- [x] Publish observable local-save status for notebook writes and show saved/failed state in the notebook top bar.
- [x] Keep generated Studio content visible when notebook persistence fails and clearly tell the learner to export it before leaving.
- [x] Add downloadable CSV summary tables, self-contained HTML presentation slides, print/Save-as-PDF and native share/copy actions for Studio learning outputs.
- [x] Keep exports frontend-only and generated from content already visible in the browser; do not upload private notebook content to an export provider.
- [ ] Run official Vitest, complete typecheck, lint, production build and real-browser export/save-failure tests when dependencies are available.

## Stage 40 — StudyHub Complete Learning Output & Export Studio (frontend-only)
- [x] Expand the Stage 39 Studio export surface into editable source/title draft and five views: edit, structured table, flowchart, mind map and slide preview.
- [x] Preserve explicit Markdown comparison tables; otherwise clearly label generated output as a section/key-point outline.
- [x] Derive visual relationships from explicit headings/nested lists only; identify ordered sequences only when ordered list markers exist.
- [x] Support CSV table, SVG diagram, self-contained offline HTML slide deck, browser print/Save-as-PDF and native share/clipboard fallback.
- [x] Keep all output processing local and do not overwrite the original saved Studio output from export-editor changes.
- [x] Add bounded parsing for Markdown, mind-map, flashcard, quiz and audio-overview outputs; escape HTML/SVG and correctly quote CSV.
- [x] Document frontend-only rules, limits, acceptance checks and cross-agent handoff.
- [ ] Run official Vitest, full project typecheck, lint, production build and browser download/share/print/mobile acceptance when dependencies are available.

Stage 40 extends the Stage 39 export workspace. The editable title/content is a local export draft only. Tables preserve explicit source Markdown columns; if no table exists, the output is a structure-derived Section/Key point outline rather than an invented comparison. Flowchart and mind-map branches reflect explicit source structure only; unordered bullets do not become a temporal sequence. Downloads include CSV, SVG and self-contained HTML slides, with browser print/PDF and Web Share/clipboard fallback. HTML is not a PowerPoint `.pptx`. No backend, schema, migration, RLS, server call, cloud storage/sync, new dependency or Android feature is added. See `docs/Stage40_StudyHub_Complete_Learning_Output_Studio.md` and `SkoolHub_Stage40_Engineer_Handoff.md`.

## Next StudyHub MVP direction after Stage 40
Remain frontend-only and MVP-first. Do not add another advanced learning engine branch. Continue closing core reliability gaps: review save-result handling in Chat, notes, lecture transcripts/study packs, cleanup and screen-study workflows; validate output export access from the main core learning surfaces only where needed; then run end-to-end desktop/mobile acceptance for first use, source ingestion, local saving, AI learning and exports. Backend remains paused.
