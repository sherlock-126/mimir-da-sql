# Mimir DA SQL

Hệ thống Data Analyst (DA) thông minh, tự cải thiện, viết SQL trực tiếp trên các domain dữ liệu của MoMo thông qua Mimir.

## Tổng Quan

Mimir DA SQL là một skill AI-powered giúp phân tích dữ liệu kinh doanh cho lãnh đạo cấp cao (C-level) và trưởng bộ phận tại MoMo. Hệ thống nhận câu hỏi kinh doanh dạng tự nhiên, phân tách thành các SQL query cụ thể, và tổng hợp kết quả thành báo cáo dễ hiểu.

**Ví dụ câu hỏi người dùng đặt:**
> "Tình hình làm ăn năm 2025 so với 2024 như thế nào?"
> "Moni đang phát triển hay đi xuống?"
> "So sánh các mảng kinh doanh Q4/2025?"

## Các Module

| Module | Mô tả | Công nghệ |
|--------|--------|-----------|
| **Mimir DA SQL** | Core — phân tích dữ liệu, viết SQL, tổng hợp báo cáo | Python, BigQuery, Mimir API |
| **Caro Game** | Thí nghiệm — game Caro (Gomoku) độc lập | Next.js 14, React 18, TypeScript, Tailwind CSS |

> **Lưu ý:** Caro Game là dự án thí nghiệm (experiment), không phải tính năng chính của hệ thống.

## Kiến Trúc Tổng Quan

```mermaid
graph TB
    User["👤 Lãnh đạo / Trưởng bộ phận"]
    Claude["🤖 Claude AI (LLM)"]
    Skills["📦 Skills<br/>(shared-claude-config)"]
    DA["📊 DA Skill<br/>(Mimir DA SQL)"]
    LTM["🧠 Long-term Memory<br/>(lt-memory/)"]
    Mimir["🔌 Mimir API"]
    BQ["🗄️ BigQuery<br/>(65 domains)"]
    Output["📋 Báo cáo & Dashboard"]

    User -->|"Câu hỏi kinh doanh"| Claude
    Claude -->|"Sử dụng"| Skills
    Claude -->|"Kích hoạt"| DA
    DA -->|"Tra cứu schema & gotchas"| LTM
    DA -->|"Gửi SQL query"| Mimir
    Mimir -->|"Thực thi"| BQ
    BQ -->|"Kết quả"| Mimir
    Mimir -->|"Data"| DA
    DA -->|"Tổng hợp"| Output
    DA -->|"Ghi nhận bài học"| LTM
    Output -->|"Trình bày"| User
```

## Cấu Trúc Thư Mục

```
mimir-da-sql/
├── .claude/                    # Cấu hình Claude IDE
│   ├── hooks/                  # Session hooks (inject team workflow)
│   ├── commands/               # CLI command definitions
│   └── settings.json           # Hook configuration
├── scripts/                    # Python scripts tiện ích
│   ├── fetch_domains.py        # Fetch metadata domain từ Mimir API
│   └── json_to_md.py           # Chuyển JSON schema → Markdown
├── lt-memory/                  # Knowledge base (bộ nhớ dài hạn)
│   ├── domains/                # 65 file schema domain (auto-generated)
│   ├── knowledge/              # Kiến thức domain do người viết
│   ├── patterns/               # SQL pattern tái sử dụng
│   ├── errors/                 # Lỗi đã gặp & cách xử lý
│   └── meta/                   # Metadata & hành vi Mimir
├── data/                       # Dữ liệu thô & output
│   ├── eval_sets/              # Bộ đánh giá (evaluation datasets)
│   └── output/                 # Báo cáo & dashboard đã tạo
├── docs/                       # Tài liệu dự án
│   ├── mimir/distill/          # Nghiên cứu & kiểm tra Mimir
│   ├── tmux/                   # Team workflow (distill-team, momo-board)
│   └── ...                     # Notes, prompts, research, reviews
├── experiments/                # Dự án thí nghiệm
│   └── caro-game/              # Game Caro (Next.js)
├── evaluation-executor.skill   # Skill đánh giá Claude DA vs Mimir (IFAB)
└── CLAUDE.md                   # Cấu hình Claude Code (auto-generated)
```

## Bắt Đầu Nhanh

### Yêu Cầu
- Python 3.x
- Node.js 18+ (chỉ cho Caro Game)
- Quyền truy cập BigQuery (cho Mimir DA SQL)
- Repository [shared-claude-config](https://github.com/hungson175/shared-claude-config)

### Cài Đặt

```bash
# Clone repository
git clone <repo-url> mimir-da-sql
cd mimir-da-sql

# Clone shared-claude-config (cung cấp skills)
git clone https://github.com/hungson175/shared-claude-config ../shared-claude-config
```

Xem hướng dẫn chi tiết:
- [Hướng dẫn cài đặt](docs/huong-dan-cai-dat.md)
- [Tích hợp shared-claude-config](docs/tich-hop-shared-config.md)

## Tài Liệu Chi Tiết

| Tài liệu | Nội dung |
|-----------|----------|
| [Kiến trúc dự án](docs/kien-truc-du-an.md) | Mô tả kiến trúc tổng thể, từng component, sơ đồ Mermaid |
| [Hướng dẫn cài đặt](docs/huong-dan-cai-dat.md) | Cài đặt môi trường Python, Node.js, BigQuery |
| [Hướng dẫn sử dụng](docs/huong-dan-su-dung.md) | Cách sử dụng Mimir DA SQL và chơi Caro Game |
| [Tích hợp shared-claude-config](docs/tich-hop-shared-config.md) | Cài đặt và sử dụng skills từ shared-claude-config |

## Phụ Thuộc Bên Ngoài

- **[shared-claude-config](https://github.com/hungson175/shared-claude-config)**: Cung cấp skills (tools/scripts) cho Claude IDE
- **Mimir API**: `https://s.mservice.io/mimir-server-to-server/v1/domain/metadata`
- **Google BigQuery**: Lưu trữ 65 domain dữ liệu kinh doanh MoMo
