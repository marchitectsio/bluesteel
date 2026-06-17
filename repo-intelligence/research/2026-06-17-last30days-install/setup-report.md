# Setup Report — Phase 1

Research date: 2026-06-17

## Commands used

```bash
npx skills add mvanhorn/last30days-skill -g
npx -y skills add mvanhorn/last30days-skill --agent codex
npx -y skills add mvanhorn/last30days-skill --agent claude-code
npm view @mvanhorn/last30days-skill name version description --json
npm search last30days skills --json
curl -I -L https://github.com/mvanhorn/last30days-skill/archive/refs/heads/main.zip
```

## Result

The installation command was attempted from `/workspace/bluesteel` but failed with an npm registry `403 Forbidden` error while requesting `https://registry.npmjs.org/skills`.

Because the `/last30days` command was not installed in this Codex session, the requested slash-command runs could not be executed directly. A corrected manual recovery pilot was created under `research/2026-06-17-last30days-skill/` using the official GitHub page, README, and runtime `SKILL.md` instead of fabricated slash-command output:

```text
/last30days AI coding repositories gaining momentum
/last30days OpenClaw vs Hermes vs Paperclip
```

## Sources successfully accessed

- GitHub web page for `mvanhorn/last30days-skill`: https://github.com/mvanhorn/last30days-skill
- Raw README for `mvanhorn/last30days-skill`: https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/README.md
- Raw runtime skill spec: https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/skills/last30days/SKILL.md
- Web search results for `last30days-skill`, OpenClaw, Hermes Agent, and Paperclip comparison terms.

## Sources requiring keys or access

- npm package install path for `skills` returned `403 Forbidden` in this environment.
- `npm view`, `npm search`, and alternate `npx -y skills add ... --agent ...` attempts also returned npm `403 Forbidden`.
- Local `curl`/clone access to GitHub returned `CONNECT tunnel failed, response 403`, while web browsing access to GitHub pages and raw files worked.
- GitHub API access was not used; unauthenticated web pages were used instead.

## Errors encountered

- `npx skills add mvanhorn/last30days-skill -g` failed with npm `E403`.
- `npx -y skills add mvanhorn/last30days-skill --agent codex` failed with npm `E403`.
- `npx -y skills add mvanhorn/last30days-skill --agent claude-code` failed with npm `E403`.
- Local GitHub clone/download attempts failed with HTTP tunnel `403`.
- The `/last30days` slash command was therefore unavailable in the Codex terminal.

## Recommended Phase 2 automation

1. Pin and document the exact installer package or binary that provides the `skills` CLI.
2. Add an install verification step such as `command -v last30days` or `skills list`.
3. Add fallback web/API collectors for GitHub, Reddit, Hacker News, and Polymarket when the slash command is unavailable.
4. Store raw collector outputs under `research/YYYY-MM-DD-repository-name/raw/` for auditability.
5. Add a script that generates the six required pilot files from a normalized source manifest.
