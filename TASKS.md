# 📋 TASKS — Vibe Coding Academy

> **HOW TO USE THIS FILE:**
>
> **Founder:** Add tasks here, update priority. Cursor reads this to know what to work on.
>
> **Cursor:** Pick task with status `📥 Ready` and highest priority. Update status as you work.
> Format khi update task: thêm commit hash + ngày khi done.

---

## 🎯 STATUS LEGEND

- `📥 Ready` — Sẵn sàng để bắt đầu
- `🟡 In Progress` — Đang làm
- `🟠 Blocked` — Bị chặn (cần input founder)
- `🔍 In Review` — Đang review (chờ founder verify)
- `✅ Done` — Hoàn thành (có commit hash)
- `❌ Cancelled` — Đã hủy
- `🧊 Frozen` — Tạm hoãn

## 🏷️ PRIORITY LEGEND

- `🔴 P0` — Critical, blocker, làm trước tất cả
- `🟠 P1` — High, làm trong sprint hiện tại
- `🟡 P2` — Medium, làm khi có thời gian
- `🟢 P3` — Low, backlog

---

## 🚀 CURRENT SPRINT (Sprint 1: Foundation)

### TASK-001: Setup monorepo với Turborepo
- **Status:** 📥 Ready
- **Priority:** 🔴 P0
- **Estimate:** 1 hour
- **Description:**
  - Init Turborepo với `pnpm`
  - Create `apps/web` (Next.js 14) + `apps/api` (Fastify) + `packages/shared` + `packages/config`
  - Shared TypeScript config, ESLint config, Prettier
  - `pnpm dev` chạy được cả 2 apps
- **Acceptance criteria:**
  - [ ] `pnpm install` thành công
  - [ ] `pnpm dev` chạy web (port 3000) + api (port 4000)
  - [ ] `pnpm typecheck` pass cho cả workspace
  - [ ] `pnpm lint` pass
- **Files involved:** Tạo mới — `turbo.json`, `pnpm-workspace.yaml`, các `package.json`
- **References:** Doc #5 Technical Architecture
- **Commit:** _(fill khi done)_

### TASK-002: Setup Next.js 14 frontend với Tailwind + shadcn/ui
- **Status:** 📥 Ready
- **Priority:** 🔴 P0
- **Estimate:** 2 hours
- **Description:**
  - Next.js 14 với App Router, TypeScript strict
  - Tailwind CSS + custom config với color palette từ CONTEXT.md
  - shadcn/ui init + install: Button, Input, Card, Dialog, Toast
  - Font: Inter (Google Fonts) + 'Be Vietnam Pro' fallback
  - Layout cơ bản: header, main, footer
- **Acceptance criteria:**
  - [ ] `apps/web` chạy với Next.js 14 App Router
  - [ ] Tailwind hoạt động (test class apply)
  - [ ] shadcn Button render được tại `/` (homepage placeholder)
  - [ ] Dark mode toggle works (next-themes)
  - [ ] Mobile responsive
- **References:** CONTEXT.md (Design Principles)
- **Commit:** _(fill khi done)_

### TASK-003: Setup Fastify API backend
- **Status:** 📥 Ready
- **Priority:** 🔴 P0
- **Estimate:** 2 hours
- **Description:**
  - Fastify với TypeScript
  - Plugins: `@fastify/cors`, `@fastify/helmet`, `@fastify/rate-limit`, `@fastify/swagger`
  - Health check endpoint `GET /health` → `{ status: "ok", version: "x.y.z" }`
  - Structured logging (Pino, default with Fastify)
  - Env config validation với Zod
- **Acceptance criteria:**
  - [ ] `apps/api` chạy port 4000
  - [ ] `GET /health` returns 200 OK
  - [ ] CORS configured cho `localhost:3000`
  - [ ] Swagger UI tại `/docs`
  - [ ] Logs structured JSON
- **References:** Doc #5 Technical Architecture
- **Commit:** _(fill khi done)_

### TASK-004: Setup Supabase project (DB + Auth)
- **Status:** 🟠 Blocked
- **Priority:** 🔴 P0
- **Estimate:** 1 hour (mostly account setup)
- **Description:**
  - Create Supabase project (free tier OK for now)
  - Configure Auth: email/password + Google OAuth + GitHub OAuth
  - Get API keys (anon + service_role)
  - Document credentials in 1Password (founder action)
- **Blocked by:** Founder needs to create Supabase account
- **Acceptance criteria:**
  - [ ] Supabase project created
  - [ ] DB connection string in `.env.example`
  - [ ] Auth providers enabled (Google, GitHub)
  - [ ] Redirect URLs configured (`http://localhost:3000/auth/callback`)
- **Note:** Cursor không tự làm bước này, chờ founder làm xong rồi continue.
- **Commit:** _(fill khi done)_

