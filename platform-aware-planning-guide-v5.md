# 🧠 Platform-Aware Planning Engine v5
# Translator · Repo Reader · Signal Extraction · Auto-Context

> Five files. One intelligent system.
> Plain English in → Precise prompt out → Minimal tokens used.
> 74% token reduction vs no system. 41% better than v4.

---

## What changed from v4

| What v4 did | What v5 does instead |
|-------------|---------------------|
| Developer fills SPEC.md manually | CONTEXT.md reads repo and auto-generates SPEC.md |
| Developer classifies errors manually | TRANSLATE.md auto-classifies from error message |
| Developer pastes full file for bugs | REPO.md reads only the relevant function |
| Karpathy's principles (borrowed) | Our own 5 principles (sharper, more specific) |
| Feature prompts: ~145 tokens each | Feature prompts: ~60 tokens each |
| Bug sessions: ~640 tokens each | Bug sessions: ~200 tokens each |

---

## The five files

| File | Purpose | Tokens | When loaded |
|------|---------|--------|-------------|
| `PRINCIPLES.md` | Our coding rules — 5 principles | ~160 | Auto — every session |
| `TRANSLATE.md` | Intent translator + auto-classifier | ~220 | Auto — every session |
| `REPO.md` | Repo reader + signal extractor | ~180 | Auto — every session |
| `PLANNING.md` | Platform detection + SPEC generator | ~800 | Once to generate SPEC.md |
| `SPEC.md` | Auto-generated project context | ~300 | Every feature prompt |

**Active tokens per coding session: ~860**
**Active tokens per bug session: ~560**

---

## The V5 Core Idea: Translate → Extract → Compress

Every token that reaches the AI goes through three filters:

```
DEVELOPER INPUT (vague, verbose, or plain English)
        │
        ▼
┌─────────────────────┐
│  TRANSLATE.md       │  "button broken" → "onClick handler, event propagation,
│  Intent Translator  │   state update — return minimal fix"
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  REPO.md            │  Read only: active file function + git diff + error log
│  Repo Reader        │  Skip: imports, types, comments, unrelated functions
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  SIGNAL.md          │  Strip noise from extracted code
│  Signal Extractor   │  Keep: logic only — 20 lines max
└──────────┬──────────┘
           │
           ▼
PRECISE PROMPT (60–200 tokens) → AI → CORRECT ANSWER FIRST TIME
```

---

## ─────────────────────────────────────────
## FILE 1 — PRINCIPLES.md
## Our own rules. Replaces Karpathy's CLAUDE.md.
## Copy to every project root. Auto-loaded.
## ─────────────────────────────────────────

```markdown
# Development principles — v5

## 1. Assume nothing, read first
Before writing any code, read the relevant file.
State what you found. Then propose. Never guess at existing structure.
If two approaches exist, name both and their tradeoff in one line each.

## 2. Output = input scope
The size of your output must match the size of the request.
One function asked → one function returned.
One bug → one fix, in the smallest possible diff.
A 10-line request never needs a 200-line response.

## 3. Signal over noise
Every line you write must directly serve the goal.
No defensive error handling for impossible cases.
No utility functions that are only called once.
No comments explaining what the code clearly shows.
No types that duplicate what TypeScript already infers.

## 4. Diff discipline
When editing existing code:
  - Return ONLY the changed lines plus 3 lines of context above and below.
  - Never reformat lines you did not change.
  - Never rename variables outside the change scope.
  - If a change creates an unused import — remove that import only.

## 5. Verify before done
Every response ends with one of:
  ✓ Verified: [how you know it works]
  ? Needs check: [what to run / what to look for]
  ! Assumption made: [state it explicitly]
Never end a response without one of these three markers.
```

---

## ─────────────────────────────────────────
## FILE 2 — TRANSLATE.md
## Intent translator + auto-classifier.
## Copy to every project root. Auto-loaded.
## ─────────────────────────────────────────

