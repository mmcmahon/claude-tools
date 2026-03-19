# claude-tools

Personal Claude Code skills and plugins.

## Skills

| Skill | Description |
|-------|-------------|
| [todo-list](skills/todo-list/) | Project-scoped priority todo list |

## Installation

Skills are symlinked into `~/.claude/skills/`:

```bash
ln -s /Users/mmcmahon/Development/personal/mmcmahon/claude-tools/skills/todo-list ~/.claude/skills/todo-list
```

After symlinking, restart Claude Code to pick up the new skill.

## Usage

Each skill is invoked via slash command in Claude Code:

```
/todo                    — show the list
/todo add Fix the bug    — add an item
/todo done 3             — mark item 3 done
```

See individual skill READMEs for full usage.
