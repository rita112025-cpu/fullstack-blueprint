# 職前學習資料 — 全端進階藍圖 · Git · SQL

三份離線可用的自學資料，純靜態 HTML，可直接部署到 GitHub Pages。

## 內容

| 檔案 | 類型 | 說明 |
|---|---|---|
| `index.html` | 索引頁 | 三份資料的入口 |
| `curriculum.html` | 學習地圖 | 全端進階藍圖，Phase 00–07 + 整合專案 + 附錄 |
| `git-checklist.html` | 互動練習 | Git & GitHub 可勾選清單，7 個 Phase，附 AI Prompt |
| `sql-practice.html` | 互動練習 | SQL 練習台，14 題，瀏覽器內跑 SQLite |

三個頁面互相連結：`curriculum.html` 的 Phase 00 連到 Git Checklist，Phase 03 連到 SQL 練習台；兩份練習頁頂端都有回索引的連結。

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "初始版本：全端進階藍圖與練習工具"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repo 名稱>.git
git push -u origin main
```

推上去之後，到 repo 的 **Settings → Pages**：

- Source 選 **Deploy from a branch**
- Branch 選 `main`，資料夾選 `/ (root)`
- 存檔後等幾分鐘，網址會是 `https://<你的帳號>.github.io/<repo 名稱>/`

`.nojekyll` 已包含在 repo 內，用來略過 Jekyll 處理，避免靜態檔被意外改寫。

## 技術細節與限制

**進度儲存**
三個頁面都沒有後端。`git-checklist.html` 與 `sql-practice.html` 的勾選／作答進度存在瀏覽器 `localStorage`，換裝置或清除瀏覽器資料就會消失。`sql-practice.html` 另外保留了 `window.storage` 分支，在支援該 API 的環境（如 Claude artifact）會改用它。

**外部相依**

- `sql-practice.html`：SQLite 引擎（sql.js）從 `cdnjs.cloudflare.com` 載入，會依序嘗試 1.12.0 / 1.10.3 / 1.8.0 / 1.14.2 四個版本。**第一次開啟需要網路**，之後靠瀏覽器快取。若網路環境有阻擋，頁面會顯示載入失敗訊息而非空白。
- 三個頁面的字型來自 Google Fonts，載入失敗時會退回系統字型，不影響閱讀。
- `git-checklist.html` 內含打包好的 React 18.3.1，不需要額外網路請求。

**內容可信度標示**
`curriculum.html` 內用三種標註區分依據強度：

- 藍色「依據」卡 — 有明確來源
- 琥珀色「缺口新增」標籤 — 依一般全端專案常見需求推論
- 灰階「關聯」小字 — 跨階段參照

附錄「視職務內容決定」的候補主題尚未確認是否需要，未編入正式階段。

## 已知未處理事項

- `curriculum.html` Phase 00 清單中的三項（code review 回饋、Conventional Commits、Merge vs Rebase）在 `git-checklist.html` 內沒有對應練習。
- `sql-practice.html` 的參考解答，原始碼註解標示已在 SQLite 3.45.1 驗證過，但本次整合未重新逐題執行驗證。
