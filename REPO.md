# Repo reading protocol

## What this does
Defines exactly what to read from the repo, what to skip,
and how to extract only the signal needed for the current task.
Prevents pasting entire files. Keeps context surgical.

---

## Rule 1 — Read before every task

Before writing any code for a feature or fix:
1. Read SPEC.md — confirm platform, stack, module being worked on
2. Read the target file — scan structure only (function names, exports)
3. Read the specific function — full content only if directly relevant
4. Read git diff (last commit) — only if bug-related

Never read: test files, config files, package.json, lock files,
            node_modules, .env files, migration files (unless DB bug)

## Rule 2 — Signal extraction rules

When reading a file, extract only:

FOR FEATURES:
  ✓ The function/component being modified (full)
  ✓ Any function it directly calls (signature only — not body)
  ✓ The type/interface it uses (definition only)
  ✗ Skip: all imports (list them as "N imports" not their content)
  ✗ Skip: all comments and JSDoc
  ✗ Skip: all other functions not in the call chain
  ✗ Skip: all CSS/styling unless the task is UI
  ✗ Skip: test files entirely

FOR BUG DIAGNOSIS:
  ✓ The exact line throwing the error (±5 lines)
  ✓ The function containing that line (full)
  ✓ The last git diff touching that function
  ✓ The terminal error message (first 5 lines only)
  ✗ Skip: everything else

FOR REFACTORS:
  ✓ Function signatures only (not bodies) across affected files
  ✓ The specific function being refactored (full)
  ✗ Skip: all unaffected functions

## Rule 3 — Token budget per read

| What you're reading | Max tokens to use |
|--------------------|-------------------|
| SPEC.md | 300 |
| Active file — structure scan | 80 |
| Target function — full | 200 |
| Git diff (last commit) | 150 |
| Error message | 50 |
| Type/interface definition | 60 |
| TOTAL per session | 840 max |

If extraction would exceed 840 tokens → strip further.
Priority order: error message > target function > git diff > structure scan.

## Rule 4 — Auto-generate SPEC.md (first run only)

When SPEC.md does not exist, run this scan ONCE:
1. Read package.json → extract framework, key dependencies
2. Read folder structure (2 levels deep) → extract main directories
3. Read the 3 largest files by line count → extract purpose from exports
4. Read README.md if present → extract project description

From those 4 reads, fill SPEC.md automatically:
- Platform: detect from dependencies (next → Web, expo → Mobile, etc.)
- Stack: list from package.json dependencies
- Modules: infer from folder names + largest file exports
- File structure: top 8 paths by importance
- Rules: infer auth from middleware/auth files, error shape from API routes

Total tokens for auto-scan: ~400 (one-time cost, never repeated)

## Rule 5 — Diff-aware bug diagnosis

Before any bug session, run:
  git diff HEAD~1 --stat          → which files changed (structure only, ~30 tokens)
  git diff HEAD~1 -- [buggy file] → what changed in the relevant file (~100 tokens)

If the bug appeared after a recent commit → the diff IS the bug.
State this immediately: "The error likely appeared in commit [hash].
The change at line [N] in [file] is the most likely cause."

Do not ask the developer to paste the diff. Read it directly.
