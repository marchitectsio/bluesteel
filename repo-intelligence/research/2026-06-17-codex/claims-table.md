# Claims Table — NousResearch/hermes-agent

Research date: 2026-06-17

| Claim | Claim source | Evidence found | Evidence type | Assessment |
|---|---|---|---|---|
| Hermes is a self-improving AI agent with a built-in learning loop. | README marketing copy | README states skill creation, skill improvement, memory nudges, past-conversation search, and user modeling. Source behavior not verified locally. | Documentation / creator claim | Partially supported |
| It can run on a $5 VPS, GPU cluster, or serverless infrastructure that costs nearly nothing when idle. | README | README states these deployment options. No local deployment, invoice, or benchmark was verified. | Documentation / promotional claim | Unverified |
| It supports many model providers and custom endpoints. | README | README lists Nous Portal, OpenRouter, NovitaAI, NVIDIA NIM, Xiaomi MiMo, z.ai/GLM, Kimi/Moonshot, MiniMax, Hugging Face, OpenAI, and custom endpoints. | Documentation | Supported |
| It provides a terminal interface with slash commands and streaming tool output. | README | README describes TUI features and lists shared slash commands. Repository tree includes `hermes_cli` and CLI-related files. | Documentation and source surface | Partially supported |
| It supports messaging through Telegram, Discord, Slack, WhatsApp, Signal, Email, and CLI. | README | README lists messaging platforms and gateway commands. Repository tree includes `gateway`. | Documentation and source surface | Partially supported |
| It includes scheduled automations. | README | README states built-in cron scheduler. Repository tree includes `cron`. | Documentation and source surface | Partially supported |
| It can spawn isolated subagents for parallel workstreams. | README | README states subagent delegation. No code path or runtime behavior was verified locally. | Documentation | Unverified |
| It runs on Linux, macOS, WSL2, Termux, and native Windows. | README | README provides install commands and Windows notes. No platform install test was completed. | Documentation | Partially supported |
| It avoids model lock-in. | README | README documents multiple providers and `hermes model`. Source implementation not locally verified. | Documentation | Partially supported |
| It is MIT licensed. | GitHub repository page | GitHub page labels the repository with MIT license. | Repository metadata | Supported |
| It is ready for organizations without additional review. | Inference sometimes implied by broad operational positioning | Gateway, tools, messaging, credentials, external APIs, and scheduled automations create security and governance questions. | Analyst inference | Qualified |
