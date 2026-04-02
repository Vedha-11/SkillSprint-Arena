# Technology Stack

**Analysis Date:** 2025-01-13

## Languages

**Primary:**
- TypeScript 5.x - Frontend application (`Codezetsu/frontend/src/**/*.tsx`, `Codezetsu/frontend/src/**/*.ts`)
- Python (Planned) - Backend application (`Codezetsu/backend/` - not yet implemented)

**Secondary:**
- CSS/Tailwind CSS 4.x - Styling (`Codezetsu/frontend/src/app/globals.css`)
- JSON - Configuration and mock data

## Runtime

**Environment:**
- Node.js (version managed by Next.js 16.2.2 requirements)
- React 19.2.4 runtime

**Package Manager:**
- npm (indicated by `package-lock.json` presence)
- Lockfile: Present at `Codezetsu/frontend/package-lock.json`

## Frameworks

**Core:**
- Next.js 16.2.2 (App Router) - Full-stack React framework
  - Config: `Codezetsu/frontend/next.config.ts`
  - Uses App Router (`src/app/` directory)
  - Server-side rendering enabled

**Testing:**
- Not yet configured (no test framework detected in `package.json`)

**Build/Dev:**
- Tailwind CSS 4.x via `@tailwindcss/postcss` - Utility CSS framework
- PostCSS - CSS processing (`Codezetsu/frontend/postcss.config.mjs`)
- ESLint 9.x with `eslint-config-next` - Linting (`Codezetsu/frontend/eslint.config.mjs`)
- TypeScript 5.x - Type checking

## Key Dependencies

**Critical Frontend:**
- `@monaco-editor/react` ^4.7.0 - VS Code-quality in-browser code editor
- `react` 19.2.4 / `react-dom` 19.2.4 - UI library (latest major version)
- `next` 16.2.2 - Framework (latest major version)
- `axios` ^1.14.0 - HTTP client for API requests
- `framer-motion` ^12.38.0 - Animation library for UI transitions
- `recharts` ^3.8.1 - Charting library for skill radar charts
- `lucide-react` ^1.7.0 - Icon library

**Planned Backend (per implementation_plan.md):**
- FastAPI - Python web framework
- Uvicorn - ASGI server
- Supabase Python SDK - Database client
- Groq SDK - Primary LLM provider
- google-generativeai - Fallback LLM provider (Gemini)
- httpx - Async HTTP client
- pydantic - Data validation
- python-dotenv - Environment variable management

**Dev Dependencies:**
- `@tailwindcss/postcss` ^4 - Tailwind CSS integration
- `@types/node` ^20 - Node.js type definitions
- `@types/react` ^19 / `@types/react-dom` ^19 - React type definitions
- `eslint-config-next` 16.2.2 - Next.js ESLint rules
- `typescript` ^5 - TypeScript compiler

## Configuration

**TypeScript:**
- Config: `Codezetsu/frontend/tsconfig.json`
- Target: ES2017
- Module: ESNext with bundler resolution
- Strict mode: Enabled
- Path alias: `@/*` maps to `./src/*`
- JSX: react-jsx (automatic runtime)

**Build:**
- `Codezetsu/frontend/next.config.ts` - Next.js configuration (currently minimal)
- `Codezetsu/frontend/postcss.config.mjs` - PostCSS with Tailwind plugin

**Linting:**
- `Codezetsu/frontend/eslint.config.mjs` - ESLint flat config
- Extends: `eslint-config-next/core-web-vitals`, `eslint-config-next/typescript`
- Ignores: `.next/**`, `out/**`, `build/**`, `next-env.d.ts`

**Environment:**
- No `.env` files detected
- Required env vars (planned per implementation_plan.md):
  - Groq API key
  - Gemini API key
  - Supabase URL and keys
  - Piston API endpoint (public, no auth)

## Platform Requirements

**Development:**
- Node.js (version compatible with Next.js 16)
- npm for package management
- Python 3.x for backend (when implemented)

**Production (Planned):**
- Frontend: Vercel (free tier)
- Backend: Railway or Render (free tier)
- Database: Supabase (free tier - 500MB DB, 50K MAUs)

## Scripts

**Available npm scripts** (`Codezetsu/frontend/package.json`):
```bash
npm run dev     # Start development server
npm run build   # Production build
npm run start   # Start production server
npm run lint    # Run ESLint
```

## Fonts

**Custom fonts loaded via next/font** (`Codezetsu/frontend/src/app/layout.tsx`):
- Inter - Sans-serif body font (`--font-inter`)
- Space Grotesk - Display/heading font (`--font-space-grotesk`)
- JetBrains Mono - Monospace code font (`--font-jetbrains-mono`)

## CSS Architecture

**Design System** (`Codezetsu/frontend/src/app/globals.css`):
- Tailwind CSS 4 with `@theme inline` for CSS variables
- Dark theme only (dungeon/arena aesthetic)
- Material Design 3 inspired color tokens
- Custom utility classes: `.glass-card`, `.glow-*`, `.btn-primary`, `.btn-ghost`
- Custom animations: `pulse-glow`, `float`, `gradient-shift`, `shimmer`

---

*Stack analysis: 2025-01-13*
