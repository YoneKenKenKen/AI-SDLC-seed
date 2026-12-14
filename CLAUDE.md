@AGENTS.md

## Claude Code only

- **Skills.** Claude Code loads skills from `.claude/skills/`, which also
  makes them available as slash commands (for example `/start-ticket`). That
  folder is generated, not maintained: if it is missing, or differs from
  `.agents/skills/`, copy every skill folder from `.agents/skills/` into
  `.claude/skills/` unchanged, then tell the user to restart the session so
  the skills load. Never edit files in `.claude/skills/` directly.
- Everything else, including all workflow rules, is in `AGENTS.md` above.
