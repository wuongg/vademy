# 📖 CONTEXT — Vibe Coding Academy

> File này tóm tắt TẤT CẢ context về project trong 5 phút đọc.
> Cursor: ĐỌC FILE NÀY trước khi làm bất kỳ task nào.

---

## 🎯 ELEVATOR PITCH

**Vibe Coding Academy** là edtech platform dạy lập trình cho người Việt với AI tutor cá nhân hóa. Mục tiêu: chuyển 1 người "tò mò về code" thành "active learner" trong 7 ngày đầu.

- **Target user:** Người Việt 18-35 tuổi, muốn học code (career switch, sinh viên, hobbyist)
- **Differentiation:** AI tutor tiếng Việt + community + vibe-driven content (không khô như traditional)
- **Stage:** MVP — pre-launch
- **Founder:** Solo (M1-6), kế hoạch hire CS rep M7+

---

## 💰 BUSINESS MODEL

```
Free tier:    3 bài học/ngày, AI cơ bản
Monthly:      99,000 VND/tháng — unlimited lessons + AI nâng cao
Annual:       1,990,000 VND/năm (tiết kiệm ~16%)
```

**Target Year 1 (Base scenario):**
- 900 paid users
- 108M VND MRR
- 1.3B VND ARR
- 45% activation rate
- 8% monthly churn
- LTV/CAC ≥ 3x

**Initial budget:** < 50M VND (RẤT TIGHT — every feature must justify cost)

---

## 🎯 NORTH STAR METRICS

| Type | Metric | Target |
|------|--------|--------|
| Primary Business | MRR | 108M VND EOY |
| Primary Product | Weekly Active Learners (WAL) | Tăng WoW |
| Activation | Signup → 1st lesson complete in 24h | ≥ 45% |
| Retention | Week-4 retention (paid) | ≥ 60% |
| Quality | NPS | ≥ 40 |

---

## 🏗️ PRODUCT SCOPE (MVP)

### Core Features (MUST HAVE)
1. **Auth** — Email/password + Google + GitHub OAuth
2. **Onboarding** — 3-step wizard (goal, level, time commitment)
3. **Lesson System** — Browse, view, complete lessons, progress tracking
4. **AI Tutor** — Chat-based, context-aware (knows current lesson)
5. **Code Editor** — Monaco editor, run JS in sandbox, submit solutions
6. **Subscriptions** — Stripe (international) + VNPay/MoMo (VN)
7. **Profile & Settings** — Edit profile, delete account, export data (NĐ 13)
8. **Email lifecycle** — Welcome, activation, retention, win-back

### Nice-to-Have (POST-MVP)
- Mobile native apps (PWA in Y1)
- Live coding sessions
- Peer code review
- Certificates
- Course recommendation engine v2

### NOT in MVP (DON'T BUILD)
- ❌ Multi-language UI (Vietnamese only M1-6)
- ❌ Affiliate program (M6+)
- ❌ Mobile app native (PWA enough)
- ❌ Live tutoring (AI only for now)
- ❌ Custom course builder

---

## 👤 USER PERSONAS

### Persona 1: "Linh - Career Switcher" (Primary)
- Age: 25-32
- Background: Đang làm office work, muốn switch sang dev
- Pain: Không biết bắt đầu từ đâu, sợ tốn tiền học mà không thành
- Goal: Có kỹ năng đủ để xin job entry-level dev trong 6-12 tháng

### Persona 2: "Minh - Sinh viên IT" (Secondary)
- Age: 18-22
- Background: Sinh viên IT, muốn học thêm thực hành
- Pain: Trường dạy lý thuyết, ít thực hành
- Goal: Build portfolio, có project để show recruiter

### Persona 3: "An - Hobbyist" (Tertiary)
- Age: 28-45
- Background: Làm khác ngành, code như hobby
- Pain: Tài liệu rời rạc, không có lộ trình
- Goal: Học có cấu trúc, làm side project

