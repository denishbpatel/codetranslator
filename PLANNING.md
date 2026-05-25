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
