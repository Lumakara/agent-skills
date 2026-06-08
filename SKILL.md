# SKILL.md - Agent Skills

## 1. Overview

- **Name:** agent-skills
- **Purpose:** A collection of 23 production-grade engineering skills for AI coding agents, covering the full software development lifecycle from spec to ship.
- **Type:** Documentation-only skill pack (no runtime, no build). Plain Markdown consumed by AI agents as structured workflows.
- **Author:** Addy Osmani
- **License:** MIT

---

## 2. Repository Map

```
agent-skills/
├── README.md                     # Project overview, skill catalog, quick start
├── CLAUDE.md                     # Agent guidance for working in this repo
├── AGENTS.md                     # Auto-discovery file
├── CONTRIBUTING.md               # Contribution guidelines
├── LICENSE                       # MIT
│
├── skills/                       # 23 skills (22 lifecycle + 1 meta)
│   ├── using-agent-skills/       # Meta: skill discovery and routing
│   ├── interview-me/             # Define phase
│   ├── idea-refine/              # Define phase
│   ├── spec-driven-development/  # Define phase
│   ├── planning-and-task-breakdown/ # Plan phase
│   ├── incremental-implementation/  # Build phase
│   ├── test-driven-development/     # Build phase
│   ├── context-engineering/         # Build phase
│   ├── source-driven-development/   # Build phase
│   ├── doubt-driven-development/    # Build phase
│   ├── frontend-ui-engineering/     # Build phase
│   ├── api-and-interface-design/    # Build phase
│   ├── browser-testing-with-devtools/ # Verify phase
│   ├── debugging-and-error-recovery/  # Verify phase
│   ├── code-review-and-quality/       # Review phase
│   ├── code-simplification/           # Review phase
│   ├── security-and-hardening/        # Review phase
│   ├── performance-optimization/      # Review phase
│   ├── git-workflow-and-versioning/   # Ship phase
│   ├── ci-cd-and-automation/          # Ship phase
│   ├── deprecation-and-migration/     # Ship phase
│   ├── documentation-and-adrs/        # Ship phase
│   └── shipping-and-launch/           # Ship phase
│
├── agents/                       # 3 specialist personas
│   ├── code-reviewer.md          # Senior Staff Engineer perspective
│   ├── test-engineer.md          # QA Specialist perspective
│   └── security-auditor.md       # Security Engineer perspective
│
├── references/                   # 4 supplementary checklists
│   ├── testing-patterns.md
│   ├── security-checklist.md
│   ├── performance-checklist.md
│   └── accessibility-checklist.md
│   └── orchestration-patterns.md
│
├── hooks/                        # Session lifecycle hooks
│   ├── hooks.json                # Hook registration (SessionStart)
│   ├── session-start.sh          # Injects meta-skill into new sessions
│   ├── session-start-test.sh     # Regression test for hook
│   ├── sdd-cache-pre.sh          # Source-driven dev cache (pre)
│   ├── sdd-cache-post.sh         # Source-driven dev cache (post)
│   └── simplify-ignore.sh        # Code simplification ignore patterns
│
├── .claude/commands/             # 7 Claude Code slash commands
│   ├── spec.md                   # /spec - Define what to build
│   ├── plan.md                   # /plan - Plan how to build it
│   ├── build.md                  # /build - Build incrementally
│   ├── test.md                   # /test - Prove it works
│   ├── review.md                 # /review - Review before merge
│   ├── code-simplify.md          # /code-simplify - Simplify the code
│   └── ship.md                   # /ship - Ship to production
│
├── .gemini/commands/             # 7 Gemini CLI TOML commands (mirrors .claude)
│
├── .claude-plugin/               # Claude Code plugin manifest
│   ├── plugin.json               # Plugin metadata + skill/agent/command paths
│   └── marketplace.json          # Marketplace listing
│
├── .opencode/skills/             # OpenCode skill mirrors (auto-discovered)
│
├── scripts/
│   └── validate-skills.js        # Validates frontmatter, sections, cross-refs
│
├── docs/                         # Setup guides per tool
│   ├── getting-started.md
│   ├── skill-anatomy.md          # Format specification for SKILL.md files
│   ├── cursor-setup.md
│   ├── gemini-cli-setup.md
│   ├── windsurf-setup.md
│   ├── opencode-setup.md
│   └── copilot-setup.md
│
└── .github/workflows/
    └── test-plugin-install.yml   # CI: validates plugin installation
```

### Key files and their roles

