---
name: skill-authoring
description:
  Create, edit, validate, or reorganize Agent Skills (SKILL.md files). Use when working with .agents/skills/,
  .cursor/skills/, or .codex/skills/. Invoke this skill when the user asks about skill structure or best practices.
---

# Skill Authoring

## When to use

- The user asks to create a new Agent Skill.
- The user asks to edit, reorganize, or improve an existing skill.
- The user wants to convert repeated instructions or workflows into a reusable skill.
- The user asks about skill structure, best practices, or validation.

## Skill directories

Skills can live in three scopes. Use the first matching location:

| Scope        | Path                                             | When to use                                                  |
| ------------ | ------------------------------------------------ | ------------------------------------------------------------ |
| Project      | `.agents/skills/` or `.cursor/skills/`           | Shared with the team via version control.                    |
| Project      | `.codex/skills/` or other compatible directories | Alternate project-level locations for specific agent setups. |
| User (local) | `~/.cursor/skills/`                              | Personal skills, not committed to a repository.              |

When creating a new skill, if the project already has a skills directory, use it. Otherwise, default to
`.agents/skills/` unless the user explicitly requests a different location.

## Directory layout

Each skill lives in its own directory named after the skill. Only `SKILL.md` is required.

```
skill-name/
├── SKILL.md              # required -- metadata + instructions
├── scripts/              # optional -- executable code agents can run
├── references/           # optional -- supplemental docs loaded on demand
└── assets/               # optional -- templates, data files, schemas, images
```

- `scripts/` -- executable code that agents can run directly. Scripts should be self-contained, include helpful error
  messages, and handle edge cases gracefully. See `references/scripts.md` for design guidance.
- `references/` -- additional documentation loaded on demand. Keep each file focused on a single topic and under 300
  lines.
- `assets/` -- static resources like templates, data files, images, and schemas.

Prefer these canonical directory names when the usage fits. Custom directories are allowed, but canonical names help
agents navigate the skill without extra guidance.

## SKILL.md format

Every `SKILL.md` starts with YAML frontmatter between `---` delimiters, followed by Markdown body content.

### Frontmatter fields

