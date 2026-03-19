# todo-list

A project-scoped priority todo list for Claude Code.

Each project gets its own todo list stored at `.claude/todo.md` in the project's working directory. Items are numbered by priority (1 = highest). New items are added to the bottom by default.

## Installation

```bash
ln -s /path/to/claude-tools/skills/todo-list ~/.claude/skills/todo-list
```

Restart Claude Code after symlinking.

## Usage

| Command | Description |
|---------|-------------|
| `/todo` | Show the current list |
| `/todo list` | Show the current list |
| `/todo add <item>` | Add item to bottom of list |
| `/todo add top <item>` | Add item to top of list (priority 1) |
| `/todo done <number>` | Mark item as done |
| `/todo undone <number>` | Unmark a done item |
| `/todo move <from> <to>` | Move item from one position to another |
| `/todo remove <number>` | Remove item from list |
| `/todo clear done` | Remove all completed items |

## Examples

```
/todo add Fix the winner dedup bug
→ Adding to ma-lottery todo list: #5 Fix the winner dedup bug

/todo done 2
→ ✓ Marked #2 as done: Typed row records Phase 2

/todo move 5 1
→ Moved "Fix the winner dedup bug" from #5 to #1

/todo
→ ma-lottery — 5 items (2 done)
  1. [ ] Fix the winner dedup bug
  2. [x] Typed row records Phase 1
  3. [ ] John Bigboote review
  4. [x] John Whorfin modernization
  5. [ ] LotteryImporter decomposition
```

## Storage

The todo list is stored as a simple markdown file at `.claude/todo.md` in the project root. It can be edited manually or committed to version control if desired.

## How it works

The skill reads and writes `.claude/todo.md` using Claude Code's Read and Write tools. No external dependencies. The file is created automatically on first use.
