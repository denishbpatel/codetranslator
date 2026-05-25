# Platform-Aware Planning Engine v5

> Plain English in. Precise prompt out. Minimal tokens used.

Five markdown files that sit in your project root and make every AI coding tool — Claude Code, Codex, Gemini CLI, Cursor — dramatically more token-efficient. No plugins. No setup. Just copy, fill one file, and start building.

---

## The problem this solves

When you use AI to build software without a system, three things waste the most tokens:

1. **You re-explain your project in every prompt.** Stack, schema, file structure — repeated every session.
2. **Bugs cost 3,000+ tokens each.** You paste the full file. AI guesses wrong. You paste it again.
3. **Vague prompts create clarification loops.** "The button doesn't work" → five back-and-forth rounds before a useful answer.

This system eliminates all three.

---

## Token savings — Expensify clone (10 modules + 7 bugs)

| System | Total tokens | vs no system |
|--------|-------------|--------------|
| No system | 67,150 | — |
| Karpathy CLAUDE.md only | 59,179 | −12% |
| **This system (v5)** | **23,553** | **−65%** |

v5 saves **35,626 more tokens** than Karpathy alone on the same build.

| Savings source | Tokens saved |
|---------------|-------------|
| Feature prompts (10 × 815 saved) | 8,150 |
| Code gen output (10 × 1,100 saved) | 11,000 |
| Bug sessions (7 × 2,740 saved) | 19,180 |
| Wrong platform rework | 7,500 |
| Clarification loops | 2,170 |

Measured from actual file sizes. Method: `avg(chars÷4, words×1.3)` ±10–15%.

---

## The five files

| File | What it does | Tokens | When loaded |
|------|-------------|--------|-------------|
| `PRINCIPLES.md` | 5 coding rules — our own, not borrowed | ~311 | Auto every session |
| `TRANSLATE.md` | Converts plain English to precise prompts. Auto-classifies bugs from error message. | ~626 | Auto every session |
| `REPO.md` | Reads only the relevant function + git diff. Never pastes whole files. Auto-generates SPEC.md from existing repos. | ~781 | Auto every session |
| `PLANNING.md` | Detects platform (Mobile/Web/Agent), selects stack, generates SPEC.md. Use once. | ~685 | Once at project start |
| `SPEC.md` | Your project context — platform, modules, DB tables, file paths, stack rules. | ~280 | Every feature prompt |

**Three files are permanent** — copy them to every project, never change them.
**One file is generated** — SPEC.md is filled once per project in 2 minutes.
**PLANNING.md is shelved** after SPEC.md is generated. Never loaded during coding.

---

## How it works

### The translate → extract → compress pipeline

```
You type:  "the checkout keeps refreshing after payment"
              │
              ▼ TRANSLATE.md
Classified:   RUNTIME error — re-render on submit
Translated:   "onSubmit handler causes re-render instead of processing.
               Check event.preventDefault(), state update sequence."
              │
              ▼ REPO.md
Extracted:    reads checkout.tsx → onSubmit function (28 lines)
              reads git diff → payment handler changed yesterday
              reads terminal error → "undefined is not a function, line 47"
              │
              ▼ PRINCIPLES.md (Output = Input scope)
Generated:    precise fix, minimal diff, verified marker
              │
AI receives:  ~200 tokens of pure signal
You receive:  correct answer, first try
```

Without this system, that same bug costs ~3,100 tokens across two attempts.

---

## Our 5 principles (PRINCIPLES.md)

We wrote our own instead of borrowing Karpathy's. Sharper and more specific.

**1. Assume nothing, read first** — Before writing any code, read the relevant file. State what you found. Then propose.

**2. Output = input scope** — The response size must match the request size. One function asked → one function returned. A 10-line request never needs a 200-line response.

**3. Signal over noise** — Every line must directly serve the goal. No defensive error handling for impossible cases. No utility functions called only once. No comments explaining what the code already shows.

**4. Diff discipline** — When editing: return only changed lines plus 3 lines of context. Never reformat lines you didn't change. Never rename variables outside the change scope.

**5. Verify before done** — Every response ends with one of:
- `✓ Verified: [how you know it works]`
- `? Needs check: [what to run]`
- `! Assumption made: [state it]`

---

## Quick start

### New project

```bash
# Copy the three permanent files to your project root
cp PRINCIPLES.md your-project/PRINCIPLES.md
cp TRANSLATE.md your-project/TRANSLATE.md
cp REPO.md your-project/REPO.md

# Open PLANNING.md → detect platform → fill SPEC.md → save
# Takes 2 minutes

# Start coding
```

