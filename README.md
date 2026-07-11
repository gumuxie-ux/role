# Three-Define Framework: Give Your AI Coding Agent a Job Description

> A methodology + reference implementation. Not a tool — a way of working.

## The Problem

If you use Claude Code, Codex CLI, or Cursor across multiple projects, you've probably hit this:

```
[Project A window] The agent reads Project B's CLAUDE.md and starts generating code
                   in the wrong framework with the wrong conventions.
[Project B window] The agent references Project A's prototype/ directory and
                   produces completely mismatched UI.
[Fresh window]    "Only touch src/, stay out of docs/" — you say this every single
                  time you open a new terminal.
```

AI coding agents have a fundamental context problem: **they don't know who they are**. CLAUDE.md gives them project background, but not role boundaries. They don't know whether this window is "the prototyping window" or "the backend window," so they treat every file they can read as fair game.

This is not a model capability problem. It's an organization problem. No human team has one person doing UI design + backend development + content writing + release management simultaneously — but we expect a single AI agent to do all of that in one context, then wonder why it can't focus.

## The Idea

**Give your AI coding agent a job description.** Just like a human job description, it defines three things:

| Dimension | Answers the question | Example |
|-----------|---------------------|---------|
| **What to own** | Which directories, tools, file types are yours | `src/`, `api/`, `.ts` files |
| **What to avoid** | Hard boundaries — directories and areas you must not touch | `prototype/`, `docs/`, third-party libs |
| **How to work** | Standard workflow — what to do first, second, third | 1. Read spec 2. Write code 3. Build 4. Screenshot verify |

This is the **Three-Define Framework**. One `ROLE.md` file, three sections, that turns an AI coding agent from a generalist who "can do anything" into a specialist who "knows exactly what to do."

## Three-Define vs Configuration Switching: Two Orthogonal Dimensions

The ecosystem already has tools like cc-persona (24K stars) and truecast for role management. They answer **"Which Claude is this?"** — switching models in settings.json, symlinking skill directories, toggling MCP servers. They are fundamentally **environment switchers**.

The Three-Define Framework answers **"What should Claude do?"** — within this environment, what are its responsibilities and behavioral boundaries? It's fundamentally a **behavioral framework**.

| Dimension | cc-persona-type tools | Three-Define Framework |
|-----------|----------------------|----------------------|
| Problem | Switch entire runtime environment | Define behavioral boundaries |
| Controls | settings.json / skills / MCP / CLAUDE.md | Scope of responsibility + workflow rules |
| Granularity | Model, plugins, config | Focus area, isolation rules |
| Use case | "I am now an engineer" | "How should the engineer work on this project" |
| Implementation | Rust CLI + symlinks + JSON patching | Markdown + native Claude capabilities |

**They are orthogonal and complementary:**

```
cc-persona engineer            → Switches to engineering environment (Opus + code review skills)
  └── /role project-builder     → Within that environment: only touch src/, follow build-test-commit flow

cc-persona designer             → Switches to design environment (Sonnet + Figma skill)
  └── /role prototype-iter      → Within that environment: only touch prototype/, follow prototype-screenshot-iterate loop
```

cc-persona manages "which operating system you're working in." The Three-Define Framework manages "which application you open and what workflow you follow inside that OS." One manages environment, the other manages behavior. They don't compete.

## Multi-Window Role File Pattern

When you apply the Three-Define Framework to multi-window development:

```
Window 1: Claude Code (designer persona + /role prototype-iter)
          → Only touches prototype/ + Figma + Playwright screenshots
          → Output: HTML prototypes + visual diff results

Window 2: Claude Code (engineer persona + /role project-builder)
          → Only touches src/ + api/
          → Output: feature code + build artifacts

Window 3: Claude Code (content persona + /role content-writer)
          → Only touches content/ templates and copy
          → Output: tiered copy + scenario cards
```

Each window has an isolated scope. They don't cross boundaries. You don't need to re-explain "only touch this directory" when switching windows — the role file already said it.

