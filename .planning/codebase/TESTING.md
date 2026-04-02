# Testing Patterns

**Analysis Date:** 2025-01-17

## Test Framework

**Status:** No testing framework currently configured

**Current state:**
- No test runner (Jest, Vitest, etc.) installed in `package.json`
- No test configuration files present (`jest.config.*`, `vitest.config.*`)
- No test files (`*.test.*`, `*.spec.*`) in `src/` directory
- ESLint is the only quality assurance tool configured

**Available scripts in `package.json`:**
```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

## Recommended Testing Setup

**For this Next.js 16 + React 19 project, install:**

**Runner:**
- **Vitest** (recommended for Vite-like DX) or **Jest** with `next/jest`
- Config: Create `vitest.config.ts` or `jest.config.ts`

**Assertion Library:**
- Vitest built-in assertions or Jest expect
- `@testing-library/jest-dom` for DOM matchers

**Component Testing:**
- `@testing-library/react` - React Testing Library
- `@testing-library/user-event` - User interaction simulation

**Recommended installation:**
```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom @vitejs/plugin-react jsdom
```

**Suggested vitest.config.ts:**
```typescript
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

## Test File Organization

**Recommended Location:**
- Co-located with source: `src/components/ComponentName.test.tsx`
- Or separate directory: `src/__tests__/components/ComponentName.test.tsx`

**Recommended Naming:**
- `ComponentName.test.tsx` for component tests
- `utilityName.test.ts` for utility function tests
- `page.test.tsx` for page component tests

**Recommended Structure:**
```
src/
├── components/
│   ├── CodeEditor.tsx
│   ├── CodeEditor.test.tsx      # Co-located test
│   ├── SkillRadar.tsx
│   └── SkillRadar.test.tsx
├── lib/
│   ├── mockData.ts
│   └── mockData.test.ts
├── app/
│   ├── arena/
│   │   ├── page.tsx
│   │   └── page.test.tsx
└── test/
    └── setup.ts                  # Test setup/globals
```

## Testable Code Analysis

**Components ready for unit testing:**

**Pure presentational components (easiest to test):**
- `AchievementBadge.tsx` - Renders achievement data, locked/unlocked states
- `StatsCard.tsx` - Displays stats with icon, trend indicators
- `XPBar.tsx` - Progress bar with level info
- `ProblemPanel.tsx` - Renders problem description, examples, hints

**Components with state (require more setup):**
- `Sidebar.tsx` - Collapse/expand state, active route highlighting
- `CodeEditor.tsx` - Monaco editor wrapper with language selection
- `BossFight.tsx` - Animated modal with accept/decline actions
- `LeaderboardTable.tsx` - Podium and table rendering with user highlighting

**Page components (integration test candidates):**
- `ArenaPage` - Problem selection, code editing, submission flow
- `DashboardPage` - Stats display, recent submissions, achievements
- `LeaderboardPage` - Tab switching, leaderboard display
- `ProfilePage` - User stats, submission history

## Mock Data Patterns

**Existing mock data (ready for testing):**

Location: `src/lib/mockData.ts`

```typescript
// Exported interfaces - use for test typing
import type { Problem, UserProfile, Submission, AIEvaluation, SkillData, Achievement, LeaderboardEntry } from '@/lib/mockData';

// Exported mock instances - use in tests
import { mockProblems, mockUser, mockSkills, mockSubmissions, mockAchievements, mockLeaderboard } from '@/lib/mockData';

// Exported utility functions - test these
import { getLevelInfo, getNextLevelXP, LEVEL_THRESHOLDS } from '@/lib/mockData';
```

**Test data factory pattern (recommended):**
```typescript
// src/test/factories.ts
import type { Problem, UserProfile } from '@/lib/mockData';

export function createProblem(overrides: Partial<Problem> = {}): Problem {
  return {
    id: 1,
    title: 'Test Problem',
    description: 'Test description',
    difficulty: 'easy',
    difficultyScore: 2,
    topics: ['arrays'],
    skillsTested: ['data_structures'],
    testCases: [{ input: 'test', expected: 'result' }],
    hints: ['Test hint'],
    source: 'test',
    starterCode: { python: '# test' },
    examples: [{ input: 'test', output: 'result', explanation: 'test' }],
    ...overrides,
  };
}

export function createUser(overrides: Partial<UserProfile> = {}): UserProfile {
  return {
    id: 'test-user-001',
    username: 'testuser',
    displayName: 'Test User',
    avatarUrl: '',
    xp: 1000,
    level: 3,
    currentStreak: 5,
    longestStreak: 10,
    lastSolveDate: '2025-01-17',
    createdAt: '2025-01-01',
    ...overrides,
  };
}
```

## Recommended Test Patterns

**Unit test for utility functions:**
```typescript
// src/lib/mockData.test.ts
import { describe, it, expect } from 'vitest';
import { getLevelInfo, getNextLevelXP, LEVEL_THRESHOLDS } from './mockData';

describe('getLevelInfo', () => {
  it('returns correct level info for valid level', () => {
    const info = getLevelInfo(5);
    expect(info.level).toBe(5);
    expect(info.title).toBe('Data Warrior');
    expect(info.xp).toBe(2000);
  });

  it('returns first level for invalid level', () => {
    const info = getLevelInfo(99);
    expect(info.level).toBe(1);
  });
});

describe('getNextLevelXP', () => {
  it('returns next level XP threshold', () => {
    expect(getNextLevelXP(1)).toBe(200);
    expect(getNextLevelXP(5)).toBe(3500);
  });

  it('returns high value for max level', () => {
    expect(getNextLevelXP(10)).toBe(99999);
  });
});
```

