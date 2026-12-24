# Create & Share → Exam History and Analytics integration

**Build date:** 18 December 2026

## What this integration does

- A submitted Create & Share attempt is converted into one Exam History record.
- In-progress attempts are never imported as completed history.
- The history ID is stable (`created-exam:<attempt-id>`), so opening History/Analytics repeatedly does not create duplicates. Re-syncing after essay grading updates the existing record.
- All four question types are represented: multiple choice, true/false, short answer and essay.
- Earned and possible marks are retained. Overall, subject and topic accuracy are weighted by marks rather than treating every question as equal when point values differ.
- A submitted attempt with an ungraded essay is marked `pending-review`. Its provisional score appears in History, but it is excluded from final accuracy, trend and subject/topic score analytics until every essay is graded.
- Once essay grading is saved, the existing history item is updated and Analytics can include the final result.
- If the creator selected `creator-only` results, the participant's personal History stores only basic attempt metadata with a `results-withheld` status. Score and answer snapshots are not copied into personal History, and the record is excluded from score analytics.
- If answer release is not `after-submission`, the expected answer and explanation are withheld from the personal history review. The selected response may still be displayed.
- Legacy JAMB progress records are treated as completed score records when merged into History, so they contribute to overall analytics while remaining without question-level detail.

## Local preview boundaries

This feature currently uses browser `localStorage` only.

- History and Create & Share attempts are available only in the same browser profile on the same device. They do not synchronise between devices or authenticated accounts.
- A participant email is a local lookup key, not a verified identity.
- Invitation codes, attempt limits, timers, result visibility and answer-release rules are not server-enforced. Browser data can be inspected or modified by the device owner.
- The creator and participant workflows can see the same local data when used in the same browser profile. This is a development preview, not account isolation.
- `after-closes` answer release is not automatically activated by a secure server-side closing time. Until that backend logic exists, expected answers and explanations remain withheld in the personal history.
- Do not use the local preview for high-stakes or confidential examinations.

A production implementation must move examination records, participant identities, attempt enforcement, timers, marking, result visibility, and answer-release decisions to authenticated server-side services with appropriate authorisation and database policies.

## Verification performed for this build

- Core history, attempt, conversion and analytics modules: strict TypeScript check passed.
- Focused Create & Share history integration and History test files: strict TypeScript check passed using a local Vitest type declaration stub. This checks test source typing but does not execute Vitest.
- Focused runtime assertions: 17/17 passed for submission sync, stable-ID deduplication, pending essay handling, re-grading updates, weighted analytics, creator-only result withholding, answer-release withholding and sync-all behavior.
- Whole-project TS/TSX syntax transpilation: 156 source files checked with zero syntax diagnostics.
- Full project TypeScript check, ESLint, Vitest suite and Vite production build remain unverified because project dependencies are not installed in this environment.
