# Is It Available

An Agent Skill that makes your AI coding agent check whether a third-party service is available in your country **before** it recommends it.

Built after wasting time researching Polar, only to find it wasn't available in my country. This skill catches that upfront: before the agent suggests a payment provider, SaaS, API, or other geo-gated service, it does a live web check against your country (default: Ghana, overridable per request) and either confirms availability or proposes an in-country alternative.

## Install

Works with Claude Code, Cursor, Windsurf, and other agents that support the Agent Skills format.

```
npx skills add grascya/is-it-available
```

Or copy the `is-it-available/` folder manually into your agent's skills directory:
- Claude Code: `.claude/skills/` (project) or `~/.claude/skills/` (personal)
- Cursor: `.cursor/skills/` (project) or `~/.cursor/skills/` (personal)
- Other agents: check your agent's docs for its skills directory

Set your home country in `config.md`.

## Files

- `SKILL.md` - the skill instructions (auto-invoked)
- `config.md` - your default country
- `references/verification-guide.md` - where to verify and how to find alternatives
