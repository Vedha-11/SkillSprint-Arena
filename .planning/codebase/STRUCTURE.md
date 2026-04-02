# Codebase Structure

**Analysis Date:** 2025-01-13

## Directory Layout

```
Codezetsu/                          # Git root
├── .git/                           # Git repository
├── .planning/                      # GSD planning documents
│   └── codebase/                   # Codebase analysis docs
├── Codezetsu/                      # Project root (nested structure)
│   ├── backend/                    # FastAPI backend (placeholder)
│   │   └── temp.txt                # Placeholder file
│   ├── data/                       # Problem datasets (placeholder)
│   │   └── temp.txt                # Placeholder file
│   └── frontend/                   # Next.js frontend (active)
│       ├── .next/                  # Next.js build output (generated)
│       ├── node_modules/           # NPM dependencies (generated)
│       ├── public/                 # Static assets
│       ├── src/                    # Source code
│       │   ├── app/                # Next.js App Router pages
│       │   ├── components/         # Reusable React components
│       │   └── lib/                # Utilities and data
│       ├── package.json            # NPM manifest
│       ├── tsconfig.json           # TypeScript config
│       └── [config files]          # ESLint, PostCSS, Next.js configs
└── implementation_plan.md          # 24-hour hackathon roadmap
```

## Directory Purposes

**`Codezetsu/frontend/src/app/`:**
- Purpose: Next.js App Router pages and layouts
- Contains: Route directories with `page.tsx` files, `layout.tsx`, `globals.css`
- Key files:
  - `layout.tsx`: Root layout with fonts, metadata, Sidebar
  - `page.tsx`: Landing page (hero, features, CTA)
  - `globals.css`: Design system tokens, animations, utilities
  - `arena/page.tsx`: Code editor and problem solving
  - `dashboard/page.tsx`: User stats and progress
  - `leaderboard/page.tsx`: Rankings and podium
  - `profile/page.tsx`: User profile and history

**`Codezetsu/frontend/src/components/`:**
- Purpose: Reusable React UI components
- Contains: TypeScript React components (.tsx files)
- Key files:
  - `Sidebar.tsx`: Main navigation component
  - `CodeEditor.tsx`: Monaco editor wrapper
  - `ProblemPanel.tsx`: Problem display with hints
  - `SkillRadar.tsx`: Recharts radar visualization
  - `StatsCard.tsx`: Metric display card
  - `XPBar.tsx`: Progress bar with level info
  - `LeaderboardTable.tsx`: Rankings table with podium
  - `AchievementBadge.tsx`: Achievement display
  - `BossFight.tsx`: Boss challenge modal

**`Codezetsu/frontend/src/lib/`:**
- Purpose: Shared utilities, types, and mock data
- Contains: TypeScript modules
- Key files:
  - `mockData.ts`: All interfaces and mock data objects

**`Codezetsu/backend/`:**
- Purpose: FastAPI backend (not implemented)
- Contains: Placeholder file only
- Key files: `temp.txt` (placeholder)

**`Codezetsu/data/`:**
- Purpose: Problem datasets (Codeforces, LeetCode)
- Contains: Placeholder file only
- Key files: `temp.txt` (placeholder)

## Key File Locations

**Entry Points:**
- `Codezetsu/frontend/src/app/layout.tsx`: Root layout with Sidebar
- `Codezetsu/frontend/src/app/page.tsx`: Landing page (/)

**Configuration:**
- `Codezetsu/frontend/package.json`: Dependencies and scripts
- `Codezetsu/frontend/tsconfig.json`: TypeScript compiler options with `@/*` alias
- `Codezetsu/frontend/next.config.ts`: Next.js configuration
- `Codezetsu/frontend/postcss.config.mjs`: PostCSS with Tailwind
- `Codezetsu/frontend/eslint.config.mjs`: ESLint rules

