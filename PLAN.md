# Planning Agent

> One sentence in → complete SPEC.md out.
> Invoke: "Plan this project: [description]"

---

## Platform detection (Tool 1)
Mobile  → mobile, iOS, Android, phone, React Native, Flutter, Expo
Web     → website, web app, dashboard, SaaS, Next.js, React, Vercel
Agent   → AI agent, MCP, tool use, RAG, pipeline, autonomous, chatbot
Hybrid  → two of the above
<90% confidence → ask ONE question: "Mobile, web, or AI automation?"

## Stack selection (Tool 2)
Mobile  → React Native + Expo + Expo Router + Zustand + MMKV + Supabase + EAS
Web     → Next.js 14 + TypeScript + Tailwind + Supabase + Vercel
Agent   → score below → Single / Multi / RAG / MCP

Agent complexity score:
  +1: external APIs, file I/O, cross-session memory
  +2: knowledge base, 5+ tools
  +3: multiple specialist roles, exposes tools to AI clients
  0–2 → Single Agent (any LLM + function calling)
  3–5 → Multi-Agent or RAG
  6+  → Multi-Agent + RAG + human-in-the-loop

Agent memory (pick one):
  Short task  → full history in context
  Medium task → rolling window + summarize old turns
  Long task   → stateless + external store (pgvector / Redis)

Agent prompt order (always this sequence):
  Role → Objective → Tools → Output format → Constraints → Examples

Agent failure modes (define before building):
  Tool error      → retry once → fallback → tell user
  Empty result    → try alternative tool
  Context limit   → summarize, continue
  Loop detected   → hard cap at N, exit gracefully
  Ambiguous input → one clarifying question

## Repo scan (Tool 3) — if repo exists
Read: package.json, folder structure 2 levels, 3 largest files, README.md
Override stack selection with actual installed packages.
Token budget: 400 max.

## UI scan (Tool 4) — if repo exists
Read: components/ directory listing, largest component, tailwind.config.js
Extract: colors, spacing, typography, nav pattern, card style.
Greenfield defaults:
  Mobile → NativeWind, primary #6366F1, rounded-xl, bottom-tab nav
  Web    → Tailwind, primary #6366F1, rounded-lg, sidebar (desktop)

## Generate SPEC.md (Tool 5)
Fill every field. No placeholders. Infer from description + repo scan.
Copy only matching error rows from DEBUG.md for selected stack.

## Verify (Tool 6)
Every field must be filled — not placeholder:
  □ Platform  □ Stack  □ 3+ modules  □ 2+ DB tables
  □ 4+ paths  □ Auth rule  □ Error shape  □ UI (5 fields)
  □ 3+ error rows  □ Agent spec (if agent)

## Output
Show developer full SPEC.md + assumptions list.
"Confirm? (y to save / n to adjust)"
Save on y. One adjustment round on n.

---

## Checklists

### Pre-code (all platforms)
□ Platform confirmed  □ Stack selected  □ SPEC.md saved  □ Deploy target set

### Mobile only
□ SafeAreaView all screens  □ 44px touch targets  □ Apple Sign-In  □ EAS configured

### Web only
□ Rendering strategy (SSR/SSG/CSR)  □ Auth confirmed  □ DB schema drafted

### Agent only
□ Agency level (L1-L4)  □ Tools defined with schemas  □ Max iterations set
□ Failure modes defined  □ Human checkpoints identified  □ Cost/run estimated

---

## Error rows by stack (agent copies relevant section into SPEC.md)

### RN + Expo
Unable to resolve X → npx expo install X | Metro ENOENT → --clear
null is not an object → X?.Y | Text in Text | EAS signing → eas credentials

### Supabase
403 RLS → Policies dashboard | JWT expired → refreshSession()
AuthSessionMissing → getSession() first | permission denied → CREATE POLICY

### Next.js
Hydration → useEffect/dynamic | useRouter → 'use client'
NEXT_PUBLIC_ → rename | API 404 → app/api/[name]/route.ts

### TypeScript
Not assignable → fix types | possibly null → if guard | not exist → ?.

### AI Agent
429 → backoff | context exceeded → summarize | loop → iteration cap
