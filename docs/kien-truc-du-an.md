# Kiến Trúc Dự Án

Tài liệu mô tả kiến trúc tổng thể của dự án Mimir DA SQL, từng component, và luồng xử lý chính.

## Tổng Quan Kiến Trúc

Mimir DA SQL là hệ thống phân tích dữ liệu AI-powered, sử dụng Claude (LLM) làm Data Analyst. Hệ thống nhận câu hỏi kinh doanh từ lãnh đạo, phân tách thành SQL queries, thực thi qua Mimir API trên BigQuery, và tổng hợp kết quả thành báo cáo.

```mermaid
graph TB
    subgraph "Người Dùng"
        User["👤 Lãnh đạo C-level"]
    end

    subgraph "Claude AI Layer"
        Claude["🤖 Claude Code CLI"]
        Hook["⚙️ SessionStart Hook"]
        TeamWF["📋 Team Workflow"]
        Skills["📦 Skills (shared-claude-config)"]
    end

    subgraph "DA Skill Core"
        DA["📊 Mimir DA SQL Skill"]
        Decompose["🔀 Phân tách câu hỏi"]
        SQLGen["✍️ Sinh SQL Query"]
        Synth["📝 Tổng hợp kết quả"]
    end

    subgraph "Knowledge Base (lt-memory/)"
        Domains["📁 domains/ (65 schemas)"]
        Knowledge["📖 knowledge/ (gotchas)"]
        Patterns["🔄 patterns/ (SQL mẫu)"]
        Errors["⚠️ errors/ (lỗi đã gặp)"]
        Meta["📊 meta/ (metadata)"]
    end

    subgraph "Data Layer"
        Mimir["🔌 Mimir API"]
        BQ["🗄️ BigQuery (65 domains)"]
    end

    subgraph "Output"
        Report["📋 Báo cáo Markdown"]
        Dashboard["📊 Dashboard"]
    end

    User -->|"Câu hỏi tự nhiên"| Claude
    Claude --> Hook
    Hook -->|"Inject"| TeamWF
    Claude --> Skills
    Claude --> DA

    DA --> Decompose
    Decompose --> SQLGen
    SQLGen -->|"Tra cứu"| Domains
    SQLGen -->|"Tra cứu"| Knowledge
    SQLGen -->|"Tham khảo"| Patterns
    SQLGen -->|"Tránh lỗi"| Errors
    SQLGen -->|"Gửi query"| Mimir
    Mimir --> BQ
    BQ --> Mimir
    Mimir --> Synth
    Synth --> Report
    Synth --> Dashboard
    DA -->|"Ghi bài học mới"| Knowledge
```

## Các Component Chính

### 1. Claude Code CLI & Hooks

**Vai trò:** Điểm vào chính của hệ thống, nơi người dùng tương tác.

**Thành phần:**
- `.claude/settings.json` — Cấu hình hook và quyền
- `.claude/hooks/session_start_team_docs.py` — Hook chạy khi bắt đầu phiên làm việc
- `.claude/commands/` — Các lệnh CLI tùy chỉnh (dis-mimir, init-role)

**Cách hoạt động:**
1. Khi Claude Code khởi động, hook `session_start_team_docs.py` được kích hoạt
2. Hook phát hiện tmux session name và role (`@role_name`)
3. Inject workflow và prompt tương ứng vào ngữ cảnh phiên

**Team được hỗ trợ:**

| Team | Roles | Mục đích |
|------|-------|----------|
| distill-team | PO, DA | Nghiên cứu & kiểm tra chất lượng Mimir |
| momo-board | CEO, CMO, CFO, PRESIDENT | Thảo luận chiến lược kinh doanh |

### 2. DA Skill (Mimir DA SQL)

**Vai trò:** Core — phân tích dữ liệu và viết SQL.

**Luồng xử lý câu hỏi:**

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant C as Claude AI
    participant LT as lt-memory
    participant M as Mimir API
    participant BQ as BigQuery

    U->>C: "So sánh doanh thu Q4/2025 với Q4/2024"
    C->>C: Phân tách thành sub-questions
    C->>LT: Tra cứu domain schema (domains/)
    LT-->>C: Schema & column descriptions
    C->>LT: Tra cứu gotchas (knowledge/)
    LT-->>C: Lưu ý đặc biệt (VD: DISBURSED vs CREATED_DATE)
    C->>LT: Tham khảo SQL patterns (patterns/)
    LT-->>C: Mẫu query tương tự

    loop Cho mỗi sub-question
        C->>M: SQL Query
        M->>BQ: Thực thi SQL
        BQ-->>M: Kết quả
        M-->>C: Data
    end

    C->>C: Tổng hợp & phân tích
    C->>LT: Ghi nhận bài học mới (nếu có)
    C-->>U: Báo cáo tổng hợp (Markdown/Dashboard)
