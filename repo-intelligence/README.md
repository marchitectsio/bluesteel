# Repo Intelligence

Manual pilot workspace for identifying repositories with recent momentum, verifying creator claims against documentation/source/community evidence, and preparing executive briefing materials for NotebookLM.

## Current status

The corrected pilot is `research/2026-06-17-last30days-skill/`.

The earlier `research/2026-06-17-codex/` Hermes Agent folder is retained as a superseded first attempt. It should not be treated as the completed pilot because `/last30days` did not install, the selected repository was not cloned, and runtime/source verification was incomplete.

## Workflow

1. Install or otherwise access `/last30days`.
2. Run `/last30days AI coding repositories gaining momentum`.
3. Run `/last30days OpenClaw vs Hermes vs Paperclip`.
4. Rank candidate repositories using momentum, activity, business relevance, and documentation depth.
5. Clone or access the selected repository and inspect claims against source evidence.
6. Produce six pilot artifacts in `research/YYYY-MM-DD-repository-name/`:
   - `last30days-brief.md`
   - `repository-analysis.md`
   - `claims-table.md`
   - `executive-brief.md`
   - `sources.md`
   - `notebooklm-source-pack.md`
7. Add optional recovery artifacts when needed: `manual-last30days-results.md` and `final-deliverable-to-rashida.md`.
8. Use the NotebookLM prompt to generate an executive audio briefing.

## Environment fallback

If `npx skills add mvanhorn/last30days-skill -g` is blocked, do not fabricate slash-command output. Use the official GitHub repository, README, runtime `SKILL.md`, and public metadata to produce a manual recovery analysis that clearly labels unverified runtime claims.
