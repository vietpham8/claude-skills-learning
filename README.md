# Claude Code Skills — Learning Journey

> Tài nguyên học tập về Claude Code Skills, Hooks, Agents và Best Practices.
> Được tổng hợp bởi Alan Pham (Việt Pham) — Seafood Industry Tech Consultant

---

## Mục tiêu

- Hiểu sâu về **Claude Code Skills** và cách tạo custom skills
- Áp dụng **Hooks system** để tự động hóa workflow
- Xây dựng **Agents** cho seafood industry workflows
- Tối ưu **CLAUDE.md** cho từng project

---

## Cấu trúc repo

```
claude-skills-learning/
├── README.md                    # File này
├── resources/                   # Tài nguyên từ cộng đồng
│   ├── top-repos.md             # Danh sách repos chất lượng cao
│   └── learning-path.md         # Lộ trình học tập
├── skills/                      # Skills tự tạo
│   ├── seafood-doc-processor/   # Xử lý tài liệu xuất khẩu thủy sản
│   ├── excel-to-report/         # Chuyển Excel thành báo cáo
│   └── template/                # Template tạo skill mới
├── hooks/                       # Hooks examples
│   ├── pre-commit-check.sh      # Hook kiểm tra trước commit
│   └── notification.sh          # Hook thông báo Telegram
├── agents/                      # Agent configurations
│   ├── seafood-consultant.md    # Agent tư vấn thủy sản
│   └── document-processor.md   # Agent xử lý tài liệu
├── claude-md-examples/          # CLAUDE.md mẫu
│   ├── flask-project.md         # Template cho Flask projects
│   ├── seafood-project.md       # Template cho seafood projects
│   └── saas-project.md          # Template cho SaaS platforms
└── notes/                       # Ghi chú học tập
    ├── week-1.md
    ├── week-2.md
    └── week-3.md
```

---

## Top GitHub Repos cần khám phá

| Priority | Repo | Mục đích |
|----------|------|----------|
| ⭐⭐⭐⭐⭐ | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Comprehensive index — bắt đầu từ đây |
| ⭐⭐⭐⭐⭐ | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | Advanced patterns, hooks system |
| ⭐⭐⭐⭐⭐ | [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | 225 templates, 271 quiz questions |
| ⭐⭐⭐⭐ | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 220+ skills, business personas |
| ⭐⭐⭐⭐ | [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | 45 practical tips |
| ⭐⭐⭐ | [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) | Claude Code internals |
| ⭐⭐⭐ | [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | Skills architecture |

---

## Lộ trình học tập (3 tuần)

### Week 1 — Foundation
- [ ] Đọc `resources/top-repos.md`
- [ ] Clone `hesreallyhim/awesome-claude-code`
- [ ] Đọc beginners section của `claude-code-ultimate-guide`
- [ ] Tạo CLAUDE.md đầu tiên cho một project thực tế

### Week 2 — Skills Development
- [ ] Study `shanraisshan/claude-code-best-practice`
- [ ] Explore `alirezarezvani/claude-skills` (220+ skills)
- [ ] Tạo skill đầu tiên: `seafood-doc-processor`
- [ ] Setup hooks system

### Week 3 — Practical Implementation
- [ ] Apply tips từ `ykdojo/claude-code-tips`
- [ ] Build custom agent cho seafood workflow
- [ ] Integrate với existing projects (Xu ly file custom, app order manager)
- [ ] Document lessons learned

---

## Anti-patterns cần tránh

```
❌ @-file docs (embeds entire file every run — tốn context)
✅ "For complex usage, see path/to/docs.md"

❌ "Never use --foo-bar flag" (không giải thích lý do)
✅ "Never use --foo-bar; prefer --baz instead — vì X"

❌ Viết manual toàn diện
✅ Document những gì Claude hay làm sai
```

---

## Kế hoạch áp dụng vào dự án của bạn

### Seafood Ecosystem
- **Xu ly file custom** (344MB) → Skill tìm kiếm nhanh công ty
- **SaaS import/export** ($1.36B data) → Agent phân tích trade data
- **app order manager** → Hook tự động cập nhật status
- **Seafood_ai** → Agent tích hợp LLaMA 3

### Document Automation
- Packing list → Excel → Report (skill pipeline)
- Health certificate OCR → Database entry
- Multi-language product specs (5 languages)

---

*Last updated: April 2026 | Alan Pham (vietpham8@outlook.com)*
