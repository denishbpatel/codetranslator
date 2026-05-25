# Debug Protocol

## Step 1 — Pre-check (60 seconds, 0 tokens)
□ Package installed? (check node_modules)
□ Env variable set? (.env.local / app.json)
□ Error in your code or a library? (stack trace line numbers)
□ Files saved?
□ Cache cleared? (expo start --clear / rm -rf .next)
□ Fails on both platforms?
□ Did this work before? What changed? (git diff)
□ Simpler version that works?
All 8 checked and still broken → Step 2.

## Step 2 — Classify, then send 2 lines
```
Bug: [exact error message]
File: [filename only]
```
TRANSLATE.md classifies automatically. REPO.md reads the function.
Do NOT paste the file. Do NOT fill a template. Two lines only.

## Step 3 — Known errors

### React Native + Expo
```
Unable to resolve module X        → npx expo install X
Metro ENOENT / cache corrupt      → npx expo start --clear
null is not an object (X.Y)       → X?.Y optional chaining
Text strings must be in Text      → wrap strings in <Text>
EAS Build iOS signing error       → run eas credentials
useRouter outside provider        → _layout.tsx needs <Stack>
Dynamic route not matching        → filename must be [param].tsx
```

### Supabase
```
403 / RLS violation               → Auth → Policies in dashboard
JWT expired                       → refreshSession() on mount
AuthSessionMissingError           → getSession() before protected route
permission denied for table X     → CREATE POLICY for authenticated role
CORS error                        → add domain in Supabase Settings → API
```

### Next.js
```
Hydration failed                  → useEffect or dynamic(ssr:false)
useRouter outside app             → add 'use client'
NEXT_PUBLIC_ undefined            → rename env var with prefix
API route 404                     → app/api/[name]/route.ts + export GET/POST
Module not found                  → npm install, check import spelling
```

### TypeScript
```
Type X not assignable to Y        → fix types, never use 'as'
Object is possibly null           → add if(x) guard
Property X does not exist         → optional chaining ?.
```

### AI Agent
```
429 rate limit                    → backoff 1s → 2s → 4s
Context length exceeded           → summarize old turns
Tool not found                    → validate names against registry
Function call loop                → iteration counter, hard cap
```

## Step 4 — Fix loop
Attempt 2+: new error only — never repaste the file.
  "Still failing. New error: [2 lines]. Your fix changed [what]."
After 3 fails: restate goal not code.
  "I'm trying to [goal]. Is there a better approach?"
