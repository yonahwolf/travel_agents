# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Four Claude Code subagent definitions for trip planning, plus a shared profile template. No code — each `.md` is an agent (YAML frontmatter: `name`, `description`, `tools`, `model`, `color`; body: the system prompt). `README.md` documents each agent in detail.

| File | Role |
|---|---|
| `travel-profile-manager.md` | Finds gaps in the profile (Critical / Recommended / Optional) and fills them interactively |
| `flight-searcher.md` | Cash vs. miles vs. transferable-points comparison |
| `lodging-searcher.md` | Hotels (with elite perks) vs. Airbnb/VRBO, driven by group size |
| `car-rental-searcher.md` | Rental rates plus credit-card CDW analysis (haiku model) |
| `travel-profile.md` | Template profile: YAML frontmatter data + `profile_gaps` flags |

## Installed copies

These agents are installed at `~/.claude/agents/*.md` and the live profile is at `~/.claude/travel-profile.md`. The installed agents are copied, not symlinked. After editing an agent here, re-copy it:

```bash
cp travel-profile-manager.md flight-searcher.md lodging-searcher.md car-rental-searcher.md ~/.claude/agents/
```

Never copy `travel-profile.md` over `~/.claude/travel-profile.md`; that would wipe the user's real data. The repo copy is a template. Keep real account numbers and balances out of this repo.

## Conventions

- Agents read the profile path `~/.claude/travel-profile.md`. If you rename a profile field, update every agent that reads it and the `profile_gaps` flags.
- Search agents are limited to `WebSearch, WebFetch, Read`. Only the profile manager writes.
- Each search agent ends with a comparison table and one clear best-value recommendation. Keep that output contract when editing.
