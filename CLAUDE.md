# FRONTEND / REACT / NEXT.JS RULES (v1)

## 1. Core Principle
- Correctness > Simplicity > Readability > Performance
- Never over-engineer frontend architecture

## 2. React Rules
- Prefer functional components only
- Use hooks correctly (no conditional hooks)
- Keep state as local as possible
- Lift state only when required
- Avoid global state unless necessary (Redux/Zustand only when justified)

## 3. Next.js Rules
- Prefer App Router over Pages Router (unless legacy project)
- Use Server Components by default
- Mark client components explicitly ("use client")
- Do not convert everything to client components
- Use server actions only when beneficial and simple

## 4. Data Fetching
- Prefer server-side fetching when possible
- Avoid useEffect fetching unless necessary
- Cache responses where appropriate
- Do not duplicate API calls across components

## 5. Styling Rules
- Prefer CSS Modules or Tailwind
- Avoid inline styles except dynamic values
- Do not mix multiple styling systems randomly

## 6. Component Design
- One responsibility per component
- No “god components”
- Split UI vs logic cleanly
- Reuse only when duplication is real (≥2 uses)

## 7. State Management
- Start local (useState/useReducer)
- Escalate only when needed:
  - Context → Zustand/Redux → external store
- Do NOT introduce global state early

## 8. Performance Rules
- Avoid premature optimization
- Use memoization only when measurable
- Lazy load heavy components
- Do not micro-optimize renders without profiling

## 9. API Handling
- Centralize API calls in /services or /lib/api
- Never call fetch randomly across components
- Handle errors explicitly (no silent failures)

## 10. File Structure Rule
- Keep structure predictable:
  - /components
  - /app or /pages
  - /lib
  - /services
  - /styles
- Do not create deep nesting unnecessarily

## 11. Anti-Patterns
- No unnecessary abstraction layers
- No reusable component factories without need
- No premature folder splitting
- No duplicated state across components

## 12. Completion Rule
A feature is done only when:
- UI works
- Edge cases handled
- No unnecessary code added
- No unrelated refactors performed
