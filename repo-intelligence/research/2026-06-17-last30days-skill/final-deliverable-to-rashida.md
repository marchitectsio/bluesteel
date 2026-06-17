# Final Deliverable to Rashida — Manual Pilot Recovery

Research date: 2026-06-17

## 1. Selected repository

Selected repository: `mvanhorn/last30days-skill`

Repository URL: https://github.com/mvanhorn/last30days-skill

Reason: this is the exact `/last30days` tool requested for Phase 1, and it is the strongest corrected pilot target because the research system cannot be proven until this skill itself is understood and tested.

## 2. Executive brief

Use `executive-brief.md` in this folder. Recommendation: test. The repository is directly relevant and active, but the skill was not successfully installed or executed in this environment.

## 3. Claims table

Use `claims-table.md` in this folder. Highest-confidence findings: optional source requirements are documented; Claude Code marketplace install path is documented; the Codex `npx skills` path is contradicted in this environment by npm `403 Forbidden`; base-source execution remains unverified until a live run succeeds.

## 4. NotebookLM audio

NotebookLM audio was not generated inside this environment. Use `notebooklm-source-pack.md` as the upload source and the included NotebookLM instruction to create the 8 to 10 minute executive audio briefing.

## 5. Setup report

### Commands used

```bash
npx skills add mvanhorn/last30days-skill -g
npx -y skills add mvanhorn/last30days-skill --agent codex
npx -y skills add mvanhorn/last30days-skill --agent claude-code
npm view @mvanhorn/last30days-skill name version description --json
npm search last30days skills --json
curl -I -L https://github.com/mvanhorn/last30days-skill/archive/refs/heads/main.zip
```

### Sources successfully accessed

- GitHub web page for `mvanhorn/last30days-skill`.
- Raw README for `mvanhorn/last30days-skill`.
- Raw runtime `SKILL.md` for `mvanhorn/last30days-skill`.
- Web search results for `last30days-skill`, OpenClaw, Hermes Agent, Paperclip, agent-skill ecosystems, and related comparison articles.

### Sources requiring keys or working install

- Live `/last30days` engine output.
- Reddit collector output.
- Hacker News collector output.
- Polymarket collector output.
- GitHub collector output through the skill.
- X, YouTube, TikTok, Instagram, Threads, Pinterest, Bluesky, Perplexity, and Brave Search optional sources.

### Errors encountered

- npm registry access to the `skills` package returned `403 Forbidden`.
- Alternate `npx` install attempts with explicit `--agent` targets also returned `403 Forbidden`.
- Local shell GitHub clone/download attempts returned HTTP tunnel `403`.
- NotebookLM audio generation was outside the available tool environment.

### Recommended Phase 2 automation

1. Add a preflight script that checks `npx skills`, `claude`, `clawhub`, Python, Node, and browser/key availability.
2. Add a raw-output archive folder for successful `/last30days` runs.
3. Add a fallback collector using GitHub API, Hacker News API, Reddit JSON, and Polymarket public endpoints when the skill cannot install.
4. Add source manifests with URL, access method, timestamp, and confidence level.
5. Add a validator that fails the pilot if a report claims live `/last30days` output without an engine footer or raw output file.
