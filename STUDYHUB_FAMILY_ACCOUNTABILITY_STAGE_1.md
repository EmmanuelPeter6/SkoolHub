# StudyHub Family Study Accountability & Rewards — Stage 1

## What was added

- A Family & Rewards workspace linked from the StudyHub notebook library.
- Parent/student preview role switch and a local invitation-code interaction.
- Parent-configurable study goals with subject, notebook, linked assessment, daily target, reward rate, pass mark and minimum session length.
- Parent-written four-option multiple-choice assessments.
- AI-generated assessments grounded in active notebook sources through the existing server-side Lovable AI Gateway and the student's selected StudyHub model/fallback configuration.
- Student study timer with pause, resume, page-hidden auto-pause and a four-hour cap.
- Assessment requirement after a study session, pass-mark enforcement, prorated reward calculation and a transparent reward ledger.
- Duplicate source grouping by normalized text fingerprint so multiple copies do not increase session time or reward calculation.
- Parent approval / rejection and a local "mark paid" ledger status.
- Seven-day report with study time, subject breakdown, assessment averages, comparison against the previous week and earned reward totals.
- Focused helper tests.

## Current prototype boundary

This is a frontend prototype using localStorage. Parent/student role switching and invitation linking are simulated in the same browser. It does not provide authenticated family relationships, cross-device synchronisation, trusted study-time verification, tamper-resistant answer storage, secure assessment delivery, server-authoritative reward calculation, payment processing, or guardian-consent workflows. Correct answers and session records are visible in browser storage and must not be used as a secure production assessment/reward system.

The AI assessment function runs server-side and validates returned question structure and source evidence, but its result is returned to the browser in this prototype. A production implementation must keep answer keys server-side and grade attempts on the server.

## Reward calculation in the prototype

- Only a completed session with a submitted assessment can produce a reward record.
- The assessment must meet the goal pass mark.
- The active timer must meet the goal's minimum session duration.
- The amount is prorated: `activeSeconds / 3600 * rewardPerHour`.
- Parent approval can be manual or automatic. "Mark paid" only changes the local ledger and does not transfer funds.
- Duplicate source copies in the same notebook are grouped before the session begins. Rewards are based on one session timer and its assessment, never on file count.

## Future backend requirements

1. Authenticated parent/guardian and student accounts with verified relationship invitations and guardian consent.
2. Server-owned goals, assessments, questions, answer keys, attempts and grading.
3. Server-authoritative study session events, anti-replay/anti-tamper rules and auditable eligibility decisions.
4. Cryptographic content fingerprints (e.g. SHA-256) plus similarity detection and duplicate upload lineage.
5. Immutable reward ledger with approval, rejection, reversal and payout reconciliation records.
6. Payment provider integration only after legal, financial and parental controls are designed.
7. Weekly scheduled reporting, notification preferences, privacy settings and student access to every eligibility decision.
8. Data retention, deletion, consent, age-appropriate privacy and parental access controls.

## Files touched

- `src/features/studyhub/FamilyRewards.tsx` (new)
- `src/features/studyhub/family-rewards.ts` (new)
- `src/features/studyhub/family-rewards.test.ts` (new)
- `src/features/studyhub/NotebookPages.tsx` (Family & Rewards entry point)
- `src/features/studyhub/notebook.css` (isolated Family & Rewards styles)
- `src/lib/study.functions.ts` (AI assessment server function)
- `src/lib/study.server.ts` (source-grounded assessment generation and validation)

## Additional review and reporting controls

- Parents can review AI-generated question options, answer keys, explanations and source evidence before assigning an assessment to a goal.
- Parent settings include daily-summary and weekly-report reminder preferences. The current page can display daily/weekly summaries, but scheduled notifications or email delivery are not active until a backend notification service exists.
- Duplicate detection uses a normalized 64-bit non-cryptographic text fingerprint across the local notebook library. It flags duplicate copies but does not penalise a legitimate later revision session. Production fraud controls must use a server-owned SHA-256 index and similarity matching.

## Verification performed for this stage

- Family helper strict TypeScript check.
- Isolated semantic type-check for the FamilyRewards component using temporary dependency declarations.
- Runtime assertions for normalized fingerprints, same-notebook and cross-notebook duplicates, reward calculations, minimum-time/pass-mark gating, malformed preference normalization, question validation and weekly trend aggregation.
- Full project TypeScript/TSX syntax parse and CSS parser check.
- Compared the resulting project with the Multi-Provider AI Stage 1 input ZIP: only the documented StudyHub files were added or changed. ExamHub feature sources and route files are unchanged.
- Full Vitest and production build remain unrun because `vitest` and `vite` are not installed in the environment.

Latest focused verification counts: 8 test cases are included in `family-rewards.test.ts`; 28 independent runtime assertions passed in the local helper harness; the FamilyRewards component and new StudyHub server-function files passed isolated semantic checks with temporary dependency declarations; all 180 TypeScript/TSX files parsed without syntax errors; `notebook.css` passed PostCSS parsing.
