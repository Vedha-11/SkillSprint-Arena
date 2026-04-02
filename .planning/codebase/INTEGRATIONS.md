# External Integrations

**Analysis Date:** 2025-01-13

## APIs & External Services

### AI/LLM Providers (Planned - Not Yet Implemented)

**Groq API (Primary):**
- Purpose: Code evaluation, skill analysis, challenge generation
- SDK/Client: `groq` Python package
- Auth: API key (env var name TBD, typically `GROQ_API_KEY`)
- Free Tier: 30 RPM, 14,400 RPD (8B model), 1,000 RPD (70B model)
- Model: Llama 3.3 70B
- Console: console.groq.com

**Google Gemini API (Fallback):**
- Purpose: Fallback LLM when Groq rate-limited
- SDK/Client: `google-generativeai` Python package
- Auth: API key (env var name TBD, typically `GEMINI_API_KEY`)
- Free Tier: 15 RPM, 1,000 RPD (Gemini 2.5 Flash)
- Console: aistudio.google.com

**Strategy:** Use Groq as primary (<1s responses), automatic fallback to Gemini when rate-limited.

### Code Execution (Planned - Not Yet Implemented)

**Piston API (Primary - Recommended for hackathon):**
- Purpose: Sandboxed code execution for 60+ languages
- Endpoint: `https://emkc.org/api/v2/piston`
- Auth: None required (public API)
- Languages: Python, JavaScript, C++, Java, and many more
- No setup required

**Judge0 CE (Alternative):**
- Purpose: Self-hosted sandboxed code execution
- Deployment: Docker-based
- Status: Available as backup option

### Problem Data Sources (Planned - Not Yet Implemented)

**Codeforces API:**
- Purpose: Source of 2,000+ competitive programming problems
- Endpoint: `https://codeforces.com/api/problemset.problems`
- Auth: None required
- Data: Problems with tags, difficulty ratings, test cases

**Kaggle LeetCode Dataset:**
- Purpose: Additional problem source
- Format: CSV/JSON download
- Data: Problem statements, difficulty, topics, test cases

**HuggingFace `newfacade/LeetCodeDataset`:**
- Purpose: Python problems with test cases
- Format: Downloadable dataset

## Data Storage

### Database (Planned - Not Yet Implemented)

**Supabase (PostgreSQL):**
- Purpose: Primary database, authentication, realtime
- Connection: Via Supabase SDK (env vars: `SUPABASE_URL`, `SUPABASE_KEY`)
- Client: `supabase` Python package (backend), potential JS SDK (frontend)
- Free Tier: 500MB database, 50K monthly active users, unlimited API calls

**Planned Tables:**
- `profiles` - User data (extends Supabase Auth)
- `problems` - Coding challenges
- `submissions` - User code submissions with results
- `user_skills` - Skill scores per dimension
- `user_achievements` - Unlocked achievements
- `leaderboard` - Materialized view for rankings

### File Storage

**Current:** Local filesystem only (mock data in `Codezetsu/frontend/src/lib/mockData.ts`)

**Planned:** Supabase Storage (part of free tier)

### Caching

**Current:** None

**Planned:** API response caching on backend

## Authentication & Identity

### Auth Provider (Planned - Not Yet Implemented)

**Supabase Auth:**
- Purpose: User registration, login, session management
- Implementation: Via Supabase SDK
- Features: Email/password, OAuth providers (optional)
- Frontend Integration: Not yet implemented

**Current State:**
- Mock user data in `Codezetsu/frontend/src/lib/mockData.ts`
- `mockUser` object simulates authenticated user
- No actual auth flow implemented

## Monitoring & Observability

### Error Tracking

**Current:** None configured

**Planned:** Not specified in implementation plan

### Logs

**Current:** Console logging only

**Planned:** Not specified in implementation plan

## CI/CD & Deployment

### Hosting (Planned)

**Frontend:**
- Platform: Vercel (free tier)
- Deploy: Automatic from Git

**Backend:**
- Platform: Railway or Render (free tier)
- Deploy: Manual or from Git

### CI Pipeline

**Current:** None configured

**Planned:** Not specified in implementation plan

### Docker

**Not currently used**
- Potential use: Judge0 CE self-hosted code execution

## Environment Configuration

### Required Environment Variables (Planned)

**Backend:**
- `GROQ_API_KEY` - Groq LLM API key
- `GEMINI_API_KEY` - Google Gemini API key (fallback)
- `SUPABASE_URL` - Supabase project URL
- `SUPABASE_KEY` - Supabase service/anon key

**Frontend:**
- `NEXT_PUBLIC_SUPABASE_URL` - Supabase project URL (public)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase anonymous key (public)
- `NEXT_PUBLIC_API_URL` - Backend API URL

### Secrets Location

**Current:** No secrets configured

**Planned:**
- Development: `.env` files (gitignored)
- Production: Platform environment variables (Vercel/Railway/Render)

## Webhooks & Callbacks

### Incoming

**Current:** None

**Planned:** Not specified

### Outgoing

**Current:** None

**Planned:** Not specified

## Current Integration Status

| Integration | Status | Location |
|-------------|--------|----------|
| Monaco Editor | ✅ Integrated | `Codezetsu/frontend/src/components/CodeEditor.tsx` |
| Recharts | ✅ Integrated | `Codezetsu/frontend/src/components/SkillRadar.tsx` |
| Framer Motion | ✅ Integrated | All component files |
| Lucide Icons | ✅ Integrated | All component files |
| Axios | ✅ Installed | Not yet used (mock data currently) |
| Supabase | ❌ Not started | Planned for backend |
| Groq API | ❌ Not started | Planned for backend |
| Gemini API | ❌ Not started | Planned for backend |
| Piston API | ❌ Not started | Planned for backend |
| FastAPI | ❌ Not started | Backend not implemented |

## Mock Data (Current Implementation)

**Location:** `Codezetsu/frontend/src/lib/mockData.ts`

**Exported Mock Data:**
- `mockProblems: Problem[]` - 4 sample coding problems
- `mockUser: UserProfile` - Demo user profile
- `mockSkills: SkillData[]` - 6 skill dimensions
- `mockSubmissions: Submission[]` - 4 sample submissions
- `mockAchievements: Achievement[]` - 10 achievement definitions
- `mockLeaderboard: LeaderboardEntry[]` - 10 mock leaderboard entries

**Helper Functions:**
- `getLevelInfo(level)` - Get level title and XP threshold
- `getNextLevelXP(level)` - Get XP required for next level

---

*Integration audit: 2025-01-13*
