# Multi-Model Provider Support — Architecture

Problem
Existing Gemini CLI model path is built around Google GenAI (“@google/genai”) types and auth. That prevents:
- Using OpenAI directly
- Using ChatGPT Codex/Claude/third-party subscriptions
- Pointing the tool at a local OpenAI-compatible endpoint (Ollama, LM Studio, vLLM)

Approach
Introduce a “ModelProviderAdapter” layer so routing, tool call generation, and auth are provider-aware.

Key abstractions
- ProviderId enum: google | openai | anthropic | openai-compatible
- ProviderConfig: includes defaults such as baseUrl, model id, apiKey handling, allowedCapabilities
- ChatRequest / ChatResponse: cross-vendor normalized shapes

Where to plug in
- packages/core/src/config/models.ts — extend ModelDefinition family/provider fields
- packages/core/src/services/modelConfigService.ts — no hard provider requirement
- Add packages/core/src/providers/ with per-vendor adapters
- packages/core/src/services/llmClient.facade.ts (new) and config.getBaseLlmClient() to select adapter

Auth model
Google: existing Application Default Credentials / API key fallback
OpenAI: OPENAI_API_KEY / config.apiKey
Anthropic: ANTHROPIC_API_KEY / config.apiKey
OpenAI-compatible: provider apiKey + baseUrl

UI/Interactive setup
Interactive CLI flow for key management:
- provider select menu (ink UI dialog)
- key input with masked entry
- connection test against provider endpoint
- validation feedback (success/error per provider)
- persistent storage via env vars
  - OPENAI_API_KEY
  - ANTHROPIC_API_KEY
  - OPENAI_COMPATIBLE_API_KEY
  - OPENAI_COMPATIBLE_BASE_URL
  - GOOGLE_GEMINI_API_KEY (renamed from GEMINI_API_KEY to be explicit)
- provider status tab in settings dialog showing configured providers

Risk calibration
- Function calling / JSON mode differs between OpenAI and Anthropic; scope first to chat/text + tool use subsets known to be safe.
- Keep provider selection config-driven and explicit to avoid hidden fallback surprises.
- Interactive UI must be cancellable and not block CI/non-interactive flows.
