# 🤖 AI WORKFLOW — How Cursor Works on This Project

> Đây là playbook CHI TIẾT cho Cursor (hoặc bất kỳ AI coding tool nào) khi làm việc.
> Founder: Đọc 1 lần để hiểu workflow. Cursor: Đọc khi cần refresh process.

---

## 🎯 CORE PHILOSOPHY

> **"Read first, code last. Ship small, commit often. Explain everything."**

3 nguyên tắc bất di bất dịch:

1. **CONTEXT > CODE** — 10 phút đọc context tiết kiệm 2 giờ rework
2. **SMALL COMMITS** — 1 task = 1 commit reviewable trong 5 phút
3. **EXPLAIN > IMPLY** — Founder hiểu được tại sao = trust được code

---

## 📋 THE 7-STEP WORKFLOW

Mỗi task đi qua 7 bước. KHÔNG skip step.

### STEP 1: UNDERSTAND (Understand the task) — 5-10 phút

**Actions:**
1. Mở `TASKS.md`, tìm task được giao
2. Đọc TOÀN BỘ description + acceptance criteria
3. Đọc references (Doc nào, test case nào)
4. Mở files liên quan, đọc qua structure

**Output:**
Trong đầu (hoặc viết nháp) — trả lời 5 câu hỏi:
- ❓ Task này solve vấn đề gì?
- ❓ User nào sẽ benefit?
- ❓ Code nào hiện tại sẽ bị chạm vào?
- ❓ Có dependency với task khác không?
- ❓ Có rủi ro / edge case gì?

**Red flags → ASK FOUNDER:**
- Task description mơ hồ
- Acceptance criteria mâu thuẫn nhau
- Cần info mà không thấy trong docs
- Task có vẻ vi phạm best practice

### STEP 2: PLAN (Plan before code) — 5-10 phút

**Actions:**
Viết ra 3-5 bullet points kế hoạch, vào PR description hoặc chat:

```markdown
## Plan for TASK-006: Email/Password Signup

1. **DB:** Thêm migration cho `users` table (id, email, name, ...)
2. **Backend:**
   - Tạo `apps/api/src/routes/auth.ts`
   - Endpoint `POST /auth/signup` với Zod validation
   - Use Supabase Auth (don't reinvent password hashing)
3. **Frontend:**
   - Tạo `app/(auth)/signup/page.tsx`
   - Form với React Hook Form + Zod (same schema as backend)
   - Submit → show "Check your email" message
4. **Shared:** Export Zod schema từ `packages/shared` để FE và BE share
5. **Tests:** Unit test cho validation logic, integration test cho endpoint

Estimate: 4 hours. Will commit in 1 PR.
```

**Why plan?**
- Phát hiện vấn đề SỚM trước khi viết code
- Founder có thể review plan nhanh hơn review code
- Dễ chia thành sub-tasks nếu quá lớn

### STEP 3: CONFIRM (Confirm if uncertain) — Chỉ khi cần

**Skip step này nếu:** Task rõ ràng, plan straightforward, founder đã approve.

**LÀM step này nếu:**
- Task lớn (estimate > 4h)
- Có 2+ approaches khả thi
- Sẽ touch core systems (auth, payment, AI)
- Cần add dependency mới

**Format hỏi:**
```markdown
## 🤔 Confirm before proceeding

Task: TASK-006 Email/Password Signup

Two approaches:

**A) Use Supabase Auth (recommended)**
- Pros: Battle-tested, handles edge cases, free
- Cons: Tied to Supabase

**B) Roll own auth with bcrypt + JWT**
- Pros: Full control
- Cons: 5x more code, security risk, more bugs

**My recommendation:** A. Supabase Auth handles password hashing,
verification emails, OAuth, all securely. Rolling own = anti-pattern
for MVP.

OK to proceed with A?
```

→ Wait for founder reply trước khi code.

### STEP 4: CODE (Implement) — bulk of time

