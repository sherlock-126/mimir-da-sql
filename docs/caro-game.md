# Caro Game — Thí nghiệm

> **Lưu ý:** Đây là thí nghiệm độc lập để kiểm thử khả năng sinh code frontend của Claude. Không phải core feature của Mimir DA SQL.

## Tổng quan

Game Cờ Caro (Gomoku / 5 in a Row) chạy trên web, được Claude sinh code hoàn toàn.

- **Bàn cờ:** 15x15
- **Luật thắng:** 5 quân liên tiếp (ngang, dọc, hoặc chéo)
- **Chế độ:** 2 người chơi (X và O), chơi luân phiên

## Tech Stack

| Công nghệ | Phiên bản | Vai trò |
|------------|-----------|---------|
| Next.js | 14.1.0 | Framework React |
| React | 18.2.0 | UI library |
| TypeScript | 5.x | Type safety |
| Tailwind CSS | 3.3.0 | Styling |
| PostCSS + Autoprefixer | — | CSS processing |

## Cấu trúc project

```
experiments/caro-game/
├── src/
│   ├── app/
│   │   ├── layout.tsx          # Root layout (lang="vi")
│   │   ├── page.tsx            # Home page → render CaroGame
│   │   └── globals.css         # Global styles
│   └── components/
│       └── CaroGame.tsx        # Toàn bộ logic game
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── postcss.config.js
└── package.json
```

## Logic game

Toàn bộ logic nằm trong `src/components/CaroGame.tsx`:

### State

| State | Type | Mô tả |
|-------|------|--------|
| `board` | `Player[][]` (15x15) | Trạng thái bàn cờ — `null`, `'X'`, hoặc `'O'` |
| `currentPlayer` | `'X' \| 'O'` | Lượt chơi hiện tại |
| `winner` | `Player` | Người thắng (null nếu chưa có) |
| `winningCells` | `[number, number][]` | Tọa độ các ô thắng (để highlight) |

### Thuật toán kiểm tra thắng

Khi đặt quân, kiểm tra 4 hướng từ vị trí vừa đặt:
- Ngang (→)
- Dọc (↓)
- Chéo xuống (↘)
- Chéo lên (↗)

Với mỗi hướng, đếm quân liên tiếp cùng loại theo cả hai chiều (positive + negative). Nếu tổng >= 5, thắng.

### UI

- Background gradient, glassmorphism effect (`bg-white/10 backdrop-blur-md`)
- Highlight lượt chơi hiện tại (scale + shadow)
- Ô thắng nhấp nháy (`animate-pulse`, background vàng)
- Thông báo thắng với animation `animate-bounce`
- Nút "Chơi lại" để reset

## Chạy development server

```bash
cd experiments/caro-game

# Cài dependencies
npm install

# Chạy dev server
npm run dev
```

Mở trình duyệt tại http://localhost:3000.

### Các lệnh khác

```bash
npm run build    # Build production
npm run start    # Chạy production server
npm run lint     # Kiểm tra linting
```

## Gameplay

1. Người chơi X đi trước
2. Click vào ô trống để đặt quân
3. Lượt chơi tự động chuyển sang người còn lại
4. Người nào có 5 quân liên tiếp (ngang/dọc/chéo) trước sẽ thắng
5. Nhấn "Chơi lại" để bắt đầu ván mới