**Cross-window handoff**: When a window finishes, it generates a "handoff block" — a structured summary: what changed, key parameters, special notes. This is the last step in the "How to work" section of every ROLE.md. The user only does Ctrl+C/V — they don't have to remember or reconstruct context.

## Why the Idea Matters More Than the Code

The reference implementation is under 100 lines — two SKILL.md files that essentially do "read a Markdown file and follow its rules." Anyone can write equivalent code in 5 minutes.

But in the LLM era, **code itself is no longer scarce**. LLMs can generate any harness, any CLI tool, any config-switching script. What's scarce is the **cognitive framework for organizing AI agent work** — how you design role boundaries, how you define scope of responsibility, how you keep multiple agent windows from stepping on each other.

The Three-Define Framework's value is not in its implementation. It's in three design decisions:

1. **Define what NOT to do before what to do.** Stating the negatives first — "don't touch these directories" — is more important than stating the positives. An agent without explicit boundaries will gradually drift into areas it shouldn't touch. Isolation beats authorization.

2. **Files, not conversation.** Role definitions are written as files, not remembered as verbal agreements. Verbal agreements must be repeated every time you open a new window. A file loads with one `/role` command. Written rules don't decay.

3. **Specialists, not generalists.** One role per window, not one full-stack agent per window. This isn't a technical limitation — it's an organizational principle. Human teams work this way for a reason.

## Usage

```bash
git clone https://github.com/gumuxie-ux/role.git /tmp/role
cp -r /tmp/role/role /tmp/role/role-create ~/.claude/skills/
rm -rf /tmp/role
```
Then restart Claude Code (or `/reload-skills`). `/role` and `/role-create` will appear in your available skills.

In Claude Code:

```
/role                           # List all roles, pick one to load
/role project-builder           # Load a specific role directly
/role-create                    # Interactive wizard to create a new role
```

Role file directory structure:

```
~/.claude/roles/
├── global/                     # Global roles (cross-project, reusable)
│   ├── code-reviewer/
│   │   └── ROLE.md
│   └── tech-explorer/
│       └── ROLE.md
└── projects/                   # Project roles (bound to a specific project)
    ├── my-app/
    │   ├── builder/
    │   │   └── ROLE.md
    │   └── writer/
    │       └── ROLE.md
    └── other-project/
        └── designer/
            └── ROLE.md
```

Example ROLE.md:

```markdown
# Prototype Iterator

## What to own
- prototype/ directory: HTML/CSS prototypes
- Figma design-to-prototype implementation
- Playwright browser screenshot verification
- Visual refinements based on user feedback

## What to avoid
- src/ directory: production source code (that's Builder's territory)
- Backend logic and API endpoints
- Content templates and marketing copy
- Build configuration and deployment scripts

## How to work
1. User describes a need → confirm understanding first, don't guess
2. Read the design quick-reference before writing any CSS
3. Edit prototype/ HTML files
4. Capture Playwright screenshot and compare against design
5. Diff > 5% → fix; < 5% → report to user
6. On completion, generate a handoff block: which files changed, key CSS values, pending decisions
```

## What This Doesn't Do

This framework deliberately does NOT:
- Switch models or settings in settings.json (use cc-persona for that)
- Manage skill activation/deactivation (use cc-persona's symlink approach)
- Toggle MCP servers on/off
- Backup or restore configuration state

The Three-Define Framework does exactly one thing: **give your AI coding agent a clear job description — what role it plays in this window, what boundaries it respects, and what workflow it follows.**

## License

MIT

## Related Projects

- [cc-persona](https://github.com/centitenka/cc-persona) — Full environment switching (Rust CLI + symlinks + settings/MCP/skills management). Complementary to this framework.
- [truecast](https://github.com/wastedcode/truecast) — Installable expert persona collection (PM, architect, security reviewer).
- [Yushio](https://github.com/Lynnouo/yushio) — Six-layer AI collaborator persona, portable across 6+ AI tools.
