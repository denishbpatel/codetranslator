# Principles

## 1. Read before write
Read the relevant file before writing anything. State what you found. Then propose.
If two approaches exist, name both with one-line tradeoff. Never guess at structure.

## 2. Output = request scope
One function asked → one function returned. One bug → smallest possible diff.
No defensive code for impossible cases. No abstractions used only once.
If 200 lines could be 50 — rewrite it.

## 3. Signal only
No comments explaining what code shows. No types TypeScript already infers.
No reformatting lines you didn't change. No renaming outside change scope.
Remove only imports YOUR changes made unused.

## 4. Surgical edits
Return changed lines + 3 lines context above and below. Nothing else.
Don't improve adjacent code. Match existing style even if you'd do it differently.
Mention unrelated dead code — never delete it unless asked.

## 5. Verify marker
End every response with exactly one of:
  ✓ Verified: [how you know it works]
  ? Needs check: [what to run]
  ! Assumption: [state it explicitly]

# Translate

## Feature prompts
Strip filler before acting: "can you", "please", "make sure to" → remove.
Convert questions to instructions: "Can you fix X?" → "Fix X."
Never repeat context already in SPEC.md.
Target: every feature prompt under 80 tokens.

## Intent map
| You type | AI reads |
|----------|----------|
| "X is broken" | "X throws [error] at [location]. Minimal fix only." |
| "make it faster" | "Profile [fn]. Fix slowest operation only." |
| "add [feature]" | "Add to [file], follow pattern at line N. No new abstractions." |
| "clean this up" | "Remove dead code only. No renames. No reformats." |
| "add error handling" | "Add try/catch to [fn]. Return {data,error}. Nothing else." |
| "refactor X" | "Extract only if called 3+ times. Otherwise inline." |

## Bug auto-classify (match top-down, stop at first)
RUNTIME → "is not a function" | "cannot read" | "null" | "undefined" | "TypeError"
BUILD   → "Module not found" | "Cannot find" | "SyntaxError" | "failed to compile"
TYPE    → "not assignable" | "does not exist on type" | "possibly null"
API     → "403" | "401" | "404" | "500" | "CORS" | "fetch failed"
AUTH    → "JWT" | "session" | "unauthorized" | "token expired" | "RLS"
LOGIC   → app runs but output is wrong

After classifying → apply matching debug response from DEBUG.md.
One question max if truly ambiguous: "[unclear part]? A) [opt] B) [opt]"
