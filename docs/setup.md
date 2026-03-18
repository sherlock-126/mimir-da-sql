# Hướng dẫn cài đặt và cấu hình

## Yêu cầu hệ thống

### Mimir DA (core)

| Yêu cầu | Chi tiết |
|----------|----------|
| Python | 3.x (chỉ dùng standard library — **không cần** `pip install` hay `requirements.txt`) |
| Claude Code CLI | Phiên bản mới nhất |
| BigQuery CLI (`bq`) | Cài qua Google Cloud SDK |
| BigQuery access | Project: `momovn-bu-fi-shared` |
| Git | Để clone repositories |

### Caro Game (experiment, tùy chọn)

| Yêu cầu | Chi tiết |
|----------|----------|
| Node.js | 18+ |
| npm | Đi kèm Node.js |

## Cài đặt

### Bước 1: Clone repositories

Mimir DA SQL phụ thuộc vào repository `shared-claude-config` để cung cấp skills. Hai repo cần nằm **cạnh nhau** (sibling directories):

```bash
# Tạo thư mục làm việc
mkdir ~/mimir-workspace && cd ~/mimir-workspace

# Clone cả hai repos
git clone https://github.com/hungson175/mimir-da-sql.git
git clone https://github.com/hungson175/shared-claude-config.git
```

Cấu trúc sau khi clone:

```
mimir-workspace/
├── mimir-da-sql/              # Repo chính
└── shared-claude-config/      # Skills & configs
```

> **Quan trọng:** Claude Code sẽ tự phát hiện `shared-claude-config` ở thư mục sibling. Không cần hardcode path.

### Bước 2: Cấu hình BigQuery

Bạn cần quyền truy cập BigQuery project `momovn-bu-fi-shared`:

```bash
# Đăng nhập Google Cloud
gcloud auth login
gcloud auth application-default login

# Verify quyền truy cập
bq query --project_id=momovn-bu-fi-shared --use_legacy_sql=false \
  'SELECT 1 AS test'
```

Nếu không có quyền truy cập BigQuery, liên hệ team Data Platform để được cấp quyền.

### Bước 3: Cập nhật domain metadata (tùy chọn)

Domain metadata đã được cache sẵn trong `lt-memory/`. Nếu cần cập nhật:

```bash
cd mimir-da-sql

# Fetch tất cả 65+ domains
python3 scripts/fetch_domains.py

# Hoặc chỉ fetch domains mới (chưa có cache)
python3 scripts/fetch_domains.py --only-new

# Hoặc fetch một domain cụ thể
python3 scripts/fetch_domains.py --domain-id <UUID>

# Dry-run để xem sẽ fetch gì
python3 scripts/fetch_domains.py --dry-run
```

Pipeline hoạt động:
1. `fetch_domains.py` gọi Mimir API, lưu JSON vào `lt-memory/_raw_api/`
2. Tự động chạy `json_to_md.py` để convert JSON → Markdown trong `lt-memory/domains/`

### Bước 4: Khởi động Claude Code

```bash
cd mimir-da-sql
claude
```

Claude Code sẽ tự động:
- Đọc `CLAUDE.md` để biết context dự án
- Load hooks từ `.claude/settings.json` (nếu chạy trong tmux team session)
- Sử dụng agents và commands từ `.claude/agents/` và `.claude/commands/`

## Tích hợp shared-claude-config

Repository `shared-claude-config` cung cấp các skills dùng chung cho Claude Code. Cách tích hợp:

### Cơ chế phát hiện

Claude Code tự phát hiện `shared-claude-config` bằng cách tìm sibling directory:

```
../shared-claude-config/    # Relative từ mimir-da-sql
```

### Skills có sẵn

Các skills từ `shared-claude-config` bao gồm (nhưng không giới hạn):
- DA skills cho viết SQL và phân tích dữ liệu
- Configuration management
- Team workflow skills

> **Lưu ý:** Cấu trúc `shared-claude-config` có thể thay đổi. Luôn tham khảo README của repo đó để biết danh sách skills mới nhất.

## Cấu hình nâng cao

### Hooks

File `.claude/settings.json` cấu hình hooks cho Claude Code:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/session_start_team_docs.py",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

Hook `session_start_team_docs.py` tự động inject team workflow và role prompt khi chạy trong tmux session (`distill-team` hoặc `momo-board`).

### Multi-agent teams

Dự án hỗ trợ chạy nhiều Claude agents song song qua tmux:

| Team | Roles | Mục đích |
|------|-------|----------|
| `distill-team` | PO, DA | Stress-test Mimir accuracy |
| `momo-board` | CEO, CMO, CFO, President | Thảo luận chiến lược kinh doanh |

Xem `docs/tmux/` để biết chi tiết cách setup team sessions.

### Slash commands

| Command | Mô tả |
|---------|--------|
| `/dis-mimir` | Stress-test Mimir accuracy — so sánh SQL tự viết vs Mimir cho cùng câu hỏi |
| `/init-role` | Khởi tạo role trong multi-agent team session |

## Cài đặt Caro Game (tùy chọn)

Caro Game là thí nghiệm độc lập, không phải core feature:

```bash
cd experiments/caro-game
npm install
npm run dev
```

Mở http://localhost:3000 để chơi. Xem [caro-game.md](caro-game.md) để biết chi tiết.

## Xử lý sự cố

### Không có quyền BigQuery

Liên hệ team Data Platform tại MoMo để được cấp quyền truy cập project `momovn-bu-fi-shared`.

### fetch_domains.py báo lỗi

- Kiểm tra kết nối mạng tới `https://s.mservice.io/mimir-server-to-server`
- Script sử dụng `urllib` (stdlib) nên không cần cài thêm package
- Xem `lt-memory/_raw_api/_domains_list.json` để verify domain list

### Claude Code không nhận shared-claude-config

Đảm bảo hai repos nằm cạnh nhau:
```bash
ls ../shared-claude-config/  # Chạy từ trong mimir-da-sql
```
