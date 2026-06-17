# /last30days Brief — Manual Recovery Run

Research date: 2026-06-17
Selected repository: `mvanhorn/last30days-skill`
Repository URL: https://github.com/mvanhorn/last30days-skill

## Recovery approach

The native `/last30days` command still could not be installed through `npx skills add` because npm registry access to the `skills` package returned `403 Forbidden`. Instead of pretending the slash command ran, this recovery pass uses the official repository README and public GitHub metadata as the source of truth for a manual pilot.

## Why this repository was selected

`mvanhorn/last30days-skill` is the best corrected pilot target because it is the exact tool requested for Phase 1. Analyzing the tool itself gives Rashida a grounded answer about whether the proposed research system is ready, what it claims to collect, what runs without keys, what requires configuration, and what still cannot be proven in this environment.

## Momentum evidence

The public GitHub page for `mvanhorn/last30days-skill` showed 43.5k stars, 3.6k forks, 642 commits, 87 open issues, 88 pull requests, MIT license, and release information indicating `v3.3.0` as a recent release. Search results and trend pages also described active discussion around the repository and recent social mentions.

## Candidate comparison

| Candidate | Repository URL | Project purpose | Momentum evidence | Primary audience | Business relevance | Concern | Recommendation |
|---|---|---|---|---|---|---|---|
| last30days-skill | https://github.com/mvanhorn/last30days-skill | Agent skill for recency-focused research across social, developer, market, video, and web sources. | 43.5k stars, 3.6k forks, 642 commits, visible issues/PRs, recent release notes, current discussion. | Strategists, marketers, operators, founders, analysts, technical researchers. | Direct fit for repository-intelligence, market scans, sales prep, tool comparisons, and trend monitoring. | Installer blocked in this environment; some sources need keys or browser sessions. | Analyze now. |
| OpenClaw | Mentioned in last30days README examples and ecosystem references. | Agent execution layer and OpenClaw-compatible skill host. | README states OpenClaw is a first-class citizen and gives OpenClaw install path. | Agent builders and technical operators. | Useful if the team wants an execution surface for agent workflows. | Separate product; not the requested research system itself. | Monitor. |
| Hermes Agent | Mentioned in install article/search results as a host where last30days can run. | Persistent AI agent / host environment. | Search results and third-party posts show current attention. | Technical operators and AI-agent users. | Could host the research skill later. | Earlier analysis overreached without local clone. | Monitor. |
| Paperclip | Mentioned in README comparison examples as a repository that `/last30days` can resolve. | Agent organization/work tracking layer. | README uses it as an example entity resolved by v3. | Agent teams. | Could be compared in later research. | Not the core Phase 1 tool. | Monitor. |
| Printing Press | Listed on the maintainer profile as another project. | Generates CLIs for APIs. | Maintainer profile shows significant stars. | Developers and automation builders. | Useful later for automation, not for the manual pilot. | Out of scope for Phase 1. | Skip for now. |

## Corrected pilot selection

Analyze `mvanhorn/last30days-skill` now. It is the requested tool, has strong visible momentum, documents source coverage, documents install methods, exposes key requirements, and provides enough repository surface for a source-grounded readiness assessment.
