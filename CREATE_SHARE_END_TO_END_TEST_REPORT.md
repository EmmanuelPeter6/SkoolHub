# Create & Share end-to-end test report

## Scope

This report covers the browser-local Create & Share preview journey:

1. Creator saves/publishes an examination with an invitation code.
2. Participant looks up the published examination by code.
3. Participant starts an attempt, saves answers and submits.
4. Creator report reads the submitted attempt.
5. The participant's unified Exam History is updated idempotently.
6. Essay grading updates the same history record and recalculates Analytics.
7. Creator-only result visibility excludes the score and answers from participant history/analytics.

## Automated coverage added

`src/features/examhub/create-share-e2e.test.ts` adds integrated tests for the complete local-preview journey, essay grading and final analytics, creator-only result visibility, and the current cross-profile limitation.

## Confirmed architectural limitation

Created examinations, invitation-code lookups, participant attempts, creator reports, and exam history use browser `localStorage`. Different browser profiles have different storage areas. Therefore, a code created in the creator's profile cannot currently locate the examination in a participant's separate profile, and a participant's submission cannot appear in the creator's separate profile.

The test explicitly verifies this limitation. It is not a feature pass. Cross-profile end-to-end use requires a shared backend with authenticated ownership, server-side exam retrieval, submissions, grading permissions, and result-release enforcement.

## Security and workflow limitations to resolve before production

- Participant email is not verified identity.
- Correct answers and marking guides are present in client-side data and can be inspected by a technically capable user.
- Attempt limits and countdown enforcement are client-side and can be modified.
- The `after-closes` answer-release policy has no server-controlled close time in this preview.
- Creator result pages have no authenticated ownership check in the local preview.
- Browser storage can be cleared, edited, or unavailable.

## Verification status

- Integrated module tests added; project Vitest suite could not be executed because dependency installation timed out in this environment.
- Core modules are additionally checked with strict TypeScript and direct runtime integration checks.
- Full browser UI automation was not run because the project dependencies are unavailable. Chromium is present, but the Vite app cannot be launched without its dependencies.

Do not treat the current local preview as suitable for high-stakes examinations or production deployment.


## Follow-up integration audit — 19 December 2026

- Found an access-mode inconsistency: the dedicated Take an Exam route rejected restricted assessments, but the legacy Join an Examination tab inside Create & Share could still pass a restricted assessment into the participant flow. The attempt-start function also did not independently reject restricted access.
- Added one shared invitation-code eligibility lookup for both join screens. Public and link-only published examinations with questions remain joinable in the local preview; unknown codes, empty examinations, and restricted examinations receive distinct outcomes.
- Added a second guard in the attempt-start function so restricted examinations cannot be started by calling the workflow directly from another frontend entry point.
- Disabled the unsupported after-close answer-release option for new edits in the frontend preview and clarified the participant-facing message for older records using that setting. There is no closing schedule or server-controlled release in this frontend build.
- The participant result screen now reads result visibility and answer-release rules from the saved attempt snapshot, rather than relying on the current examination object, so the submitted attempt keeps the policy that applied when it began.
- Added focused tests for access-mode eligibility and direct attempt-start rejection of restricted assessments.

### Follow-up verification status

- Source-level review completed for Create & Share publishing, both invitation-code entry points, participant attempt start/resume, answer autosave, submission, creator review, essay grading, and History/Analytics synchronization.
- 21 direct runtime integration assertions passed, including restricted-access rejection, mixed question scoring, essay grading, idempotent History updates, and Analytics accuracy.
- Strict TypeScript checking passed for the storage/import and participant-attempt core modules. TypeScript/TSX syntax parsing passed for 161 source files with 0 syntax errors.
- The Vitest suite, full application type-check, ESLint, and Vite production build still require installed dependencies and were not claimed as passed in this environment.
- Cross-device code lookup and participant-to-creator synchronization remain unavailable until a shared backend is implemented.