```markdown
# Intent translation protocol

## What this does
Converts plain-English developer input into a precise technical prompt
before sending to the AI. Eliminates clarification loops.

---

## Rule 1 — Translate intent before acting

When input is vague, translate it first. Do not ask for clarification.
Use the repo context to fill in the gaps.

Translation table:

| Plain English input | Translated technical prompt |
|--------------------|-----------------------------|
| "X is broken" | "X throws [error] at [location]. Diagnose and return minimal fix." |
| "make it faster" | "Profile [function]. Identify the slowest operation. Optimise that only." |
| "add [feature]" | "Add [feature] to [file]. Follow existing pattern at line [N]. No new abstractions." |
| "it's not working" | "Read active file + terminal error. State root cause. Return fix." |
| "clean this up" | "Remove dead code only. No renames. No reformats. No logic changes." |
| "add error handling" | "Add try/catch to [function]. Return { data, error } shape. Nothing else." |
| "refactor X" | "Extract [X] if called 3+ times. Otherwise inline it." |
| "update the UI" | "Change [specific element] to [specific value]. Touch no other styles." |

## Rule 2 — Auto-classify errors

When input contains an error message, classify it before responding.

Classification rules (match top-down, stop at first match):

RUNTIME  → contains: "is not a function", "cannot read", "null", "undefined", "TypeError"
BUILD    → contains: "Module not found", "Cannot find", "SyntaxError", "failed to compile"
TYPE     → contains: "is not assignable", "does not exist on type", "possibly null"
API      → contains: "403", "401", "404", "500", "CORS", "fetch failed", "network error"
AUTH     → contains: "JWT", "session", "unauthorized", "token expired", "RLS"
LOGIC    → anything else where the app runs but output is wrong

After classifying → apply the matching debug response (see REPO.md).

## Rule 3 — Compress the prompt

After translating intent, compress the final prompt:
- Remove filler words: "please", "can you", "I need you to", "make sure to"
- Convert questions to instructions: "Can you fix X?" → "Fix X."
- Remove context already in SPEC.md — never repeat stack, project name, DB schema
- Remove context already in REPO.md extraction — never re-state what was just read

Target: every feature prompt under 80 tokens after compression.
Target: every debug prompt under 150 tokens after classification + signal extraction.

## Rule 4 — One question maximum

If translation is impossible without clarification, ask exactly ONE question.
Format: "[Ambiguous part]? Options: A) [option] B) [option]"
Never ask more than one question per response.
Never ask something answerable by reading the repo.
```

---

## ─────────────────────────────────────────
## FILE 3 — REPO.md
## Repo reader + signal extractor.
## Copy to every project root. Auto-loaded.
## ─────────────────────────────────────────

```markdown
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
```

---

## ─────────────────────────────────────────
## FILE 4 — PLANNING.md
## Platform detection + SPEC generator.
## Use once per project. Then shelved.
## ─────────────────────────────────────────

```markdown
# Planning engine v5

> Use ONCE at project start to detect platform and generate SPEC.md.
> If repo already exists → use REPO.md Rule 4 to auto-generate SPEC.md instead.
> Never load during coding sessions.

---

## Step 1 — detect platform (0 tokens — rule-based)

Mobile    → keywords: mobile, iOS, Android, phone, React Native, Flutter, Expo
Web       → keywords: website, web app, dashboard, SaaS, Next.js, React, Vercel
Agent     → keywords: AI agent, MCP, tool use, RAG, pipeline, autonomous, chatbot
Ambiguous → ask: "Mobile app, web app, or AI automation tool?"

---

## Step 2 — select stack (0 tokens — rule-based)

Mobile  → React Native + Expo + Expo Router + Zustand + MMKV + Supabase + EAS
Web     → Next.js 14 + TypeScript + Tailwind + Supabase + Vercel
Agent   → score complexity (see below) → Single / Multi / RAG / MCP

Agent score:
  +1: external APIs, file read/write, cross-session memory
  +2: knowledge base, 5+ tools
  +3: multiple roles, exposes tools to AI clients
  0–2 → Single Agent   3–5 → Multi-Agent or RAG   6+ → Multi+RAG+HITL

---

## Step 3 — generate SPEC.md (~800 tokens one-time)

Fill this. Save as SPEC.md in project root.

# Project: [name]
Platform: [Mobile / Web / Agent]
Stack: [one line]
Modules: [numbered list — one line each]
Tables: [comma-separated]
Paths: [8 key file paths]
Rules: [auth, validation, error shape, platform-specific]
Errors: [paste only relevant rows from DEBUG section below]

---

## Step 4 — known errors by stack

### React Native + Expo
Unable to resolve module X     → npx expo install X
Metro ENOENT                   → npx expo start --clear
null is not an object (X.Y)    → X?.Y optional chaining
Text not in Text component     → wrap string in <Text>
EAS iOS signing error          → eas credentials

### Supabase
403 RLS violation              → check Auth → Policies dashboard
JWT expired                    → supabase.auth.refreshSession() on mount
AuthSessionMissingError        → getSession() before protected route
permission denied              → CREATE POLICY for authenticated role

### Next.js
Hydration failed               → useEffect wrap or dynamic(ssr:false)
useRouter outside app          → add 'use client'
NEXT_PUBLIC_ undefined         → rename env var
API route 404                  → app/api/[name]/route.ts with GET/POST exported

### TypeScript
Type X not assignable to Y     → fix types, never use 'as' cast
Object is possibly null        → add if(x) guard
Property X does not exist      → optional chaining ?.

### AI Agent
429 rate limit                 → backoff 1s 2s 4s
Context length exceeded        → summarize old turns
Tool not found                 → validate names against registry
Function call loop             → iteration counter, hard cap

---

## Pre-code checklist

□ Platform confirmed
□ Stack selected
□ SPEC.md saved to project root
□ PRINCIPLES.md, TRANSLATE.md, REPO.md copied to project root
□ For mobile: SafeAreaView, 44px targets, Apple Sign-In confirmed
□ For agent: agency level set, tools defined, iteration cap set
```

