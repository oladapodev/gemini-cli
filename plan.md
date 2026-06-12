# Multi-Model Provider Support — Plan

Goal: Add non-Google model support to Gemini CLI with minimal disruption.

Success criteria
- Default Google experience is unchanged on main branch.
- A non-Google provider can be selected via config and auth is loaded successfully.
- Simple chat and basic tool calls work against the selected provider.
- For OpenAI-compatible endpoints, users can point Gemini CLI at a local model URL.
- Interactive key setup UI exists, is non-blocking, and writes to env vars.

Phases
- Phase 0: Baseline understanding + dependency plan
- Phase 1: Data model + config schema + interactive key UI
- Phase 2: Provider adapters
- Phase 3: Framework wiring
- Phase 4: Verification
- Phase 5: Docs + commands

UI/Key management plan
- Command: `/models` or `gemini models --setup`
- Flow:
  1. Select provider (openai / anthropic / openai-compatible)
  2. Enter API key (masked)
  3. Optionally enter base URL for openai-compatible
  4. Test connection
  5. Save to env vars:
     - OPENAI_API_KEY
     - ANTHROPIC_API_KEY
     - OPENAI_COMPATIBLE_API_KEY
     - OPENAI_COMPATIBLE_BASE_URL
  6. Confirm and return to shell
- Non-interactive behavior: no prompt, honor env vars only

Dependency plan
- Use optional/implicit vendor SDKs: do not add `openai` or `@anthropic-ai/sdk` to root package.json unless user enables that provider.
- Primary implementation path: Vercel AI SDK as unified provider layer once the key UI is in place.
