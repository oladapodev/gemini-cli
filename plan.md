# Multi-Model Provider Support — Plan

Goal: Add non-Google model support to Gemini CLI with minimal disruption.

Success criteria
- Default Google experience is unchanged on main branch.
- A non-Google provider can be selected via config and auth is loaded successfully.
- Simple chat and basic tool calls work against the selected provider.
- For OpenAI-compatible endpoints, users can point Gemini CLI at a local model URL.

Phases
- Phase 0: Baseline understanding + dependency plan
- Phase 1: Data model + config schema
- Phase 2: Provider adapters
- Phase 3: Framework wiring
- Phase 4: Auth, commands, docs
- Phase 5: Verification

Dependency plan
- Use optional/implicit vendor SDKs: do not add `openai` or `@anthropic-ai/sdk` to root package.json until feature flag is enabled in config.
