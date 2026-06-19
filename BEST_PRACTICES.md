# 💎 BEST PRACTICES — Quản lý AI-Generated Code

> File này tổng hợp INSIGHTS thực tế từ các founders đã ship sản phẩm với AI coding tools.
> Không phải lý thuyết — đây là những bài học **đắt giá** mà bạn nên biết TRƯỚC khi bắt đầu.

---

## 🎯 BIG PICTURE — TƯ DUY ĐÚNG

### Mindset 1: AI là Junior Dev xuất sắc, không phải Senior Dev
- 🟢 Cursor làm tốt: syntax, boilerplate, refactor, follow patterns
- 🔴 Cursor làm tệ: architecture decisions, business logic edge cases, security thinking
- ✅ Bạn (founder) là **architect + tech lead**, Cursor là **implementer**

### Mindset 2: Document > Code
Trong dự án AI-driven, **DOCS LÀ SOURCE OF TRUTH**. Lý do:
- Cursor "quên" code đã viết sau 1 vài phiên
- Docs persist, code có thể rewrite
- 1 trang docs tốt = save 10 giờ debug

### Mindset 3: Commit small, ship often
- ❌ 1 PR = 50 files thay đổi → impossible to review → bugs sneak in
- ✅ 1 PR = 5-10 files → reviewable trong 10 phút → quality up

### Mindset 4: Trust but verify
- Trust Cursor để tăng tốc
- Verify để bảo vệ business
- Sweet spot: 80% trust, 20% verify

---

## 🚨 TOP 10 PITFALLS (Và cách tránh)

### Pitfall #1: "Vibe coding" — Code không có plan
**Sự cố thực tế:** Founder X dùng Cursor 3 tháng, codebase 100K lines, không ai (kể cả Cursor) hiểu architecture. Phải rewrite từ đầu.

**Tránh:** ALWAYS PLAN BEFORE CODE.
- Mỗi task: 5 phút plan trước
- Mỗi sprint: review architecture
- Tạo ADR (Architecture Decision Records) cho quyết định lớn

### Pitfall #2: Cursor "loop" sửa lỗi mà không fix root cause
**Triệu chứng:** Cursor cứ thử "let me fix that error" 5 lần, vẫn không work.

**Tránh:** Khi Cursor loop, STOP và:
1. Hỏi Cursor: "Explain WHY this is failing, don't fix yet"
2. Force Cursor reason ra root cause
3. Decide fix approach yourself
4. Then let Cursor implement

**Magic prompt:**
```
Stop trying to fix. Explain in 3 bullet points:
1. What is the actual error?
2. What's the root cause?
3. What are 2-3 possible solutions with trade-offs?

Wait for my decision before coding.
```

### Pitfall #3: Tin Cursor cho security-sensitive code
**Sự cố thực tế:** Founder Y let Cursor build auth — Cursor used `md5` for password hashing. Got pwned trong 2 tuần.

**Tránh:**
- Security code: PHẢI có human review
- Use battle-tested libs (Supabase Auth, NextAuth) — đừng để Cursor roll own
- Run `npm audit` mỗi tuần
- Bug bounty từ Y2+

### Pitfall #4: Codebase trở thành "Frankenstein"
**Triệu chứng:** Mỗi feature dùng pattern khác nhau (some use Zustand, some Redux, some Context). Codebase không có "style".

**Tránh:**
- `.cursorrules` define rõ ràng (1 state manager only — Zustand)
- Refactor sprint mỗi 4-6 tuần
- "If you'd do it differently today, refactor"

### Pitfall #5: Quá phụ thuộc AI, mất skill
**Sự cố:** Founder không hiểu code AI viết → khi cần debug urgent → bất lực.

**Tránh:**
- Mỗi tuần dành 1-2h tự code (KHÔNG AI)
- Đọc code AI viết, hiểu LOGIC, không chỉ accept
- Pair-coding với Cursor: bạn dẫn, Cursor follow

