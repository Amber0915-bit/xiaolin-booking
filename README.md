# 曉璘碳烤可訂日期（靜態網站）

客人查詢哪幾天可以詢問訂位的靜態網站，部署在 GitHub Pages。
客人先選用餐人數（小朋友也佔位），月曆依桌型判斷顯示「可詢問（待 LINE 確認）／額滿／公休」；
點有位的日期可複製訂位訊息範本，再用 LINE 傳給店家。網站不收集任何客人資料，
實際是否有位以 LINE 回覆確認為準。當天不開放訂位。

## 檔案

- `index.html` — 網站本體（HTML/CSS/JS 全部在這一個檔案）
- `data.json` — 每日訂位資料，網站載入時即時抓取（帶 cache-busting，不會被快取卡住）
- `.github/workflows/pages.yml` — push 到 `main` 時自動部署到 GitHub Pages

## data.json 格式

```json
{
  "updated_at": "2026-12-28T13:22:48Z",
  "days": {
    "2026-12-31": { "groups": [2, 4, 10], "manual": null },
    "2027-01-05": { "groups": [], "manual": "closed" }
  }
}
```

- `updated_at`：ISO 時間，顯示在頁面下方「資料更新時間」。
- `days`：以日期（`YYYY-MM-DD`）為 key。沒有寫到的日期視為尚無訂位、全部可詢問。
  - `groups`：當天已訂位的各組人數陣列（只放人數，不放客人姓名）。
  - `manual`：手動標記，可為 `null`（依桌型自動判斷）、`"open"`（強制可詢問）、
    `"full"`（強制額滿）、`"closed"`（公休）。手動標記蓋過自動判斷。

### 桌型判斷規則（index.html 內建）

- 桌型：2 位桌 ×3、3–4 位桌 ×1、10 位桌 ×2、12 位桌 ×1。
- 2 位客人只能坐 2 位桌，2 位桌滿了不往大桌坐。
- 3 位以上可往大桌坐（3–4 位可用 4／10／12 位桌，5–10 位可用 10／12 位桌，11–12 位只能用 12 位桌）。
- 超過 12 位分兩張大桌，需要兩張大桌（10／12 位桌）都空且總容量足夠。
- 當天滿 6 組一定額滿。
- 今天一律不開放訂位，過去日期不可選。

## 如何更新 data.json

排程程式（或手動）把最新訂位寫入 `data.json` 後 commit + push 到 `main`，
GitHub Actions 會自動重新部署，約一兩分鐘後客人看到的就是新資料。

手動更新範例：

```bash
# 編輯 data.json 後
git add data.json
git commit -m "update booking data"
git push
```

## GitHub Pages 設定（第一次）

1. 把本資料夾推上 GitHub repo 的 `main` 分支。
2. 到 repo 的 **Settings → Pages**，Source 選 **GitHub Actions**。
3. 之後每次 push 到 `main`，`.github/workflows/pages.yml` 會自動部署。
4. 網址會是 `https://<帳號>.github.io/<repo 名稱>/`，可放進 LINE 圖文選單。

注意：repo 若為 private，GitHub Pages 需要付費方案（GitHub Pro 以上）才能發布；
免費帳號請用 public repo。`data.json` 只含每日各組人數、不含客人姓名，公開無個資疑慮。
