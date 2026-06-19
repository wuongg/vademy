# 📝 COMMIT CONVENTION — Vibe Coding Academy

> Sử dụng **Conventional Commits** + Task ID reference. Cursor: tuân thủ NGHIÊM NGẶT.

---

## 📐 FORMAT

```
<type>(<scope>): <subject> (<task-id>)

<body — optional, explain WHY not WHAT>

<footer — optional>
```

### Rules
- **Subject:** Tối đa 72 ký tự, viết thường, KHÔNG dấu chấm cuối
- **Body:** Wrap 72 ký tự/dòng, giải thích "tại sao" không phải "cái gì"
- **Task ID:** Luôn reference task: `(TASK-001)` hoặc `(BUG-005)`
- **Language:** Tiếng Anh cho commit message (dễ tra cứu)

---

## 🏷️ TYPES (Bắt buộc)

| Type | Khi nào dùng | Example |
|------|--------------|---------|
| `feat` | Tính năng mới | `feat(auth): add Google OAuth login (TASK-007)` |
| `fix` | Sửa bug | `fix(ai): handle rate limit error gracefully (BUG-012)` |
| `refactor` | Refactor code, không thay đổi behavior | `refactor(db): extract user queries to repository (TASK-018)` |
| `perf` | Cải thiện performance | `perf(lessons): add index on user_id for progress queries (TASK-045)` |
| `docs` | Chỉ thay đổi docs | `docs(api): add JSDoc to lesson endpoints (TASK-067)` |
| `style` | Format, whitespace, không đổi code | `style: apply prettier formatting (TASK-089)` |
| `test` | Thêm/sửa tests | `test(auth): add edge cases for signup validation (TASK-091)` |
| `chore` | Build, config, dependencies | `chore(deps): bump next from 14.2.0 to 14.2.5 (TASK-093)` |
| `ci` | CI/CD changes | `ci: add lint check to PR workflow (TASK-008)` |
| `build` | Build system, package manager | `build: switch from npm to pnpm (TASK-095)` |
| `revert` | Revert a previous commit | `revert: feat(auth): add Google OAuth login` |

---

## 🎯 SCOPES (Chọn 1)

Các scopes phù hợp với folder structure:

### Frontend (`apps/web`)
- `web` — Generic web changes
- `auth` — Authentication UI
- `lessons` — Lesson pages, browse, detail
- `ai` — AI tutor UI
- `editor` — Code editor (Monaco)
- `profile` — Profile, settings pages
- `payment` — Checkout, subscription UI
- `onboarding` — Onboarding wizard
- `home` — Homepage, marketing pages

### Backend (`apps/api`)
- `api` — Generic API changes
- `auth-api` — Auth endpoints
- `lessons-api` — Lessons endpoints
- `ai-api` — AI tutor endpoints
- `payment-api` — Stripe/VNPay endpoints
- `user-api` — User profile endpoints

### Other
- `db` — Database schema, migrations
- `shared` — `packages/shared`
- `deps` — Dependencies updates
- `config` — Configuration files
- `infra` — Infrastructure (Vercel, Railway config)

**Quy tắc:** Nếu commit chạm nhiều scopes → chọn scope chính HOẶC bỏ scope.

---

## ✅ GOOD EXAMPLES

### Feature
```
feat(auth): implement email/password signup flow (TASK-006)

- Add /signup page with form (email, password, name)
- Add POST /auth/signup endpoint using Supabase Auth
- Add Zod validation schemas in packages/shared
- Send verification email via Supabase (auto)
- Redirect to /verify-email after signup

Refs: Doc #2 PRD section 3.2, TC-AUTH-001 to TC-AUTH-005
```

### Bug fix
```
fix(ai): handle OpenRouter timeout gracefully (BUG-023)

OpenRouter occasionally returns 503 errors during peak hours.
Previously this crashed the entire chat. Now:
- Catch timeout error specifically
- Show user-friendly message "AI tạm thời không phản hồi"
- Log error to Sentry with context

Refs: Operations Runbook section 6.3
```

### Refactor
```
refactor(db): move user queries to repository pattern (TASK-018)

User queries were scattered across 5 route handlers. This made:
1. Testing hard (each route needed DB mock)
2. Performance issues (some queries didn't use indexes)

Centralized in src/db/repositories/user.repo.ts.
All existing functionality preserved, all tests pass.
```

### Chore
```
chore(deps): bump @vercel/next from 14.2.0 to 14.2.5 (TASK-093)

Includes security fix for hydration issue.
No breaking changes.
```

---

## ❌ BAD EXAMPLES (KHÔNG LÀM)

### Quá generic
```bash
❌ "fix bug"                            # Bug nào?
❌ "update code"                        # Update gì?
❌ "WIP"                                # Work in progress thì đừng commit lên main
❌ "asdfasdf"                           # Dùng não đi 😂
```