### Pitfall #6: Không có test → Cursor break code cũ
**Triệu chứng:** Mỗi feature mới → 1-2 features cũ broken (regression).

**Tránh:**
- Test coverage tối thiểu 60% từ ngày 1
- CI tự động chạy tests mỗi PR
- Cursor MUST run tests before commit (in `.cursorrules`)

### Pitfall #7: Cursor "hallucinate" library/method
**Sự cố:** Cursor dùng `fastify.useBodyParser()` — method này KHÔNG TỒN TẠI.

**Tránh:**
- Verify mỗi library call lạ
- `pnpm typecheck` catch most cases
- Nếu Cursor dùng API lạ → ask: "Show me the docs reference"

### Pitfall #8: Commit lớn = Code review impossible
**Sự cố:** PR 30 files, 2000 lines → founder click "approve" without read → bug ship.

**Tránh:**
- Strict rule: 1 task = 1 PR
- Nếu PR > 500 lines → split it
- Use GitHub draft PR: "WIP, don't merge yet"

### Pitfall #9: Không update docs khi code thay đổi
**Sự cố:** Code says A, docs says B → Cursor confused → code wrong things.

**Tránh:**
- Docs change = part of feature work, không phải afterthought
- PR template có checkbox: "Updated relevant docs?"
- Periodic docs audit (monthly)

### Pitfall #10: "It works on my machine"
**Sự cố:** Cursor code work locally, broke on production. Different Node version, env vars missing, etc.

**Tránh:**
- Docker Compose cho local = mimic production
- `.env.example` luôn up-to-date
- Staging environment matches prod
- Pre-deploy checklist (Operations Runbook)

---

## 🏆 TOP 10 BEST PRACTICES

### Practice #1: Context Loading Ritual
**Đầu mỗi phiên Cursor:**
```
/context

Đọc:
1. .cursorrules
2. docs/skill/CONTEXT.md  
3. docs/skill/TASKS.md
4. Top 3 files liên quan đến task tôi sắp giao

Sau đó wait. Tôi sẽ giao task.
```

**Tại sao?** Cursor không có persistent memory. Bắt đầu phiên với context = saves debugging time.

### Practice #2: One Task At A Time
- Không multi-task với Cursor (Cursor không multitask tốt)
- 1 chat session = 1 task
- Hoàn thành task → commit → start new session for next task

### Practice #3: Smaller Commits, Better Reviews
**Rule of thumb:**
- Trivial: 1 commit
- Small (1-2 hours work): 1-2 commits
- Medium (half day): 2-5 commits
- Large (1+ day): 5+ commits → consider breaking into multiple tasks

### Practice #4: Question Cursor's Decisions
Khi Cursor làm xong, không chỉ accept. Ask:
```
Why did you choose X instead of Y?
What's the trade-off?
What could go wrong with this approach?
```

Force Cursor justify decisions → catch bad approaches early.

### Practice #5: Use Feature Flags
Mỗi feature risky → behind feature flag:
```typescript
if (env.NEXT_PUBLIC_FF_NEW_AI_TUTOR === "true") {
  // New code
} else {
  // Old code (safe)
}
```

Benefits:
- Rollback without code revert
- Gradual rollout (5% users → 50% → 100%)
- A/B test naturally
- Sleep peacefully at night

### Practice #6: Pre-Mortem Before Big Changes
Trước khi implement feature lớn, ask Cursor:
```
Pre-mortem TASK-030 (Stripe integration):

Imagine 3 months later this feature failed catastrophically.
What were the top 5 reasons?

For each reason, what should we do NOW to prevent it?
```

This catches issues that future-you would face.

### Practice #7: Atomic Commits with Rollback in Mind
Mỗi commit phải:
- ✅ Standalone (build + tests pass)
- ✅ Revertable (revert nó không break other things)
- ✅ Có clear scope (commit message tells everything)

