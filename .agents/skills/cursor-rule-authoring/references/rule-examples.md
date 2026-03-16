# Rule Examples

Complete examples demonstrating the conventions from the main skill file.

## Always Apply

````
---
alwaysApply: true
---

Always use strict equality (`===` and `!==`). Never use loose equality (`==` and `!=`).

```typescript
// Good
if (count === 0) { ... }
if (name !== '') { ... }

// Bad
if (count == 0) { ... }
if (name != '') { ... }
```

Enforced by the `eqeqeq` ESLint rule.
````

## Specific Files

````
---
alwaysApply: false
globs: **/*.test.ts, **/*.spec.ts
---

Use `describe` blocks to group related tests by function or behavior. Use `it` (not `test`) for individual test cases.
Start test descriptions with a lowercase verb.

```typescript
// Good
describe('formatDate', () => {
	it('returns ISO string for valid dates', () => { ... });
	it('throws for invalid input', () => { ... });
});

// Bad
test('formatDate works', () => { ... });
```
````

## Intelligently

```
---
alwaysApply: false
description: Guidelines for writing and organizing database migration files.
---

Name migration files with a timestamp prefix and a kebab-case description (e.g., `20260312120000-add-users-table.sql`).

Each migration must be reversible. Always provide both `up` and `down` operations. Never modify a migration that has
already been applied to a shared environment -- create a new migration instead.
```

## Manually

````
---
alwaysApply: false
---

When generating a changelog entry, follow this format:

```markdown
## [VERSION] - YYYY-MM-DD

### Added
- New features.

### Changed
- Changes to existing features.

### Fixed
- Bug fixes.
```

Group entries by type. Use past tense. Include the pull request number in parentheses after each entry.
````
