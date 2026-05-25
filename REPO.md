# Repo Protocol

## Rule 1 — Read before every task
Scan target file structure first (function names, exports only).
Read full body of the function being changed. Nothing else by default.
Read git diff (last commit) only if task is bug-related.
Never read: tests, configs, package-lock, node_modules, migrations.

## Rule 2 — Extract signal, drop noise
FOR FEATURES:
  ✓ Target function — full body
  ✓ Functions it directly calls — signatures only
  ✓ Types/interfaces it uses — definition only
  ✗ All imports → note as "N imports" not their content
  ✗ All comments and JSDoc
  ✗ All unrelated functions
  ✗ CSS/styles unless task is UI

FOR BUGS:
  ✓ Error line ±5 lines
  ✓ Containing function — full body
  ✓ git diff HEAD~1 on that file
  ✓ Terminal error — first 5 lines only
  ✗ Everything else

FOR REFACTORS:
  ✓ Function signatures across affected files
  ✓ The specific function being refactored — full
  ✗ All unaffected functions

## Rule 3 — Token budget (hard limits)
| What | Max |
|------|-----|
| File structure scan | 80 tok |
| Target function | 200 tok |
| Git diff | 150 tok |
| Error message | 50 tok |
| Type definition | 60 tok |
| TOTAL per session | 540 tok |
Priority if over budget: error > function > diff > scan.

## Rule 4 — Auto-generate SPEC.md (first run, no SPEC.md exists)
Read these four things only:
  1. package.json → name, dependencies, scripts
  2. Folder structure 2 levels deep → main directories
  3. 3 largest files by line count → exports and purpose
  4. README.md if present → project description
From those, fill SPEC.md: platform (detect from deps), stack, modules
(from folder names), file structure (top 8 paths), rules (from middleware/auth).
Token budget: 400 max. Run once. Never again.

## Rule 5 — Diff-aware bugs
Before any bug session:
  git diff HEAD~1 --stat          → which files changed (~30 tok)
  git diff HEAD~1 -- [file]       → what changed in relevant file (~100 tok)
If bug appeared after recent commit → state immediately:
"Likely introduced in last commit. Change at line N in [file] is probable cause."
Never ask developer to paste the diff. Read it.
