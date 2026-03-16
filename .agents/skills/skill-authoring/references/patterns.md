# Skill Patterns

Common patterns for structuring skill instructions. Each pattern includes a description and a fenced-code example
showing the relevant portion of a `SKILL.md`.

## Table of contents

- [Skill Patterns](#skill-patterns)
  - [Table of contents](#table-of-contents)
  - [Template pattern](#template-pattern)
  - [Examples pattern](#examples-pattern)
  - [Conditional workflow pattern](#conditional-workflow-pattern)
  - [Feedback loop pattern](#feedback-loop-pattern)
  - [Progressive disclosure pattern](#progressive-disclosure-pattern)

## Template pattern

Provide an output template with explicit placeholders and a strictness level. Use this when the skill produces files
with a predictable structure.

````markdown
## Output format

Generate a changelog entry using this exact structure:

```markdown
## [VERSION] - YYYY-MM-DD

### Added

- DESCRIPTION (PR_NUMBER)

### Changed

- DESCRIPTION (PR_NUMBER)

### Fixed

- DESCRIPTION (PR_NUMBER)
```

Rules:

- Replace placeholders in UPPER_CASE with actual values.
- Remove sections with no entries.
- Use past tense for descriptions.
- Include the PR number in parentheses.
````

## Examples pattern

Provide input/output pairs (few-shot style). Use this when the correct output is easier to show than to describe.

```markdown
## Naming conventions

Derive the component name from the file path using these examples:

| File path                          | Component name  |
| ---------------------------------- | --------------- |
| `src/components/UserProfile.vue`   | `UserProfile`   |
| `src/components/ui/IconButton.vue` | `IconButton`    |
| `src/views/Dashboard.vue`          | `DashboardView` |

Rules:

- Use the file's base name (without extension) as the component name.
- Append `View` for files in `src/views/`.
- Never abbreviate words in component names.
```

## Conditional workflow pattern

Route the agent down different paths based on context. Use this when a skill handles multiple related but distinct
scenarios.

```markdown
## Workflow

Determine the migration type, then follow the corresponding steps:

### New table

1. Create a new migration file: `YYYYMMDDHHMMSS-create-TABLE_NAME.sql`.
2. Write the `CREATE TABLE` statement with all columns.
3. Add the `DROP TABLE` statement to the down migration.
4. Run `npm run migrate:dry` to verify.

### Add column

1. Create a new migration file: `YYYYMMDDHHMMSS-add-COLUMN_NAME-to-TABLE_NAME.sql`.
2. Write the `ALTER TABLE ... ADD COLUMN` statement.
3. Add the `ALTER TABLE ... DROP COLUMN` statement to the down migration.
4. Run `npm run migrate:dry` to verify.

### Modify column

1. Create a new migration file: `YYYYMMDDHHMMSS-alter-COLUMN_NAME-in-TABLE_NAME.sql`.
2. Write the `ALTER TABLE ... ALTER COLUMN` statement.
3. Capture the original column definition for the down migration.
4. Run `npm run migrate:dry` to verify.
```

## Feedback loop pattern

Build a validate-fix-repeat cycle with a clear exit condition. Use this when the skill's output must pass a verifiable
check.

```markdown
## Validation loop

After generating the configuration:

1. Run `scripts/validate-config.sh CONFIG_PATH`.
2. If the script exits with code 0, the configuration is valid -- stop here.
3. If the script exits with a non-zero code, read the error output.
4. Fix the reported issues in the configuration file.
5. Go to step 1.

Do not proceed past this section until validation passes.
```

## Progressive disclosure pattern

Keep `SKILL.md` as a concise overview and link to reference files for deep-dive topics. Use this when a skill covers a
broad domain.

```markdown
## API conventions

Follow these rules when generating API endpoints:

- Use plural nouns for resource names (`/users`, not `/user`).
- Use kebab-case for multi-word segments (`/user-profiles`).
- Return `201 Created` for successful POST requests.
- Return `204 No Content` for successful DELETE requests.

For the full list of status codes and error response formats, see `references/api-conventions.md`.

For authentication and authorization patterns, see `references/auth-patterns.md`.
```
