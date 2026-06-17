# Sources — mvanhorn/last30days-skill Corrected Pilot

Research date: 2026-06-17

## Primary sources

- Official GitHub repository: https://github.com/mvanhorn/last30days-skill
- Official README raw file: https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/README.md
- Official runtime skill spec: https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/skills/last30days/SKILL.md

## Relevant official facts captured

- Repository description: AI agent skill for researching recent topic discussion across Reddit, X, YouTube, Hacker News, Polymarket, GitHub, and the web.
- Public GitHub metadata observed on 2026-06-17: 43.5k stars, 3.6k forks, 642 commits, 87 issues, 88 pull requests, MIT license.
- README install path for Codex-compatible Agent Skills hosts: `npx skills add mvanhorn/last30days-skill -g`.
- README install path for Claude Code marketplace: `/plugin marketplace add mvanhorn/last30days-skill` followed by `/plugin install last30days`.
- README says Reddit, Hacker News, Polymarket, and GitHub work immediately.
- README says optional sources require browser sessions, tooling, or API keys.
- SKILL metadata lists optional environment variables including `SCRAPECREATORS_API_KEY`, `OPENAI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, `PARALLEL_API_KEY`, `BRAVE_API_KEY`, `APIFY_API_TOKEN`, `AUTH_TOKEN`, `CT0`, `BSKY_HANDLE`, `BSKY_APP_PASSWORD`, and `TRUTHSOCIAL_TOKEN`.

## Local commands attempted

```bash
npx skills add mvanhorn/last30days-skill -g
npx -y skills add mvanhorn/last30days-skill --agent codex
npx -y skills add mvanhorn/last30days-skill --agent claude-code
git clone https://github.com/nousresearch/hermes-agent.git
```

## Local access errors

- npm registry access to the `skills` package returned `403 Forbidden`.
- Direct GitHub clone over local shell returned `CONNECT tunnel failed, response 403`.
- Web browsing access to GitHub pages and raw GitHub content worked.

## Not accessed

- Live Reddit collector output.
- Live Hacker News collector output.
- Live Polymarket collector output.
- Live GitHub API output from the installed skill.
- X, YouTube, TikTok, Instagram, Threads, Pinterest, Bluesky, Perplexity, or Brave Search collector output.
- NotebookLM audio generation.

## Additional recovery sources used for manual command results

- GitHub repository search result for `mvanhorn/last30days-skill`, including README snippets and repository metadata.
- Official `last30days-skill` releases search result, including v3 source coverage and comparison-mode claims.
- YouTube search result for Paperclip growth discussion.
- Reddit search result for OpenClaw versus Hermes positioning.
- Medium search result describing AI-agent star-race momentum.
- Economic Times result describing OpenClaw's ClawHub launch and GitHub star traction.
- TechRadar result describing OpenClaw use cases and security cautions.
- GitHub topic result for `prompt-security/clawsec` as supporting agent-security infrastructure.
