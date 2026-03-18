# Mimir DA SQL

Hệ thống Data Analyst AI-powered cho MoMo, sử dụng Claude (LLM) để phân tích dữ liệu kinh doanh trực tiếp trên BigQuery thông qua Mimir API.

## Tổng quan

Mimir DA SQL gồm hai module chính:

1. **Mimir DA** — Claude Code hoạt động như Data Analyst, nhận câu hỏi kinh doanh bằng tiếng Việt từ C-level executives, phân tách thành nhiều SQL queries trên 65+ domain BigQuery, tổng hợp kết quả thành báo cáo.

2. **Caro Game** — Thí nghiệm độc lập (Next.js) để kiểm thử khả năng sinh code frontend của Claude. Không phải core feature.

## Kiến trúc tổng quan

```mermaid
graph TB
    User["C-level / Department Head"]
    Claude["Claude Code CLI"]
    KB["Knowledge Base<br/>(lt-memory/)"]
    Mimir["Mimir API"]
    BQ["BigQuery<br/>(65+ domains)"]
    Eval["Evaluation System<br/>(IFAB 62 câu)"]
    Pipeline["Data Pipeline<br/>(fetch → convert)"]

    User -->|"Câu hỏi kinh doanh<br/>(tiếng Việt)"| Claude
    Claude -->|"Đọc schema,<br/>gotchas, patterns"| KB
    Claude -->|"Gửi SQL"| BQ
    Claude -->|"Cross-validate"| Mimir
    Mimir --> BQ
    Pipeline -->|"Cập nhật metadata"| KB
    Eval -->|"Đánh giá accuracy"| Claude
    Claude -->|"Báo cáo +<br/>Dashboard HTML"| User
```

## Ai sử dụng?

**C-level executives và department heads** tại MoMo. Họ đặt câu hỏi kinh doanh mở như:

> "Tình hình làm ăn năm 2025 so với 2024 thế nào?"
> "Moni đang phát triển hay đi xuống?"
> "So sánh các mảng kinh doanh Q4/2025?"

DA sẽ tự động phân tách câu hỏi thành nhiều SQL queries cụ thể, truy vấn đúng domain, và tổng hợp kết quả.

## Cấu trúc thư mục

```
mimir-da-sql/
├── .claude/                    # Claude Code configuration
│   ├── agents/                 # Agent definitions (da-sql-analyst, ceo, cfo, cmo...)
│   ├── commands/               # Slash commands (dis-mimir, init-role)
│   ├── hooks/                  # Session hooks (team workflow injection)
│   └── settings.json           # Hook configuration
├── scripts/                    # Data pipeline
│   ├── fetch_domains.py        # Fetch metadata từ Mimir API
│   └── json_to_md.py           # Convert JSON → Markdown
├── lt-memory/                  # Knowledge Base
│   ├── domains/                # Schema + metadata cho 65+ domains
│   ├── knowledge/              # Business knowledge (gotchas, patterns)
│   ├── patterns/               # SQL patterns đã kiểm chứng
│   ├── errors/                 # Lỗi đã gặp và cách xử lý
│   └── _raw_api/               # Raw JSON từ Mimir API
├── data/
│   ├── eval_sets/              # Bộ đánh giá (IFAB 62 câu, Mimir test set)
│   ├── output/                 # Kết quả phân tích (dashboards, reports)
│   ├── domain-review-*/        # Domain review worksheets
│   └── knowledge-extracted/    # Knowledge trích xuất từ xlsx
├── docs/
│   ├── ref/                    # Tài liệu tham khảo (API, patterns, playbook)
│   ├── prompts/                # Role prompts (DA, PO, Dis-Mimir)
│   ├── research/               # Kết quả nghiên cứu và dashboard HTML
│   ├── tmux/                   # Multi-agent team configs
│   ├── setup.md                # Hướng dẫn cài đặt
│   ├── architecture.md         # Kiến trúc chi tiết
│   └── caro-game.md            # Hướng dẫn Caro Game
├── experiments/
│   ├── caro-game/              # Next.js Caro Game experiment
│   └── mimir-domains/          # Domain JSON cache (legacy)
├── evaluation-executor.skill   # Skill package cho DA Evaluator
└── .gitignore
```

## Quick Start

### Yêu cầu

- Python 3.x (chỉ dùng standard library, không cần pip install)
- Claude Code CLI
- BigQuery access (project: `momovn-bu-fi-shared`)
- Repository [shared-claude-config](https://github.com/hungson175/shared-claude-config) (sibling directory)

### Bắt đầu nhanh

```bash
# 1. Clone cả hai repos cạnh nhau
git clone https://github.com/hungson175/mimir-da-sql.git
git clone https://github.com/hungson175/shared-claude-config.git

# 2. Cập nhật domain metadata (nếu cần)
cd mimir-da-sql
python3 scripts/fetch_domains.py

# 3. Khởi động Claude Code trong thư mục dự án
claude
```

Xem [docs/setup.md](docs/setup.md) để biết hướng dẫn cài đặt chi tiết.

## Tài liệu

| Tài liệu | Mô tả |
|-----------|--------|
| [docs/setup.md](docs/setup.md) | Hướng dẫn cài đặt và cấu hình |
| [docs/architecture.md](docs/architecture.md) | Kiến trúc hệ thống chi tiết |
| [docs/caro-game.md](docs/caro-game.md) | Hướng dẫn Caro Game experiment |
| [docs/ref/mimir-api.md](docs/ref/mimir-api.md) | Tài liệu Mimir API |
| [docs/ref/decomposition-playbook.md](docs/ref/decomposition-playbook.md) | Playbook phân tách câu hỏi |

## Dependency

Dự án phụ thuộc vào repository [shared-claude-config](https://github.com/hungson175/shared-claude-config) để cung cấp các skills và configurations cho Claude Code. Xem [docs/setup.md](docs/setup.md) để biết cách tích hợp.
