# Script Design for Agentic Use

Guidelines for writing executable scripts that agents can run as part of a skill. Sourced from
[agentskills.io](https://agentskills.io/skill-creation/using-scripts) and Anthropic best practices.

## Table of contents

- [Script Design for Agentic Use](#script-design-for-agentic-use)
  - [Table of contents](#table-of-contents)
  - [Language selection](#language-selection)
  - [No interactive prompts](#no-interactive-prompts)
  - [`--help` output](#--help-output)
  - [Helpful error messages](#helpful-error-messages)
  - [Structured output](#structured-output)
  - [Self-contained dependencies](#self-contained-dependencies)
  - [Safe defaults](#safe-defaults)
  - [Meaningful exit codes](#meaningful-exit-codes)
  - [Idempotency](#idempotency)
  - [Dry-run support](#dry-run-support)
  - [Predictable output size](#predictable-output-size)

## Language selection

Choose the script language using these priorities (in order):

1. **Must be supported by the agent implementation.** Python, Bash, and JavaScript/TypeScript are the most widely
   supported. If the target agent only supports specific runtimes, that takes precedence.
2. **Choose the language that produces the most concise, natural script for the task.** A 10-line Bash script that calls
   existing CLI tools is better than a 50-line Python script that reimplements the same logic.
3. **Prefer the project's own language(s) when they satisfy the above.** If the project is TypeScript, a TypeScript
   script is easier for the team to maintain and review.

## No interactive prompts

Agents run scripts in non-interactive shells. A script that blocks on `input()`, `read`, or `prompt()` will hang
indefinitely. Accept all input via command-line arguments, environment variables, or stdin piping.

```python
# Good
import argparse
parser = argparse.ArgumentParser()
parser.add_argument('--name', required=True)

# Bad -- will hang
name = input("Enter name: ")
```

## `--help` output

`--help` is the primary way agents discover a script's interface. Include it and keep it concise:

- List all flags and arguments with one-line descriptions.
- Show a usage example.
- Document the expected output format.

## Helpful error messages

When something goes wrong, tell the agent:

1. **What** went wrong (the symptom).
2. **Why** it failed (the cause, if known).
3. **What to try** (the fix or next step).

```bash
# Good
echo "Error: config.json not found at $CONFIG_PATH. Create it from config.example.json." >&2

# Bad
echo "Error" >&2
```

## Structured output

Prefer structured output formats (JSON, CSV) written to stdout. Write diagnostics and progress messages to stderr so
they do not contaminate the parseable output.

```bash
# Results to stdout, progress to stderr
echo "Processing..." >&2
echo '{"status": "ok", "count": 42}'
```

## Self-contained dependencies

Scripts should either:

- Use only standard library features, or
- Declare dependencies inline so agents can install them automatically.

For Python, use [PEP 723](https://peps.python.org/pep-0723/) inline script metadata:

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["requests>=2.31"]
# ///
```

For Deno/TypeScript, use `npm:` specifiers directly in imports.

If inline declaration is not possible, document prerequisites clearly at the top of the script or in a sibling
`requirements.txt` / `package.json`.

## Safe defaults

Destructive operations (deleting files, overwriting data, modifying production resources) should require an explicit
confirmation flag:

```bash
# Safe default -- dry run
# Must pass --apply to actually execute
if [[ "$1" != "--apply" ]]; then
    echo "Dry run. Pass --apply to execute." >&2
fi
```

## Meaningful exit codes

Use distinct exit codes for different failure types and document them in `--help`:

| Code | Meaning                 |
| ---- | ----------------------- |
| 0    | Success                 |
| 1    | General / unknown error |
| 2    | Invalid arguments       |
| 3    | Missing dependencies    |
| 4    | Validation failure      |

## Idempotency

Prefer "create if not exists" over "create and fail on duplicate." An agent may re-run a script after a partial failure,
and idempotent scripts handle this gracefully.

```bash
# Good -- idempotent
mkdir -p "$OUTPUT_DIR"

# Bad -- fails on second run
mkdir "$OUTPUT_DIR"
```

## Dry-run support

For scripts that modify state (files, databases, external services), support a `--dry-run` flag that shows what would
happen without making changes. This lets agents preview the effect before committing.

## Predictable output size

If a script's output can grow unboundedly (e.g., listing all files in a large repo), default to a summary or support
pagination flags (`--limit`, `--offset`). Unbounded output can overflow an agent's context window.
