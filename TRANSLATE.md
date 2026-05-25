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