Test: `git revert <commit>` should work cleanly.

### Practice #8: Documentation-Driven Development (DDD)
Workflow:
1. Write spec trong `TASKS.md`
2. Cursor đọc spec → đề xuất plan
3. Founder approve plan
4. Cursor code theo plan
5. Update docs nếu spec evolve

DDD prevents "feature creep" và "vibe coding".

### Practice #9: Weekly Code Review (Self)
Mỗi cuối tuần, dành 30 phút:
1. Mở GitHub → Pull Requests → Closed (last 7 days)
2. Đọc lại các commits
3. Note: chỗ nào xấu, cần refactor?
4. Tạo task `TASK-XXX: Refactor [area]`

→ Tech debt visible, không accumulate silently.

### Practice #10: AI-Resistant Test Cases
Cursor có thể write tests, NHƯNG đôi khi test sai cách (test implementation, not behavior).

**Tip:** Founder viết test CASES (cases nào cần cover), Cursor viết test CODE.

Example:
```markdown
Test cases for TASK-006 signup:

1. Valid input → success
2. Empty email → error "Email bắt buộc"
3. Invalid email format → error "Email không hợp lệ"
4. Password < 8 chars → error
5. Email already exists → error "Email đã tồn tại"
6. Network failure → user-friendly error + retry button
7. Slow network (5s response) → loading state shown
8. SQL injection attempt → input sanitized, no DB error

Cursor: implement these 8 test cases in Vitest.
```

---

## 🛠️ TOOL STACK ĐỀ XUẤT

### Must-Have
| Tool | Purpose | Cost |
|------|---------|------|
| **Cursor** | AI IDE | $20/mo Pro |
| **GitHub** | Code hosting | Free (public) / $4/mo (private) |
| **GitHub Actions** | CI/CD | Free tier |
| **Conventional Commits** | Commit format | Free |
| **Husky + commitlint** | Pre-commit hooks | Free |
| **Vitest** | Testing | Free |
| **Sentry** | Error tracking | Free tier |
| **PostHog** | Analytics | Free tier |

### Nice-to-Have
| Tool | Purpose | When to add |
|------|---------|-------------|
| **Linear** | Task management | Khi tasks > 50 |
| **Notion** | Docs hub | Khi có team Y2+ |
| **CodeRabbit** | AI code review | Khi solo, để có "second opinion" |
| **Vercel Analytics** | Frontend perf | Khi production |
| **Stripe Atlas** | Company formation | Khi raise vốn |

### Avoid Initially
- ❌ Datadog ($$$$ — overkill cho MVP)
- ❌ AWS từ đầu (Vercel + Railway dễ hơn nhiều)
- ❌ Kubernetes (no, just no)
- ❌ Microservices (monolith first)
- ❌ GraphQL (REST đủ rồi)

---

## 🎮 ADVANCED CURSOR TIPS

### Tip 1: Multi-file context via `@`
Trong Cursor chat:
```
@TASKS.md @apps/web/app/login/page.tsx
Refactor login page following the pattern in @TASKS.md TASK-006.
```

→ Cursor reads multiple files in context.

### Tip 2: Codebase-wide search
```
@Codebase Tìm tất cả nơi gọi getUserById, tôi muốn refactor.
```

### Tip 3: Use `Cmd+K` for inline edits
- Highlight code
- `Cmd+K`
- Type instruction: "Add Vietnamese error message" / "Convert to async" / etc.

→ Faster than chat for small edits.

### Tip 4: Chat mode vs Composer mode
- **Chat:** For discussions, planning, debugging
- **Composer (Cmd+I):** For multi-file changes (auto-applies)

Use Composer for bigger features.

### Tip 5: Custom Instructions per Project
Trong `.cursorrules`, add:
```
ALWAYS:
- Reply in Vietnamese when discussing business logic
- Reply in English for code comments
- Use Vietnamese variable names ONLY for UI strings (i18n)
- Use English for everything else (code, comments, commits)
```