Listed in preferred order. Constraints follow the [Agent Skills specification](https://agentskills.io/specification).

| Field                      | Required | Constraints                                                                                                                                          |
| -------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                     | Yes      | Max 64 chars. Lowercase alphanumeric + hyphens only. Must not start/end with a hyphen. No consecutive hyphens. Must match the parent directory name. |
| `description`              | Yes      | Max 1024 chars. What it does + when to use it.                                                                                                       |
| `license`                  | No       | License name or reference to a bundled license file.                                                                                                 |
| `disable-model-invocation` | No       | Boolean. When `true`, the skill is only included via `/skill-name` (never auto-invoked).                                                             |
| `compatibility`            | No       | Max 500 chars. Environment requirements (OS, runtime, etc.). Most skills do not need this.                                                           |
| `metadata`                 | No       | Arbitrary string key-value map for custom data.                                                                                                      |
| `allowed-tools`            | No       | Experimental. Space-delimited list of pre-approved tools.                                                                                            |

### Frontmatter example

```yaml
---
name: my-skill
description: Generate API client stubs from OpenAPI specs. Use when the user asks to scaffold or update API clients.
---
```

## Writing effective descriptions

The `description` field determines when an agent invokes the skill. Write it carefully.

- Include both **what** the skill does and **when** to use it.
- Use imperative phrasing aimed at the agent: "Use this skill when..." rather than "This skill helps..."
- Write in third person -- never "I can help you..."
- Include specific keywords and phrases a user would type, including cases where they do not name the domain directly.
- Err on the side of being pushy about when the skill applies -- an agent that misses a trigger is worse than one that
  checks unnecessarily.
- Focus on user intent, not implementation details.

```yaml
# Good
description: Create, edit, or reorganize database migrations. Use when working with schema changes, migration files, or database versioning.

# Bad -- too vague, missing triggers
description: Helps with database stuff.

# Bad -- implementation-focused, not intent-focused
description: Generates SQL ALTER TABLE statements using the knex migration API.
```

## Writing effective instructions

The body of `SKILL.md` is the agent's instruction manual. Optimize for clarity and brevity.

- Assume the agent already knows common tools and programming concepts -- only add context it lacks.
- Keep `SKILL.md` body under **500 lines**. Move detailed reference material to `references/` files.
- Use direct, prescriptive language ("Always...", "Never...", "Must...").
- Provide **one default approach** rather than listing many alternatives.
- Use concrete input/output examples over abstract descriptions.
- Use consistent terminology throughout -- do not alternate between synonyms.
- Avoid time-sensitive information (version numbers that will change, "currently", "as of 2025").

## Progressive disclosure

`SKILL.md` is always loaded when the skill is triggered. Reference files are loaded on demand when the agent encounters
a file reference. Use this to keep the main file lean:

- Put the most important instructions directly in `SKILL.md`.
- Move detailed examples, lookup tables, and deep-dive topics to `references/`.
- Keep references one level deep from `SKILL.md` -- do not nest `references/` within `references/`.
- Add a table of contents at the top of reference files over 100 lines.
- Name reference files descriptively (e.g., `api-conventions.md`, not `ref1.md`).

## Workflows and feedback loops

For multi-step tasks, structure instructions as numbered workflows:

1. Use numbered steps for sequential operations.
2. Include copyable checklists for manual verification steps.
3. Build in validate-fix-repeat loops where applicable (e.g., "Run the linter. If errors remain, fix them and re-run.").
4. Reference tool output the agent can use to verify success.

See `references/patterns.md` for detailed examples of common skill patterns including template, examples, conditional
workflow, feedback loop, and progressive disclosure patterns.

## Scripts

Include executable scripts when a task benefits from automation over prose instructions. Common cases:

- Validation or linting that can be codified.
- File generation or scaffolding.
- Data transformation or formatting.
- Operations that require precise, repeatable steps.

Keep scripts in the `scripts/` directory. See `references/scripts.md` for detailed guidance on language selection, error
handling, and designing scripts for agentic use.

## What to avoid

- Do not explain things agents already know (common CLI tools, standard library APIs, basic language features).
- Do not write vague descriptions that fail to trigger the skill at the right time.
- Do not present many alternatives without a clear default -- pick one approach and document it.
- Do not nest references more than one level deep from `SKILL.md`.
- Do not use Windows-style paths (`\`) -- always use forward slashes.
- Do not include time-sensitive information that will become stale.
- Do not duplicate information that already exists in the codebase -- point to it instead.

## Creating a skill

1. **Choose a directory.** If the project already has a skills directory (`.agents/skills/`, `.cursor/skills/`, etc.),
   use it. Otherwise, default to `.agents/skills/` unless the user explicitly requests a different location.
2. **Read the template.** Load `assets/SKILL.md.template` (relative to this file) as a starting point.
3. **Create the skill folder.** Name it with lowercase alphanumeric characters and hyphens (e.g., `my-skill`). The
   folder name must match the `name` frontmatter field.
4. **Write the frontmatter.** Fill in `name` and `description` at minimum. Add optional fields only if needed.
5. **Write the body.** Start with "When to use" triggers, then add instructions. Keep it under 500 lines.
6. **Add reference files.** If the body exceeds 500 lines or contains detailed reference material, extract it into
   `references/` files and link to them from the body.
7. **Add scripts.** If the skill involves automatable tasks, add scripts to `scripts/`. Follow the guidance in
   `references/scripts.md`.
8. **Validate.** Verify the skill passes all checks (see Validation below).

## File references

Always use relative paths from the skill directory root when referencing other files within the skill:

```markdown
See `references/patterns.md` for examples. Run `scripts/validate.sh` to check the output. Load `assets/template.json` as
the base configuration.
```

Keep all referenced files within the skill directory. Do not reference files outside the skill boundary.

## Validation

Every skill must be validated before it is finalized. See `references/validation.md` for the full checklist and external
tooling options.

The manual checklist covers structure, frontmatter, name constraints, description quality scoring, sizing limits, file
reference integrity, and cross-agent compatibility. Use it when external tools are not available or not permitted. When
external tools are allowed, [`skillcheck`](https://pypi.org/project/skillcheck/) provides automated coverage of the same
checks.
