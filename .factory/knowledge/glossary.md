# Glossary

| Term | Definition |
| --- | --- |
| Core | Gold Valley Bot Core (`gvs-core-bot`), the shared base image all bots are built on |
| Bot pack | The `/bot/` directory contents copied onto Core: `bot.yaml`, `role.md`, `skills/`, `tools/`, `services/`, `theme.yaml`, `Dockerfile` |
| Role | The bot's system prompt in `role.md`, defining its personality and capabilities |
| Tool | A function registered with `@tool()` that the model can call during chat |
| Service | A FastAPI router mounted under `/r/<slug>/` for bot-specific web pages |
| Stub LLM | Core's test model that echoes tool calls without calling an AI provider |
| Demo manuals | Bundled coffee-shop manuals in `bot/demo/manuals/` shown until the owner adds their own |
| Fence | XML-like tags wrapping manual excerpts to mark them as untrusted data |
| Actor | The authenticated user making a request; `"visitor"` or `""` means not signed in |
| CORE_SHA | The pinned commit of gvs-core-bot that tests run against |
| Walkthrough | The `scripts/manuals-expert-steps.sh` script that tests a built Docker image end-to-end |
