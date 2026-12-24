# Create & Share participant workflow — implementation notes

## Implemented in this frontend build

- Participants find a locally published exam by its invitation code.
- Participants enter a name and email address before starting.
- The email is used as a local attempt key only; it is not verified and is not an authentication mechanism.
- The participant can resume an in-progress attempt in the same browser profile and reopen their latest submitted result by entering the same email.
- Attempts capture a frozen copy of the questions and option order, apply configured shuffling, persist answers, track the timer, and auto-submit at expiry while the page is open.
- Multiple-choice, true/false, and short-answer questions are marked using normalised exact-answer matching.
- Essay responses remain pending until the creator manually grades them.
- The creator can inspect submitted attempts, responses, provisional/final scores, and save essay grades with feedback.
- The creator can choose whether participants see their scores and when answer explanations are released.

## Deliberate limitations

This is a same-browser frontend preview. Local storage can be inspected or modified by the browser user. Invitation codes do not work across devices, identities can be spoofed, access modes cannot be securely enforced, and answer keys are not protected from a technically capable participant. Timer and attempt-limit enforcement are client-side only. The `after-closes` release policy remains locked in this preview because there is no server-controlled closing schedule. Public listing, restricted participant allowlists, account ownership, proctoring, and server-side grading are not implemented.

Do not use this frontend-only flow for a high-stakes or credentialed examination. Production use requires authenticated server-side attempt creation, server-owned question/answer delivery rules, transactional attempt limits, server timestamps, submission APIs, results access policies, and audit logging.
