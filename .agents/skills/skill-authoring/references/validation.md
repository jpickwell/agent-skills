# Skill Validation

Validation checklist and tooling for Agent Skills. Always validate a skill before finalizing it.

## Table of contents

- [Skill Validation](#skill-validation)
  - [Table of contents](#table-of-contents)
  - [Manual checklist](#manual-checklist)
    - [Structure](#structure)
    - [Frontmatter fields](#frontmatter-fields)
    - [Name](#name)
    - [Description](#description)
    - [Description quality score](#description-quality-score)
      - [1. Action verbs (max 25 points)](#1-action-verbs-max-25-points)
      - [2. Trigger phrases (max 25 points)](#2-trigger-phrases-max-25-points)
      - [3. Keyword density (max 25 points)](#3-keyword-density-max-25-points)
      - [4. Specificity (max 15 points)](#4-specificity-max-15-points)
      - [5. Length (max 10 points)](#5-length-max-10-points)
      - [Interpreting the score](#interpreting-the-score)
    - [Compatibility field](#compatibility-field)
    - [Sizing](#sizing)
    - [File references](#file-references)
    - [Cross-agent compatibility](#cross-agent-compatibility)
  - [External tools](#external-tools)
    - [skillcheck](#skillcheck)
    - [skills-ref](#skills-ref)

---

## Manual checklist

Run through these checks without installing any external tools. Derived from the validation rules in
[`skillcheck`](https://pypi.org/project/skillcheck/) v0.2.0 and
[`skills-ref`](https://github.com/agentskills/agentskills/tree/main/skills-ref).

### Structure

- [ ] Skill path is a directory containing a file named `SKILL.md`
- [ ] `SKILL.md` starts with YAML frontmatter between `---` delimiters
- [ ] Frontmatter is a valid YAML mapping (not a list or scalar)

### Frontmatter fields

- [ ] `name` is present and is a string (reject YAML-coerced values like `true`, `123`, `null`)
- [ ] `description` is present, is a string, and is non-empty after trimming whitespace
- [ ] No unknown fields -- only these are recognized:

  `allowed-tools`, `compatibility`, `description`, `disable-model-invocation`, `license`, `metadata`, `name`

- [ ] No YAML anchors (`&`) or aliases (`*`) in frontmatter

### Name

- [ ] Max 64 characters
- [ ] Lowercase alphanumeric and hyphens only (`^[a-z0-9-]+$`)
- [ ] Does not start or end with a hyphen
- [ ] No consecutive hyphens (`--`)
- [ ] Matches the parent directory name exactly (VS Code silently fails to load the skill otherwise)
- [ ] Does not contain reserved words: `claude`, `anthropic`

### Description

- [ ] Max 1024 characters
- [ ] No XML or HTML tags (`<...>`)
- [ ] No first-person pronouns ("I can", "I will", "My")
- [ ] No second-person pronouns ("You can", "You should", "You must")
- [ ] Includes both what the skill does and when to use it
- [ ] Quality score is 80 or higher (see scoring algorithm below)

### Description quality score

Score the description on five dimensions (0-100 total). Each dimension is scored independently and the results are
summed.

#### 1. Action verbs (max 25 points)

Check whether the description starts with an action verb and count how many action verbs appear in total.

| Condition                                                     | Points |
| ------------------------------------------------------------- | ------ |
| Starts with an action verb AND contains 2+ action verbs total | 25     |
| Starts with an action verb only                               | 20     |
| Does not start with one, but contains 2+ action verbs         | 15     |
| Contains exactly 1 action verb (not leading)                  | 10     |
| No action verbs found                                         | 0      |

Action verb list (match both base and third-person `-s` forms):

`automate`, `build`, `check`, `classify`, `compile`, `configure`, `convert`, `create`, `decrypt`, `deploy`, `detect`,
`download`, `encrypt`, `execute`, `extract`, `fetch`, `format`, `generate`, `identify`, `install`, `lint`, `migrate`,
`monitor`, `parse`, `process`, `provision`, `rank`, `remove`, `run`, `scaffold`, `scan`, `score`, `send`, `set`,
`summarize`, `sync`, `test`, `transform`, `translate`, `update`, `upload`, `validate`

#### 2. Trigger phrases (max 25 points)

Count how many trigger phrase patterns match the description (case-insensitive).

| Condition                                                                              | Points |
| -------------------------------------------------------------------------------------- | ------ |
| 2 or more trigger phrases match                                                        | 25     |
| Exactly 1 trigger phrase matches                                                       | 20     |
| No trigger phrases, but contains weak signal words (`when`, `whenever`, `if the user`) | 10     |
| No matches at all                                                                      | 0      |

Trigger phrase patterns:

- "use (this) (skill) when"
- "activate (this) (skill) for/when"
- "run (this) (skill) when"
- "invoke (this) (skill) when"
- "whenever (the) user mentions/asks/requests/needs/wants"
- "make sure to use this skill"
- "trigger(s/ed) when/for/by"

#### 3. Keyword density (max 25 points)

Compute the ratio of content words (non-stop-words) to total words.

| Content-word ratio | Points |
| ------------------ | ------ |
| >= 0.60            | 25     |
| >= 0.45            | 20     |
| >= 0.30            | 15     |
| < 0.30             | 5      |

Stop words (exclude these when counting content words):

`a`, `about`, `above`, `after`, `again`, `all`, `an`, `and`, `any`, `are`, `as`, `at`, `be`, `because`, `been`,
`before`, `being`, `below`, `between`, `both`, `but`, `by`, `can`, `could`, `did`, `do`, `does`, `during`, `each`,
`few`, `for`, `from`, `further`, `had`, `has`, `have`, `how`, `if`, `in`, `into`, `is`, `it`, `its`, `just`, `may`,
`might`, `more`, `most`, `must`, `no`, `nor`, `not`, `of`, `on`, `once`, `only`, `or`, `other`, `own`, `same`, `shall`,
`should`, `so`, `some`, `such`, `than`, `that`, `the`, `then`, `these`, `this`, `those`, `through`, `to`, `too`,
`under`, `very`, `was`, `were`, `when`, `where`, `will`, `with`, `would`, `yet`

#### 4. Specificity (max 15 points)

Calculate the percentage of words in the description that are vague words.

| Vague-word percentage | Points |
| --------------------- | ------ |
| 0% (no vague words)   | 15     |
| <= 10%                | 10     |
| <= 20%                | 5      |
| > 20%                 | 0      |

Vague words:

`awesome`, `basic`, `comprehensive`, `cool`, `easy`, `effective`, `efficient`, `flexible`, `general`, `generic`, `good`,
`great`, `handles`, `helpful`, `helper`, `important`, `nice`, `powerful`, `robust`, `simple`, `stuff`, `things`, `tool`,
`useful`, `utility`, `various`

#### 5. Length (max 10 points)

Score based on the character count of the description.

| Character count | Points |
| --------------- | ------ |
| 40-300          | 10     |
| 300-500         | 7      |
| 20-40           | 3      |
| > 500           | 3      |
| < 20            | 0      |

#### Interpreting the score

| Score  | Assessment                                                                            |
| ------ | ------------------------------------------------------------------------------------- |
| 80-100 | Excellent -- description is highly discoverable by agents                             |
| 60-79  | Good -- minor improvements possible                                                   |
| 40-59  | Fair -- likely to be missed in some scenarios; revise trigger phrases and specificity |
| 0-39   | Poor -- agents will struggle to match this skill to user intent; rewrite              |

### Compatibility field

If the `compatibility` field is present:

- [ ] Must be a string
- [ ] Max 500 characters

### Sizing

- [ ] `SKILL.md` body is under 500 lines (frontmatter excluded)
- [ ] No code blocks over 50 lines in the body (extract to reference files)
- [ ] No tables over 20 data rows in the body (extract to reference files)
- [ ] No embedded base64 data in the body

### File references

- [ ] All relative paths in markdown links (`[text](path)`) resolve to existing files within the skill directory
- [ ] All paths in `source:`, `file:`, or `include:` directives resolve to existing files
- [ ] No references escape the skill directory (no `../` that resolves outside the skill root)
- [ ] References are at most one directory level deep from `SKILL.md` (e.g., `references/foo.md` is valid,
      `references/sub/foo.md` is not)

### Cross-agent compatibility

These are informational notes, not errors:

- `model`, `disable-model-invocation`, `mode`, `hooks`, `agent`, `skills` are Claude Code-specific fields. They are
  ignored by VS Code/Copilot.
- `version`, `author`, `tags`, `allowed-tools`, `user-invocable`, `context` have unverified behavior in Codex and
  Cursor.

---

## External tools

When the project permits installing third-party packages, these tools provide automated validation.

### skillcheck

Comprehensive quality gate with description scoring, token budgets, file reference validation, and CI integration.

```bash
pip install 'skillcheck[tiktoken]'
skillcheck path/to/SKILL.md
```

The `tiktoken` extra improves token count accuracy (~5% error vs. ~15% with the heuristic fallback).

Key options:

- `--format json` -- machine-readable output for CI pipelines
- `--min-desc-score N` -- fail if description quality score is below N
- `--strict-vscode` -- promote VS Code compatibility issues to errors
- `--skip-dirname-check` -- skip directory-name matching (useful for CI temp paths)
- `--skip-ref-check` -- skip file reference validation

See [`skillcheck` on PyPI](https://pypi.org/project/skillcheck/) for the full option list.

### skills-ref

Lighter reference implementation for basic spec compliance. Checks frontmatter validity, name constraints, and directory
structure, but does not score descriptions or validate file references.

```bash
# Clone and install from the agentskills repository
git clone https://github.com/agentskills/agentskills.git
cd agentskills/skills-ref
pip install -e .

# Validate a skill
skills-ref validate path/to/skill-directory
```

See [`skills-ref` on GitHub](https://github.com/agentskills/agentskills/tree/main/skills-ref) for details.
