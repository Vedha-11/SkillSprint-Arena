# Codebase Concerns

**Analysis Date:** 2025-01-14

## Tech Debt

**No Backend Implementation:**
- Issue: Backend directory `Codezetsu/backend/` contains only a placeholder `temp.txt` file with no actual code
- Files: `Codezetsu/backend/temp.txt`
- Impact: Frontend is entirely dependent on mock data; no real API, database, authentication, or code execution functionality exists
- Fix approach: Implement FastAPI backend as specified in `implementation_plan.md` including:
  - User auth endpoints with Supabase
  - Problem CRUD APIs
  - Code execution via Piston API
  - AI evaluation via Groq/Gemini
  - Leaderboard and stats endpoints

**No Data Pipeline:**
- Issue: Data directory `Codezetsu/data/` contains only a placeholder `temp.txt` with no actual problem datasets
- Files: `Codezetsu/data/temp.txt`
- Impact: No real coding problems available; blocked on seeding Supabase with Codeforces/Kaggle datasets
- Fix approach: Download Codeforces API data and Kaggle LeetCode dataset, parse into database format, seed Supabase

**Hardcoded Mock Data Throughout Frontend:**
- Issue: All user data, problems, submissions, achievements, and leaderboard entries are hardcoded in `mockData.ts`
- Files: `Codezetsu/frontend/src/lib/mockData.ts`
- Impact: No real user persistence; app resets on refresh; all users see identical fake data
- Fix approach: Replace mock imports with API calls using axios; implement React Query or SWR for data fetching

**Mock Submission Flow:**
- Issue: Submit button simulates results with `Math.random()` instead of actual code execution
- Files: `Codezetsu/frontend/src/app/arena/page.tsx` (lines 37-56)
- Impact: Code is never actually run; AI evaluation is entirely fake
- Fix approach: Connect to backend `/api/submit` endpoint; implement actual Piston API code execution and LLM evaluation

## Known Bugs

**Fixed Sidebar Width Breaking Small Screens:**
- Symptoms: `ml-[240px]` hardcoded on main content causes layout issues on mobile
- Files: `Codezetsu/frontend/src/app/layout.tsx` (line 38)
- Trigger: View app on screens <768px width
- Workaround: None currently; sidebar collapses but margin remains

**Unused `bossHP` State:**
- Symptoms: Boss HP bar shows 100 always; never decrements
- Files: `Codezetsu/frontend/src/components/BossFight.tsx` (line 16)
- Trigger: Open any boss fight challenge
- Workaround: Visual only; no gameplay impact

**Duplicated `StatusBadge` Component:**
- Symptoms: Identical StatusBadge component defined in two files
- Files: `Codezetsu/frontend/src/app/dashboard/page.tsx` (lines 13-33), `Codezetsu/frontend/src/app/profile/page.tsx` (lines 13-33)
- Trigger: Code duplication; maintenance burden
- Workaround: Extract to shared component in `src/components/`

**Time Calculation Bug:**
- Symptoms: `timeAgo()` calculates against current real time but mock data uses future dates (2026)
- Files: `Codezetsu/frontend/src/app/dashboard/page.tsx` (lines 36-47)
- Trigger: View recent submissions; shows negative/incorrect time
- Workaround: Update mock dates or fix calculation

## Security Considerations

**No Authentication:**
- Risk: App has no real user authentication; anyone can access all features
- Files: Entire `Codezetsu/frontend/src/` directory
- Current mitigation: None - mock data only
- Recommendations: Implement Supabase Auth as planned; add protected routes; implement JWT validation on backend

**No Environment Variables:**
- Risk: No `.env` files detected; API keys will need secure storage when backend is built
- Files: Project root and `Codezetsu/frontend/`
- Current mitigation: No secrets exist yet
- Recommendations: Create `.env.example` template; add `.env` to `.gitignore`; use environment variables for Groq/Gemini/Supabase keys

**Unvalidated User Code Execution (Planned):**
- Risk: Future code execution via Piston API needs sandboxing and timeouts
- Files: Backend not yet implemented
- Current mitigation: N/A
- Recommendations: Use Piston API's built-in sandboxing; enforce 10s timeout as specified in plan; sanitize all user input

**No Rate Limiting:**
- Risk: Future API endpoints will be vulnerable to abuse
- Files: Backend not yet implemented
- Current mitigation: N/A
- Recommendations: Implement rate limiting on `/api/submit` and LLM endpoints; use token bucket algorithm

## Performance Bottlenecks

**Heavy Animation on Landing Page:**
- Problem: 15 floating particles with infinite Framer Motion animations
- Files: `Codezetsu/frontend/src/app/page.tsx` (lines 63-86)
- Cause: Multiple simultaneous `animate` transitions with `repeat: Infinity`
- Improvement path: Reduce particle count; use CSS animations instead of Framer Motion; add `will-change` hints

