---
name: role
description: List all roles for user selection. Type /role or /role list to browse; /role <name> to load directly.
---

# Role Loader

Reference implementation of the Three-Define Framework. Loads a ROLE.md file and makes Claude Code follow its behavioral boundaries.

## /role (no arguments) or /role list

1. Scan `~/.claude/roles/global/` and `~/.claude/roles/projects/` directories
2. List roles grouped by scope:
   ```
   ## Global Roles
   1. tech-explorer
   2. code-reviewer

   ## Project Roles
   3. my-app > builder
   4. my-app > writer
   ```
3. Use AskUserQuestion to let the user pick
4. Read the selected `ROLE.md` and adopt that role's behavioral framework from this turn onward

## /role <role-name>

1. Search `global/` and `projects/` for a matching directory name
2. Found → read `ROLE.md` and load the role; not found → report "no such role"
3. If the name matches multiple entries under projects/, list all matches and let the user pick
