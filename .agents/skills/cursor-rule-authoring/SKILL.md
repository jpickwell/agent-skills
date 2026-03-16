---
description: Create, edit, merge, or split Cursor project rules (.mdc files). Use when working with .cursor/rules/.
name: cursor-rule-authoring
---

# Cursor Rule Authoring

## When to use

- The user asks to create a new Cursor rule or project convention.
- The user asks to edit, merge, or split existing rules in `.cursor/rules/`.
- The user wants to convert a convention or repeated instruction into a Cursor rule.

## Rule types

Cursor supports four rule types. Choose the type that best fits the rule's intended scope, then use the corresponding
template from the `templates/` directory (relative to this file) as a starting point.

| Type           | Template                                | When to use                                                                                                                   |
| -------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Always Apply   | `templates/always-apply.mdc`            | Universal standards that apply to every chat session regardless of file or context (e.g., indentation, naming, import style). |
| Specific Files | `templates/apply-to-specific-files.mdc` | Rules scoped to files matching a glob pattern (e.g., Vue SFC conventions for `**/*.vue`).                                     |
| Intelligently  | `templates/apply-intelligently.mdc`     | Rules the AI applies when it judges them relevant based on the `description` field.                                           |
| Manually       | `templates/apply-manually.mdc`          | Rules only activated when a user explicitly mentions them with `@ruleName` in chat.                                           |

## File conventions

- **Location:** `.cursor/rules/`
- **Extension:** `.mdc`
- **Naming:** kebab-case, descriptive of the rule's concern (e.g., `tab-indentation.mdc`, `vue-sfc-block-order.mdc`).
- **Scope:** One concern per file. A file may contain multiple related rules if they share a scope (e.g.,
  `vue-sfc-conventions.mdc` for Vue SFC conventions, `js-ts-conventions.mdc` for JS/TS conventions).

## Frontmatter

Every rule file starts with YAML frontmatter between `---` delimiters. The three available fields are:

- `alwaysApply` (boolean) -- `true` for Always Apply rules, `false` for all other types. Always include this field
  explicitly; do not omit it.
- `globs` (string) -- glob pattern(s) that scope the rule to matching files. Used by the Specific Files type. See
  `references/glob-syntax.md` for supported syntax.
- `description` (string) -- short description of when the rule is relevant. Required for Intelligently rules. Allowed
  (but optional) on Always Apply and Specific Files rules. Not used on Manually rules.

### Field combinations by type

- **Always Apply:** `alwaysApply: true`. Optionally `description`.
- **Specific Files:** `alwaysApply: false`, `globs` set. Optionally `description`.
- **Intelligently:** `alwaysApply: false`, `description` set (required).
- **Manually:** `alwaysApply: false` only. No `globs`, no `description`.

## Writing effective rule content

- Use direct, prescriptive language ("Always...", "Never...", "Must...").
- Keep rules concise -- a few sentences or a short list.
- Keep rules under 500 lines. Split large rules into multiple composable files.
- Include `// Good` / `// Bad` code examples when the rule is non-obvious.
- Use fenced code blocks with the appropriate language tag for examples.
- Provide concrete examples or reference files rather than copying their contents.
- Wrap lines at 120 characters (per the project's `.editorconfig`).
- Leave one blank line after the closing `---` of frontmatter before content begins.
- Reference relevant linter/formatter rules when they enforce the same convention.
- Write rules like clear internal docs -- avoid vague guidance.

See `references/rule-examples.md` for complete examples.

## What to avoid

- Do not copy entire style guides -- use a linter instead. The AI already knows common style conventions.
- Do not document every possible command -- the AI knows common tools like npm, git, etc.
- Do not add instructions for edge cases that rarely apply -- focus on patterns used frequently.
- Do not duplicate what is already in the codebase -- point to canonical examples instead of copying code.
- Start simple. Add rules only when the AI makes the same mistake repeatedly.

## Creating a rule

1. Determine the appropriate rule type (see the table above).
2. Read the corresponding template file from the `templates/` directory.
3. Copy the template's frontmatter into a new `.mdc` file in `.cursor/rules/`.
4. Replace the placeholder values (`GLOBS`, `DESCRIPTION`, `CONTENT`) with the actual rule content.

## Merging rules

Merge rules when multiple files cover the same concern or share the same scope.

1. Verify the rules share the same type and frontmatter configuration (e.g., same `globs` pattern).
2. Combine the content into one file, removing duplication.
3. If merging rules with different `globs`, comma-separate them -- or reconsider whether they belong together.
4. Delete the original files.

## Splitting rules

Split a rule when it covers multiple unrelated concerns or exceeds 500 lines.

1. Identify the distinct concerns within the file.
2. Create a new `.mdc` file for each concern, choosing the appropriate type and frontmatter for each.
3. Move the relevant content into each new file, ensuring each can stand alone.
4. Delete the original file.
