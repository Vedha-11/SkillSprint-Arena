# Architecture

**Analysis Date:** 2025-01-13

## Pattern Overview

**Overall:** Monorepo Client-Side Application (Frontend-Only MVP)

**Key Characteristics:**
- Next.js 14+ App Router with client-side rendering ('use client')
- Mock data layer simulating backend services
- Component-based UI architecture with gamification patterns
- No backend implementation yet (placeholder directory exists)

## Layers

**Presentation Layer:**
- Purpose: React components for UI rendering and user interaction
- Location: `Codezetsu/frontend/src/components/`
- Contains: Reusable UI components (CodeEditor, ProblemPanel, SkillRadar, etc.)
- Depends on: Mock data, Framer Motion, Recharts, Monaco Editor, Lucide Icons
- Used by: Page components

**Page Layer:**
- Purpose: Route handling and page-level composition
- Location: `Codezetsu/frontend/src/app/`
- Contains: Next.js App Router pages (page.tsx files)
- Depends on: Presentation components, mock data
- Used by: Next.js routing system

**Data Layer (Mock):**
- Purpose: Simulate backend data for frontend development
- Location: `Codezetsu/frontend/src/lib/mockData.ts`
- Contains: TypeScript interfaces, mock objects for users, problems, submissions
- Depends on: Nothing
- Used by: All pages and components

**Styling Layer:**
- Purpose: Global styles, design system tokens, CSS animations
- Location: `Codezetsu/frontend/src/app/globals.css`
- Contains: Tailwind v4 theme config, glassmorphism, glow effects, badges
- Depends on: Tailwind CSS
- Used by: All components

**Backend Layer (Placeholder):**
- Purpose: FastAPI server (not yet implemented)
- Location: `Codezetsu/backend/`
- Contains: Only `temp.txt` placeholder file
- Depends on: Python, FastAPI (planned)
- Used by: Not yet connected

## Data Flow

**Code Submission Flow (Current - Mocked):**

1. User writes code in `CodeEditor` component (`src/components/CodeEditor.tsx`)
2. User clicks Submit button in `ArenaPage` (`src/app/arena/page.tsx`)
3. `handleSubmit()` simulates 2-second delay
4. Mock result object generated with random pass/fail status
5. Result displayed in Results Panel within ArenaPage

**Page Navigation Flow:**

1. User clicks navigation item in `Sidebar` component (`src/components/Sidebar.tsx`)
2. Next.js App Router handles route change
3. Corresponding `page.tsx` renders with mock data
4. `RootLayout` (`src/app/layout.tsx`) provides persistent Sidebar

**State Management:**
- Local component state via React `useState` hooks
- No global state management (Redux, Zustand, etc.)
- Data hydration from mock objects on each page load
- Path alias `@/*` maps to `src/*` for imports

## Key Abstractions

**Problem:**
- Purpose: Represents a coding challenge with metadata
- Examples: `Codezetsu/frontend/src/lib/mockData.ts` (lines 3-16)
- Pattern: TypeScript interface with nested objects (testCases, starterCode, examples)

**UserProfile:**
- Purpose: Represents user account and progress data
- Examples: `Codezetsu/frontend/src/lib/mockData.ts` (lines 18-29)
- Pattern: Interface with XP, level, streak tracking

**Submission:**
- Purpose: Represents a code submission with evaluation results
- Examples: `Codezetsu/frontend/src/lib/mockData.ts` (lines 31-44)
- Pattern: Interface linking problem, code, status, and AI evaluation

**AIEvaluation:**
- Purpose: Structured AI feedback on code quality
- Examples: `Codezetsu/frontend/src/lib/mockData.ts` (lines 46-56)
- Pattern: Interface with scores, complexity analysis, suggestions

**SkillData:**
- Purpose: Radar chart skill dimension data
- Examples: `Codezetsu/frontend/src/lib/mockData.ts` (lines 58-62)
- Pattern: Simple interface for Recharts radar visualization

## Entry Points

**Application Root:**
- Location: `Codezetsu/frontend/src/app/layout.tsx`
- Triggers: Next.js server startup, initial page load
- Responsibilities: Font loading, metadata, persistent Sidebar, main content wrapper

**Landing Page:**
- Location: `Codezetsu/frontend/src/app/page.tsx`
- Triggers: Route to `/`
- Responsibilities: Hero section, feature cards, CTA buttons

**Arena Page:**
- Location: `Codezetsu/frontend/src/app/arena/page.tsx`
- Triggers: Route to `/arena`
- Responsibilities: Code editor, problem panel, submission handling, results display

**Dashboard Page:**
- Location: `Codezetsu/frontend/src/app/dashboard/page.tsx`
- Triggers: Route to `/dashboard`
- Responsibilities: Stats cards, skill radar, recent submissions, achievements

**Leaderboard Page:**
- Location: `Codezetsu/frontend/src/app/leaderboard/page.tsx`
- Triggers: Route to `/leaderboard`
- Responsibilities: Podium visualization, ranking table

**Profile Page:**
- Location: `Codezetsu/frontend/src/app/profile/page.tsx`
- Triggers: Route to `/profile`
- Responsibilities: User stats, skill radar, achievement collection, submission history

## Error Handling

**Strategy:** Minimal error handling in current MVP state

**Patterns:**
- Try/catch not observed in page components
- No error boundaries implemented
- Monaco editor has built-in loading fallback
- Form validation not implemented
- API errors not handled (no API calls yet)

## Cross-Cutting Concerns

**Logging:**
- Not implemented
- No console.log statements for debugging observed

**Validation:**
- Not implemented
- Code submission accepts any input
- No form validation on pages

**Authentication:**
- Not implemented
- Mock user data hardcoded
- Supabase Auth planned per implementation_plan.md

**Animation:**
- Framer Motion used throughout
- `motion` components for entrance/exit animations
- Consistent animation patterns: `initial`, `animate`, `transition`
- `AnimatePresence` for conditional rendering animations

**Theming:**
- Dark theme only ("Kinetic Arena" design system)
- CSS variables in `globals.css` (lines 6-54)
- Tailwind v4 inline theme configuration
- Glassmorphism and glow effects via utility classes

---

*Architecture analysis: 2025-01-13*
