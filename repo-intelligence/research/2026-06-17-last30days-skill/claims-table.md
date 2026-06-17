# Claims Table — mvanhorn/last30days-skill

Research date: 2026-06-17

| Claim | Claim source | Evidence found | Evidence type | Assessment |
|---|---|---|---|---|
| `/last30days` researches recent discussion across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web. | README and SKILL metadata | README and SKILL metadata list those sources. Runtime execution was not possible here. | Documentation | Partially supported |
| Reddit, Hacker News, Polymarket, and GitHub work immediately with zero configuration. | README | README states those base sources work without configuration. No live run was completed. | Documentation | Unverified |
| Codex can install the skill using `npx skills add mvanhorn/last30days-skill -g`. | README | README documents this install path, but npm returned `403 Forbidden` in this environment. | Documentation plus local command | Contradicted in this environment |
| Claude Code marketplace install is the recommended path. | README | README documents `/plugin marketplace add mvanhorn/last30days-skill` and `/plugin install last30days`. | Documentation | Supported |
| v3 supports shareable HTML briefs. | README | README documents `--emit=html`, saved files, inline CSS, offline viewing, and no JavaScript. | Documentation | Partially supported |
| v3 performs intelligent pre-search resolution. | README | README describes entity resolution for people, repos, communities, handles, and hashtags. Source execution not verified. | Documentation | Unverified |
| v3 supports single-pass comparisons. | README | README says comparison runs use entity-aware subqueries and can run in about three minutes. No benchmark was run. | Documentation / promotional claim | Unverified |
| GitHub person-mode can report PR velocity and repo activity. | README | README describes author-scoped GitHub queries and PR merge summaries. No live query was run. | Documentation | Unverified |
| The project has 1,012 tests passing. | README | README states 1,012 tests passing and repository surface includes `tests` and `test-run.log`. Local tests were not executed. | Documentation and source surface | Partially supported |
| Optional sources require keys or browser sessions. | README and SKILL metadata | README lists ScrapeCreators, OpenRouter, Brave Search, Bluesky, and browser login requirements; SKILL metadata lists optional env vars. | Documentation | Supported |
| Research stays on the user's machine with no tracking or analytics. | README / project marketing | README claims no tracking/analytics. Optional third-party APIs may still receive queries or content. | Documentation plus analyst inference | Qualified |
| The tool is ready for organizational use without privacy review. | Implied adoption framing | Browser sessions, API keys, provider calls, saved briefs, and research topics can expose sensitive information. | Analyst inference | Qualified |
