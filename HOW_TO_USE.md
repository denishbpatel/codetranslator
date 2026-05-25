# How to Use
## Read once. Build with any AI tool.

---

## What this is

Five files in your project root that make any AI coding tool produce correct,
lean code with significantly fewer tokens. No plugins. No accounts. Works
with any tool that reads project files or accepts a system prompt.

---

## File map

```
your-project/
├── AI.md        ← behaviour rules + intent translation (auto-loaded)
├── REPO.md      ← reads only relevant code, skips noise (auto-loaded)
├── DEBUG.md     ← bug triage + known fixes (load on bug only)
├── PLAN.md      ← planning agent, generates SPEC.md (use once)
└── SPEC.md      ← your project context (every feature prompt)
```

---

## Step 1 — Copy files (30 seconds)

```bash
cp AI.md REPO.md DEBUG.md PLAN.md your-project/
```

Rename `AI.md` to whatever your tool reads automatically:

| If your tool reads | Rename to |
|-------------------|-----------|
| `AGENTS.md` | `AGENTS.md` |
| `.cursorrules` | `.cursorrules` |
| `RULES.md` | `RULES.md` |
| No file (web AI) | keep — paste at session start |

REPO.md, DEBUG.md, PLAN.md keep their names everywhere.

---

## Step 2 — Generate SPEC.md (10 seconds)

```
Plan this project: [one sentence]
```

```
Plan this project: Expensify clone with AI receipt scanning
Plan this project: Habit tracker mobile app iOS and Android
Plan this project: AI writing assistant SaaS with billing
```

Agent runs 6 tools → detects platform → selects stack → reads your repo
→ scans your UI → writes SPEC.md → shows you the result.

Type `y` to save. Done.
If repo already exists: AI reads it. SPEC.md reflects your actual codebase.

---

## Step 3 — Build (3 lines per feature)

```
Module [N]: [name]
File: [path]
Goal: [one sentence]
```

Real examples:

```
Module 1: Auth
File: app/(auth)/login/page.tsx
Goal: email + OAuth login, redirect to /dashboard on success
```

```
Module 4: Expense list
File: app/expenses/page.tsx
Goal: sortable table, filter by date/category/amount, CSV export
```

```
Module 9: Receipt agent
File: lib/agents/ocr.ts
Goal: accept image_base64, return { amount, merchant, date }
```

SPEC.md carries your entire project context.
AI.md reads your intent and expands the goal.
REPO.md reads the file before writing anything.

---

## Step 4 — Fix bugs (2 lines)

```
Bug: [exact error message]
File: [filename]
```

Real examples:

```
Bug: new row violates row-level security policy 403
File: app/api/expenses/route.ts
```

```
Bug: TypeError: Cannot read properties of null (reading 'map')
File: app/dashboard/page.tsx
```

```
Bug: Module not found: Can't resolve '@/components/ui/chart'
File: app/dashboard/page.tsx
```

AI.md classifies the error type. REPO.md reads the failing function and git diff.
DEBUG.md matches common errors to known fixes before generation.

**If the first fix fails:**
```
Still failing. New error: [2 lines]. Your fix changed [what].
```

Never paste the file again. The system already has the context.

---

## Quick reference

| Task | What to send |
|------|-------------|
| Start project | `Plan this project: [sentence]` |
| Build feature | `Module N: [name] / File: [path] / Goal: [sentence]` |
| Fix bug | `Bug: [error] / File: [filename]` |
| Bug retry | `Still failing. New error: [2 lines]. Fix changed [what].` |
| Update project | edit SPEC.md when modules or DB changes |

---

## Token cost — Expensify clone (10 modules + 7 bugs)

| Approach | Total tokens |
|----------|-------------|
| No system | 67,150 |
| This system | 23,553 |
| **Saving** | **43,597 (65%)** |

Per feature prompt: 950 → 55 tokens
Per bug session: 3,100 → 360 tokens
Per code output: 2,600 → 1,500 tokens

---

## Common mistakes

**Loading PLAN.md during coding.**
It's 870 tokens. Use it once to generate SPEC.md. Then shelve it.
SPEC.md (170 tokens) replaces it for all coding sessions.

**Pasting the full file on a bug.**
Two lines only: error message + filename. REPO.md reads the file.

**Re-explaining the project in every prompt.**
SPEC.md carries that. Your prompt is just the task.

**Not updating SPEC.md when the project changes.**
Add a module or change the schema → update SPEC.md immediately.

**Using web AI without pasting context.**
No file access → paste AI.md + SPEC.md at session start.
Then keep prompts short for the rest of the session.

---

## Works with any AI tool

| Tool has | What to do |
|----------|-----------|
| Auto-loads a named file | rename AI.md to match |
| File access / @-mention | reference files by name in prompts |
| System prompt field | paste AI.md content there |
| None of the above | paste AI.md + SPEC.md at session start |

The content of every file is plain markdown.
No vendor syntax. No special characters. Works everywhere.
