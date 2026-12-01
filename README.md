# 錢錢闖關大冒險 💰

把記帳變成闖關遊戲的理財與支出分析 App（卡通搞怪風互動原型）。

## 功能
- **月初任務牆**：收入、控制支出、儲蓄、自訂挑戰四種任務，自動計算進度，達成時跳出搞怪鼓勵彈窗
- **收支紀錄**：日期、金額、分類、備註；支出分類「美食／娛樂／必要支出」＋自訂分類
- **支出分析（每月／每週）**：圓餅圖、分類比例、付款方式統計、花費排行、搞怪消費診斷；每週模式含每日花費長條圖與上週比較
- **收支紀錄進階**：支出付款方式（現金、轉帳、LINE Pay…可自訂）、跨月歸屬（如 12/5 入帳的 11 月薪水）、分兩次入帳
- **匯出圓餅圖卡（PNG）**：以 Canvas 繪製分享用圖卡並下載
- **多銀行 × 多項目儲蓄**：自訂銀行，儲蓄項目用選單挑選（備用金、緊急備用金、投資、美金…或自訂），顯示各銀行總額與項目占比
- **資料保存**：localStorage 自動存檔、趣味範例資料、JSON 匯出／匯入備份

## 技術
單一 `index.html`：React 18 + Tailwind CSS（CDN）＋ Babel Standalone，不需要建置步驟。

## 本機執行
直接用瀏覽器開啟 `index.html` 即可。

## 部署到 GitHub Pages
1. 把 `index.html`、`README.md`、`.nojekyll` 推到 repository 的 `main` 分支根目錄
2. 進入 repository → **Settings → Pages**
3. **Source** 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)`，按 **Save**
4. 約 1～2 分鐘後，網址會是 `https://<你的帳號>.github.io/<repository 名稱>/`

> 資料只存在使用者自己的瀏覽器裡（localStorage），換裝置請用 JSON 備份搬家。
