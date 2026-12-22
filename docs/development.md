[回到 README](../README.md)

# 開發

## 自己架設或開發

需要 Node.js 22.12 以上。

```bash
git clone https://github.com/NatLee/ask-taipei-city-hall.git
cd ask-taipei-city-hall
npm ci
npm run data:build   # 下載開放資料，產生 public/data/faq.json（約 7 MB）
npm run dev          # http://localhost:5173
```

沒有網路或只想快速試試，可以改用 repo 裡的小樣本（約 90 則）：

```bash
npm run data:sample
```

其他指令：

```bash
npm test            # Vitest：斷詞、檢索、資料清理、AI 請求（模擬 API）、金鑰保存
npm run lint
npm run typecheck
npm run build       # 輸出到 dist/；部署到子路徑時設定 BASE_PATH，例如 BASE_PATH=/ask-taipei-city-hall
```

部署由 [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) 負責：每次合併到 `main`、每週一早上 4 點（台北時間）都會重新抓資料、重新建置。
GitHub 會在 repo 60 天沒有活動時暫停排程，屆時到 Actions 頁面按一下就能恢復。