### Sai format
```bash
❌ "Fixed the login bug"                # Past tense, missing type
❌ "FEAT: add login"                    # Type uppercase
❌ "feat: add login."                   # Dấu chấm cuối
❌ "feat(auth)add login"                # Thiếu dấu :
❌ "feat(auth): added user login"       # Past tense "added"
```

### Bundle nhiều việc
```bash
❌ "feat(auth): add login + fix navbar + update docs"
   → 3 commits riêng:
   ✅ feat(auth): add login (TASK-006)
   ✅ fix(web): correct navbar alignment (BUG-005)
   ✅ docs(readme): update setup instructions (TASK-089)
```

### Không có task ID
```bash
❌ "feat(auth): add login flow"
✅ "feat(auth): add login flow (TASK-006)"
```

---

## 🔥 BREAKING CHANGES

Nếu commit có breaking change (đổi API contract, đổi DB schema không backward-compatible):

```
feat(api)!: rename /users to /accounts (TASK-105)

BREAKING CHANGE: All API endpoints under /users have been renamed to /accounts.
Clients calling /users/* must update to /accounts/*.

Migration guide:
- /users/me → /accounts/me
- /users/:id → /accounts/:id

Reason: "accounts" better matches our domain model now that we have
team accounts coming in Y2.
```

Note: dấu `!` sau type/scope báo hiệu breaking change.

---

## 📦 COMMIT SIZE GUIDELINES

### ✅ Good commit size
- 1-5 files changed (typical)
- 50-200 lines changed (typical)
- 1 logical unit of work
- Can be reverted independently without breaking other things

### ❌ Too small (avoid micro-commits)
```bash
❌ "fix: typo in comment"
❌ "chore: change variable name"
❌ "style: add semicolon"
```
→ Bundle vào commit related lớn hơn

### ❌ Too large
```bash
❌ Commit thay đổi 50 files, 2000 lines
```
→ Break into smaller commits

### Exception: Initial setup
Lần setup đầu (TASK-001) có thể có commit lớn, OK:
```
chore: initial project setup with monorepo (TASK-001)

- Init Turborepo + pnpm workspaces
- Setup apps/web (Next.js 14)
- Setup apps/api (Fastify)
- Setup packages/shared, packages/config
- Configure TypeScript, ESLint, Prettier
- Add basic CI workflow

Refs: Doc #5 Technical Architecture
```

---

## 🚀 PUSHING & PR WORKFLOW

### Branch naming
```
feature/TASK-006-email-signup
fix/BUG-023-ai-timeout
hotfix/BUG-099-payment-broken
refactor/TASK-018-user-repository
```

### When to push
- **Push to feature branch:** Often (daily, multiple times)
- **Open PR:** Khi task done, sẵn sàng review
- **Merge to main:** Sau khi tests pass + self-review + smoke test

### Commit count per PR
- **1 task = 1 PR**
- Trong PR: 1-3 commits là LÝ TƯỞNG
  - 1 commit: simple feature/fix
  - 2-3 commits: refactor + feature, hoặc multi-part feature
- Trên 5 commits → consider squash khi merge

### Squash vs Merge
- **Squash** (default): Khi merge to main, squash thành 1 commit
- **Merge commit:** Chỉ khi PR có nhiều commits có ý nghĩa độc lập (rare)
- **Rebase:** Trước khi merge, rebase lên main mới nhất

---

## 🤖 AUTOMATION

### Husky pre-commit hook (đã setup sẵn)
Trước mỗi commit, chạy tự động:
1. `lint-staged` — lint + format staged files
2. `typecheck` — TypeScript check
3. `test` — Run affected tests

Nếu fail → commit bị reject. **KHÔNG dùng `--no-verify` để bypass.**

### Commitlint
Validate commit message format. Nếu sai format → reject.

### Setup commands (chỉ chạy 1 lần)
```bash
pnpm install -D husky lint-staged @commitlint/cli @commitlint/config-conventional
npx husky init
echo "npx commitlint --edit \$1" > .husky/commit-msg
echo "pnpm lint-staged && pnpm typecheck" > .husky/pre-commit
```

---

## 📋 CHECKLIST TRƯỚC KHI COMMIT

Mỗi lần commit, run mental check:

- [ ] Commit message theo format `<type>(<scope>): <subject> (<task-id>)`
- [ ] Subject ngắn gọn, < 72 ký tự, present tense
- [ ] Body giải thích "tại sao" (nếu có changes phức tạp)
- [ ] Reference đúng task ID
- [ ] Commit chỉ chứa changes liên quan đến 1 task
- [ ] Code đã pass typecheck + lint + tests
- [ ] Đã review diff lại (`git diff --staged`)
- [ ] Không có secrets / API keys
- [ ] Không có `console.log` debug
- [ ] Không có `.only` trong tests (Vitest sẽ skip others)

---

## 🎓 LEARNING REFERENCES

- [Conventional Commits Spec](https://www.conventionalcommits.org/)
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
- [Why Atomic Commits Matter](https://www.aleksandrhovhannisyan.com/blog/atomic-git-commits/)

---

**Last updated:** 2026-06-18
**Version:** 1.0
