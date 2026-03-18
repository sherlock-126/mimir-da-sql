# Kiến trúc hệ thống

## Tổng quan

Mimir DA SQL là hệ thống AI-powered Data Analyst cho MoMo, gồm 6 thành phần chính:

1. **Claude Code CLI** — Interface chính, nhận câu hỏi kinh doanh từ user
2. **DA Skill** — Core logic phân tách câu hỏi và viết SQL
3. **Knowledge Base** — Schema, gotchas, patterns trong `lt-memory/`
4. **Data Pipeline** — Scripts cập nhật domain metadata
5. **Evaluation System** — Đánh giá accuracy (IFAB 62 câu hỏi)
6. **Multi-agent Teams** — Nhiều Claude agents phối hợp qua tmux

## Luồng xử lý chính

### Business Question → SQL → Báo cáo

```mermaid
sequenceDiagram
    participant User as C-level Executive
    participant Claude as Claude Code (DA)
    participant KB as Knowledge Base
    participant BQ as BigQuery
    participant Mimir as Mimir API

    User->>Claude: Câu hỏi kinh doanh mở<br/>"Tình hình FS 2025 so với 2024?"

    Note over Claude: Decomposition Phase
    Claude->>KB: Đọc domain schemas + knowledge
    KB-->>Claude: Schema, gotchas, patterns
    Claude->>Claude: Phân tách thành N câu hỏi cụ thể<br/>(1 query = 1 metric + 1 time range + 1 domain)

    Note over Claude: Execution Phase
    loop Với mỗi sub-query
        Claude->>BQ: Dry-run SQL (ước lượng scan size)
        BQ-->>Claude: Estimated bytes
        Claude->>BQ: Execute SQL (với tiered limits)
        BQ-->>Claude: Kết quả
    end

    Note over Claude: Validation Phase (tùy chọn)
    Claude->>Mimir: Cross-validate với Mimir
    Mimir->>BQ: Mimir's SQL
    BQ-->>Mimir: Kết quả
    Mimir-->>Claude: So sánh kết quả

    Note over Claude: Synthesis Phase
    Claude->>Claude: Tổng hợp, phân tích trends,<br/>tạo dashboard HTML
    Claude-->>User: Báo cáo + Dashboard + Insights
```

### Nguyên tắc decomposition

**Một Mimir query = một metric + một time range + một domain.**

Câu hỏi rộng được phân tách theo các pattern:

| Loại câu hỏi | Pattern | Ví dụ |
|---------------|---------|-------|
| Product Adoption | 6 dimensions (Scale, Frequency, Depth, Funnel, Context, Retention) | "Moni đang phát triển hay đi xuống?" |
| Business Health | Revenue + Users + Growth rate theo từng BU | "Tình hình làm ăn năm 2025?" |
| Comparison | YoY/QoQ metrics cho từng sản phẩm | "So sánh Q4/2024 vs Q4/2025?" |

Chi tiết tại [docs/ref/decomposition-playbook.md](ref/decomposition-playbook.md).

## Knowledge Base

Knowledge Base nằm trong `lt-memory/` với hai nguồn dữ liệu:

```mermaid
graph LR
    subgraph "Nguồn 1: Mimir API"
        API["Mimir Domain<br/>Metadata API"]
        Fetch["fetch_domains.py"]
        Convert["json_to_md.py"]
        Raw["_raw_api/<br/>(JSON cache)"]
        Domains["domains/<br/>(65+ Markdown files)"]

        API --> Fetch --> Raw --> Convert --> Domains
    end

    subgraph "Nguồn 2: Hand-curated"
        Knowledge["knowledge/<br/>(business rules)"]
        Patterns["patterns/<br/>(SQL patterns)"]
        Errors["errors/<br/>(known issues)"]
    end

    subgraph "Consumer"
        DA["DA Agent"]
    end

    Domains --> DA
    Knowledge --> DA
    Patterns --> DA
    Errors --> DA
```

### Cấu trúc lt-memory/

| Thư mục | Nội dung | Nguồn |
|---------|----------|-------|
| `domains/` | Schema (tables, columns, types), description, instructions, memory entries cho 65+ domains | Tự động từ Mimir API |
| `knowledge/` | Business knowledge: gotchas, quy tắc tính metrics, mapping sản phẩm | Hand-curated |
| `patterns/` | SQL patterns đã kiểm chứng (cross-sell, disbursement...) | Tích lũy từ queries thành công |
| `errors/` | Lỗi đã gặp (BigQuery access, schema không khớp) và cách xử lý | Tích lũy từ incidents |
| `_raw_api/` | Raw JSON responses từ Mimir API | Tự động |

### Domain file format

Mỗi file trong `domains/` chứa:
- **Tên domain** và Domain ID
- **Description** — Mô tả domain bằng tiếng Việt
- **Instructions** — Hướng dẫn sử dụng domain
- **Tables** — Schema với column name, type, description, example data
- **Memory** — User-trained knowledge (corrections, gotchas từ Mimir team)

