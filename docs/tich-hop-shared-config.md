# Tích Hợp Shared-Claude-Config

Tài liệu hướng dẫn cài đặt và sử dụng skills từ repository [shared-claude-config](https://github.com/hungson175/shared-claude-config).

## Tại Sao Cần Shared-Claude-Config?

Mimir DA SQL phụ thuộc vào repository `shared-claude-config` để cung cấp các **skills** (tools/scripts) cho Claude Code. Đây là các khả năng mở rộng giúp Claude thực hiện các tác vụ chuyên biệt như phân tích dữ liệu, đánh giá chất lượng, và quản lý workflow.

Nếu không có shared-claude-config, hệ thống vẫn hoạt động nhưng sẽ thiếu một số tính năng nâng cao.

```mermaid
graph TB
    subgraph "mimir-da-sql"
        Claude["Claude Code CLI"]
        Hook["SessionStart Hook"]
        DA["DA Skill"]
        Eval["Evaluation Executor"]
    end

    subgraph "shared-claude-config"
        SkillDef["Skill Definitions"]
        SharedScripts["Shared Scripts"]
        Templates["Prompt Templates"]
    end

    Claude -->|"Load"| SkillDef
    DA -->|"Sử dụng"| SharedScripts
    Eval -->|"Tham chiếu"| Templates

    style SkillDef fill:#e3f2fd
    style SharedScripts fill:#e3f2fd
    style Templates fill:#e3f2fd
```

## Cài Đặt

### Bước 1: Clone Repository

Clone `shared-claude-config` vào cùng thư mục cha với `mimir-da-sql`:

```bash
# Từ thư mục cha chứa mimir-da-sql
cd ..
git clone https://github.com/hungson175/shared-claude-config
```

Cấu trúc thư mục:
```
parent-directory/
├── mimir-da-sql/               # Repository chính
└── shared-claude-config/       # Skills & tools
```

### Bước 2: Xác Nhận Cấu Trúc

Kiểm tra repository đã clone đúng:

```bash
ls shared-claude-config/
# Phải thấy các thư mục skills, scripts, templates, v.v.
```

### Bước 3: Liên Kết Với Claude Code

Claude Code tự động phát hiện và load skills từ `shared-claude-config` nếu repository nằm ở đúng vị trí. Không cần cấu hình thêm.

Để xác nhận skills đã được load, mở Claude Code trong thư mục `mimir-da-sql` và kiểm tra danh sách skills khả dụng.

## Cách Sử Dụng Skills

### Skills Khả Dụng

Skills từ shared-claude-config mở rộng khả năng của Claude Code. Chúng được gọi tự động khi Claude xử lý tác vụ, hoặc có thể gọi thủ công qua slash commands.

### Gọi Skills Thủ Công

Trong Claude Code CLI, sử dụng slash commands:

```
# Ví dụ: stress-test Mimir
/dis-mimir

# Ví dụ: khởi tạo role
/init-role
```

### Skills Tự Động

Một số skills được gọi tự động trong quá trình Claude xử lý câu hỏi:
- Khi phân tích dữ liệu, Claude tự động sử dụng DA skill
- Khi đánh giá chất lượng, evaluation-executor skill được kích hoạt
- Khi làm việc theo team, workflow skills inject context phù hợp

## Cập Nhật

### Cập Nhật Shared-Claude-Config

```bash
cd ../shared-claude-config
git pull origin main
```

### Lưu Ý Về Phiên Bản

- Tài liệu này tham chiếu trạng thái repository tại thời điểm viết (2026-03-18)
- Repository `shared-claude-config` có thể thay đổi cấu trúc theo thời gian
- Nếu gặp lỗi sau khi update, kiểm tra changelog hoặc README của shared-claude-config
- Khuyến nghị: pin commit cụ thể nếu cần tính ổn định cao

```bash
# Pin commit cụ thể (ví dụ)
cd ../shared-claude-config
git checkout <commit-hash>
```

## Xử Lý Sự Cố

### Skills không được load

1. Kiểm tra `shared-claude-config` nằm cùng thư mục cha với `mimir-da-sql`
2. Kiểm tra đã clone đúng repository: `git remote -v` trong thư mục shared-claude-config
3. Restart Claude Code CLI

### Lỗi khi gọi skill

1. Kiểm tra phiên bản shared-claude-config: `git log -1` trong thư mục shared-claude-config
2. Thử `git pull` để cập nhật phiên bản mới nhất
3. Kiểm tra log lỗi trong terminal

### Shared-claude-config thay đổi cấu trúc

Nếu sau khi update mà skills không hoạt động:
1. Đọc README hoặc CHANGELOG trong shared-claude-config
2. Kiểm tra breaking changes
3. Nếu cần, revert về commit cũ: `git checkout <previous-commit>`
