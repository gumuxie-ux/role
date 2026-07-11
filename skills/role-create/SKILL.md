---
name: role-create
description: Create a new role definition. /role-create starts the interactive wizard.
---

# Role Creator

Reference implementation of the Three-Define Framework. Uses AskUserQuestion to guide the user through creating a ROLE.md with all three definitions.

## Process

### 1. Role Name

- Ask for the role name
- Validate: 1-50 characters, any language, numbers, and hyphens allowed
- Invalid → explain why and re-ask
- Blank or "cancel" → exit

### 2. Scope

AskUserQuestion with two options:
- **Global role**: stored at `~/.claude/roles/global/<role-name>/`
- **Project role**: then ask which project

For project roles:
- First scan `~/.claude/roles/projects/` to list existing project names
- User can pick an existing project or enter a new one (directory auto-created)

### 3. Name Conflict Check

Before creating the directory, check if `<target-path>/` already exists:
- Exists → "Role already exists: overwrite / rename / cancel?"
- Overwrite → replace ROLE.md
- Rename → back to step 1

### 4. What to Own

- Ask line by line, each line as `- xxx`
- Blank line ends the list
- Show summary, confirm

### 5. What to Avoid

Same as above.

### 6. How to Work

Same as above (numbered list `1. xxx`).

### 7. Summary & Confirm

Show the complete ROLE.md:

```markdown
# <Role Name>
## What to own
- ...
## What to avoid
- ...
## How to work
1. ...
```

Path: `~/.claude/roles/<global|projects/ProjectName>/<RoleName>/ROLE.md`

User confirms → create directory and write ROLE.md. User rejects → back to step 1.

## Exit Anytime

Enter blank or "cancel" at any step → exit without creating anything.