### TASK-005: Setup Drizzle ORM với initial schema
- **Status:** 📥 Ready (depends on TASK-004)
- **Priority:** 🔴 P0
- **Estimate:** 2 hours
- **Description:**
  - Install Drizzle ORM + drizzle-kit
  - Setup `apps/api/src/db/schema.ts` với base tables:
    - `users` (id, email, name, avatar_url, created_at, ...)
    - `subscriptions` (id, user_id, plan, status, ...)
    - `lessons` (id, title, content, level, category, ...)
    - `lesson_progress` (id, user_id, lesson_id, started_at, completed_at, ...)
  - Drizzle config + migration script
  - Run first migration
- **Acceptance criteria:**
  - [ ] Schema file with at least 4 tables
  - [ ] `pnpm db:migrate:generate` works
  - [ ] `pnpm db:migrate:up` applies to Supabase
  - [ ] Can query tables from Fastify
- **References:** Doc #5 (Schema design)
- **Commit:** _(fill khi done)_

### TASK-006: Implement email/password signup + login
- **Status:** 📥 Ready (depends on TASK-005)
- **Priority:** 🔴 P0
- **Estimate:** 4 hours
- **Description:**
  - `/signup` page với form (email, password, name)
  - `/login` page với form (email, password)
  - Backend endpoints: `POST /auth/signup`, `POST /auth/login`, `POST /auth/logout`
  - Use Supabase Auth client (don't reinvent)
  - Email verification flow (Supabase auto-sends)
  - Session management (cookies, httpOnly, secure)
  - Form validation với Zod + React Hook Form
- **Acceptance criteria:**
  - [ ] Can signup with valid email/password
  - [ ] Verification email sent
  - [ ] Can login after verification
  - [ ] Session persists across reloads
  - [ ] Logout clears session
  - [ ] Error states handled (wrong password, email exists, etc.)
- **Test cases:** Reference TC-AUTH-001 to TC-AUTH-010 in Doc #9
- **Commit:** _(fill khi done)_

### TASK-007: Implement Google + GitHub OAuth
- **Status:** 📥 Ready (depends on TASK-006)
- **Priority:** 🟠 P1
- **Estimate:** 2 hours
- **Description:**
  - "Continue with Google" + "Continue with GitHub" buttons
  - Use Supabase Auth OAuth flow
  - Handle callback `/auth/callback`
  - Link OAuth account to existing email if matches
- **Acceptance criteria:**
  - [ ] Google OAuth works end-to-end
  - [ ] GitHub OAuth works end-to-end
  - [ ] New user via OAuth → row created in users table
  - [ ] Existing user with same email → linked, not duplicate
- **Test cases:** TC-AUTH-011, TC-AUTH-012
- **Commit:** _(fill khi done)_

### TASK-008: Setup CI/CD pipeline
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 2 hours
- **Description:**
  - GitHub Actions workflow:
    - On push: lint + typecheck + test
    - On PR: same + build check
  - Vercel auto-deploy on push to `main` and `staging`
  - Railway auto-deploy backend on push
  - Branch protection: require checks before merge to `main`
- **Acceptance criteria:**
  - [ ] CI workflow passes for current code
  - [ ] PR creates Vercel preview deployment
  - [ ] Merge to `main` deploys to production
  - [ ] Branch protection prevents direct push to `main`
- **Commit:** _(fill khi done)_

---

## 📦 BACKLOG (Sprint 2+)

### TASK-010: Implement onboarding wizard (3 steps)
- **Status:** 📥 Ready (after Sprint 1)
- **Priority:** 🟠 P1
- **Estimate:** 4 hours
- **Description:** 3-step wizard: Goal → Level → Time commitment. Save to user profile.
- **Test cases:** TC-ONB-001 to TC-ONB-008

### TASK-011: Lesson list page with filtering
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 3 hours

### TASK-012: Lesson detail page
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 5 hours (complex: video + content + Monaco editor)

### TASK-013: Monaco editor integration với code runner
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 4 hours
- **Note:** Use sandboxed iframe for code execution security

### TASK-014: Progress tracking
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 2 hours

### TASK-015: First 5 sample lessons (content)
- **Status:** 📥 Ready
- **Priority:** 🟡 P2
- **Estimate:** 3 hours (1 hr / lesson)

### TASK-020: AI Tutor — OpenRouter integration
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 4 hours
- **Description:**
  - Backend endpoint `POST /api/ai/chat` (streaming)
  - System prompt với context (current lesson)
  - Track cost per user (log tokens)

### TASK-021: AI Tutor — Chat UI
- **Status:** 📥 Ready (after TASK-020)
- **Priority:** 🟠 P1
- **Estimate:** 3 hours
- **Description:** Streaming UI, message history, markdown rendering

### TASK-022: AI Tutor — Rate limiting
- **Status:** 📥 Ready (after TASK-020)
- **Priority:** 🟠 P1
- **Estimate:** 2 hours
- **Description:** Free: 10 msg/day, Paid: 100 msg/day. Use Upstash Redis.

### TASK-030: Stripe integration (Monthly + Annual)
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 5 hours
- **Description:** Checkout, webhook, subscription lifecycle

### TASK-031: VNPay integration
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 6 hours
- **Description:** VN payment, webhook, e-invoice

### TASK-032: Paywall + upgrade flow
- **Status:** 📥 Ready
- **Priority:** 🟠 P1
- **Estimate:** 3 hours

### TASK-040: Email lifecycle (Welcome, activation, etc.)
- **Status:** 📥 Ready
- **Priority:** 🟡 P2
- **Estimate:** 4 hours
- **References:** Doc #11 Customer Success Playbook

### TASK-050: PostHog analytics integration
- **Status:** 📥 Ready
- **Priority:** 🟡 P2
- **Estimate:** 3 hours
- **References:** Doc #12 Data & Analytics Spec (54 events)

### TASK-060: Settings page (profile, password, delete, export)
- **Status:** 📥 Ready
- **Priority:** 🟡 P2
- **Estimate:** 5 hours
- **Important:** NĐ 13 compliance — delete & export must work

### TASK-070: Mobile responsive QA pass
- **Status:** 📥 Ready
- **Priority:** 🟡 P2
- **Estimate:** 4 hours

### TASK-080: Pre-launch security audit
- **Status:** 📥 Ready
- **Priority:** 🔴 P0 (before launch)
- **Estimate:** 4 hours
- **References:** Doc #9 Pre-Launch Checklist

---

## ✅ COMPLETED

_Empty - Tasks done sẽ move xuống đây với commit hash + date_

Example format khi có:
```
### ✅ TASK-001: Setup monorepo với Turborepo
- **Completed:** 2026-06-19
- **Commit:** `a3f4d2e` feat(setup): init monorepo with Turborepo (TASK-001)
- **Notes:** Took 1.5h actual. Added pnpm-lock to gitignore initially (mistake), corrected.
```

---

## 🐛 BUGS

_Track bugs phát hiện được trong quá trình develop_

Format:
```
### BUG-XXX: [Short description]
- **Status:** 📥 / 🟡 / ✅
- **Severity:** P0 / P1 / P2 / P3
- **Reported:** YYYY-MM-DD
- **Reproduction:** Steps to reproduce
- **Expected vs Actual:** ...
- **Fix commit:** _(when done)_
```

---

## 🔧 TECH DEBT

_Issues phát sinh nhưng chưa critical, sẽ fix sau_

Format:
```
### DEBT-XXX: [Short description]
- **Discovered:** YYYY-MM-DD trong TASK-YYY
- **Description:** ...
- **Why deferred:** ...
- **Priority to address:** P1 / P2 / P3
```

Examples cần track:
- Files > 300 dòng cần refactor
- Missing tests cho features đã ship
- Hardcoded values nên move ra config
- Type `any` còn lại đâu đó

---

## ❓ QUESTIONS FOR FOUNDER

_Cursor: dùng section này để hỏi founder, không cần stop work toàn bộ_

Format:
```
### Q-XXX: [Question]
- **Asked by:** Cursor
- **Date:** YYYY-MM-DD
- **Context:** Đang làm TASK-YYY thì gặp vấn đề ...
- **Options:**
  - A) ...
  - B) ...
- **Recommendation:** A (vì lý do ...)
- **Founder answer:** _(empty until answered)_
```

---

## 📊 PROGRESS TRACKING

**Sprint 1 progress:** 0 / 8 tasks done (0%)

**Overall MVP progress:** 0 / 30 tasks done (0%)

**Last update:** 2026-06-18

---

## 💡 PROCESS NOTES

### How to add a new task
1. Pick TASK ID không trùng (TASK-XXX, incrementing)
2. Fill in all sections (Description, AC, Estimate, References)
3. Set Status = `📥 Ready` and Priority
4. Mention dependencies (blocked by TASK-YYY)

### How to update a task
1. When picking up: Status `📥 Ready` → `🟡 In Progress`
2. If blocked: Status → `🟠 Blocked`, mention what's blocking
3. When PR opened: Status → `🔍 In Review`
4. When merged: Status → `✅ Done`, add commit hash, move to COMPLETED section

### Estimate Guidelines
- 1h = Trivial (config tweak)
- 2-3h = Small feature (1 page, 1 endpoint)
- 4-6h = Medium feature (multiple files, some logic)
- 8h+ = Large → BREAK DOWN into smaller tasks

### Definition of Done (Per Task)
Trước khi mark `✅ Done`:
- [ ] All acceptance criteria met
- [ ] `pnpm typecheck` pass
- [ ] `pnpm lint` pass
- [ ] `pnpm test` pass (existing tests don't break)
- [ ] New tests written if applicable (per `.cursorrules`)
- [ ] Manual smoke test done
- [ ] PR opened with description
- [ ] Self-reviewed the diff
- [ ] Documentation updated if API/schema changed
- [ ] Commit message follows COMMIT_CONVENTION.md
