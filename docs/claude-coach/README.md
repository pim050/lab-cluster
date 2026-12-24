# Claude Coach

A [Claude Code](https://claude.com/claude-code) skill for learning by doing. You solve the assignment yourself. Claude keeps your project log, asks what you learned, and points only to the official docs when you're stuck: no hints, no solutions.

## What's in this folder

- [SKILL.md](SKILL.md): the skill itself, usable for any hands-on learning project
- [claudecoach-audiobookshelf.md](claudecoach-audiobookshelf.md): how I use it on my own project, deploying Audiobookshelf to my homelab cluster. The resulting log is in [audiobookshelf.md](../audiobookshelf.md).

## Install

Run this in your project folder:

```bash
mkdir -p .claude/skills/claude-coach
curl -fsSL -o .claude/skills/claude-coach/SKILL.md \
  https://raw.githubusercontent.com/pim050/lab-cluster/main/docs/claude-coach/SKILL.md
```

To use it in all your projects, use `~/.claude/skills/claude-coach` instead.

Then type `/claude-coach` in Claude Code, or tell Claude you're working on an assignment you want to solve yourself.
