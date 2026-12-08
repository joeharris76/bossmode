# Bossmode skill repository instructions

## Authority

- `.agents/skills/bossmode/SKILL.md` in this repository is the canonical source for the Bossmode skill.
- This repository is the sole editable authority for the Bossmode skill.
- `.agents/skills/shared-agent-execution/` is a generated copy from the skill-sync-skills catalog,
  pinned in `skill-sync.conf`. Do not edit it here; change the catalog, bump `rev`, and run `skill-sync apply`.
- Do not create a second editable authority or distribution source.

## Repository scope

- This repository contains the canonical Bossmode skill, a pinned copy of the sibling `shared-agent-execution` skill, and minimal supporting documentation.
- Runtime, package, database, CLI, scheduler, and Python code do not belong here.
- Keep the README and repository instructions minimal.
- Preserve local `.bossmode/`, `.tractable/`, and `_project/` state. Do not delete or commit it.

## Change safety

- Update the Bossmode skill only in this repository.
- Stage changed paths explicitly. Never use `git add -A`.
- Preserve unrelated work and use the repository's normal worktree and review safeguards.
