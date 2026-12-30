# skills

[![skills.sh](https://skills.sh/b/pikcloud/skills)](https://skills.sh/pikcloud/skills)

Agent Skills published by [PikPak](https://mypikpak.com). Each skill teaches an AI
coding agent (Claude Code, Codex, Cursor, opencode, Gemini CLI, …) how to drive one
of our tools.

## Install

```bash
# pick skills interactively
npx skills add pikcloud/skills

# see what is in here first
npx skills add pikcloud/skills --list

# install one skill, globally, for Claude Code, no prompts
npx skills add pikcloud/skills --skill pikpak-cli -g -a claude-code -y
```

`npx skills` is the [open agent skills CLI](https://github.com/vercel-labs/skills); it
installs into whichever agents it finds on your machine.

## Skills

| Skill | What it does |
|---|---|
| [`pikpak-cli`](skills/pikpak-cli/) | Search PikPak files and folders by name, find copies by exact file hash (GCID), cloud-download magnets/torrents, manage tasks, stream videos, upload/download, share and restore, organize files, and manage accounts and tokens. |

## Layout

One directory per skill under `skills/`, with `SKILL.md` at its root:

```
skills/
  <skill-name>/
    SKILL.md      # required: YAML frontmatter + instructions
    references/   # optional: detail files the agent loads on demand
    scripts/      # optional: executable helpers shipped with the skill
    assets/       # optional: templates and other resources
```

- The directory name is the skill name: kebab-case, and it **must** equal the
  frontmatter `name`.
- `npx skills add pikcloud/skills --skill <name>` resolves skills by that name, so
  adding a skill is just adding a directory — no index file to update.

## Frontmatter

Follows the [Agent Skills specification](https://agentskills.io/specification). Only
these top-level keys are allowed: `name`, `description`, `license`, `compatibility`,
`metadata`, `allowed-tools`.

```markdown
---
name: my-skill
description: |
  What the skill does, and the situations that must trigger it.
metadata:
  version: "1.0.0"
---

# My Skill

Instructions for the agent…
```

- `name`: ≤64 chars, `[a-z0-9][a-z0-9._-]*`, unique in this repo.
- `description`: **≤1024 chars**. This is the only text an agent sees when deciding
  whether to load the skill, so spell out the trigger conditions, not just the
  feature list. Over the limit the skill gets rejected or truncated.
- `metadata.version`: SemVer, quoted (`"1.0.0"` — unquoted `1.0` parses as a number).
  Bump it on every content change.

## Adding a skill

1. `mkdir -p skills/<name>` and write `SKILL.md` (or run `npx skills init <name>`).
2. Add a row to the **Skills** table above.
3. Open a PR against `main`. Merging is the release: skills.sh indexes the public
   repo and `npx skills add pikcloud/skills` serves the new skill immediately.

## Keeping `pikpak-cli` in sync

`skills/pikpak-cli/SKILL.md` is a copy of `skills/SKILL.md` in the `pikpak-cli`
repository, which packs the same file into the `pikpak.skill` archive that
`pikpak skill install` downloads. Edit it there, then copy it here, so both
distribution channels ship identical instructions.
