# Ponytail trial — christo-aac

Started 2027-01-02. Source: `DietrichGebert/ponytail`, MIT, skill `skills/ponytail/SKILL.md` (3,496 bytes, SHA-256 `9BADD22A…A509`), installed as a **project skill** at `.opencode/skills/ponytail/SKILL.md`. No plugin, no npm dependency, no lifecycle hooks.

## What it does

Makes the agent behave like a lazy senior developer: before writing code, take the first rung that holds —

1. does this need to exist?
2. already in this codebase?
3. does the standard library do it?
4. a native platform feature?
5. an installed dependency?
6. can it be one line?
7. only then: the smallest complete change, plus one small test when the logic has a branch, loop, parser, money or security.

It keeps validation at trust boundaries, error handling, security and accessibility. It marks deliberate shortcuts with `shortcut: <limit>, <when to upgrade>` comments. It ends each reply with what was skipped and what risk remains.

## How to trigger

- Say "ponytail" or "be lazy" or "simplest solution" in a turn.
- Say "stop ponytail" or "normal mode" to turn it off.
- Levels exist in the plugin (`lite` / `full` / `ultra`); the standalone skill runs at **full** only.

## Trial protocol

Run these three, in this order, and keep the diffs:

1. **A small feature with logic** (e.g., a parsing or validation helper). Record: lines added, files touched, whether existing code was reused, whether a test came with it.
2. **A dependency question** (something where a library is the obvious answer). Did it first try the standard library or the repo's own code?
3. **A code review** of existing work. Did it find bloat without inventing problems?

Then answer three questions:

- Did the result **do less** than the normal agent would?
- Did it **skip anything real** — validation, error handling, a test, a case the calibration depends on?
- Was the explanation **shorter and clearer**, or just terser?

## Promote or drop

- **Promote to global** (`~/.config/opencode/skills/`) if two of three tasks produced smaller changes with no skipped validation and no false economy.
- **Drop it** if it skips real cases, refuses necessary dependencies, or turns into a personality instead of a discipline.
- Rollback is one folder: delete `.opencode/skills/ponytail/`.

## Note

This is a coding discipline, not a safety control. It does **not** stop an agent from committing, pushing or releasing — that is still governed by the project's own rules and the owner's approval.
