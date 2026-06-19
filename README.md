# 🎯 Cursor Skill Pack — Vibe Coding Academy

> **Cho Founder:** Đây là bộ "skill cards" cho Cursor AI (hoặc bất kỳ AI coding tool nào như Claude Code, Aider, Continue.dev). Setup 1 lần, dùng cả vòng đời project.

---

## 📁 FILES TRONG BỘ NÀY

| File | Mục đích | Ai đọc | Khi nào |
|------|----------|--------|---------|
| `.cursorrules` | Skill chính — rules tổng quát | Cursor | TRƯỚC mọi task |
| `CONTEXT.md` | Tóm tắt project trong 5 phút | Cursor | Khi bắt đầu phiên mới |
| `TASKS.md` | Task tracking, status, priority | Cả 2 | Hàng ngày |
| `COMMIT_CONVENTION.md` | Format commit message | Cursor | Mỗi lần commit |
| `AI_WORKFLOW.md` | Playbook chi tiết 7-step workflow | Cursor | Khi cần refresh process |
| `BEST_PRACTICES.md` | Insights & tips từ experience | Founder | Đọc 1 lần để hiểu philosophy |
| `README.md` | File này — hướng dẫn setup | Founder | Bây giờ |

---

## 🚀 SETUP TRONG 10 PHÚT

### Bước 1: Setup project Cursor

```bash
# Tại root của project (vibe-coding-academy/)
mkdir -p docs/skill
```

### Bước 2: Copy files vào đúng vị trí

```bash
# .cursorrules phải nằm ở ROOT của project (Cursor sẽ tự đọc)
cp .cursorrules ./

# Các skill files vào docs/skill/
cp CONTEXT.md TASKS.md COMMIT_CONVENTION.md AI_WORKFLOW.md BEST_PRACTICES.md docs/skill/
```

Final structure:
```
vibe-coding-academy/
├── .cursorrules               ← ROOT — Cursor auto-loads
├── docs/
│   ├── 01-brd.md
│   ├── ... (13 docs gốc)
│   └── skill/
│       ├── CONTEXT.md
│       ├── TASKS.md
│       ├── COMMIT_CONVENTION.md
│       ├── AI_WORKFLOW.md
│       └── BEST_PRACTICES.md
└── README.md
```

### Bước 3: Cấu hình Cursor

Mở Cursor → Settings → Rules → Make sure "Use `.cursorrules`" is ENABLED.

(Cursor sẽ tự động đọc `.cursorrules` ở root.)

### Bước 4: Đầu mỗi phiên Cursor — Prime context

Khi mở Cursor lần đầu hoặc bắt đầu phiên mới, gõ vào chat:

```
Đọc file .cursorrules + docs/skill/CONTEXT.md + docs/skill/TASKS.md.
Sau đó tell me: hiện tại đang ở sprint nào, task nào nên làm tiếp theo?
```

Cursor sẽ:
1. Đọc toàn bộ context
2. Báo lại bạn đang ở đâu
3. Đề xuất task tiếp theo

### Bước 5: Giao task

```
Pick TASK-001 và làm theo workflow trong AI_WORKFLOW.md.
```

Cursor sẽ:
1. Đọc task chi tiết
2. Lập plan
3. Hỏi confirm (nếu cần)
4. Code
5. Test
6. Commit
7. Report cho bạn

---

## 🔄 DAILY WORKFLOW (Founder Side)

### Mỗi sáng (5 phút)
1. Mở `TASKS.md`
2. Update priority nếu cần
3. Pick task cần làm hôm nay
4. Mở Cursor, giao task: "Làm TASK-XXX"

### Mỗi khi Cursor report done (10 phút)
1. Đọc report
2. Check commit (review diff trên GitHub)
3. Test locally hoặc trên Vercel preview
4. ✅ Approve → merge | ❌ Request changes

### Mỗi cuối ngày (5 phút)
1. Review TASKS.md
2. Update progress
3. Plan task ngày mai

### Mỗi tuần (30 phút)
1. Sprint review (xem hoàn thành gì)
2. Update TASKS.md với new tasks
3. Review tech debt, bugs đã accumulate
4. Decide: tackle debt week này, hay tiếp tục feature?

---

## 🎯 PRO TIPS CHO FOUNDER

### Tip 1: KHÔNG để Cursor "freestyle"
❌ Đừng nói: "Build me a login page"
✅ Nói: "Làm TASK-006 theo spec trong TASKS.md"

→ Specific = predictable output

### Tip 2: Review commit, không phải code line-by-line
- Mở GitHub PR
- Đọc commit message + description
- Đọc diff (focus vào: logic, security, edge cases)
- 80% trust Cursor, 20% review

### Tip 3: Push back khi Cursor sai
Nếu Cursor làm sai:
```
Wait, cách bạn làm có vấn đề:
1. [Vấn đề 1]
2. [Vấn đề 2]

Cách đúng nên là:
[Approach đúng]

Làm lại và commit replacement.
```

Cursor sẽ học (trong phiên này) và adjust.

### Tip 4: Update CONTEXT.md khi project evolve
Mỗi 2-4 tuần, đọc lại CONTEXT.md, update:
- Tech stack có thay đổi không?
- Priorities có shift không?
- Có lesson learned nào không?

