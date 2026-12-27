# Skills

Security profiles: core

Published collection of reusable agent skills (`loutab4k/skills`), installed via `npx skills@latest add loutab4k/skills`. `AGENTS.md` is the single project instruction file.

## Structure and conventions

- Each skill lives in `skills/<name>/SKILL.md`, with optional supporting docs in the same directory.
- `<name>` is lowercase kebab-case and matches YAML frontmatter `name: <name>`.
- Every `SKILL.md` starts with YAML frontmatter containing `name` and a concise `description` stating what the skill does and when to trigger it (optional `disable-model-invocation: true` / `argument-hint:` when needed).
- Keep published skills generic and host-independent: never commit `BINDINGS.md`, host-private paths, or secrets. Six skills optionally read a local `BINDINGS.md` beside `SKILL.md` (see `README.md`).

## Downstream sync

- Keep shared agent rules and host bindings in the downstream Dotfiles repository. Only portable skill sources belong here.
- Keep `README.md` in sync when adding, renaming, or removing public skills.
- Keep skill docs in English.
