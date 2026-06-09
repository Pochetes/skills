# skills

My central agent-skills repo — a dotfiles-style single source of truth for every coding agent I use (Claude Code, Claude Desktop, Cursor, Cursor CLI, Codex, Codex CLI).

Each skill lives in its own folder with a `SKILL.md` ([Agent Skills format](https://code.claude.com/docs/en/skills)), so the same skills work across agents.

## How agents reference this repo

Each agent's user-level skills directory contains symlinks into this repo:

| Agent | Skills directory |
|---|---|
| Claude Code / Claude Desktop | `~/.claude/skills/` |
| Cursor (app + CLI) | `~/.cursor/skills/` |
| Codex (app + CLI) | `~/.codex/skills/` |

To add a skill to an agent:

```sh
ln -s ~/Programming/ai/skills/<skill-name> ~/.claude/skills/<skill-name>
```

## Skill sources

Most skills here were installed from public skill repos (provenance tracked in `.skill-lock.json`), including:

- [mattpocock/skills](https://github.com/mattpocock/skills) — `prototype`, `tdd`, `caveman`, `grill-me`, `grill-with-docs`, `triage`, `zoom-out`, `diagnose`, `to-prd`, `improve-codebase-architecture`, and more
- [anthropics/skills](https://github.com/anthropics/skills) — `frontend-design`
- [ibelick/ui-skills](https://github.com/ibelick/ui-skills) — `baseline-ui`, `fixing-accessibility`, `fixing-metadata`, `fixing-motion-performance`
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — `find-skills`
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — `seo-audit`, `copywriting`
- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) — `obsidian-*`, `json-canvas`, `defuddle`