---

## 🎨 DESIGN PRINCIPLES

1. **Vibe > Formal** — Friendly, casual tone (không "Quý khách thân mến")
2. **Mobile-first** — 60%+ user vào từ mobile
3. **Fast** — < 2s page load, < 5s AI first token
4. **Vietnamese-first** — UI hoàn toàn tiếng Việt, không Vietglish
5. **Empowering** — User feel smart sau khi học, không stupid

### Color Palette
```
Primary:    #1F4E79 (Dark blue) - trust, depth
Accent:     #FFD700 (Gold)      - achievement, premium
Success:    #16A34A             - completion, win
Warning:    #F59E0B             - caution
Error:      #DC2626             - bug, fail
Background: #FAFAFA (light) / #0A0A0A (dark)
```

### Typography
```
Headings:  Inter (or local: 'Be Vietnam Pro')
Body:      Inter
Code:      'Fira Code' với ligatures
```

---

## 🔧 TECH ARCHITECTURE (1-min overview)

```
Browser
   ↓ HTTPS
Cloudflare (CDN + WAF)
   ↓
Vercel (Next.js 14 frontend)
   ↓ API calls
Railway (Fastify backend)
   ├→ Supabase (Postgres + Auth + Storage)
   ├→ Upstash Redis (cache, rate limit, queue)
   ├→ OpenRouter (AI: GPT-4o-mini default, fallback to OpenAI/Anthropic)
   ├→ Stripe / VNPay / MoMo (payments)
   └→ Resend (transactional email)

Monitoring: Sentry (errors) + PostHog (analytics)
```