```

### 3. Knowledge Base (lt-memory/)

**Vai trò:** Bộ nhớ dài hạn — lưu trữ kiến thức domain, patterns, và bài học.

**Cấu trúc:**

| Thư mục | Nội dung | Cách cập nhật |
|---------|----------|---------------|
| `domains/` | 65 file schema domain (table, columns, types) | Auto-generated bởi `json_to_md.py` |
| `knowledge/` | Kiến thức domain do người viết (gotchas, business logic) | Thủ công — không bao giờ bị ghi đè tự động |
| `patterns/` | SQL query patterns tái sử dụng | Thủ công |
| `errors/` | Lỗi đã gặp, BigQuery access map | Thủ công |
| `meta/` | Test queries, trust level từng domain | Thủ công |
| `_raw_api/` | Raw JSON từ Mimir API | Auto-generated bởi `fetch_domains.py` |

**Ví dụ knowledge file (`knowledge/paylater.md`):**
- Gotcha: `result_code` có phân bổ 40/40/20
- Lưu ý: Phân biệt DISBURSED date vs CREATED_DATE
- Business context: CreditTech Paylater product specifics

### 4. Scripts (Data Pipeline)

**Vai trò:** Công cụ cập nhật và duy trì knowledge base.

```mermaid
graph LR
    API["Mimir API"] -->|"HTTP GET"| Fetch["fetch_domains.py"]
    Fetch -->|"JSON files"| Raw["lt-memory/_raw_api/"]
    Raw -->|"Đọc JSON"| Convert["json_to_md.py"]
    Convert -->|"Markdown files"| Domains["lt-memory/domains/"]

    style API fill:#e1f5fe
    style Domains fill:#e8f5e9
```

**`scripts/fetch_domains.py`:**
- Đọc danh sách domain từ `_domains_list.json`
- Gọi Mimir API lấy metadata
- Lưu raw JSON vào `lt-memory/_raw_api/`
- Rate limiting: 0.5s giữa các request
- CLI options: `--only-new`, `--domain-id UUID`, `--dry-run`

**`scripts/json_to_md.py`:**
- Đọc JSON từ `_raw_api/`
- Xử lý 5 format schema khác nhau (A–E)
- Xuất Markdown vào `lt-memory/domains/`
- Parse: table names, descriptions, column types, nested structures

### 5. Evaluation System

**Vai trò:** Đánh giá chất lượng Claude DA so với Mimir.

**File:** `evaluation-executor.skill` (ZIP archive)

**Nội dung:**
- Framework IFAB với 62 câu hỏi đánh giá
- Scripts: `csv_append.py`, `validate_golden.py`, `generate_report.py`
- Tiêu chí: scoring rules, reversal rules, weighting
- So sánh: Claude DA vs Mimir cho từng câu hỏi

### 6. Caro Game (Experiment)

**Vai trò:** Dự án thí nghiệm — game Caro (Gomoku) độc lập.

> **Lưu ý:** Đây KHÔNG phải tính năng chính. Caro Game là thí nghiệm độc lập, không liên quan đến chức năng phân tích dữ liệu.

**Công nghệ:** Next.js 14 + React 18 + TypeScript + Tailwind CSS

**Cấu trúc:**
```
experiments/caro-game/
├── src/
│   ├── app/
│   │   ├── layout.tsx      # Root layout
│   │   ├── page.tsx         # Home page → render CaroGame
│   │   └── globals.css      # Tailwind imports
│   └── components/
│       └── CaroGame.tsx     # Game logic: board, turns, win detection
├── package.json             # Dependencies
├── next.config.js           # Next.js config
└── tailwind.config.ts       # Tailwind theming
```

## Tích Hợp Shared-Claude-Config

Dự án phụ thuộc vào repository [shared-claude-config](https://github.com/hungson175/shared-claude-config) để cung cấp skills cho Claude Code.

```mermaid
graph LR
    subgraph "mimir-da-sql"
        Claude["Claude Code"]
        DA["DA Skill"]
    end

    subgraph "shared-claude-config"
        Skills["Skills & Tools"]
        Scripts["Shared Scripts"]
    end

    Claude -->|"Load skills"| Skills
    DA -->|"Sử dụng"| Scripts
```

Xem chi tiết tại [Tích hợp shared-claude-config](tich-hop-shared-config.md).

## Luồng Dữ Liệu Tổng Thể

```mermaid
graph TD
    subgraph "Input"
        Q["Câu hỏi kinh doanh"]
        API["Mimir Metadata API"]
    end

    subgraph "Processing"
        Fetch["fetch_domains.py"]
        Convert["json_to_md.py"]
        DA["DA Skill (Claude)"]
    end

    subgraph "Storage"
        Raw["_raw_api/ (JSON)"]
        Dom["domains/ (Markdown)"]
        Know["knowledge/ (Markdown)"]
        Out["data/output/"]
    end

    subgraph "External"
        Mimir["Mimir API"]
        BQ["BigQuery"]
    end

    API --> Fetch --> Raw --> Convert --> Dom
    Q --> DA
    Dom --> DA
    Know --> DA
    DA -->|"SQL"| Mimir --> BQ --> Mimir --> DA
    DA --> Out
```
