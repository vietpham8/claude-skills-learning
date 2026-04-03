# Lộ trình học Claude Code Skills

## Week 1 — Foundation (Hiểu cơ bản)

### Ngày 1-2: Ecosystem Overview
- [ ] Clone `hesreallyhim/awesome-claude-code`
- [ ] Đọc README, browse categories
- [ ] Identify 5 skills/hooks phù hợp nhất với workflow của bạn

### Ngày 3-4: Skills Anatomy
- [ ] Đọc `travisvn/awesome-claude-skills` — hiểu structure của một skill
- [ ] Xem YAML frontmatter: name, description, allowed-tools, model
- [ ] Đọc 3-5 skill examples từ `alirezarezvani/claude-skills`

### Ngày 5-7: First CLAUDE.md
- [ ] Cải thiện CLAUDE.md cho project bạn dùng nhiều nhất
- [ ] Apply anti-patterns checklist (xem README)
- [ ] Test với Claude Code — xem context có tốt hơn không

---

## Week 2 — Skills & Hooks

### Ngày 8-10: Build Your First Skill
- [ ] Dùng template trong `skills/template/SKILL.md`
- [ ] Tạo `seafood-doc` skill (đã có draft trong repo này)
- [ ] Test với 3-5 file thực tế

### Ngày 11-12: Hooks System
- [ ] Đọc `shanraisshan/claude-code-best-practice` hooks section
- [ ] Xem 31 hooks examples trong `claude-code-ultimate-guide`
- [ ] Tạo 1 hook đơn giản: notification khi task done

### Ngày 13-14: Advanced Patterns
- [ ] Progressive disclosure architecture
- [ ] Skill vs Command vs Agent decision matrix
- [ ] Setup hooks trong `.claude/settings.json`

---

## Week 3 — Agents & Integration

### Ngày 15-17: Agents
- [ ] Đọc 9 agent personas trong `claude-code-ultimate-guide`
- [ ] Tạo `seafood-consultant` agent
- [ ] Test với real queries về trade data

### Ngày 18-19: Productivity Hacks
- [ ] Apply 10 tips từ `ykdojo/claude-code-tips`
- [ ] Custom status line script
- [ ] Voice input nếu phù hợp

### Ngày 20-21: Apply to Your Projects
- [ ] Integrate skills với `Xu ly file custom`
- [ ] Hook cho `app order manager`
- [ ] Agent cho `SaaS import/export` data analysis

---

## Key Decisions — Skills vs Subagents vs Hooks

| Tình huống | Dùng gì |
|-----------|---------|
| Capability portable across Claude instances | Skill |
| Self-contained task với independent workflow | Subagent |
| Tự động chạy trước/sau tool call | Hook |
| Quick slash command | Slash command |
| Phức tạp, multi-step, cần judgment | Agent |

---

## Áp dụng vào Seafood Workflow của bạn

### Skills cần build:
1. `seafood-doc` — Extract từ invoice/packing list
2. `excel-report` — Tạo báo cáo từ Excel files
3. `company-lookup` — Tìm kiếm trong 344MB company DB
4. `trade-analyze` — Phân tích 74,819 transactions

### Hooks hữu ích:
1. Pre-commit: Kiểm tra không commit file sensitive (.env, DB)
2. Post-task: Gửi Telegram notification khi xong
3. Pre-edit: Backup file quan trọng trước khi edit

### Agents cần tạo:
1. `sourcing-consultant` — Tư vấn sourcing thủy sản
2. `doc-processor` — Xử lý batch documents
3. `trade-analyst` — Phân tích market trends
