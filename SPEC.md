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
## UI
Component library: [shadcn/ui / NativeBase / custom]
Styling: [Tailwind / StyleSheet / NativeWind]
Colors: primary #[hex], surface #[hex], error #[hex]
Typography: heading font-semibold text-xl, body text-sm text-gray-600
Spacing: base unit 4px — use multiples (p-4, gap-8, etc.)
Border radius: rounded-lg on cards, rounded-md on inputs
Buttons: primary = bg-primary text-white, secondary = border border-primary
Cards: bg-white rounded-lg border border-gray-200 p-4 shadow-sm
Forms: label above input, error below, full width inputs
Nav: bottom tab bar (mobile) / left sidebar (web)
Empty states: centered icon + heading + subtext + CTA button
Loading: skeleton screens, not spinners

## UI — Mobile
Safe area: SafeAreaView on all screens
Touch targets: min 44×44px on all tappable elements
Gestures: swipe left to delete, pull to refresh on lists
Keyboard: KeyboardAvoidingView on all forms
Platform: iOS uses SF Symbols style, Android uses Material style

## UI — Web
Layout: max-w-7xl mx-auto px-4 wrapper on all pages
Responsive: mobile-first, md: breakpoint for sidebar
Dark mode: supported via Tailwind dark: classes
Animations: framer-motion, 200ms ease transitions only
Tables: striped rows, sticky header, sortable columns
Errors: [paste only your stack's rows from PLANNING.md Step 4]