## Data Pipeline

```mermaid
graph LR
    A["Mimir API<br/>/v1/domain/metadata"] -->|"fetch_domains.py"| B["lt-memory/_raw_api/<br/>(*.json)"]
    B -->|"json_to_md.py"| C["lt-memory/domains/<br/>(*.md)"]

    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

### fetch_domains.py

- Đọc danh sách domains từ `_raw_api/_domains_list.json`
- Gọi Mimir Metadata API cho từng domain
- Lưu raw JSON vào `_raw_api/`
- Tự động chạy `json_to_md.py` sau khi fetch xong
- Hỗ trợ: `--only-new`, `--domain-id`, `--dry-run`
- **Chỉ dùng stdlib** (urllib, json, pathlib)

### json_to_md.py

- Convert JSON → Markdown readable
- Xử lý 5 formats schema_ddl khác nhau (table_columns, column_desc, nested schema_ddl, CREATE TABLE SQL, empty)
- Render nested struct children (recursive)
- Bảo toàn smart_top_value (distinct value annotations)
- **Chỉ dùng stdlib** (json, re, ast, pathlib)

## Agent System

### Agents

Các agents được định nghĩa trong `.claude/agents/`:

| Agent | Model | Mô tả |
|-------|-------|--------|
| `da-sql-analyst` | Opus | SQL domain specialist — đọc schema, viết BQ SQL, trả kết quả dạng markdown table |
| `ceo` | — | CEO agent cho boardroom discussions |
| `cfo` | — | CFO agent — financial modeling, revenue strategy |
| `cmo` | — | CMO agent — marketing, growth perspective |
| `president` | — | President agent — final approver |
| `eval-da` | — | DA SQL writer cho evaluation (isolated, không có golden SQL) |
| `eval-mimir` | — | Gọi Mimir API cho evaluation |
| `sub-researcher` | — | Web research agent cho deep research tasks |

### DA SQL Analyst — Execution Pattern

DA agent tuân theo quy trình nghiêm ngặt:

1. **Read** — Đọc domain files và knowledge files
2. **Dry-run** — Chạy `bq query --dry_run` để ước lượng scan size
3. **Tiered limits** — Áp dụng giới hạn dựa trên bytes ước lượng
4. **Execute** — Chạy SQL trên BigQuery
5. **Return** — Trả kết quả dạng markdown table

## Hooks System

### SessionStart Hook

File: `.claude/hooks/session_start_team_docs.py`

Khi Claude Code khởi động trong tmux session, hook tự động:
1. Detect tmux session name (`distill-team` hoặc `momo-board`)
2. Đọc role từ tmux pane option `@role_name`
3. Inject team workflow (`workflow.md`) và role prompt (`{ROLE}_PROMPT.md`) vào context

```mermaid
graph TD
    Start["Claude Code khởi động"] --> Check["Detect tmux session"]
    Check -->|"distill-team"| DT["Load distill-team workflow"]
    Check -->|"momo-board"| MB["Load momo-board workflow"]
    Check -->|"Không phải team"| Skip["Bỏ qua"]
    DT --> Role["Đọc @role_name từ pane"]
    MB --> Role
    Role --> Inject["Inject workflow + role prompt<br/>vào Claude context"]
```

## Evaluation System

### IFAB Method

Hệ thống đánh giá accuracy với 62 câu hỏi:

1. **Golden SQL** — SQL chuẩn đã kiểm chứng cho mỗi câu hỏi
2. **Question Reversal** — Từ golden SQL, sinh câu hỏi tiếng Việt tự nhiên
3. **Dual evaluation:**
   - **Criterion 1 (weight 0.5):** SQL comparison — SQL sinh ra vs golden SQL
   - **Criterion 2 (weight 0.5):** Numerical comparison — kết quả query vs golden results
4. **Agents:** `eval-da` viết SQL (không biết golden SQL), `eval-mimir` gọi Mimir API

Dữ liệu evaluation nằm trong `data/eval_sets/evaluator_skill/`.

## Mimir API

Mimir là hệ thống Text-to-SQL nội bộ MoMo. Trong dự án này, Mimir được dùng để:

1. **Validate** — Cross-check kết quả SQL tự viết vs Mimir
2. **Discover** — Tìm tables/columns cho domains chưa biết schema
3. **Schema discovery** — Cho domains hidden schema (như InsurTech)

### Endpoints chính

| Endpoint | Method | Mô tả |
|----------|--------|--------|
| `/v1/domain/available` | GET | Liệt kê tất cả domains |
| `/v1/domain/metadata?domain_id=` | GET | Lấy schema + metadata |
| `/v1/domain/send_question` | POST | Gửi câu hỏi (async) |
| `/v1/domain/get_answer?request_id=` | GET | Lấy kết quả (poll) |

Chi tiết tại [docs/ref/mimir-api.md](ref/mimir-api.md).
