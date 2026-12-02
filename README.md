[readme.md](https://github.com/user-attachments/files/35718781/readme.md)
#一頁式網站

行動版優先（Mobile-First）的響應式一頁式個人履歷與工程師作品集網站，完全使用原生 HTML、CSS 與 JavaScript 建置，不依賴任何外部前端函式庫。

## 專案特色與功能

- **行動版優先 RWD 設計**：從手機小螢幕延伸至平板與桌面版面，搭配流體字級（`clamp()`）、固定導覽列、行動版滑出抽屜選單與無障礙鍵盤操作（支援 `Escape` 關閉與 `prefers-reduced-motion`）。
- **深色／淺色配色切換**：預設跟隨系統偏好，並透過 `localStorage` 記住使用者的主題選擇。
- **可開關背景音樂**：內建原生 HTML5 `<audio>` 播放器（預設不自動播放），於頂部導覽列與主視覺區塊提供播放／暫停與靜音控制。
- **互動式履歷與協作視角**：
  - 專業技能支援「全部技能／後端／前端／資料庫」分類聚焦篩選。
  - 「實務協作與交付視角」提供產品與後台、前端與介面、第三方金流、遊戲與外部廠商四種視角切換。
  - 支援一鍵複製履歷重點摘要與社群連結（Facebook、Instagram、LinkedIn）快速前往。
- **洽談合作表單與 Google 試算表串接**：點擊右上角「洽談合作」可開啟互動表單視窗，進行欄位驗證、合作項目類型選擇，並透過 Google Apps Script（GAS）Web App 將資料寫入綁定的 Google 試算表（採用 `text/plain;charset=utf-8` 與 `redirect: "follow"` 避開瀏覽器 CORS `OPTIONS` 預檢問題）。
- **SEO / GEO / AEO 結構化架構**：
  - **SEO**：包含語系宣告（`zh-Hant-TW`）、Meta Description、Canonical、Open Graph 與 Twitter Card。
  - **GEO**：內建 JSON-LD `@graph` 知識圖譜，串聯 `ProfilePage`、`Person`（含 `sameAs`、`knowsAbout`、`hasOccupation`）與 `FAQPage`。
  - **AEO**：提供語意化 `<dl>` 核心能力快覽與 `<details><summary>` 常見問題結構。

## 專案結構

目前專案以單一檔案為主，方便直接部署於 GitHub Pages、Netlify、Vercel 或任何靜態網頁主機：

```text
.
├── index.html   # 完整網頁結構、樣式、SEO/GEO/AEO JSON-LD 與原生 JS 互動邏輯
└── README.md    # 專案說明文件
```

## 本地預覽與部署方式

### 1. 本地瀏覽
由於本專案為純靜態網頁，可直接以瀏覽器開啟 `index.html`，或使用任意本機靜態伺服器啟動：

```bash
# 使用 Python 啟動本機伺服器
python3 -m http.server 8080
```

啟動後於瀏覽器開啟 `http://localhost:8080`。

### 2. 部署至 GitHub Pages
1. 將 `index.html` 與 `README.md` 推送至您的 GitHub Public Repository（例如 `main` 分支）。
2. 前往 GitHub 儲存庫的 **Settings → Pages**。
3. 在 **Build and deployment** 的 **Source** 選擇 **Deploy from a branch**，指定 `main` 分支與 `/ (root)` 資料夾後儲存。
4. 等待部署完成即可透過 GitHub Pages 網址公開瀏覽。

## Google Apps Script 串接與公開儲存庫注意事項

- **最小權限原則（`@OnlyCurrentDoc`）**：搭配的 Google Apps Script 建議加上 `@OnlyCurrentDoc` 註解宣告，限制腳本僅能存取當前綁定的試算表。
- **公開 Repo 網址設定建議**：`index.html` 中已串接表單送出端點（`GAS_WEB_APP_URL`）。若您希望在公開儲存庫中避免硬編碼特定部署網址，或未來更換新的 GAS 部署網址，可於 `index.html` 的 `<script>` 區塊中更新 `GAS_WEB_APP_URL` 常數，並確認 GAS 部署權限設定為「執行身分：我」、「誰可以存取：所有人」。
- **外部資源可用性**：形象照與背景音樂目前使用外部網址載入，若遇到網路或來源主機存取限制，頁面皆備有對應的狀態提示與備援操作。

