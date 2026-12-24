# ExamHub Create & Share — frontend behavior

## Supported question types

- `multiple-choice`: requires at least two distinct options and a correct answer matching one option.
- `true-false`: correct answer must be `True` or `False`.
- `short-answer`: requires an expected answer/key phrase.
- `essay`: requires a marking guide or expected response points; essay grading is manual.

Each question can include `subject`, `topic`, `explanation`, and `points`.

## Import formats

Only `.csv` and `.json` are currently supported. The file size limit is 5 MB, with a maximum of 500 processed questions per import.

CSV header example:

```csv
question,type,optionA,optionB,optionC,optionD,correctAnswer,explanation,subject,topic,points
"Which organ pumps blood?",multiple-choice,Liver,Heart,Kidney,Lung,Heart,"The heart pumps blood.",Biology,Human physiology,1
```

For multiple-choice CSV records, `correctAnswer` may be the full option text or its letter (`A`–`D`). JSON may be an array of questions or `{ "questions": [...] }`; question objects may use `text` or `question`, `correctAnswer`/`expectedAnswer`/`answer`, `options`, or `correctIndex`.

## Local persistence

Examinations are stored under `schoolhub.examhub.created-exams.v1` in the browser's local storage. Drafts, published records, templates, invitation codes and settings therefore remain on the same browser profile and origin only.

Invitation-code lookup is a local preview. It does not provide remote access, authentication, server-side code validation, attempts, participant submissions, results, or secure answer release.

## UI workflow

1. Examination information.
2. Add/edit/import/reorder questions.
3. Configure settings.
4. Review and preview as a participant, then publish locally.
5. Manage drafts and published exams, copy codes/share details, archive, delete, or reuse a saved template. Dirty drafts are saved before switching tabs when required identifying fields are present; an unfinished question editor must first be completed or cancelled.