→ Consistent communication style.

### Tip 6: Reference docs explicitly
```
Reading @docs/skill/COMMIT_CONVENTION.md, write a commit message
for the changes I just staged.
```

---

## 📊 METRICS ĐỂ TRACK

### Code Quality Metrics
| Metric | Target | How to track |
|--------|--------|--------------|
| Test coverage | > 60% | Vitest coverage report |
| TS errors | 0 | `pnpm typecheck` |
| Lint warnings | 0 | `pnpm lint` |
| Bundle size | < 200KB initial JS | Next.js build analyzer |
| Lighthouse score | > 80 | Lighthouse CI |

### AI Productivity Metrics
| Metric | Track to | Why |
|--------|----------|-----|
| Avg task time | Compare with estimate | Catch over/under-estimating |
| % first-try success | Cursor PRs merged without rework | Quality signal |
| Bug rate per task | Track in TASKS.md | If high, slow down + plan more |
| Cursor "ASK" rate | How often Cursor asks vs guesses | High ASK = good (less hallucination) |

### Velocity Metrics
| Metric | Target | Note |
|--------|--------|------|
| Tasks/week | 10-20 small tasks | Quality > quantity |
| Sprint completion | 70-90% of planned | 100% = over-planning |
| Tech debt added vs paid | Net positive (more paid) | Long-term health |

---

## 🚦 RED FLAGS (Pause + Reflect)

Nếu thấy các dấu hiệu này → STOP và đánh giá lại:

### Red flag 1: Cursor "hallucinate" thường xuyên
- Method/library không tồn tại
- Đúng syntax nhưng sai semantics

**Action:**
- Update `.cursorrules` với strict tech list
- Cho Cursor đọc actual docs (paste link)
- Manual verify hơn

### Red flag 2: Mỗi PR cần > 2 round revision
**Cause possibilities:**
- Task không rõ ràng
- Context không đủ
- Founder không patient enough → đổi mind

**Action:**
- Better TASKS.md
- Better acceptance criteria
- Patience with Cursor

### Red flag 3: Codebase ngày càng khó hiểu
**Trigger:** Founder mở file → "What does this do?"

**Action:**
- Refactor sprint
- Add JSDoc comments
- Simplify abstractions

### Red flag 4: Bug rate increasing
- Week 1: 2 bugs/week
- Week 4: 10 bugs/week
- Week 8: 20 bugs/week 🚨

**Action:**
- Tăng test coverage
- Slow down feature velocity
- Pay tech debt
- Possibly: rewrite problematic modules

### Red flag 5: Founder burnout
**Triệu chứng:** Founder hate codebase, dread Cursor sessions.

**Action:**
- Take 1 week break
- Reflect: what's the friction?
- Adjust workflow
- Maybe hire help

---

## 💪 PHILOSOPHIES TO INTERNALIZE

### "Make it work → Make it right → Make it fast"
Kent Beck's wisdom:
1. **First:** Just make it work (Cursor là tốt cho step này)
2. **Then:** Refactor để right (Cursor + Founder co-pilot)
3. **Last:** Optimize when needed (Founder lead, Cursor execute)

Đừng skip step 1 cố làm "right" từ đầu — paralysis.

### "Premature optimization is the root of all evil" — Donald Knuth
- ❌ Add Redis cache "just in case"
- ❌ Optimize DB query before measuring
- ❌ Add complex error handling for hypothetical failures
- ✅ Ship, measure, then optimize hot paths

### "Boring technology is good" — Dan McKinley
For MVP:
- ✅ PostgreSQL (boring, reliable)
- ✅ Node.js + Express/Fastify (boring, abundant docs)
- ✅ Tailwind (boring CSS, ship faster)
- ❌ New framework JS/月 (đổi mỗi tháng)
- ❌ Distributed systems (Y3+ maybe)