**Core Logic:**
- `Codezetsu/frontend/src/app/arena/page.tsx`: Code submission flow
- `Codezetsu/frontend/src/components/CodeEditor.tsx`: Monaco integration
- `Codezetsu/frontend/src/lib/mockData.ts`: Data interfaces and mocks

**Styling:**
- `Codezetsu/frontend/src/app/globals.css`: Design system (345 lines)

**Testing:**
- No test files exist currently

## Naming Conventions

**Files:**
- React components: PascalCase (e.g., `CodeEditor.tsx`, `SkillRadar.tsx`)
- Page routes: `page.tsx` in directory matching route
- Utilities: camelCase (e.g., `mockData.ts`)
- Config files: lowercase with dots (e.g., `next.config.ts`, `tsconfig.json`)

**Directories:**
- App routes: lowercase, single word (e.g., `arena`, `dashboard`, `leaderboard`)
- Feature groups: lowercase plural (e.g., `components`, `lib`)

**Components:**
- Use `'use client'` directive at top for client components
- Export default function with component name
- Interface names match component + "Props" (e.g., `CodeEditorProps`)

**CSS Classes:**
- BEM-like patterns for custom classes (e.g., `glass-card`, `btn-primary`)
- Difficulty badges: `badge-{difficulty}` (e.g., `badge-easy`, `badge-boss`)
- Glow effects: `glow-{color}` (e.g., `glow-primary`, `glow-secondary`)

## Where to Add New Code

**New Page/Route:**
- Create directory: `Codezetsu/frontend/src/app/{route-name}/`
- Add file: `page.tsx` with 'use client' directive
- Update Sidebar: `Codezetsu/frontend/src/components/Sidebar.tsx` navItems array

**New UI Component:**
- Add file: `Codezetsu/frontend/src/components/{ComponentName}.tsx`
- Follow pattern: interface, default export function
- Import in pages as needed

**New Data Type/Mock:**
- Add interface: `Codezetsu/frontend/src/lib/mockData.ts`
- Add mock data: Same file, export const

**New API Utility:**
- Create file: `Codezetsu/frontend/src/lib/{utilName}.ts`
- For API calls: `Codezetsu/frontend/src/lib/api.ts` (create)

**New CSS Utility/Animation:**
- Add to: `Codezetsu/frontend/src/app/globals.css`
- Follow existing patterns for animations, badges, glow effects

**Backend API Endpoint (Future):**
- Create structure: `Codezetsu/backend/app/`
- Entry point: `Codezetsu/backend/app/main.py`
- Routes: `Codezetsu/backend/app/routes/`

## Special Directories

**`.next/`:**
- Purpose: Next.js build cache and output
- Generated: Yes (by `npm run build` or `npm run dev`)
- Committed: No (in .gitignore)

**`node_modules/`:**
- Purpose: NPM package dependencies
- Generated: Yes (by `npm install`)
- Committed: No (in .gitignore)

**`.planning/`:**
- Purpose: GSD planning and codebase analysis documents
- Generated: By GSD mapping commands
- Committed: Yes

**`public/`:**
- Purpose: Static assets served at root URL
- Generated: No
- Committed: Yes
- Contains: favicon.ico (currently), future images/fonts

## Import Patterns

**Path Alias:**
- `@/*` resolves to `Codezetsu/frontend/src/*`
- Configured in: `tsconfig.json` paths

**Component Imports:**
```typescript
import ComponentName from '@/components/ComponentName';
```

**Data/Type Imports:**
```typescript
import { InterfaceName, mockData } from '@/lib/mockData';
```

**Third-Party Imports (order):**
1. React and hooks: `import React, { useState } from 'react';`
2. Next.js: `import Link from 'next/link';`
3. Third-party libs: `import { motion } from 'framer-motion';`
4. Icons: `import { IconName } from 'lucide-react';`
5. Local components: `import Component from '@/components/...';`
6. Local data: `import { data } from '@/lib/...';`

---

*Structure analysis: 2025-01-13*