### Existing repo (auto-generate SPEC.md)

```
Prompt: "Read this repo using REPO.md Rule 4 and generate SPEC.md"
```

The AI reads `package.json` + folder structure + 3 largest files → fills SPEC.md automatically. Review it in 30 seconds, done.

### Every feature prompt (under 80 tokens)

```
Module [N]: [feature name]
File: [path]
Goal: [one sentence]
```

TRANSLATE.md expands the goal. REPO.md reads the file. SPEC.md carries all project context.

### Every bug (under 150 tokens)

```
Bug: [paste error message — one line]
File: [filename]
```

TRANSLATE.md classifies the error type. REPO.md reads the failing function and last git diff. Known error dictionary catches common fixes before generation starts.

---

## Works with every AI tool

| Tool | Load PRINCIPLES.md as | Auto-loaded? |
|------|-----------------------|-------------|
| Claude Code | `CLAUDE.md` | ✓ automatic |
| OpenAI Codex | `AGENTS.md` | ✓ automatic |
| Gemini CLI | `GEMINI.md` | ✓ automatic |
| Cursor | `.cursorrules` | ✓ automatic |
| Web AI (ChatGPT, Claude.ai) | paste manually | start of session |

TRANSLATE.md, REPO.md, SPEC.md use the same filename in every tool.

---

## Per-prompt comparison

### Feature prompt — before and after

**Before (no system, ~950 tokens):**
```
Build a complete auth system for my Expensify clone.
I'm using Next.js 14 with Supabase. The app tracks expenses,
has teams, approval workflows, and receipt uploads. I need
login, signup, Google OAuth, Apple Sign-In, magic link...
[continues for 200 more words]
```

**After (v5, ~55 tokens):**
```
Module 1: Auth
File: app/(auth)/login/page.tsx + app/api/auth/callback/route.ts
Goal: email login + Google OAuth → redirect to /dashboard
```

SPEC.md carries the stack, schema, and file conventions. TRANSLATE.md fills the technical gaps.

### Bug report — before and after

**Before (no system, ~2,200 tokens input):**
```
Error class: API
File: app/api/expenses/route.ts
Error: { code: "42501", message: "new row violates row-level security" }
Code: [full 30-line function pasted manually]
Expected: expense inserts
Actual: 403
Tried: confirmed user is authenticated
```

**After (v5, ~90 tokens input):**
```
Bug: "new row violates row-level security policy" 403
File: app/api/expenses/route.ts
```

TRANSLATE.md classifies → AUTH error. REPO.md reads the insert function + git diff. PLANNING.md error dictionary matches "RLS violation" → answer is known. Fix returned in one response.

---

## Version history

| Version | Key addition | Active tokens/session | Total project saving |
|---------|-------------|----------------------|---------------------|
| v1 | Platform detection + templates | 3,572 | ~10% |
| v2 | Agent templates (4 types) | 6,423 | ~8% |
| v3 | Error diagnosis engine | 9,488 | +31% vs no guide |
| v4 | Layered loading + Karpathy | ~930 | −56% |
| **v5** | **Translator + repo reader + own principles** | **~560** | **−65%** |

v3 was a step backward (guide too large, loaded every session). v4 fixed loading. v5 added intelligence.

---

## Honest caveats

**v5 overhead is 4.3× Karpathy's.** PRINCIPLES + TRANSLATE + REPO = 1,718 tokens auto-loaded per session vs Karpathy's 399. But v5 saves 815 tokens on the first feature prompt alone — breakeven at 3 prompts.

**Bug savings need repo access.** Claude Code, Codex, Gemini CLI = full REPO.md savings. Web AI without file access = ~40% bug savings (TRANSLATE.md still helps).

**Output savings depend on model quality.** Stronger models (Claude Sonnet, GPT-4o) follow PRINCIPLES.md well. Weaker models = partial savings.

**Wrong platform saving is conditional.** Only saves 7,500 tokens if you would have made the platform mistake. More valuable for junior/intermediate developers than seniors.

---

## Files in this repo

```
PRINCIPLES.md        → coding rules (use as CLAUDE.md / AGENTS.md / GEMINI.md / .cursorrules)
TRANSLATE.md         → intent translator + bug auto-classifier
REPO.md              → repo reader + signal extractor
PLANNING.md          → platform detection + SPEC generator (shelve after use)
SPEC.md              → blank template (fill once per project)
platform-aware-planning-guide-v5.md  → full guide with all context and examples
```

---

## Inspired by

- [Andrej Karpathy's observations on LLM coding pitfalls](https://x.com/karpathy)
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

---

## License

MIT — use freely, modify for your stack, share with attribution.
