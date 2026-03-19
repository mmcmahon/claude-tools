---
name: todo
description: Project-scoped priority todo list. Add, complete, reorder, and view items. Use when user says "add to my todo list", "show my todos", "todo", or "what's on my list".
allowed-tools: Read, Write, Glob
---

# /todo — Project Todo List

Manage a project-scoped priority todo list stored at `.claude/todo.md` in the current working directory.

## Trigger Detection

This skill activates on:
- `/todo` or `/todo list` — show list
- `/todo add ...` — add item
- `/todo done N` — mark done
- `/todo undone N` — unmark done
- `/todo move N M` — reorder
- `/todo remove N` — delete item
- `/todo clear done` — remove completed items
- "add to my todo list" / "put X on my todo list" — natural language add

## File Location

The todo file lives at `<project-root>/.claude/todo.md`. Detect the project root from the current working directory. If `.claude/` exists, use it. If `.claude/todo.md` does not exist, create it on first write.

## File Format

```markdown
# <project-name> Todo List

- [ ] 1. First item (highest priority)
- [ ] 2. Second item
- [x] 3. Completed item
- [ ] 4. Fourth item (lowest priority)
```

The project name is derived from the working directory basename (e.g., `ma-lottery` from `/Users/mmcmahon/Development/HoHF/ma-lottery`).

Items are always numbered sequentially starting at 1. When items are added, removed, or reordered, renumber everything.

## Operations

### Show list (`/todo` or `/todo list`)

1. Read `.claude/todo.md`
2. If file doesn't exist, say "No todo list yet. Use `/todo add <item>` to start one."
3. Display the list with a header showing project name, total count, and done count:

```
**ma-lottery** — 5 items (2 done)

1. [ ] Fix the winner dedup bug
2. [x] Typed row records Phase 1
3. [ ] John Bigboote review
4. [x] John Whorfin modernization
5. [ ] LotteryImporter decomposition
```

### Add item (`/todo add <text>`)

1. Read existing file (or start fresh if none)
2. Append item to the bottom with next number, unchecked
3. Write file
4. Respond: `Adding to **<project>** todo list: #N <text>`

If the user says `/todo add top <text>`, insert at position 1 and renumber everything else.

### Mark done (`/todo done <N>`)

1. Read file, find item N
2. Change `- [ ]` to `- [x]`
3. Write file
4. Respond with checkmark: `Done: #N <text>`

### Unmark done (`/todo undone <N>`)

1. Read file, find item N
2. Change `- [x]` to `- [ ]`
3. Write file
4. Respond: `Reopened: #N <text>`

### Move item (`/todo move <from> <to>`)

1. Read file, extract item at position `from`
2. Remove it, insert at position `to`
3. Renumber all items
4. Write file
5. Respond: `Moved "#<from> <text>" to #<to>`

### Remove item (`/todo remove <N>`)

1. Read file, find item N
2. Remove it, renumber remaining items
3. Write file
4. Respond: `Removed: #N <text>`

### Clear done (`/todo clear done`)

1. Read file, remove all `[x]` items
2. Renumber remaining items
3. Write file
4. Respond: `Cleared N completed items. M remaining.`

## Natural Language Handling

When the user says something like "add X to my todo list" or "put X on the list" outside of the slash command, treat it as `/todo add X`. Respond with the same "Adding to **<project>** todo list" format.

When the user says "what's on my todo list" or "show my todos", treat as `/todo list`.

## Edge Cases

- If item number is out of range, say "Item #N not found. List has N items."
- If moving to the same position, do nothing and say so.
- Empty list after clearing: show "No items on the list."
- Multiple items in one message: add each one separately, show all additions.
