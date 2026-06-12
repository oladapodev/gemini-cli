# Multi-Model Provider Support — Architecture

## Findings from the repo
- `config.ts` + `contentGenerator.ts` are the main integration points.
- Auth is tightly coupled: `AuthType` is only Google/Vertex/Gateway, and client creation funnels through `createContentGenerator(...)`.
- Request/response types import from `@google/genai`.
- `getBaseLlmClient()` and `modelRouterService` route only Gemini-branded models.
- Config schema is Google-centric; no OpenAI-compatible/adapter concept exists.

## Plan
Introduce a provider layer without breaking existing Google-first behavior.

### 1. Provider enum + config
Add a `llmProvider` config field:
- google (existing default)
- openai
- anthropic
- openai-compatible

Keep Google as default. Unknown/empty values fall back to Google to preserve existing behavior.

### 2. Adapters
Create `packages/core/src/providers/` with:
- base adapter contract (generateContentStream, generateContent, countTokens)
- google adapter that wraps current code path
- openai adapter using `openai` npm package, mapped to model names
- anthropic adapter using `@anthropic-ai/sdk`, mapped to model names
- openai-compatible adapter used for Ollama/LM Studio/vLLM

### 3. Auth model
Per-provider auth config:
- google: existing `authType` + gemini/vertex logic
- openai: requires API key, source order: config > OPENAI_API_KEY
- anthropic: requires API key, source order: config > ANTHROPIC_API_KEY
- openai-compatible: baseUrl + apiKey

### 4. Normalized shapes
Keep `ContentGenerator` as the stable contract. Convert to/from vendor request/response formats inside each adapter.

## accepts trade-offs
- Function calling parity is limited to common denominator first.
- Tool use on OpenAI/Anthropic is guarded by config/proxy helpers.
- No breaking changes for existing Google users.
