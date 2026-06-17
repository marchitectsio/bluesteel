# NotebookLM Source Pack — Corrected `/last30days` Pilot

Research date: 2026-06-17

## 1. Executive brief

Use `executive-brief.md` from this folder as the primary narrative source. Core finding: `mvanhorn/last30days-skill` is the correct pilot target because it is the actual tool Rashida asked to prove. It should be tested in a working install environment before being used for production research.

## 2. Manual `/last30days` brief

Use `last30days-brief.md` from this folder. It explains why the earlier Hermes pilot was replaced with a corrected pilot focused on `last30days-skill` itself. The native slash command did not run because the Agent Skills installer was blocked by npm `403 Forbidden`.

## 3. Manual recovery command results

Use `manual-last30days-results.md` as the closest available recovery output for the two requested commands: `/last30days AI coding repositories gaining momentum` and `/last30days OpenClaw vs Hermes vs Paperclip`. Treat it as manually recovered evidence, not native engine output.

## 4. Claims table

Use `claims-table.md`. Key assessments:

- Supported: documented optional source requirements and Claude Code install path.
- Partially supported: source coverage, HTML briefs, tests passing, and documented implementation surface.
- Qualified: privacy claims because optional providers can receive queries or content.
- Contradicted in this environment: Codex installation via `npx skills add` because npm blocked the package.
- Unverified: live collector quality, comparison quality, intelligent pre-search behavior, and source freshness.

## 5. Official README summary

The README describes `/last30days` as a research skill that searches recent social, developer, video, market, and web signals, then synthesizes a brief. It documents install paths for Claude Code, Codex-compatible Agent Skills hosts, claude.ai web upload, and OpenClaw. It states that Reddit, Hacker News, Polymarket, and GitHub work immediately, while optional sources need keys, browser sessions, or additional tooling.

## 6. Runtime skill spec summary

The runtime `SKILL.md` identifies the skill as version `3.3.2` and lists sources including Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web. Its metadata lists optional environment variables for ScrapeCreators, OpenAI, xAI, OpenRouter, Parallel, Brave, Apify, X browser tokens, Bluesky, and Truth Social.

## 7. Latest release notes

Release notes were not fully inspected. The public GitHub page and search results referenced recent release activity, including `v3.3.0` as a May 2026 release. Add full changelog review before final publication.

## 8. Selected source-code explanation

Local source code was not cloned. Public repository surface shows the skill directory, tests, docs, fixtures, hooks, project metadata, and lockfile. This supports project structure but does not verify runtime behavior.

## 9. Important issues and discussions

The public GitHub page showed visible issue and pull request counts. Specific issues, recurring complaints, and PR review themes were not triaged. This must be completed in a fully network-enabled environment or through GitHub API access.

## 10. License and dependency summary

The repository is MIT licensed. Documented dependency surfaces include Agent Skills CLI, compatible agent host, optional `yt-dlp`, optional browser sessions, optional ScrapeCreators API, optional OpenRouter API, optional Brave Search API, optional Bluesky app password, and other optional tokens.

## 11. NotebookLM instruction

Create an 8 to 10 minute executive audio briefing.

The audience consists of strategists, marketers, operators, founders, and technically curious business owners.

Organize the discussion around:

1. What `/last30days` does
2. Why it matters for repository intelligence now
3. How it works in practical terms
4. Where business and operating value exists
5. Which claims are verified by documentation
6. Which claims remain unverified until a live run succeeds
7. Costs, dependencies, privacy considerations, and implementation risks
8. Three concrete use cases
9. Final assessment: test, then automate

Clearly distinguish creator claims, documentation-supported findings, source-surface findings, community momentum signals, and analyst conclusions. Avoid treating repository popularity as proof of output quality.