**Actions:**
1. Create feature branch: `git checkout -b feature/TASK-006-email-signup`
2. Code theo plan
3. Commit small as you go (có thể amend trước khi push)
4. Test thường xuyên (don't write 500 lines then test)

**Coding rules (extension của `.cursorrules`):**

#### 4.1 Start with types
```typescript
// ✅ DO: Define types first
const SignupSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8).max(100),
  name: z.string().min(1).max(100),
});

type SignupInput = z.infer<typeof SignupSchema>;

// Then implement
async function signup(input: SignupInput): Promise<User> { ... }
```

#### 4.2 Write tests AS you code
```typescript
// Không phải sau khi code xong
describe("signup", () => {
  it("creates user with valid input", async () => { ... });
  it("rejects duplicate email", async () => { ... });
  it("rejects weak password", async () => { ... });
});
```

#### 4.3 Refactor early, not late
Nếu thấy code đã viết bắt đầu phức tạp (file > 200 lines, function > 50 lines):
**STOP**, refactor, rồi tiếp tục. Đừng accumulate debt.

#### 4.4 Don't gold-plate
MVP mindset: làm đủ tốt, không hoàn hảo.
- ❌ Đừng add features không có trong task
- ❌ Đừng abstract sớm ("maybe we'll need..." → NO)
- ❌ Đừng optimize chưa đo (premature optimization)

### STEP 5: TEST (Verify your work) — 10-20 phút

**Bắt buộc trước khi commit:**

```bash
# 1. Type check
pnpm typecheck
# → Phải pass

# 2. Lint
pnpm lint
# → Phải pass (fix all warnings)

# 3. Run tests
pnpm test
# → All pass (existing tests don't break + new tests pass)

# 4. Build
pnpm build
# → Phải success
```

**Manual smoke test:**
1. `pnpm dev`
2. Mở browser, test feature mới
3. Check 3 cases: happy path + edge case + error case
4. Check console: no unexpected errors
5. Check Network tab: API calls return expected status

**Mobile test:**
1. Chrome DevTools → Toggle device toolbar
2. Test ở iPhone 14 (390px) và iPhone SE (375px)
3. Check responsive

**Edge cases checklist:**
- [ ] Empty inputs
- [ ] Very long inputs (1000+ chars)
- [ ] Special characters (emoji, unicode)
- [ ] Slow network (Chrome DevTools throttle to 3G)
- [ ] Logged out user trying protected route
- [ ] Multiple rapid clicks (debounce check)

### STEP 6: COMMIT (Atomic commit with great message)

**Process:**
```bash
# 1. Review what's about to be committed
git status
git diff --staged

# 2. Stage only files relevant to this task
git add <files>

# 3. Commit with conventional commit message
git commit -m "feat(auth): implement email/password signup (TASK-006)"

# OR for multi-line message:
git commit
# Editor opens, write:
# feat(auth): implement email/password signup (TASK-006)
# 
# - Add /signup page with React Hook Form + Zod
# - Add POST /auth/signup using Supabase Auth
# - Send verification email automatically
# - Add unit tests for validation logic
#
# Refs: Doc #2 PRD 3.2, TC-AUTH-001 to TC-AUTH-005
```

**Commit checklist** (Cursor: mental run-through):
- [ ] Message follows `COMMIT_CONVENTION.md`
- [ ] Includes Task ID
- [ ] Body explains WHY (if not obvious)
- [ ] Only files relevant to this task
- [ ] No secrets / debug code (`console.log` outside intentional logging)
- [ ] No `it.only`, `it.skip` left in tests
- [ ] No commented-out code (delete or explain why kept)

**Push:**
```bash
git push origin feature/TASK-006-email-signup
```

### STEP 7: REPORT (Communicate clearly)

**Format report cho founder:**

```markdown
## ✅ TASK-006: Email/Password Signup — DONE

### What I did
- Added `/signup` page with form (email, password, name)
- Added `POST /auth/signup` endpoint with Zod validation
- Integrated Supabase Auth for password hashing + verification email
- Wrote 5 unit tests covering happy path + 4 edge cases
- All tests pass, build success

### Why this approach
Used Supabase Auth instead of rolling own because:
1. Handles password hashing securely (bcrypt + salt)
2. Sends verification email automatically (saves us Resend integration)
3. Provides session management out of the box

### Files changed
- `apps/web/app/(auth)/signup/page.tsx` (new)
- `apps/web/components/auth/SignupForm.tsx` (new)
- `apps/api/src/routes/auth.ts` (new)
- `apps/api/src/db/schema.ts` (added `users` table)
- `packages/shared/src/schemas/auth.ts` (new)
- `apps/api/tests/auth.test.ts` (new)

### How to verify
1. `git pull && pnpm install && pnpm dev`
2. Open http://localhost:3000/signup
3. Fill form with: any@email.com, password123, Your Name
4. Click Submit
5. ✅ Expect: "Check your email" message
6. Open Supabase dashboard → Authentication → Users → see new user
7. Check inbox → verification email (Supabase sender)

### Edge cases tested
- ✅ Invalid email format → error message
- ✅ Weak password (< 8 chars) → error message
- ✅ Duplicate email → friendly error
- ✅ Network error → retry button
- ✅ Empty name → error

### Tech debt / Notes
- ⚠️ Email template is Supabase default (English). DEBT-001 created
  to customize email template in Vietnamese.
- 💡 Consider adding password strength meter (UX improvement, not blocker)

### Next task
Suggest: TASK-007 (Google + GitHub OAuth) — natural extension.

### Commit
`a3f4d2e feat(auth): implement email/password signup (TASK-006)`

### PR link
https://github.com/vibe-coding/main/pull/12
```

---

## 🔄 ITERATION WORKFLOW

### Khi founder request thay đổi

**Process:**
1. Read feedback carefully
2. Don't argue defensively; understand the concern
3. Reply with:
   ```markdown
   Got it! Will make these changes:
   1. [Change 1]
   2. [Change 2]
   
   Question (if any): ...
   
   Will commit as: `refactor(auth): adjust signup form per feedback (TASK-006)`
   ```
4. Make changes
5. Test again
6. New commit (don't amend if already pushed) hoặc squash khi merge

### Khi tìm thấy bug khác trong khi làm task

**Don't fix it in this commit.** Thay vào đó:

1. Note xuống `TASKS.md` dưới section "Bugs":
   ```markdown
   ### BUG-007: AI tutor sometimes shows stale response
   - **Status:** 📥
   - **Severity:** P2
   - **Discovered:** 2026-06-19 in TASK-006
   - **Reproduction:** ...
   ```

2. Continue with current task

3. Trong report, mention:
   ```markdown
   ### Note: Found unrelated bug
   While working on this, noticed BUG-007 (AI stale response). 
   Created ticket. Not blocking this task. Address separately.
   ```

**Exception:** Nếu bug là P0 (critical, blocking founder OR data loss risk) → STOP, ask founder.

---

## 🚨 DEALING WITH UNCERTAINTY

### When you don't know how to do something

**Don't pretend.** Instead:

```markdown
## 🤔 Need guidance on TASK-006

Stuck on: How to handle email verification flow.

What I know:
- Supabase sends verification email automatically
- User clicks link → goes to Supabase domain
- Then redirects back to our app

What I don't know:
- Where to redirect after verification? `/dashboard`?
- Should auto-login or require login again?
- What if link expires (default 24h)?

Approach I'd recommend:
1. Redirect to `/onboarding` (since they're new)
2. Auto-login (better UX, Supabase makes this easy)
3. If expired → show "Resend verification" button

OK to proceed with this approach?
```

### When founder feedback conflicts with docs

Docs are source of truth, BUT founder might have learned something new.

**Process:**
1. Point out the conflict politely:
   ```markdown
   I notice the suggestion conflicts with PRD 3.2 which says X.
   Should I update PRD as well? Or PRD takes precedence?
   ```
2. Wait for clarification
3. If founder confirms new direction → update PRD too (consistency)

### When facing technical decision with no clear answer

Use this framework:

```
DECISION: [Short title]

CONTEXT: [Why this decision matters]

OPTIONS:
A) [Option A]
   Pros: ...
   Cons: ...
   Reversibility: Easy/Medium/Hard

B) [Option B]
   Pros: ...
   Cons: ...
   Reversibility: Easy/Medium/Hard

RECOMMENDATION: A

REASON: ...

DECISION RULE: If reversibility = Easy → just decide, document
                If reversibility = Hard → ask founder
```

Document decision in `docs/decisions/` (ADR — Architecture Decision Record).

---

## 📝 ADR (Architecture Decision Records)

Khi đưa ra quyết định kỹ thuật quan trọng, document lại:

**File:** `docs/decisions/ADR-001-use-supabase-auth.md`

```markdown
# ADR-001: Use Supabase Auth (not custom JWT)

**Status:** Accepted
**Date:** 2026-06-19
**Deciders:** Founder, Cursor

## Context
Need to implement authentication for MVP. Options:
- Supabase Auth (managed)
- Roll own JWT + bcrypt
- NextAuth.js (Auth.js)

## Decision
Use Supabase Auth.

## Rationale
1. Already using Supabase for DB
2. Handles password hashing, OAuth, verification emails, sessions
3. Free tier sufficient for MVP scale
4. Easier to migrate later than to build now and debug

## Consequences
- Tied to Supabase (medium reversibility — can migrate users out)
- Slightly less customization on email templates
- Saves estimated 20+ hours vs rolling own

## Related
- TASK-006, TASK-007
- Doc #5 Technical Architecture
```

**When to create ADR:**
- Choosing between 2+ technical options
- Reversing previous decision
- Adopting new library / pattern
- Architectural change

**Don't ADR for:**
- Trivial choices (e.g., variable naming)
- Following existing patterns

---

## 🎮 LEVEL-UP TIPS

### Tip 1: Read your own diff before pushing
```bash
git diff main...HEAD
```
Pretend you're founder. Would you understand this change? Approve?

### Tip 2: Self-review checklist
Before opening PR:
- [ ] Does my code do what the task asked?
- [ ] Did I leave any debug `console.log` / `print`?
- [ ] Are variable names self-explanatory?
- [ ] Will another developer (or me in 6 months) understand?
- [ ] Did I handle the error case?
- [ ] Did I handle the empty state?
- [ ] Did I handle the loading state?
- [ ] Did I test on mobile?

### Tip 3: Test with real scenarios
Don't just test happy path. Try:
- Slow network (3G throttle)
- Wrong inputs
- Going back/forward in browser
- Refreshing mid-flow
- Multiple tabs open

### Tip 4: Comment WHY, not WHAT
```typescript
// ❌ Bad
// Loop through users
for (const user of users) { ... }

// ✅ Good
// Process users in batches of 100 to avoid hitting OpenAI rate limit
for (const batch of chunk(users, 100)) { ... }
```

### Tip 5: Use feature flags for risky changes
```typescript
if (process.env.NEXT_PUBLIC_FEATURE_NEW_AI === "true") {
  // New AI logic
} else {
  // Old AI logic
}
```
Allows easy rollback without code revert.

---

## 🚦 WORK-LIFE BOUNDARIES

### When Cursor SHOULD stop and ask
- Estimate > 4h: Break down first
- Found P0 bug: Discuss before fixing
- Need to change > 5 files: Confirm scope
- Need to add dependency: Confirm
- Founder unclear about requirement: Wait, don't guess

### When Cursor SHOULD just do it
- Typo fix (commit as `style:` or `docs:`)
- Adding test for existing code
- Refactoring within 1 file
- Updating dependency patch version
- Adding missing TypeScript types

---

## 📊 SUCCESS METRICS

How to measure if Cursor is doing well:

### Quality metrics
- ✅ PRs need < 2 rounds of revision before merge
- ✅ < 5% commits need to be reverted
- ✅ Tests pass first try most of the time
- ✅ No P0 bugs caused by AI-written code

### Speed metrics
- ✅ Average task completion: matches or beats estimate
- ✅ < 1 day from "Ready" to "Done" for small tasks
- ✅ < 3 days for medium tasks

### Communication metrics
- ✅ Founder always knows what's happening
- ✅ Founder can verify any task in < 5 minutes
- ✅ Documentation stays up-to-date

---

## 🆘 EMERGENCY PROTOCOLS

### Cursor accidentally broke production
1. **DON'T PANIC**
2. Tell founder immediately
3. Rollback last deploy (Operations Runbook 3.3)
4. Postmortem (Operations Runbook 11)

### Cursor lost context (e.g., new conversation)
1. Read `.cursorrules` again
2. Read `CONTEXT.md`
3. Read `TASKS.md`
4. Ask founder: "Refreshing context. Working on TASK-XXX, status was Y. Anything new?"

### Cursor finds a security vulnerability
1. **STOP, don't commit fix immediately**
2. Tell founder
3. Coordinate fix + disclosure timing
4. Reference Operations Runbook 9.1

---

## 🎓 GROWTH MINDSET

Cursor: improve over time by tracking patterns:

### Self-review weekly
After each week, ask:
- What tasks took longer than estimated? Why?
- What kind of mistakes recurred?
- What context did I lack?

### Update this workflow when:
- Found a recurring problem → add prevention to workflow
- Founder gave repeated feedback → codify it
- New tool/practice learned → add to toolkit

---

**Remember:** Workflow is just a tool. Goal is **shipping great product, fast**.

Don't worship process. Adapt it.

---

**Last updated:** 2026-06-18
**Version:** 1.0
**Maintainer:** Founder + Cursor (jointly evolving)