**Component test pattern:**
```typescript
// src/components/StatsCard.test.tsx
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { Zap } from 'lucide-react';
import StatsCard from './StatsCard';

describe('StatsCard', () => {
  it('renders label and value', () => {
    render(
      <StatsCard
        icon={Zap}
        label="Total XP"
        value="2,350"
        accentColor="primary"
      />
    );

    expect(screen.getByText('Total XP')).toBeInTheDocument();
    expect(screen.getByText('2,350')).toBeInTheDocument();
  });

  it('renders trend indicator when provided', () => {
    render(
      <StatsCard
        icon={Zap}
        label="XP"
        value="100"
        trend={{ value: '+25', positive: true }}
      />
    );

    expect(screen.getByText('+25')).toBeInTheDocument();
  });

  it('applies correct accent color class', () => {
    const { container } = render(
      <StatsCard
        icon={Zap}
        label="XP"
        value="100"
        accentColor="secondary"
      />
    );

    expect(container.querySelector('.text-secondary')).toBeInTheDocument();
  });
});
```

**Async component test (simulated submission):**
```typescript
// src/app/arena/page.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import ArenaPage from './page';

// Mock framer-motion to avoid animation issues in tests
vi.mock('framer-motion', () => ({
  motion: {
    div: ({ children, ...props }: any) => <div {...props}>{children}</div>,
    button: ({ children, ...props }: any) => <button {...props}>{children}</button>,
  },
  AnimatePresence: ({ children }: any) => children,
}));

describe('ArenaPage', () => {
  it('renders problem title', () => {
    render(<ArenaPage />);
    expect(screen.getByText('Two Sum')).toBeInTheDocument();
  });

  it('shows loading state on submit', async () => {
    render(<ArenaPage />);
    
    const submitButton = screen.getByRole('button', { name: /submit/i });
    fireEvent.click(submitButton);
    
    expect(screen.getByText(/evaluating/i)).toBeInTheDocument();
  });
});
```

## What to Mock

**External dependencies to mock:**
- `@monaco-editor/react` - Heavy editor component
- `framer-motion` - Animation library (simplify to plain elements)
- `next/navigation` - Router hooks (`usePathname`)
- API calls (currently simulated with `setTimeout`)

**What NOT to mock:**
- Internal components (unless testing in isolation)
- Mock data from `@/lib/mockData` (use real data or factories)
- CSS classes (test visual appearance with snapshot tests if needed)

## Coverage

**Requirements:** None enforced (no coverage tooling configured)

**To enable coverage:**
```bash
npm run test -- --coverage
```

**Recommended targets:**
- Utility functions: 90%+ coverage
- Presentational components: 80%+ coverage
- Page components: 70%+ coverage (integration-level)

## Test Types

**Unit Tests:**
- Target: Utility functions in `src/lib/`
- Target: Individual UI components in `src/components/`
- Scope: Single function or component in isolation

**Integration Tests:**
- Target: Page components in `src/app/*/page.tsx`
- Scope: Component with children, state, and interactions
- Mock: External services, navigation

**E2E Tests:**
- Framework: Not configured (recommend Playwright or Cypress)
- Target: Full user flows (login, solve problem, view leaderboard)
- Would test: Code editor interaction, submission flow, navigation

## Critical Test Scenarios

**High-priority tests to write:**

1. **Utility functions (quick wins):**
   - `getLevelInfo()` - Level lookup
   - `getNextLevelXP()` - XP threshold calculation

2. **Presentational components:**
   - `StatsCard` - Renders with all prop variants
   - `AchievementBadge` - Locked vs unlocked states
   - `XPBar` - Progress calculation, "close to level up" state

3. **Interactive components:**
   - `CodeEditor` - Language switching triggers `onLanguageChange`
   - `ProblemPanel` - Hints toggle (show/hide)
   - `Sidebar` - Collapse/expand, active route highlighting

4. **Page-level behavior:**
   - `ArenaPage` - Problem selection, submit button states
   - `DashboardPage` - Stats rendering, achievement display

## Test Setup File

**Recommended `src/test/setup.ts`:**
```typescript
import '@testing-library/jest-dom';
import { vi } from 'vitest';

// Mock Next.js router
vi.mock('next/navigation', () => ({
  usePathname: () => '/',
  useRouter: () => ({
    push: vi.fn(),
    replace: vi.fn(),
    prefetch: vi.fn(),
  }),
}));

// Mock framer-motion for simpler testing
vi.mock('framer-motion', async () => {
  const actual = await vi.importActual('framer-motion');
  return {
    ...actual,
    motion: new Proxy({}, {
      get: (_, tag) => ({ children, ...props }: any) => {
        const Tag = tag as keyof JSX.IntrinsicElements;
        return <Tag {...props}>{children}</Tag>;
      },
    }),
    AnimatePresence: ({ children }: any) => children,
  };
});
```

---

*Testing analysis: 2025-01-17*