| File | Role |
|------|------|
| `skills/using-agent-skills/SKILL.md` | Meta-skill: routes incoming work to the right skill |
| `.claude-plugin/plugin.json` | Plugin manifest defining skills, agents, commands paths |
| `hooks/hooks.json` | Registers SessionStart hook for meta-skill injection |
| `hooks/session-start.sh` | Injects `using-agent-skills` content into each new session |
| `scripts/validate-skills.js` | CI validator for skill format compliance |
| `docs/skill-anatomy.md` | Format specification all skills must follow |

---

## 3. Architecture Summary

### System Architecture

Agent-skills is a **documentation-as-code** project. There is no runtime application. The "architecture" is a structured collection of Markdown skill files that AI agents load as behavioral instructions.

```
Session Start
    |
    v
hooks/session-start.sh injects using-agent-skills/SKILL.md
    |
    v
Meta-skill routes to appropriate lifecycle skill based on task
    |
    v
Skills activate automatically or via slash commands
    |
    v
Agent follows structured workflow (Process, Verification)
```

### Skill Anatomy (standard structure)

Every skill follows this anatomy:

```
SKILL.md
├── YAML Frontmatter (name, description)
├── Overview - what this skill does
├── When to Use - triggering conditions
├── Process - step-by-step workflow
├── Common Rationalizations - excuses + rebuttals
├── Red Flags - signs of misapplication
└── Verification - evidence requirements
```

### Lifecycle Phases

Skills map to a development lifecycle:

```
Define (interview-me, idea-refine, spec-driven-development)
  -> Plan (planning-and-task-breakdown)
    -> Build (incremental-implementation, TDD, context-engineering, ...)
      -> Verify (browser-testing, debugging)
        -> Review (code-review, simplification, security, performance)
          -> Ship (git-workflow, CI/CD, deprecation, docs, shipping)
```

### Agent Personas

Three specialist agent definitions provide focused review perspectives:
- **code-reviewer** - Senior Staff Engineer (five-axis code review)
- **test-engineer** - QA Specialist (test strategy, coverage)
- **security-auditor** - Security Engineer (OWASP, threat modeling)

### Hook System

The `hooks/session-start.sh` script is registered via `hooks/hooks.json` as a Claude Code SessionStart hook. It reads `skills/using-agent-skills/SKILL.md` and emits it as an IMPORTANT-priority JSON payload, ensuring every new session starts with the meta-skill context. Requires `jq` on PATH; degrades gracefully to an INFO-priority hint if absent.

---

## 4. Tech Stack

| Category | Technology |
|----------|-----------|
| Language | Markdown (skills), Bash (hooks), JavaScript (validator), TOML (Gemini commands) |
| Runtime | None (documentation-only project) |
| Package Manager | None |
| Build System | None |
| Validation | `scripts/validate-skills.js` (Node.js, stdlib only) |
| CI | GitHub Actions (`test-plugin-install.yml`) |
| Plugin System | Claude Code plugin (`.claude-plugin/plugin.json`) |
| Distribution | Claude Code marketplace, Gemini CLI, Cursor rules, local clone |

---

## 5. Setup & Run

### Install (end user)

**Claude Code (recommended):**
```bash
# Marketplace install
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills

# Or local development
git clone https://github.com/addyosmani/agent-skills.git
claude --plugin-dir /path/to/agent-skills
```

**Gemini CLI:**
```bash
gemini skills install https://github.com/addyosmani/agent-skills.git --path skills
```

**Cursor:**
Copy any `SKILL.md` into `.cursor/rules/`

**Other agents:**
Skills are plain Markdown - they work with any agent accepting system prompts or instruction files.

### Development

```bash
git clone https://github.com/addyosmani/agent-skills.git
cd agent-skills
```

### Validate skills

```bash
node scripts/validate-skills.js
```

### Test hooks

```bash
bash hooks/session-start-test.sh
```

### No build/test command

This is a documentation-only project. There is no `npm test` or build step. Validation is done via `scripts/validate-skills.js`.

---

## 6. Environment Variables

| Variable | Purpose | Used By |
|----------|---------|---------|
| `CLAUDE_PLUGIN_ROOT` | Plugin root path (set by Claude Code) | `hooks/session-start.sh` |
| `PATH` | Must include `jq` for full hook functionality | `hooks/session-start.sh` |

There are no `.env` files or secret configurations in this project.

---

## 7. Coding Conventions

### Skill files