**Key decisions (don't question):**
- Monorepo với Turborepo (apps/web + apps/api + packages/shared)
- Drizzle ORM (NOT Prisma) — better performance, SQL-first
- Fastify (NOT Express) — 2-3x faster, better TypeScript
- Server Components by default trong Next.js
- shadcn/ui (NOT Material UI / Chakra) — own the code, customize freely

---

## 📋 13 PROJECT DOCUMENTS

Bạn có access đến 13 documents chi tiết. Khi cần info, đọc cái phù hợp:

| # | Doc | When to read |
|---|-----|--------------|
| 1 | BRD | Hiểu business yêu cầu (ít khi cần code) |
| 2 | PRD | Hiểu feature requirements (đọc khi implement feature) |
| 3 | UX Wireframe | Tham khảo layout (đọc khi build UI) |
| 4 | UX Flow | Hiểu user journey (đọc khi build flow) |
| 5 | Technical Architecture | **Tech reference, đọc thường xuyên** |
| 6 | Development Plan | Sprint plan, priorities |
| 7 | Financial Model | Pricing reference, cost constraints |
| 8 | Legal & Compliance | **NĐ 13 compliance, đọc khi handle data** |
| 9 | QA & Test Cases | **Test cases reference, đọc khi viết tests** |
| 10 | Operations Runbook | Đọc khi setup CI/CD, monitoring |
| 11 | Customer Success | Email templates, CS workflows |
| 12 | Data & Analytics Spec | **Event taxonomy, đọc khi track events** |
| 13 | Risk Register | Security considerations, edge cases |

---

## ⚙️ DEVELOPMENT WORKFLOW

### Branches
- `main` — production-ready, auto-deploy to prod
- `staging` — integration testing, auto-deploy to staging
- `feature/[task-id]-short-desc` — per feature
- `fix/[task-id]-short-desc` — per bug fix
- `hotfix/[task-id]-short-desc` — production emergency

### Commit per Task
**1 task = 1 commit minimum** (có thể nhiều commits cho task lớn, NHƯNG mỗi commit phải standalone — pass tests, không break build).

### Code Review (Solo Founder)
- Self-review trước khi merge (check diff lại)
- AI review: bật Copilot/Codex review trên PR
- Smoke test trên staging trước khi merge to main

### Deploy
- Auto-deploy: push to `staging` → Vercel + Railway auto-build
- Production deploy: manual promote từ Vercel dashboard sau khi verify staging

---

## 🚨 CONSTRAINTS & GOTCHAS

### Budget Constraints
- **Total Y1 budget:** < 50M VND
- **AI cost per user:** target < 15K VND/tháng
- **Don't pick:** expensive tools (Datadog $$$ ❌, use Sentry/PostHog free tier)

### Performance Constraints
- **Page load:** < 2s (use SSR + ISR)
- **AI first token:** < 2s (stream response, không block UI)
- **DB query p95:** < 100ms (index everything queried often)

### Compliance Constraints (NĐ 13/2023)
- Consent flow tại signup (checkbox rõ ràng)
- User có quyền: view, edit, delete, export data — tất cả phải implement
- Data breach notification: < 72h to authorities + users
- Cross-border data transfer: assess + may need to register

### AI Constraints
- AI **CAN** be wrong (LLM hallucination)
- Disclaimer phải hiển thị rõ ràng
- Log AI cost per user (cho cost analysis)
- Rate limit: free user 10 msg/day, paid 100 msg/day
- NEVER pass raw user PII to LLM (sanitize first)

---

## 🎯 IMMEDIATE PRIORITIES (Update khi roadmap thay đổi)

### Sprint 1 (Week 1-2): Foundation
- [ ] Setup monorepo (Turborepo)
- [ ] Setup Next.js app với Tailwind + shadcn/ui
- [ ] Setup Fastify API
- [ ] Setup Supabase project (DB + Auth)
- [ ] Implement auth (email/password + Google OAuth)
- [ ] Setup CI/CD (GitHub Actions → Vercel + Railway)

### Sprint 2 (Week 3-4): Core Learning
- [ ] DB schema cho lessons, progress
- [ ] Lesson list page
- [ ] Lesson detail page (video + content + Monaco editor)
- [ ] Progress tracking
- [ ] First 5 sample lessons

### Sprint 3 (Week 5-6): AI Tutor
- [ ] OpenRouter integration
- [ ] AI chat UI (streaming)
- [ ] Context-aware prompts (knows current lesson)
- [ ] Rate limiting

### Sprint 4 (Week 7-8): Monetization
- [ ] Stripe integration
- [ ] VNPay integration
- [ ] Subscription management UI
- [ ] Paywall logic

### Sprint 5 (Week 9-10): Polish & Launch Prep
- [ ] Onboarding flow
- [ ] Email lifecycle (Resend)
- [ ] Analytics (PostHog events from Doc #12)
- [ ] Mobile responsive testing
- [ ] Pre-launch QA (Doc #9 checklist)

### Sprint 6 (Week 11-12): Soft Launch
- [ ] Soft launch to 50 beta users
- [ ] Monitor + fix critical bugs
- [ ] Iterate based on feedback
- [ ] Prep for public launch

---

## 💬 COMMUNICATION CHANNELS

When Cursor needs help, choose based on urgency:

| Situation | Action |
|-----------|--------|
| Clear task, no blockers | Just code |
| Unclear requirement | Ask in PR/chat with specific question |
| Found a bug in spec | Document in `TASKS.md` under "Issues" + ask |
| Cannot decide between 2 approaches | List pros/cons, ask founder to pick |
| Discovered tech debt | Document in `TASKS.md` under "Tech Debt" |
| Found security issue | STOP, ask founder immediately |

---

## 🎓 LEARN AS YOU GO

**Update this file when:**
- Founder makes new business decision
- Tech stack changes
- Constraint changes (budget, timeline)
- Lesson learned from incident

**DON'T update when:**
- Just normal feature changes (those go in TASKS.md)
- Minor refactor (just do it)

---

**Last updated:** 2026-06-18
**Version:** 1.0
**Maintainer:** Founder