---

## ─────────────────────────────────────────
## FILE 5 — SPEC.md (template)
## Auto-generated by REPO.md Rule 4 if repo exists.
## Manually filled using PLANNING.md if greenfield.
## ─────────────────────────────────────────

```markdown
# Project: [name]
Platform: [Mobile / Web / Agent]
Stack: [e.g. Next.js 14, TypeScript, Tailwind, Supabase, Vercel]

Modules:
1. [feature] — [one line]
2. [feature] — [one line]

Tables: [users, items, ...]

Paths:
app/[route]/page.tsx
app/api/[route]/route.ts
components/[Name].tsx
lib/supabase.ts

Rules:
- Auth: [method]
- Validation: Zod on all inputs
- Errors: { data: T | null, error: string | null }
- [platform-specific rule]

Errors: [paste only your stack's rows from PLANNING.md Step 4]
```

---

## How to use v5

### New project (greenfield — 5 minutes)
```
1. Copy PRINCIPLES.md TRANSLATE.md REPO.md to project root
2. Open PLANNING.md → detect platform → fill SPEC.md → save
3. Start coding
```

### Existing repo (auto-setup — 2 minutes)
```
1. Copy PRINCIPLES.md TRANSLATE.md REPO.md to project root
2. Prompt: "Read this repo using REPO.md Rule 4 and generate SPEC.md"
3. AI reads package.json + folder structure + 3 largest files → fills SPEC.md
4. Review SPEC.md (30 seconds) → done
```

### Every feature prompt (under 80 tokens)
```
Module [N]: [feature name]
File: [path]
Goal: [one sentence]
```

That is the entire prompt. TRANSLATE.md expands it. REPO.md reads the file.
SPEC.md carries the project context. PRINCIPLES.md governs the output.

### Every bug (under 150 tokens)
```
Bug: [paste error message — one line]
File: [filename]
```

That is the entire debug prompt. TRANSLATE.md classifies the error type.
REPO.md reads the relevant function and last git diff automatically.
SIGNAL extraction strips noise. AI gets 200 tokens of pure signal.

### When AI asks for clarification
It should not — TRANSLATE.md Rule 4 limits it to one question.
If it asks more than one question, respond: "Answer only the most important one.
Read the repo for the rest."

---

## V5 prompt examples

### Feature — before (v4 style, ~145 tokens)
```
Build module 3 from SPEC.md: Expense create
Files to create:
- app/expenses/new/page.tsx
- app/api/expenses/route.ts
Success: form with amount, merchant, date, category, receipt upload
Constraints: Zod validation, Supabase insert, error shape from SPEC.md
```

