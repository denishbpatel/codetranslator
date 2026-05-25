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
