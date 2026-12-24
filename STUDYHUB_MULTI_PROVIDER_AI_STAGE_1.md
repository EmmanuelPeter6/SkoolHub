# StudyHub multi-provider AI — Stage 1

## Scope

This stage introduces model selection and bounded automatic fallback for text-based `askStudy` requests used by notebook chat, AI tutor, Studio generation, and Folder Intelligence. It also routes lecture note generation and structured lecture analysis through the same selected model and fallback preferences.

## Available models

The choices are drawn from the workspace-generated `chat-completions` model catalogue currently committed in `src/generated/ai-gateway/models.d.ts`:

- OpenAI GPT-6 Astra
- OpenAI GPT-5.6 Sol
- OpenAI GPT-5.6 Terra
- OpenAI GPT-5.6 Luna
- OpenAI GPT-5.5
- Google Gemini 3.8 Flash
- Google Gemini 3.1 Flash Lite
- Google Gemini 3.1 Pro Preview

Refresh the AI Gateway generated catalogue when the workspace model availability changes. Do not add a model to the selector until the workspace catalogue lists it for chat completions.

## Student controls

- Select a primary model.
- Enable or disable automatic fallback.
- Select up to five fallback models.
- Reorder fallback priority.
- Persist preferences locally in `schoolhub.studyhub.ai-settings.v1`.
- See which model generated an answer.

The preference record contains model IDs only. It never contains provider credentials.

## Fallback policy

The server validates all model IDs against a fixed allowlist before making a request. The fallback sequence is primary model followed by the configured fallback order.

Fallback is allowed for model-specific rate limits (429), temporary service/network failures (408/425/5xx), and unavailable/unknown model responses (404). The stream must finish with a completion marker (or final finish reason) before its answer is accepted. A response that has already emitted partial text is not automatically replayed, to avoid mixing partial and duplicate answers; the student is asked to retry instead.

Fallback is not attempted for:

- 402: shared Lovable AI workspace credits are exhausted; switching models cannot bypass the shared balance.
- 401/403: gateway authentication/configuration problem.
- Other 4xx request-validation errors.

A successful fallback returns `modelUsed` and `fallbackFrom` metadata. The UI shows the actual model used.

## Current limitations

- This stage uses the connected Lovable AI Gateway project credential, not separate student-owned provider credentials.
- Gateway usage may consume workspace credits; model choices are not represented as free.
- Anthropic/Claude is not present in the current generated chat-completions catalogue for this workspace and is therefore not shown.
- Students cannot yet connect their personal provider API keys. That requires authenticated, encrypted, per-user credential storage and server-side access controls; never collect/store those keys in browser localStorage.
- Image OCR and audio transcription continue to use their current fixed AI paths. Lecture note generation and structured lecture analysis use the selected model and fallback policy; the audio transcription step itself does not.
- The chat-completions endpoint is called server-side. The gateway key remains in server environment variables only.

## Regression protection

Existing notebook records remain compatible: `ChatMessage.modelId` and `fallbackFrom` are optional. The existing notebook storage key is unchanged. No ExamHub files, routes, tables, or migrations are changed.

## Verification

Focused tests cover preference sanitisation, cross-provider fallback order, disabled fallback, retryable failure classes, and non-fallback cases for exhausted workspace credits and invalid credentials. Isolated mocked server checks also cover model fallback for chat and lecture tasks, shared-credit exhaustion, and interrupted/partial streams. Full app build and live gateway tests must be run in a dependency-installed Lovable deployment with a valid `LOVABLE_API_KEY`.