### Tip 5: Bonus — Custom Cursor Commands

Cursor support shortcuts. Tạo `cursor-commands.md`:

```markdown
## Common Commands

### /context
Re-read .cursorrules + CONTEXT.md + TASKS.md.
Tell me current state.

### /next
Pick next task from TASKS.md (highest priority, status Ready).
Follow AI_WORKFLOW.md.

### /review-pr
Review the open PR. Check:
- Commit message follows COMMIT_CONVENTION.md
- Code follows .cursorrules
- Tests included
- Security concerns

### /debug
Help me debug this. Walk through your reasoning step by step
before suggesting a fix.

### /explain
Explain this code in plain Vietnamese as if teaching to junior dev.
```

Khi dùng, gõ trong chat: `/context` hoặc `/next` — Cursor sẽ thực thi command.

---

## ⚠️ COMMON PITFALLS — TRÁNH

### Pitfall 1: Để task description quá mơ hồ
❌ "Build payment system"
✅ "Build TASK-030 (Stripe integration) theo spec trong TASKS.md"

### Pitfall 2: Không update TASKS.md
Sau mỗi task, PHẢI update TASKS.md (Cursor có thể tự làm, nhưng bạn check).
Nếu không, mất tracking nhanh.

### Pitfall 3: Bypass commit convention
Đừng commit thẳng vào main mà không qua format. Để rules.
Nếu bạn break rules, Cursor sẽ học theo và break theo.

### Pitfall 4: Đọc code thay vì review architecture
Đừng focus quá vào syntax. Focus vào:
- Logic có đúng không?
- Security có ổn không?
- Performance có vấn đề không?
- Có over-engineer không?

### Pitfall 5: Không refactor khi cần
Khi codebase grow, refactor là cần thiết. Tạo task refactor explicit:
```
TASK-100: Refactor auth module
- Files > 300 lines split into smaller
- Extract repeated patterns
```

---

## 🎓 KHI NÀO CẦN UPDATE FILES NÀY?

| File | Update khi |
|------|-----------|
| `.cursorrules` | Discover new rule cần enforce, tech stack thay đổi |
| `CONTEXT.md` | Pivot business model, change target user, major tech change |
| `TASKS.md` | DAILY — add/update tasks |
| `COMMIT_CONVENTION.md` | Hiếm khi — only nếu adopt new convention |
| `AI_WORKFLOW.md` | Khi tìm thấy pattern works better |
| `BEST_PRACTICES.md` | Khi học được lesson lớn |

---

## 🆘 TROUBLESHOOTING

### "Cursor cứ generate code không theo style của tôi"
→ `.cursorrules` không được đọc. Check:
1. File ở root project chưa?
2. Cursor Settings → Rules enabled chưa?
3. Try: copy `.cursorrules` content vào chat prompt directly

### "Cursor không biết tổng quan project"
→ Prime context đầu phiên:
```
Đọc và summarize:
1. .cursorrules
2. docs/skill/CONTEXT.md
3. docs/skill/TASKS.md

Confirm bạn hiểu trước khi tôi giao task.
```

### "Cursor commit messy"
→ Force convention:
```
Trước khi commit, đọc lại COMMIT_CONVENTION.md.
Nếu message không match format → reject, viết lại.
```

### "Cursor sửa quá nhiều file"
→ Set scope:
```
CHỈ touch những files cần thiết cho TASK-XXX.
Nếu muốn touch file khác, hỏi tôi trước.
```

---

## 🚀 NEXT LEVEL: SCALING UP

Khi bạn lên team (Y2+), expand skill pack:

### Multi-AI workflow
- `.cursorrules` cho Cursor
- `.aider.conf.yml` cho Aider
- `claude.md` cho Claude Code
- Same context, different AI tools

### Per-developer rules
```
.cursorrules                    # Team rules
.cursor/personal-rules.md       # Personal preferences (gitignored)
```

### CI integration
- Lint commit messages: `commitlint`
- Block bad PRs: `dangerJS`
- Auto-label PRs: based on task ID

---

## 📚 RESOURCES

### Official docs
- [Cursor Docs](https://docs.cursor.com/)
- [Cursor Rules guide](https://docs.cursor.com/context/rules-for-ai)

### Best practices articles
- [How I Use AI to Ship Faster](https://every.to/p/dont-build-mediocre-software)
- [Cursor for Solo Founders](https://twitter.com/_jasonzhou)

### Communities
- [r/cursor](https://reddit.com/r/cursor)
- [Cursor Discord](https://discord.gg/cursor)

---

## ✨ KẾT LUẬN

Bộ skill pack này là **vũ khí bí mật** của solo founder:

- 🤖 AI làm 80% code
- 🧠 Bạn focus product + business
- 📋 System đảm bảo quality
- 📈 Codebase maintain được lâu dài

**Quan trọng nhất:** Đừng tin AI 100%. Luôn review.

**Nhưng cũng đừng micromanage.** Trust the process.

🚀 Now go build!

---

**Created by:** Founder + AI assistant
**Last updated:** 2026-06-18
**License:** Free to use, fork, adapt
