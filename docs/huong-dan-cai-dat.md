# Hướng Dẫn Cài Đặt

Tài liệu này hướng dẫn cài đặt và cấu hình môi trường phát triển cho dự án Mimir DA SQL.

## Yêu Cầu Hệ Thống

| Thành phần | Phiên bản | Ghi chú |
|------------|-----------|---------|
| Python | 3.x | Chỉ dùng thư viện chuẩn (không cần pip install) |
| Node.js | 18+ | Chỉ cần cho Caro Game |
| npm / yarn | Mới nhất | Chỉ cần cho Caro Game |
| Git | 2.x+ | Quản lý source code |
| Claude Code CLI | Mới nhất | Môi trường chạy AI assistant |

### Yêu Cầu Truy Cập

- **Google BigQuery**: Cần có quyền truy cập vào các dataset của MoMo trên BigQuery. Liên hệ team Data Platform để được cấp quyền nếu chưa có.
- **Mimir API**: Cần có quyền gọi API `https://s.mservice.io/mimir-server-to-server/v1/domain/metadata`.

## Bước 1: Clone Repositories

Dự án phụ thuộc vào repository `shared-claude-config` để cung cấp skills. Cần clone cả hai repo:

```bash
# Clone mimir-da-sql
git clone <repo-url> mimir-da-sql

# Clone shared-claude-config (cùng thư mục cha)
git clone https://github.com/hungson175/shared-claude-config ../shared-claude-config
```

Cấu trúc thư mục sau khi clone:

```
parent-directory/
├── mimir-da-sql/           # Repository chính
└── shared-claude-config/   # Skills & tools cho Claude
```

> Xem thêm [Tích hợp shared-claude-config](tich-hop-shared-config.md) để cấu hình chi tiết.

## Bước 2: Cấu Hình Mimir DA SQL (Python)

### 2.1. Kiểm tra Python

```bash
python3 --version
# Yêu cầu: Python 3.x
```

Các scripts Python trong dự án (`scripts/fetch_domains.py`, `scripts/json_to_md.py`) chỉ sử dụng thư viện chuẩn Python (urllib, json, pathlib, argparse), không cần cài đặt thêm package nào.

### 2.2. Cấu Hình BigQuery Credentials

Để thực thi SQL query qua Mimir, cần có credentials BigQuery:

```bash
# Cách 1: Sử dụng Application Default Credentials
gcloud auth application-default login

# Cách 2: Sử dụng Service Account Key
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
```

> **Lưu ý bảo mật:** Không commit file credentials vào git. Các file `service-account*.json` và `application_default_credentials.json` đã được thêm vào `.gitignore`.

### 2.3. Kiểm Tra Domain Metadata

Chạy script fetch domain để kiểm tra kết nối:

```bash
# Xem danh sách domain (dry run)
python3 scripts/fetch_domains.py --dry-run

# Fetch metadata cho domain mới
python3 scripts/fetch_domains.py --only-new
```

## Bước 3: Cấu Hình Caro Game (Node.js) — Tùy Chọn

> Caro Game là dự án thí nghiệm, không bắt buộc cài đặt nếu chỉ sử dụng Mimir DA SQL.

### 3.1. Cài Đặt Dependencies

```bash
cd experiments/caro-game

# Cài đặt packages
npm install
```

### 3.2. Chạy Development Server

```bash
npm run dev
# Mở http://localhost:3000 trên trình duyệt
```

### 3.3. Build Production

```bash
npm run build
npm run start
```

## Bước 4: Cấu Hình Claude Code

### 4.1. Cài Đặt Claude Code CLI

Cài đặt Claude Code theo hướng dẫn chính thức tại [claude.com/claude-code](https://claude.com/claude-code).

### 4.2. Xác Nhận Hook Hoạt Động

Dự án có SessionStart hook tại `.claude/hooks/session_start_team_docs.py` để inject team workflow. Hook này được cấu hình trong `.claude/settings.json` và tự động chạy khi bắt đầu phiên Claude Code.

Để kiểm tra hook:
```bash
# Xem cấu hình hook
cat .claude/settings.json
```

## Bước 5: Cấu Hình Team Workflow (Tùy Chọn)

Nếu làm việc trong team (distill-team hoặc momo-board), cần thiết lập tmux session:

### Distill Team (PO/DA)

```bash
# Tạo tmux session cho distill-team
tmux new-session -s distill-team

# Thiết lập role (trong tmux pane)
tmux set-option -p @role_name DA    # hoặc PO
```

### MoMo Board (CEO/CMO/CFO/PRESIDENT)

```bash
# Tạo tmux session cho momo-board
tmux new-session -s momo-board

# Thiết lập role
tmux set-option -p @role_name CEO   # hoặc CMO, CFO, PRESIDENT
```

Workflow chi tiết cho từng team:
- Distill team: `docs/tmux/distill-team/workflow.md`
- MoMo board: `docs/tmux/momo-board/workflow.md`

## Xử Lý Sự Cố

### Không kết nối được BigQuery

1. Kiểm tra `GOOGLE_APPLICATION_CREDENTIALS` đã được set
2. Kiểm tra quyền truy cập: liên hệ team Data Platform
3. Kiểm tra VPN/mạng nội bộ

### Script fetch_domains.py báo lỗi

1. Kiểm tra file `lt-memory/_raw_api/_domains_list.json` tồn tại
2. Kiểm tra kết nối mạng tới Mimir API
3. Thử chạy với `--dry-run` trước

### Caro Game không chạy được

1. Kiểm tra Node.js version: `node --version` (cần 18+)
2. Xóa `node_modules` và cài lại: `rm -rf node_modules && npm install`
3. Kiểm tra port 3000 không bị chiếm: `lsof -i :3000`
