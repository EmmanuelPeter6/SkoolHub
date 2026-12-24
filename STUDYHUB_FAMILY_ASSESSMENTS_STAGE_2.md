# StudyHub Family Assessments — Stage 2

## What was added

- Assessment questions now support three formats: multiple choice, short answer and written response / essay.
- Existing saved assessments without a question type remain compatible and are treated as multiple-choice questions.
- Parents can set an assessment time limit (0 = untimed, maximum 240 minutes), shuffle question order, include explanations in the parent review and select AI-generated question formats (multiple choice, short answer, written response or mixed).
- Each question has a configurable mark value from 1 to 20.
- Manual question creation supports four-option multiple-choice questions, short-answer model answers plus accepted answer variants, and written-response model answers plus line-by-line marking rubrics.
- AI assessment generation now requests structured question types and validates each format server-side. The existing verbatim source-evidence check still applies to every generated question.
- Short answers are automatically marked only by normalised exact matching against the parent's / AI's accepted answer variants and model answer. This intentionally avoids fuzzy or semantic grading that could produce unfair reward decisions.
- Written responses are never automatically graded for reward eligibility. They are saved as a submitted response and held in an `awaiting_parent_review` state.
- Parents can inspect the student's response, marking rubric, model answer and source evidence, then assign integer marks within the question's maximum.
- The final percentage is calculated from weighted marks across all objective and parent-marked questions. Reward eligibility is calculated only after required written marking is complete.
- Assessments can be timed and question order can be shuffled at attempt start.

## Backward compatibility

- The family localStorage key and version (`schoolhub.studyhub.family-rewards.v1`, version 1) remain unchanged.
- Previously saved questions with no `type` field are interpreted as multiple-choice questions.
- Legacy assessments receive safe defaults: untimed, fixed question order and explanations enabled.
- Existing multiple-choice scoring remains equivalent when every question has the default one mark.
- Existing StudyHub notebook storage, Sources, AI Learning Room, Output Studio and ExamHub code are unchanged by this stage.

## Prototype boundaries and safety

- Family state, attempt answers, review marks and reward outcomes remain browser-local in this frontend prototype.
- A timed attempt in this stage is tracked in component memory; an in-progress attempt is not synchronised or restored after a refresh. The awaiting-assessment session remains available to restart.
- The browser timer and local marks are not tamper-resistant. Do not use this preview for real payments or high-stakes verification.
- Correct answers, accepted short-answer variants, rubrics and model answers are delivered to the browser as part of the prototype. Production assessment delivery must keep answer keys and grading on the server.
- A production backend must authenticate the parent, protect assessment content, persist attempts and timing server-side, grade objective answers server-side, record parent marking with an audit trail, enforce attempt rules, and calculate reward eligibility from server-owned records.
- Short-answer exact matching can reject legitimate synonyms not included in the accepted-answer list. Parents should review variants before assigning the assessment.
- Written marking is a parent assessment decision. The UI provides a rubric but does not claim to prove marking objectivity.

## Files changed / added in this stage

- `src/features/studyhub/FamilyRewards.tsx`
- `src/features/studyhub/family-rewards.ts`
- `src/features/studyhub/family-rewards.test.ts`
- `src/features/studyhub/notebook.css`
- `src/lib/study.functions.ts`
- `src/lib/study.server.ts`
- `STUDYHUB_FAMILY_ASSESSMENTS_STAGE_2.md`

## Focused verification performed

- Strict TypeScript check of `family-rewards.ts`.
- Isolated semantic TypeScript checks of `FamilyRewards.tsx` and the StudyHub server-function module using temporary external dependency stubs.
- 9/9 direct runtime assertions for legacy-assessment compatibility, malformed question handling, exact short-answer grading, weighted objective scoring, and the written-response marking gate (including missing, fractional, out-of-range and valid marks).
- TypeScript/TSX syntax parse across 179 project source files, with zero syntax/transpile errors.
- CSS brace-structure validation.
- Source-tree comparison against the preceding cumulative ZIP: only the six listed StudyHub files changed, one feature-specification file was added, no files were removed, and no ExamHub files changed.
- Final ZIP archive integrity validation.
- Full Vitest, ESLint, production build and live browser/AI gateway interactions require project dependencies and runtime secrets that are not installed/configured in this environment; these checks are not claimed as passed.
