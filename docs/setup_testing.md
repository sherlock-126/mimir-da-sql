# Hướng dẫn Setup và Test đặt câu hỏi — Mimir DA SQL

Tài liệu này hướng dẫn chi tiết cách cài đặt môi trường và chạy bộ test câu hỏi để verify hệ thống Mimir DA SQL hoạt động đúng. Dành cho thành viên mới hoặc khi cần setup lại môi trường.

> **Xem thêm:** [setup.md](setup.md) — hướng dẫn cài đặt đầy đủ bao gồm cấu hình nâng cao, hooks, multi-agent teams.

---

## Mục lục

1. [Bước 1: Clone repositories](#bước-1-clone-repositories)
2. [Bước 2: Verify Python](#bước-2-verify-python)
3. [Bước 3: Cấu hình BigQuery](#bước-3-cấu-hình-bigquery)
4. [Bước 4: Verify shared-claude-config](#bước-4-verify-shared-claude-config)
5. [Bước 5: Bộ test câu hỏi](#bước-5-bộ-test-câu-hỏi)

---

## Bước 1: Clone repositories

Mimir DA SQL cần 2 repos nằm **cạnh nhau** (sibling directories). Chi tiết xem [setup.md](setup.md#bước-1-clone-repositories).

```bash
mkdir ~/mimir-workspace && cd ~/mimir-workspace

git clone https://github.com/hungson175/mimir-da-sql.git
git clone https://github.com/hungson175/shared-claude-config.git
```

Verify cấu trúc:

```bash
ls ~/mimir-workspace/
# Expected: mimir-da-sql/  shared-claude-config/
```

---

## Bước 2: Verify Python

Mimir DA SQL chỉ dùng Python standard library — **không cần pip install** hay `requirements.txt`.

```bash
python3 --version
# Expected: Python 3.x (bất kỳ version 3.x nào)
```

**Nếu không có Python 3:**
- macOS: `brew install python3`
- Ubuntu/Debian: `sudo apt install python3`
- Kiểm tra lại: `python3 --version`

---

## Bước 3: Cấu hình BigQuery

### 3.1 Cài Google Cloud SDK

Nếu chưa có `gcloud` và `bq`:
- Tải từ https://cloud.google.com/sdk/docs/install
- Hoặc: `brew install google-cloud-sdk` (macOS)

### 3.2 Đăng nhập và xác thực

```bash
gcloud auth login
gcloud auth application-default login
```

### 3.3 Verify quyền truy cập BigQuery

```bash
bq query --project_id=momovn-bu-fi-shared --use_legacy_sql=false \
  'SELECT 1 AS test'
```

**Expected:** Trả về bảng với 1 dòng, cột `test = 1`.

**Nếu lỗi quyền truy cập:**
- Liên hệ team **Data Platform** tại MoMo để được cấp quyền project `momovn-bu-fi-shared`
- Cần quyền `roles/bigquery.user` hoặc tương đương

**Nếu lỗi kết nối:**
- Đảm bảo đang kết nối **mạng nội bộ MoMo** hoặc **VPN**
- Mimir API endpoint (`s.mservice.io`) yêu cầu internal network

---

## Bước 4: Verify shared-claude-config

### 4.1 Kiểm tra vị trí

Chạy từ trong thư mục `mimir-da-sql`:

```bash
cd ~/mimir-workspace/mimir-da-sql
ls ../shared-claude-config/
```

**Expected:** Hiển thị nội dung repo shared-claude-config (README.md, skills/, ...).

**Nếu không tìm thấy:**
- Đảm bảo 2 repos nằm cùng thư mục cha
- Re-clone: `cd .. && git clone https://github.com/hungson175/shared-claude-config.git`

### 4.2 Verify Claude Code CLI

```bash
claude --version
```

**Nếu chưa cài Claude Code CLI:**
- Tham khảo: https://docs.anthropic.com/en/docs/claude-code/overview
- Cài bằng: `npm install -g @anthropic-ai/claude-code`

### 4.3 Verify data pipeline

```bash
cd ~/mimir-workspace/mimir-da-sql

# Kiểm tra domain metadata đã có sẵn
ls lt-memory/domains/ | head -5
# Expected: Hiển thị các file .md (domain metadata đã cache)

# (Tùy chọn) Dry-run fetch để xem danh sách domains
python3 scripts/fetch_domains.py --dry-run
```

---

## Bước 5: Bộ test câu hỏi

Bộ test gồm 3 tier: **Smoke**, **Functional**, **Integration**. Mỗi tier kiểm tra một mức độ phức tạp khác nhau.

Để đặt câu hỏi, khởi động Claude Code trong thư mục `mimir-da-sql`:

```bash
cd ~/mimir-workspace/mimir-da-sql
claude
```

### Tier 1: Smoke Test (Kiểm tra cơ bản)

Mục đích: Verify hệ thống khởi động được, đọc domain metadata, và trả lời câu hỏi đơn giản.

| # | Câu hỏi | Loại | Expected Behavior |
|---|---------|------|-------------------|
| S1 | `Tong gia tri giai ngan va gia tri trung binh moi khoan Vay Nhanh thang 2/2026?` | Aggregation — Simple | Viết 1 SQL query đơn giản trên bảng `BAOTU_VAYNHANH_LOAN_INFO`. Trả về tổng giải ngân và giá trị trung bình. Tham khảo: Q7 trong gold_dataset. |
| S2 | `Top 10 ly do tu choi don vay Vay Nhanh thang 2/2026?` | Aggregation — Simple | Query GROUP BY `REJECTED_REASON`, ORDER BY count DESC, LIMIT 10. Tham khảo: Q10 trong gold_dataset. |
| S3 | `AUM tháng 1 bao nhiêu?` | Aggregation — Simple | Query trên domain TTT (Tiết kiệm/Tích trữ). Trả về tổng AUM. Tham khảo: TTT001 trong gold_dataset. |

**Tiêu chí PASS:**
- Claude Code đọc đúng domain metadata từ `lt-memory/domains/`
- SQL syntax hợp lệ (chạy được trên BigQuery)
- Kết quả trả về có ý nghĩa (không lỗi, không rỗng)

### Tier 2: Functional Test (Logic nghiệp vụ)

Mục đích: Verify hệ thống xử lý đúng các câu hỏi cần JOIN, subquery, window function.

| # | Câu hỏi | Loại | Expected Behavior |
|---|---------|------|-------------------|
| F1 | `So sanh giai ngan Vay Nhanh thang 1 va thang 2/2026?` | Aggregation — So sánh | So sánh 2 tháng trên cùng bảng. Có thể dùng CASE WHEN hoặc 2 CTE. Tham khảo: Q8 trong gold_dataset. |
| F2 | `Thoi gian trung binh tu submit den giai ngan Vay Nhanh thang 2/2026 theo lender?` | Aggregation — Moderate | Tính TIMESTAMP_DIFF giữa SUBMITTED_TIME và DISBURSED_TIME, GROUP BY lender. Tham khảo: Q14 trong gold_dataset. |
| F3 | `Tan suat truy cap theo ngay truoc giai ngan (day 0 den day -30) cua user Vay Nhanh thang 2?` | JOIN — Moderate | JOIN bảng LOAN_INFO với ENTRY_POINT, tính khoảng cách ngày. Tham khảo: Q15 trong gold_dataset. |
| F4 | `Phan bo ky han (tenor) cac khoan vay Vay Nhanh thang 2/2026?` | Aggregation — Simple | GROUP BY tenor, đếm số khoản và tính trung bình giải ngân. Tham khảo: Q12 trong gold_dataset. |

**Tiêu chí PASS:**
- SQL sử dụng đúng bảng và cột (tham khảo domain metadata)
- Logic JOIN/filter/aggregation chính xác
- Kết quả phù hợp với business logic (ví dụ: thời gian submit < thời gian giải ngân)

### Tier 3: Integration Test (Câu hỏi phức tạp, đa bước)

Mục đích: Verify hệ thống phân tách (decompose) câu hỏi phức tạp thành nhiều SQL queries và tổng hợp kết quả.

| # | Câu hỏi | Loại | Expected Behavior |
|---|---------|------|-------------------|
| I1 | `Tinh last touchpoint ma user giai ngan Vay Nhanh thang 2 chia theo final segment user` | Window + Complex | Dùng ROW_NUMBER() OVER (PARTITION BY ... ORDER BY EVENT_TIME DESC) để tìm last touchpoint. Chia theo FINAL_SEGMENT_USER. Tham khảo: Q3 trong gold_dataset. |
| I2 | `Cohort liquidation theo thang: ty le reloan trong 30/60/90 ngay sau khi tat toan?` | Multi-step — Moderate | Tạo cohort theo tháng tất toán, tính tỷ lệ reloan trong các khoảng thời gian. Cần nhiều CTE. Tham khảo: Q5 trong gold_dataset. |
| I3 | `So sanh traffic user khong co khoan vay giua thang 3/2026 va thang 1/2026 cung ky (1-11)?` | Subquery — Complex | LEFT JOIN loan_info WHERE active loan IS NULL để xác định no-loan users. So sánh cùng kỳ 2 tháng. Tham khảo: Q18 trong gold_dataset. |

**Tiêu chí PASS:**
- Claude phân tích câu hỏi và xác định đúng các bước cần thực hiện
- SQL phức tạp nhưng logic đúng (CTE, window functions, subqueries)
- Kết quả được tổng hợp và trình bày rõ ràng
- Nếu cần nhiều queries, Claude giải thích mối quan hệ giữa chúng

---

## Cách đánh giá kết quả

### So sánh với Gold Dataset

Bộ câu hỏi test được lấy từ `data/eval_sets/evaluator_skill/gold_dataset.csv`. File này chứa:
- **Gold SQL**: SQL chuẩn đã được verify
- **Gold Result**: Kết quả mong đợi (tóm tắt)
- **Expected Row Count**: Số dòng kết quả mong đợi

Để so sánh kết quả, mở gold_dataset.csv và tìm câu hỏi tương ứng (Q7, Q8, Q10, ...).

### Bảng tổng hợp kết quả

| Tier | Tổng câu | PASS | FAIL | Ghi chú |
|------|----------|------|------|---------|
| Smoke | 3 | | | |
| Functional | 4 | | | |
| Integration | 3 | | | |
| **Tổng** | **10** | | | |

> **Gợi ý:** Ghi kết quả vào bảng trên để track tiến độ testing. Tier 1 (Smoke) phải PASS 100% trước khi chuyển sang Tier 2.

---

## Xử lý sự cố thường gặp

| Vấn đề | Nguyên nhân | Cách xử lý |
|--------|-------------|-------------|
| `gcloud: command not found` | Chưa cài Google Cloud SDK | Cài từ https://cloud.google.com/sdk/docs/install |
| `bq query` trả về lỗi 403 | Không có quyền BigQuery | Liên hệ team Data Platform để cấp quyền project `momovn-bu-fi-shared` |
| `python3: command not found` | Chưa cài Python 3 | `brew install python3` (macOS) hoặc `apt install python3` (Linux) |
| Claude Code không nhận domain | `lt-memory/domains/` trống | Chạy `python3 scripts/fetch_domains.py` để fetch metadata |
| Không kết nối được Mimir API | Không có mạng nội bộ | Kết nối VPN MoMo hoặc mạng công ty |
| `shared-claude-config` không tìm thấy | Repos không nằm cạnh nhau | Verify bằng `ls ../shared-claude-config/` từ trong `mimir-da-sql` |
| Claude Code chưa cài | Chưa install CLI | `npm install -g @anthropic-ai/claude-code` |
| SQL chạy lỗi syntax | Domain metadata cũ | Cập nhật: `python3 scripts/fetch_domains.py --only-new` |