- **Location:** `skills/<kebab-case-name>/SKILL.md`
- **Frontmatter:** Required YAML with `name` (matches directory) and `description` (max 1024 chars)
- **Description format:** Starts with what the skill does (third person), followed by "Use when..." trigger conditions
- **Sections:** Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification
- **Cross-references:** Use patterns like `use the \`skill-name\` skill` - validator checks these

### Exemptions

Skills exempted from section checks are listed in `scripts/validate-skills.js` in `SECTION_EXEMPT_SKILLS`. Exemptions cannot be self-declared in frontmatter.

### Commands

- Claude: `.claude/commands/<name>.md`
- Gemini: `.gemini/commands/<name>.toml`
- 7 commands map to lifecycle phases: spec, plan, build, test, review, code-simplify, ship

### Naming

- Skills: lowercase-kebab-case directory names
- Agent files: `<role>.md` in `agents/`
- References: `<topic>-checklist.md` in `references/`

### Content rules

- Never duplicate content between skills - reference other skills instead
- Supporting files only when content exceeds 100 lines
- No empty `scripts/` directories
- Reference material goes in `references/`, not inside skill directories
- Keep process-oriented, not prose-oriented (workflows, not essays)

---

## 8. Key Workflows

### Skill discovery (via meta-skill)

1. Session starts, hook injects `using-agent-skills/SKILL.md`
2. Meta-skill contains a flowchart mapping task types to skills
3. Agent identifies current task type (Define/Plan/Build/Verify/Review/Ship)
4. Agent activates the matched skill and follows its Process section
5. Skills can chain to other skills (e.g., after spec, go to planning)

### Slash command lifecycle

| Command | Phase | Activates |
|---------|-------|-----------|
| `/spec` | Define | spec-driven-development |
| `/plan` | Plan | planning-and-task-breakdown |
| `/build` | Build | incremental-implementation |
| `/test` | Verify | test-driven-development |
| `/review` | Review | code-review-and-quality |
| `/code-simplify` | Review | code-simplification |
| `/ship` | Ship | shipping-and-launch |

### Verification pattern (all skills)

Every skill ends with a Verification section requiring evidence:
- Tests passing
- Build output clean
- Runtime data correct
- "Seems right" is never sufficient

### Anti-rationalization pattern

Every skill includes a table of common excuses agents use to skip steps (e.g., "I'll add tests later") paired with rebuttals. This prevents agents from shortcutting quality gates.

---

## 9. Constraints & Gotchas

- **No npm test / no build.** This is purely a documentation project. Do not add build tooling.
- **Validator is strict.** All skills must pass `scripts/validate-skills.js`. Missing frontmatter or sections will fail CI.
- **Description max 1024 chars.** Agents inject this into system prompts, so length matters.
- **Self-declared exemptions are rejected.** Only the validator's `SECTION_EXEMPT_SKILLS` allowlist controls exemptions.
- **Cross-skill references are validated.** Dead references to nonexistent skills trigger warnings.
- **Session hook requires jq.** Without `jq` on PATH, the hook degrades to a minimal INFO-priority payload.
- **Plugin requires SSH keys** for marketplace install. HTTPS fallback URL documented in README.
- **Skills are not generic advice.** Each must be actionable process with steps, checkpoints, and exit criteria.
- **Do not put references inside skill directories.** They go in `references/`.
- **OpenCode mirrors in `.opencode/skills/`** are auto-discovered copies, not sources of truth.

---

## 10. Agent Instructions

When working in this repository:

1. **Always validate after changes.** Run `node scripts/validate-skills.js` after editing any skill.
2. **Follow skill-anatomy.md format** for new skills. Read `docs/skill-anatomy.md` first.
3. **Never duplicate content.** Reference other skills with the proper cross-reference syntax.
4. **Keep skills actionable.** Every skill must have a process with concrete steps, not vague advice.
5. **Frontmatter is required.** Every SKILL.md needs `name` (matching directory) and `description` (starting with what it does, including "Use when" triggers).
6. **Test hook changes.** Run `bash hooks/session-start-test.sh` before submitting changes to hooks or the meta-skill.
7. **Respect the phase taxonomy.** Skills belong to Define/Plan/Build/Verify/Review/Ship. New skills must fit one phase.
8. **Verification is non-negotiable.** Every skill must end with concrete evidence requirements.
9. **Do not add build tooling.** This project is intentionally documentation-only.
10. **Preserve existing structure and tone** when modifying skills. Changes should be focused and minimal.
11. **Check that `.claude/commands/` and `.gemini/commands/` stay in sync** when adding new slash commands.
12. **Agent personas in `agents/`** are standalone Markdown files, not skills. They define a review perspective, not a workflow.
