# Glob syntax

Reference for the `globs` frontmatter field in Cursor rule files.

## Operators

| Operator | Description                                                 | Example                                           |
| -------- | ----------------------------------------------------------- | ------------------------------------------------- |
| `*`      | Any characters in one path segment (including leading dots) | `*.ts` matches `foo.ts`; `*` matches `.gitignore` |
| `**`     | Zero or more path segments                                  | `**/*.vue` matches `src/components/App.vue`       |
| `?`      | Exactly one character                                       | `?.ts` matches `a.ts` but not `ab.ts`             |
| `[...]`  | One character from a set or range                           | `[abc].ts`, `[a-z].ts`                            |
| `[!...]` | One character not in a set or range                         | `[!0-9].ts`                                       |

## Combining patterns

Comma-separate multiple globs. A space after the comma is preferred for readability.

- Preferred: `*.js, *.ts`
- Also valid: `*.js,*.ts`

## Unsupported features

These features are not available in Cursor rule globs:

- Brace expansion (e.g., `*.{js,ts}`) -- use comma-separated globs instead.
- Negation patterns (e.g., `!*.test.ts`).
- Extglob patterns (e.g., `?(pattern)`, `+(pattern)`, `!(pattern)`).
- POSIX character classes (e.g., `[:alpha:]`).
- Escaping special characters (e.g., `\*`).

## Examples

| Pattern       | Matches                                        |
| ------------- | ---------------------------------------------- |
| `**/*.vue`    | All `.vue` files in any directory              |
| `src/**/*.ts` | All `.ts` files under `src/`                   |
| `*.js, *.ts`  | `.js` and `.ts` files                          |
| `**/*test*.*` | Files with "test" in the name and an extension |
| `**/?.ts`     | `.ts` files with a single-character name       |
| `**/*.[jt]s`  | `.js` and `.ts` files                          |
| `**/[!_]*`    | Files whose name doesn't start with `_`        |