**Monaco Editor Initial Load:**
- Problem: Monaco editor is a heavy dependency (~2MB) that loads on first render
- Files: `Codezetsu/frontend/src/components/CodeEditor.tsx`
- Cause: Dynamic import not used; full editor loaded immediately
- Improvement path: Use `next/dynamic` with `ssr: false` for Monaco; implement suspense boundary

**Large Mock Data File:**
- Problem: 328-line mockData.ts is imported in 5+ components
- Files: `Codezetsu/frontend/src/lib/mockData.ts`
- Cause: All mock data bundled together regardless of page needs
- Improvement path: Split mock data by domain; use dynamic imports; replace with API calls

## Fragile Areas

**Arena Page State Management:**
- Files: `Codezetsu/frontend/src/app/arena/page.tsx`
- Why fragile: Multiple useState hooks (7 total) managing interconnected state; `useEffect` resets code on problem/language change
- Safe modification: Consider extracting to custom hook or Zustand store
- Test coverage: None - no tests exist

**Problem Panel Markdown Parsing:**
- Files: `Codezetsu/frontend/src/components/ProblemPanel.tsx` (lines 55-81)
- Why fragile: Manual string splitting and regex for markdown rendering; doesn't handle all markdown syntax
- Safe modification: Replace with proper markdown parser (react-markdown); add test cases
- Test coverage: None

**Recharts Radar Chart:**
- Files: `Codezetsu/frontend/src/components/SkillRadar.tsx`
- Why fragile: Custom tooltip implementation; hardcoded gradient IDs could conflict
- Safe modification: Use unique ID generator for gradients; test with edge data (0 scores, max scores)
- Test coverage: None

## Scaling Limits

**Mock Data Array Iteration:**
- Current capacity: 4 problems, 10 leaderboard entries
- Limit: O(n) operations throughout; will degrade with real data volumes (2000+ problems)
- Scaling path: Implement pagination on backend; use virtualized lists for large arrays

**Sidebar User Data:**
- Current capacity: Single mock user
- Limit: No real session management; cannot support multiple users
- Scaling path: Implement Supabase Auth session; use React Context for current user

## Dependencies at Risk

**React 19 (RC):**
- Risk: Using `"react": "19.2.4"` which appears to be a pre-release or edge version
- Impact: Potential breaking changes; limited community support; potential compatibility issues with libraries
- Migration plan: Pin to stable React 18.x or verified React 19 stable release

**Next.js 16 (Edge):**
- Risk: `"next": "16.2.2"` is an extremely new/edge version
- Impact: Limited documentation; potential bugs; may have breaking changes
- Migration plan: Consider downgrading to Next.js 14.x LTS for stability

**Recharts Compatibility:**
- Risk: Recharts may have React 19 compatibility issues
- Impact: Radar chart could break on certain React versions
- Migration plan: Monitor Recharts issues; have Nivo or Chart.js as fallback

## Missing Critical Features

**No Authentication System:**
- Problem: Cannot identify or persist users
- Blocks: Leaderboard persistence, personal stats, achievement tracking

**No Code Execution:**
- Problem: Submitted code is never evaluated
- Blocks: Real problem solving, accurate skill assessment, gamification

**No AI Integration:**
- Problem: No Groq or Gemini integration exists
- Blocks: Intelligent code evaluation, adaptive challenge generation, skill analysis

**No Database Connection:**
- Problem: No Supabase client configured
- Blocks: All data persistence, real leaderboards, submission history

**No Error Boundaries:**
- Problem: No React error boundaries implemented
- Blocks: Graceful error handling; entire app crashes on component errors

## Test Coverage Gaps

**No Tests Exist:**
- What's not tested: Entire codebase (2,203 lines of TypeScript/TSX)
- Files: All files in `Codezetsu/frontend/src/`
- Risk: Regressions go unnoticed; refactoring is dangerous; no confidence in changes
- Priority: High

**Critical Untested Logic:**
- What's not tested: XP calculation, level progression, streak logic in `mockData.ts`
- Files: `Codezetsu/frontend/src/lib/mockData.ts` (lines 99-107)
- Risk: Gamification bugs could break user experience
- Priority: High

**Component Behavior:**
- What's not tested: Form submissions, modal interactions, language switching
- Files: All components in `Codezetsu/frontend/src/components/`
- Risk: UI regressions; broken interactions
- Priority: Medium

**Edge Cases:**
- What's not tested: Empty states, error states, boundary conditions (max level, 0 XP)
- Files: `XPBar.tsx`, `LeaderboardTable.tsx`, `SkillRadar.tsx`
- Risk: Crashes or visual bugs with edge data
- Priority: Medium

---

*Concerns audit: 2025-01-14*
