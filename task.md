# Multi-Model Provider Support — Tasks

Phase 0 — Baseline
- [0.1] Confirm `createContentGenerator` is the canonical provider boundary
- [0.2] Identify missing deps: add `openai` and `@anthropic-ai/sdk` only where needed

Phase 1 — Data model
- [1.1] Add `LLMProvider` enum to `packages/core/src/providers/types.ts`
- [1.2] Add `ProviderConfig` schema to `packages/core/src/config/config.ts`
  - providerId, apiKey, baseUrl, model alias mappings, feature flags
- [1.3] Keep default path unchanged: empty/unknown providerId -> Google

Phase 2 — Adapters
- [2.1] Implement `openai` adapter conforming to `ContentGenerator`
- [2.2] Implement `anthropic` adapter conforming to `ContentGenerator`
- [2.3] Implement `openai-compatible` adapter for Ollama/LM Studio/vLLM
- [2.4] Implement Google adapter that delegates to existing generator code

Phase 3 — Wiring
- [3.1] Extend `createContentGenerator` with provider-based dispatch
- [3.2] Add `getBaseLlmClient(...)` provider selection branch
- [3.3] Update model resolution to allow non-gemini identifiers when non-Google provider is selected

Phase 4 — Auth + CLI surface
- [4.1] Add config commands and env vars for non-Google auth keys
- [4.2] Add documentation for each provider
- [4.3] Update examples in `docs/`

Phase 5 — Verification
- [5.1] Unit tests for adapters, config resolution, and auth precedence
- [5.2] Integration tests for at least Google + OpenAI + local ollama-like endpoint
- [5.3] Smoke tests and regression tests to verify Google path is unchanged
