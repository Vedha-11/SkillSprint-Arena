# Coding Conventions

**Analysis Date:** 2025-01-17

## Naming Patterns

**Files:**
- React components: `PascalCase.tsx` (e.g., `CodeEditor.tsx`, `SkillRadar.tsx`, `AchievementBadge.tsx`)
- Next.js pages: `page.tsx` in directory-based routes (e.g., `arena/page.tsx`, `dashboard/page.tsx`)
- Utility/data files: `camelCase.ts` (e.g., `mockData.ts`)
- Config files: `lowercase.config.mjs` or `lowercase.config.ts` (e.g., `eslint.config.mjs`, `postcss.config.mjs`)

**Functions:**
- React components: `PascalCase` exported as default (e.g., `export default function ArenaPage()`)
- Helper functions: `camelCase` (e.g., `getLevelInfo`, `getNextLevelXP`, `timeAgo`)
- Event handlers: `handleAction` pattern (e.g., `handleSubmit`, `onAccept`, `onDecline`)
- Callback props: `onAction` pattern (e.g., `onChange`, `onLanguageChange`)

**Variables:**
- State variables: `camelCase` (e.g., `isSubmitting`, `showBossFight`, `selectedProblemIdx`)
- Constants: `camelCase` or `SCREAMING_SNAKE_CASE` for exported constants (e.g., `LEVEL_THRESHOLDS`)
- CSS class mappings: `camelCase` objects (e.g., `accentClasses`, `accentMap`)

**Types/Interfaces:**
- Interfaces: `PascalCase` (e.g., `Problem`, `UserProfile`, `Submission`, `AIEvaluation`)
- Component props: `ComponentNameProps` pattern (e.g., `CodeEditorProps`, `SkillRadarProps`, `StatsCardProps`)
- Type unions: Inline string unions for constrained values (e.g., `'easy' | 'medium' | 'hard' | 'boss'`)

## Code Style

**Formatting:**
- **Indentation:** 2 spaces
- **Semicolons:** Optional (not consistently enforced; most code omits them)
- **Quotes:** Single quotes for strings in TypeScript
- **Line length:** No strict limit; long lines acceptable
- **Trailing commas:** Used in arrays and objects

**Linting:**
- **Tool:** ESLint 9 with `eslint-config-next`
- **Config file:** `eslint.config.mjs`
- **Key rules:** Next.js core-web-vitals and TypeScript rules enabled
- **Run command:** `npm run lint`

## Import Organization

**Order:**
1. React/Next.js framework imports (`'use client'` directive first if present)
2. React core (`import React from 'react'`)
3. Next.js imports (`next/link`, `next/navigation`, `next/font/google`)
4. Third-party libraries (`framer-motion`, `recharts`, `lucide-react`, `@monaco-editor/react`)
5. Local components with path alias (`@/components/*`)
6. Local utilities with path alias (`@/lib/*`)

**Path Aliases:**
- `@/*` maps to `./src/*` (configured in `tsconfig.json`)
- Use `@/components/ComponentName` for component imports
- Use `@/lib/mockData` for utility imports

**Example:**
```typescript
'use client';

import React, { useState } from 'react';
import Link from 'next/link';
import { motion, AnimatePresence } from 'framer-motion';
import { Swords, Brain, Target } from 'lucide-react';
import CodeEditor from '@/components/CodeEditor';
import { mockProblems, Problem } from '@/lib/mockData';
```

## Component Structure

**Pattern:** Functional components with hooks

**Standard component structure:**
```typescript
'use client';  // Required for client-side interactivity

import React from 'react';
// ... other imports

interface ComponentNameProps {
  propA: string;
  propB?: number;  // Optional props use ?
}

export default function ComponentName({ propA, propB = defaultValue }: ComponentNameProps) {
  // 1. State hooks
  const [state, setState] = useState(initialValue);
  
  // 2. Derived values
  const derivedValue = computeFromState(state);
  
  // 3. Effects (if needed)
  React.useEffect(() => { /* ... */ }, [deps]);
  
  // 4. Event handlers (inline or named)
  const handleAction = () => { /* ... */ };
  
  // 5. Return JSX
  return (
    <motion.div>
      {/* Component content */}
    </motion.div>
  );
}
```

**Helper components:** Define inline within the same file for small, single-use components:
```typescript
function DifficultyBadge({ difficulty }: { difficulty: string }) {
  const badgeClass = `badge-${difficulty}`;
  return <span className={badgeClass}>{difficulty}</span>;
}

function StatusBadge({ status }: { status: string }) {
  // Implementation
}
```

## Error Handling

**Patterns:**
- No explicit try/catch blocks in current codebase
- Async operations use `await` with simulated delays
- Fallback values using OR operator: `monacoLangMap[language] || 'python'`
- Conditional rendering for null/undefined states