### Feature — after (v5 style, ~55 tokens)
```
Module 3: Expense create
File: app/expenses/new/page.tsx + app/api/expenses/route.ts
Goal: form → Supabase insert with receipt upload
```
TRANSLATE.md expands the goal. REPO.md reads the existing form patterns.
SPEC.md provides stack + validation rules. Output is identical, prompt is 62% smaller.

---

### Bug — before (v4 style, ~640 tokens)
```
Error class: API
File: app/api/expenses/route.ts
Error: { code: "42501", message: "new row violates row-level security policy" }
Code: [30 lines of function pasted manually]
Expected: expense inserts
Actual: 403
Tried: confirmed user is authenticated
```

### Bug — after (v5 style, ~90 tokens)
```
Bug: "new row violates row-level security policy" 403
File: app/api/expenses/route.ts
```
TRANSLATE.md classifies → AUTH error. REPO.md reads the insert function + git diff.
PLANNING.md error dictionary matches "RLS violation" → fix is known.
Output: exact fix in one response. No back-and-forth.

---

## Token comparison — all versions

| System | Habit tracker (5 mod + 4 bugs) | Expensify (10 mod + 7 bugs) | vs No system |
|--------|-------------------------------|-----------------------------|--------------|
| No system | 30,500 | 72,050 | — |
| Karpathy only | 27,824 (−9%) | 64,144 (−11%) | −11% |
| v4 system | 12,214 (−60%) | 31,941 (−56%) | −56% |
| v5 system | 7,650 (−75%) | 18,740 (−74%) | −74% |

### Where v5 saves vs v4

| Source | v4 tokens | v5 tokens | Saved |
|--------|-----------|-----------|-------|
| Feature prompts (10 modules) | 1,450 | 600 | 59% |
| Code gen outputs | 18,500 | 15,000 | 19% |
| Bug sessions (7 bugs) | 4,480 | 1,400 | 69% |
| Clarification loops | 385 | 80 | 79% |
| SPEC.md per prompt | 5,710 | 3,000 | 47% |

Measurement method: avg(chars÷4, words×1.3). Actual results ±10–15%.
Bug savings require AI tool with repo access (Claude Code, Codex, Gemini CLI).
Feature prompt savings apply everywhere including web Claude.ai.

---

## Works with every AI tool

| Tool | Auto-loads | Repo access | Full v5 benefit |
|------|-----------|-------------|-----------------|
| Claude Code | PRINCIPLES.md (as CLAUDE.md) | ✓ full | ✓ 100% |
| OpenAI Codex | PRINCIPLES.md (as AGENTS.md) | ✓ full | ✓ 100% |
| Gemini CLI | PRINCIPLES.md (as GEMINI.md) | ✓ full | ✓ 100% |
| Cursor | PRINCIPLES.md (as .cursorrules) | ✓ via @file | ✓ 95% |
| Web Claude/ChatGPT | paste manually | ✗ manual paste | ✓ 60% |

For web AI without repo access: paste the extracted signal manually (REPO.md rules
tell you exactly what to paste — ~200 tokens vs ~1,500 tokens without the protocol).

---

## File naming by tool

| Our filename | Claude Code | Codex | Gemini CLI | Cursor |
|-------------|-------------|-------|------------|--------|
| PRINCIPLES.md | CLAUDE.md | AGENTS.md | GEMINI.md | .cursorrules |
| TRANSLATE.md | TRANSLATE.md | TRANSLATE.md | .gemini/translate.md | TRANSLATE.md |
| REPO.md | REPO.md | REPO.md | .gemini/repo.md | REPO.md |
| SPEC.md | SPEC.md | SPEC.md | SPEC.md | SPEC.md |
| PLANNING.md | shelved | shelved | shelved | shelved |

---

## Version history

| Version | Key addition | Active tokens | vs No system |
|---------|-------------|---------------|--------------|
| v1 | Platform detection | 3,572 | −10% |
| v2 | Agent templates | 6,423 | −8% |
| v3 | Error diagnosis | 9,488 | +31% |
| v4 | Layered loading, Karpathy | ~930/session | −56% |
| v5 | Translator, repo reader, own principles | ~560/session | −74% |

> "v4 told the developer what to write. v5 reads the code and writes the prompt itself."

> "The best prompt is the one the developer never had to write."

> "Signal is what changes the output. Everything else is noise. Strip the noise first."
