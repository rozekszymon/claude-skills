# Contributing

Ideas and fixes are welcome.

- **A new skill**: open an issue first with the procedure it captures and where it was used for real.
  Skills here come from work that shipped, not from theory.
- **A fix**: if a skill gave Claude a wrong or outdated instruction, open a pull request that changes the rule
  and says what happened (versions, error message).

Basic skills live in `skills/basic/<name>/` and must work on their own. Composite skills live in
`skills/composite/<name>/`, start with a discovery interview, and refer to basic skills by name instead of copying
their rules. Add a link in `.claude/skills/` for every new skill.

Each skill has a `SKILL.md` with `name` and `description` front matter, written as rules and
steps, under about 150 lines. Helper files (templates, scripts) sit next to it. No secrets, IDs, client or
company names, in text or in images.
