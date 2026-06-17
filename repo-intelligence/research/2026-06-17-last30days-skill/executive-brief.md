# Executive Intelligence Brief — mvanhorn/last30days-skill

Research date: 2026-06-17

## 1. Executive finding

`mvanhorn/last30days-skill` is the corrected Phase 1 pilot target. The earlier Hermes Agent pilot was a useful placeholder, but it did not directly test the system Rashida asked to prove. `/last30days` is the actual research skill requested for the workflow, so the better manual recovery approach is to evaluate the skill itself: what it claims, what sources it covers, what works without keys, what requires credentials, and what remains unverified when installation is blocked.

The recommendation is to test, not deploy. The repository has strong visible momentum, extensive documentation, a clear operating use case, and direct relevance for marketers, strategists, founders, operators, and technical researchers. However, this environment blocked both `npx skills add` and direct clone access, so runtime behavior was not proven here.

## 2. What the repository does

`/last30days` is an agent skill for recency-focused research. Its stated job is to search recent discussion and activity across social, developer, prediction-market, video, and web sources, then synthesize a grounded brief. The README positions it as an alternative to static SEO-style search because it emphasizes what people recently engaged with: Reddit upvotes, X likes, YouTube transcripts, TikTok engagement, Hacker News discussion, Polymarket odds, GitHub release and PR activity, and web coverage.

For the repo-intelligence workflow, this matters because repository selection is not just a GitHub star-count exercise. The goal is to identify repositories gaining momentum across communities, then choose one that has enough documentation and source evidence for deeper verification.

## 3. Why it matters now

AI tooling changes quickly. Static model knowledge and old blog posts are often behind the actual market conversation. A tool that can search recent social and developer signals can help a team detect what practitioners are adopting, complaining about, comparing, or abandoning.

That is useful for a strategist preparing a market brief, a marketer identifying rising terms, an operator evaluating tools, a founder tracking competitive movement, or an analyst deciding which repository deserves a deeper review.

## 4. Evidence of current momentum

The public GitHub page showed 43.5k stars, 3.6k forks, 642 commits, 87 issues, and 88 pull requests. The repository also exposes docs, tests, fixtures, changelog, configuration files, and the runtime skill under `skills/last30days`. Search results showed current trend pages and social mention summaries for the repository.

These are meaningful momentum signals. They are not proof of accuracy. Popularity shows attention; adoption decisions still require test runs, source review, output quality checks, and privacy review.

## 5. How the system works in plain English

The documented workflow is straightforward. A user installs the skill into an agent host such as Codex, Claude Code, Cursor, Copilot, Gemini CLI, or OpenClaw. The user then types a command such as `/last30days AI coding repositories gaining momentum` or `/last30days OpenClaw vs Hermes vs Paperclip`.

The skill is supposed to resolve the topic, search relevant platforms, score results by engagement and relevance, cluster similar findings, and produce a synthesis. For comparisons, the README says v3 can run entity-aware subqueries in one pass and create a side-by-side synthesis.

Base sources are documented as Reddit, Hacker News, Polymarket, and GitHub. Additional sources require setup: X/browser sessions, YouTube tooling, ScrapeCreators for several social platforms, OpenRouter for Perplexity, Brave Search for web search, and Bluesky credentials for Bluesky.

## 6. Strongest practical applications

The strongest business uses are:

1. repository momentum scans before investing analysis time;
2. competitor and tool comparisons;
3. sales-call or meeting preparation;
4. market narrative monitoring;
5. prompt and workflow research;
6. launch and reaction tracking;
7. customer-problem discovery from recent complaints;
8. source packs for NotebookLM or executive briefings.

For Rashida's workflow, the best first use is exactly the requested pilot: identify AI coding repositories gaining recent momentum, rank candidates, select one, then perform source-grounded analysis.

## 7. Required services, keys, dependencies, and costs

The documented base path requires the Agent Skills installer and a compatible host. The README says Codex can use `npx skills add mvanhorn/last30days-skill -g`, while Claude Code can use a marketplace install. In this environment, the `npx` path failed because npm registry access to the `skills` package returned `403 Forbidden`.

The README says Reddit, Hacker News, Polymarket, and GitHub require no configuration. Optional sources can require browser login, `yt-dlp`, ScrapeCreators, OpenRouter, Brave Search, Bluesky app password, and other tokens. Costs depend on the optional sources used. Free-source mode should be tested first.

## 8. Verified limitations

The largest limitation is environmental: the skill could not be installed or executed here. Therefore, no actual `/last30days` report was generated. The pilot artifacts in this folder are a manual recovery analysis, not a successful skill output.

Second, documentation is not execution. Claims about source coverage, intelligent resolution, single-pass comparisons, and tests passing remain partially verified or unverified until the tool runs in a working host.

Third, optional sources introduce privacy and cost risks. Bringing browser sessions and API keys into a research tool can expose queries, tokens, social accounts, and sensitive topics if not isolated.

## 9. Claims requiring further proof

The following need a real run:

- base-source operation without keys;
- actual output quality for `AI coding repositories gaining momentum`;
- actual comparison quality for `OpenClaw vs Hermes vs Paperclip`;
- accuracy of GitHub stars, forks, releases, issues, and PR activity;
- source freshness across Reddit, Hacker News, Polymarket, and GitHub;
- performance and reliability of the comparison engine;
- whether generated NotebookLM source packs remain grounded and citation-safe.

## 10. Commercial or operating implications

If the skill works as documented, it could become the front end of a useful research system. The commercial value is not the slash command itself; it is the repeatable operating workflow it enables: find momentum, pick a target, inspect claims, write an executive brief, package sources, and produce an audio briefing.

This is valuable to non-developers because it turns open-source repository evaluation into a business-intelligence product. It can help teams decide what to test, what to ignore, what to monitor, and where opportunities are forming.

## 11. Recommendation: use now, test, monitor, or skip

Recommendation: test.

Do not skip the project. It is directly relevant and active. Do not declare it production-ready either. The next correct step is to install it in an environment where the Agent Skills CLI or Claude Code marketplace is available, run the two requested commands, save raw outputs, and rerun repository selection from real collector data.

## 12. Sources and research date

Research date: 2026-06-17. Sources used: official GitHub repository page, official README, official runtime `SKILL.md`, search results for the repository, and local command output documenting install failures.
