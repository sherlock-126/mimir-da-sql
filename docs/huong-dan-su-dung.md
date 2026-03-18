# Hướng Dẫn Sử Dụng

Tài liệu hướng dẫn sử dụng Mimir DA SQL cho người dùng cuối và chơi Caro Game.

## Phần 1: Sử Dụng Mimir DA SQL

### Đối Tượng Sử Dụng

Mimir DA SQL được thiết kế cho **lãnh đạo cấp cao (C-level) và trưởng bộ phận** tại MoMo. Người dùng không cần biết SQL — hệ thống tự động phân tích câu hỏi và viết query.

### Cách Đặt Câu Hỏi

Mở Claude Code CLI trong thư mục dự án và đặt câu hỏi bằng tiếng Việt tự nhiên:

```
# Câu hỏi tổng quan kinh doanh
"Tình hình làm ăn năm 2025 so với 2024 như thế nào?"

# Câu hỏi về xu hướng
"Moni đang phát triển hay đi xuống?"

# Câu hỏi so sánh
"So sánh các mảng kinh doanh Q4/2025?"

# Câu hỏi cụ thể
"Doanh thu Vay Nhanh tháng 1/2026 bao nhiêu?"
```

### Cách Hệ Thống Xử Lý

1. **Phân tách câu hỏi:** Câu hỏi tổng quát được tách thành nhiều sub-questions cụ thể
2. **Tra cứu domain:** Hệ thống tra cứu schema và gotchas từ knowledge base (65 domains)
3. **Viết SQL:** Sinh SQL query tối ưu cho BigQuery
4. **Thực thi:** Gửi query qua Mimir API → BigQuery
5. **Tổng hợp:** Kết hợp kết quả từ nhiều query thành báo cáo dễ hiểu

### Xem Kết Quả

Kết quả được trả về dưới dạng:
- **Markdown** — Bảng dữ liệu, phân tích, nhận xét
- **Dashboard** — Được lưu tại `data/output/` với biểu đồ và số liệu

Ví dụ output đã tạo:
- `data/output/momo_business_2024_vs_2025.md` — So sánh kinh doanh cross-year
- `data/output/vaynhanh_dashboard_2026-03-06/` — Dashboard Vay Nhanh

### Các Domain Dữ Liệu

Hệ thống hỗ trợ **65 domain dữ liệu** trên BigQuery, bao gồm:

| Nhóm | Ví dụ domain | Mô tả |
|------|-------------|-------|
| Financial Services (FS) | Paylater, Vay Nhanh, TTT, CLO | Cho vay, đầu tư, bảo hiểm |
| Payment | P2P, VietQR, Bill Payment | Thanh toán, chuyển tiền |
| MDS Platform | Notification, Growth Platform | Nền tảng & dịch vụ |

Danh sách đầy đủ: xem `lt-memory/domains/_all.md`

### Lưu Ý Khi Sử Dụng

- **Quyền truy cập:** Cần có quyền BigQuery để hệ thống thực thi SQL. Liên hệ team Data Platform nếu gặp lỗi quyền.
- **Độ trễ dữ liệu:** Một số domain có ETL lag (VD: Expense Management có độ trễ 1-2 ngày).
- **Câu hỏi càng cụ thể, kết quả càng chính xác:** Hệ thống xử lý tốt câu hỏi tổng quát, nhưng câu hỏi cụ thể sẽ cho kết quả nhanh và chính xác hơn.

### Sử Dụng Team Workflow

#### Distill Team (Nghiên cứu chất lượng Mimir)

Dành cho team kiểm tra và cải thiện chất lượng Mimir:

1. Khởi tạo tmux session: `tmux new-session -s distill-team`
2. Set role: `tmux set-option -p @role_name DA` (hoặc `PO`)
3. Mở Claude Code — hook tự động inject workflow phù hợp
4. Sử dụng lệnh `/dis-mimir` để stress-test Mimir

#### MoMo Board (Thảo luận chiến lược)

Dành cho C-level thảo luận chiến lược kinh doanh:

1. Khởi tạo tmux session: `tmux new-session -s momo-board`
2. Set role: `tmux set-option -p @role_name CEO` (hoặc `CMO`, `CFO`, `PRESIDENT`)
3. Mở Claude Code — mỗi role có prompt và góc nhìn riêng

---

## Phần 2: Chơi Caro Game

> **Lưu ý:** Caro Game là dự án thí nghiệm (experiment), không phải tính năng chính của Mimir DA SQL.

### Giới Thiệu

Caro Game (Gomoku) là trò chơi cờ caro cổ điển, hai người chơi luân phiên đặt quân X và O trên bàn cờ. Người chơi nào xếp được 5 quân liên tiếp (ngang, dọc, hoặc chéo) sẽ thắng.

### Khởi Động

```bash
# Di chuyển vào thư mục Caro Game
cd experiments/caro-game

# Cài đặt dependencies (lần đầu)
npm install

# Chạy development server
npm run dev
```

Mở trình duyệt tại **http://localhost:3000**.

### Cách Chơi

1. **Bắt đầu:** Người chơi X đi trước
2. **Đặt quân:** Click vào ô trống trên bàn cờ để đặt quân
3. **Luân phiên:** Hệ thống tự động chuyển lượt giữa X và O
4. **Thắng:** Xếp 5 quân liên tiếp theo hàng ngang, dọc, hoặc chéo
5. **Chơi lại:** Nhấn nút Reset để bắt đầu ván mới

### Công Nghệ

| Thành phần | Công nghệ |
|------------|-----------|
| Framework | Next.js 14.1.0 |
| UI Library | React 18.2 |
| Ngôn ngữ | TypeScript 5 |
| Styling | Tailwind CSS 3.3 |

### Scripts

```bash
npm run dev      # Chạy development server (localhost:3000)
npm run build    # Build production
npm run start    # Chạy production build
npm run lint     # Kiểm tra code với ESLint
```