### "Done > Perfect"
- Ship 80% solution today > 95% solution next month
- Perfect = enemy of done
- User feedback > internal opinion
- Ship → learn → iterate

### "Bus factor of 1 is dangerous"
Solo founder = bus factor 1. Mitigate:
- DOCUMENTATION (this set of 13 docs!)
- Automate ruthlessly
- Backup contact has access
- Code understandable (not "clever")

---

## 🎁 BONUS: Cursor "Magic" Prompts

### Prompt 1: Architecture Review
```
Review the current architecture by reading:
1. apps/api/src/routes/
2. apps/api/src/services/
3. apps/web/app/

Tell me:
1. What patterns are inconsistent?
2. What's most likely to break as we scale to 10x users?
3. What's the #1 refactor opportunity?

Be honest, even if it means a lot of work.
```

### Prompt 2: Security Audit
```
Security audit on auth flow:
- @apps/api/src/routes/auth.ts
- @apps/web/app/(auth)/

Check for:
- SQL injection risks
- XSS vulnerabilities  
- Insecure direct object references
- Missing authorization checks
- Secrets in code
- Logging of PII

List findings ranked by severity (P0/P1/P2).
For each, suggest fix.
```

### Prompt 3: Performance Audit
```
Find performance bottlenecks:

Check:
1. N+1 query problems in API routes
2. Missing DB indexes on filtered/joined columns
3. Bundle size of frontend (large dependencies)
4. Synchronous operations that should be async
5. Missing caching opportunities

Rank by impact. Output as table.
```

### Prompt 4: Tech Debt Inventory
```
Scan codebase. List tech debt items:

1. TODO/FIXME comments
2. Functions > 50 lines
3. Files > 300 lines
4. Repeated code (> 3 instances)
5. Type 'any' usages
6. Missing error handling
7. Missing tests for critical paths

Output as TASKS.md compatible format (DEBT-XXX items).
```

### Prompt 5: Onboarding New Developer (Future)
```
Generate ONBOARDING.md for a new junior dev joining the team.

Should cover:
1. Setup steps (in 30 min)
2. Architecture in 5 paragraphs
3. Where to find things (folders)
4. How to make a feature (1 task end-to-end)
5. Common gotchas

Audience: someone who knows React but not our codebase.
```

---

## 🌟 FINAL WORDS

### Cho founder
- AI là **leverage**, không phải **replacement**
- Bạn vẫn là **CEO của codebase** — make decisions, set direction
- AI giúp bạn **10x output**, nhưng cũng có thể **10x mistakes** nếu không quản lý
- **Quality > Speed** trong MVP — bug khó fix hơn build slow

### Cho team future
- Set culture from day 1: convention, review, documentation
- Don't let "fast" become "sloppy"
- Hire người có growth mindset, không hiring "AI-native bros"
- Code review is teaching opportunity

### Last quote
> "The best code is no code. The second best is code you don't have to maintain."
>
> Use AI to write LESS code (not more). Smaller code = easier to maintain = ship faster long-term.

---

## 📚 FURTHER READING

### Books
- *The Pragmatic Programmer* (Hunt & Thomas) — Timeless
- *Clean Code* (Martin) — Take with grain of salt
- *Designing Data-Intensive Applications* (Kleppmann) — When scale matters

### Blogs
- [Patrick McKenzie (patio11)](https://www.kalzumeus.com/)
- [Joel Spolsky](https://www.joelonsoftware.com/)
- [Jason Cohen (WP Engine)](https://longform.asmartbear.com/)

### Talks
- "Boring Technology Club" — Dan McKinley
- "Simple Made Easy" — Rich Hickey
- "How to be a Good Software Engineer" — Lex Fridman conversations

---

**Created:** 2026-06-18
**Updated:** When you learn something new (please do)
**License:** Free to share with future founders
