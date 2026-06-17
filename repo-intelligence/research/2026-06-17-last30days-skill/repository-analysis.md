# Repository Analysis — mvanhorn/last30days-skill

Research date: 2026-06-17
Repository: https://github.com/mvanhorn/last30days-skill

## Access and methodology

Local `npx skills add` and `git clone` were blocked by environment access restrictions. This analysis therefore uses the official public GitHub page, official README, and official `skills/last30days/SKILL.md` content accessed through web tooling.

## Repository surface

The public GitHub page identifies the repository as `mvanhorn/last30days-skill`, public, MIT licensed, with visible folders including `.agents/plugins`, `.claude-plugin`, `.github`, `docs`, `fixtures`, `hooks`, `media/pr-assets`, `skills/last30days`, and `tests`. Visible root files include `AGENTS.md`, `CHANGELOG.md`, `CLAUDE.md`, `CONCEPTS.md`, `CONFIGURATION.md`, `CONTRIBUTORS.md`, `HERMES_SETUP.md`, `LICENSE`, `README.md`, `gemini-extension.json`, `pyproject.toml`, `test-run.log`, and `uv.lock`.

## Creator claims

The README describes `/last30days` as an AI agent-led search engine scored by upvotes, likes, and real money rather than editors. It claims the skill searches Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web, then synthesizes a grounded brief.

The README says Reddit, Hacker News, Polymarket, and GitHub work immediately with zero configuration. It also says running the skill once can unlock X, YouTube, TikTok, and more through setup.

The README claims v3 adds shareable HTML briefs, intelligent search, cross-source cluster merging, single-pass comparisons, auto-discovered competitor comparisons, GitHub person-mode, ELI5 mode, resilient Reddit, per-author caps, entity disambiguation, and 1,012 tests passing.

## Demonstrated in documentation

The README documents install paths for Claude Code, Codex/Cursor/Copilot/Gemini and other Agent Skills hosts, claude.ai web upload, and OpenClaw. It states the Codex-compatible install path is `npx skills add mvanhorn/last30days-skill -g` and that updates use `npx skills update last30days -g`.

The README documents source categories and requirements. Free/no-key sources are listed as Reddit with comments, Hacker News, Polymarket, and GitHub. Optional sources include X through browser login, YouTube through `yt-dlp`, Bluesky through an app password, TikTok/Instagram/Threads/Pinterest/YouTube comments through ScrapeCreators, Perplexity through OpenRouter, and web search through Brave Search.

The runtime `SKILL.md` metadata documents optional environment variables including `SCRAPECREATORS_API_KEY`, `OPENAI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, `PARALLEL_API_KEY`, `BRAVE_API_KEY`, `APIFY_API_TOKEN`, `AUTH_TOKEN`, `CT0`, `BSKY_HANDLE`, `BSKY_APP_PASSWORD`, and `TRUTHSOCIAL_TOKEN`.

## Demonstrated in source-code surface

The repository visibly includes `skills/last30days`, `tests`, `docs`, `fixtures`, `hooks`, `pyproject.toml`, `uv.lock`, and `test-run.log`. That supports the existence of an installable skill package, test assets, and Python project metadata. Because local clone was blocked, implementation details inside scripts were not executed or audited line by line.

## Community report

Visible GitHub activity showed 43.5k stars, 3.6k forks, 642 commits, 87 issues, and 88 pull requests. Third-party search results described recent trend attention and social mentions. These are momentum indicators but not quality guarantees.

## Analyst inference

The repository is a stronger Phase 1 pilot than Hermes because it directly implements the requested research workflow. If the install path works in Rashida's normal Codex environment, the skill is likely useful for repository selection, market scanning, and briefing preparation. However, this environment blocked npm and direct GitHub clone traffic, so the manual pilot proves documentation readiness, not runtime readiness.

## Unverified claims

The following remain unverified in this environment:

- that Reddit, Hacker News, Polymarket, and GitHub execute immediately without keys;
- that the engine returns complete and accurate results;
- that single-pass comparison reliably completes in the advertised time;
- that 1,012 tests pass in the current checkout;
- that X, YouTube, TikTok, Instagram, Threads, Pinterest, Bluesky, Perplexity, and web search integrations work under current APIs;
- that output formatting laws are consistently followed by all host agents.

## Setup complexity

The base setup is documented as simple, but advanced coverage requires several external dependencies or credentials. Practical rollout should treat `/last30days` as a staged system: start with free sources, then add X/browser auth, YouTube tooling, ScrapeCreators, OpenRouter, Brave Search, Bluesky, and other providers only when the use case justifies the cost and privacy tradeoff.

## Privacy and security implications

The README says research stays on the user's machine and the project has no tracking or analytics, but queries sent to optional providers necessarily expose some search intent or content to those providers. Browser tokens, API keys, and social sessions should be handled as sensitive credentials. Organizations should isolate the tool in a research workspace and avoid sensitive client data until provider behavior and logging are reviewed.

## Recommendation

Recommendation: test once the installer path works. The repository is relevant, documented, active, and directly aligned with the requested research workflow. It should replace the earlier Hermes pilot as the corrected Phase 1 target.
