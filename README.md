# skill-vet

A personal [Claude Code](https://docs.claude.com/en/docs/claude-code) skill.

**What it does:** Evaluate an external Claude Code skill, plugin, or MCP server (usually a GitHub URL) before installing it. Use when the user says "look at this skill", "evaluate whether these skills would be useful", "install this skill", or pastes a repo/marketplace link. Produces a verdict (install / skip / install-modified) with reasoning, then installs cleanly on approval.

## Install

Copy the `skill-vet/` directory into your Claude Code skills folder:

```
~/.claude/skills/skill-vet/SKILL.md          # user-level (all projects)
<project>/.claude/skills/skill-vet/SKILL.md  # project-level
```

Claude discovers it automatically and invokes it on the trigger phrases in the skill's description, or on `/skill-vet`.