**Null safety:**
```typescript
// Default values in destructuring
const s = sizes[size];

// Conditional access
sub.aiEvaluation?.overallScore

// Fallback rendering
{sub.aiEvaluation && (
  <p>{sub.aiEvaluation.overallScore}/10</p>
)}
```

## Animation Patterns

**Framework:** Framer Motion

**Standard entrance animation:**
```typescript
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ delay: 0.1, duration: 0.5 }}
>
```

**Hover/tap interactions:**
```typescript
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
>
```

**Layout animations (AnimatePresence):**
```typescript
<AnimatePresence>
  {showElement && (
    <motion.div
      initial={{ height: 0, opacity: 0 }}
      animate={{ height: 'auto', opacity: 1 }}
      exit={{ height: 0, opacity: 0 }}
    >
      {content}
    </motion.div>
  )}
</AnimatePresence>
```

**Looping animations:**
```typescript
<motion.div
  animate={{ y: [0, -8, 0], rotate: [0, 3, -3, 0] }}
  transition={{ repeat: Infinity, duration: 3 }}
>
```

## Styling Conventions

**Framework:** Tailwind CSS v4 with custom theme

**Approach:** Utility-first classes with custom CSS classes for complex effects

**Custom CSS classes (defined in `globals.css`):**
- `.glass-card` - Glassmorphism effect with blur
- `.btn-primary`, `.btn-ghost` - Button variants
- `.glow-primary`, `.glow-secondary`, `.glow-tertiary` - Glow effects
- `.badge-easy`, `.badge-medium`, `.badge-hard`, `.badge-boss` - Difficulty badges
- `.xp-bar`, `.xp-bar-fill` - Progress bar styling
- `.gradient-text` - Animated gradient text
- `.label-competitive` - Uppercase label styling

**Color tokens (use these, not raw hex):**
- `text-on-surface`, `text-on-surface-variant` - Text colors
- `bg-surface-container`, `bg-surface-container-high`, `bg-surface-container-lowest` - Background colors
- `text-primary`, `text-secondary`, `text-tertiary` - Accent text
- `text-success`, `text-error`, `text-warning` - Status colors
- `bg-primary-container`, `bg-secondary-container`, `bg-tertiary-container` - Accent backgrounds

**Inline styles:** Used sparingly for complex gradients and calculated values:
```typescript
style={{
  background: 'linear-gradient(135deg, #d2bbff, #7c3aed)',
  fontFamily: 'Space Grotesk',
  boxShadow: '0 0 20px rgba(124,58,237,0.3)',
}}
```

**Responsive patterns:**
- Grid breakpoints: `grid-cols-1 md:grid-cols-3`, `grid-cols-2 md:grid-cols-4`
- Layout: `flex flex-col md:flex-row`
- Padding: `p-6 md:p-8`

## Comments

**When to Comment:**
- File-level purpose (sparse in codebase)
- Complex data transformations (rarely needed)
- Intentional design decisions

**JSDoc/TSDoc:**
- Not used in current codebase
- Type safety comes from TypeScript interfaces

**Inline comments style:**
```typescript
// Set starter code when problem or language changes
React.useEffect(() => { /* ... */ }, [deps]);

// Mock result
const mockResult = { /* ... */ };

// Top 3 podium
const top3 = data.slice(0, 3);
```

## Function Design

**Size:** Keep components focused; extract helpers when logic is reused

**Parameters:** 
- Use object destructuring for props
- Optional params with default values: `size = 'md'`
- Type unions for constrained string values

**Return Values:**
- Components return JSX elements
- Helper functions return typed values
- Avoid returning null from components; use conditional rendering instead

## Module Design

**Exports:**
- One default export per component file (the component)
- Named exports for types and utilities in data files
- Re-export related items together:

```typescript
// mockData.ts
export interface Problem { /* ... */ }
export interface UserProfile { /* ... */ }
export const mockProblems: Problem[] = [ /* ... */ ];
export const mockUser: UserProfile = { /* ... */ };
export function getLevelInfo(level: number) { /* ... */ }
```

**Barrel Files:**
- Not used currently
- Components imported directly from their file path

## TypeScript Patterns

**Strict mode:** Enabled in `tsconfig.json`

**Type assertions:** Rarely used; prefer type inference

**Record types for mappings:**
```typescript
const monacoLangMap: Record<string, string> = {
  python: 'python',
  javascript: 'javascript',
};

const styles: Record<string, string> = {
  accepted: 'bg-success/15 text-success',
  wrong_answer: 'bg-error/15 text-error',
};
```

**Typed arrays with object literals:**
```typescript
const features = [
  {
    icon: Brain,
    title: 'AI Code Evaluation',
    description: 'Real-time analysis...',
    accent: 'primary' as const,  // Use `as const` for literal types
  },
];
```

---

*Convention analysis: 2025-01-17*
