# 名古屋・飛驒高山 9 天 8 夜冬季獨旅作戰儀表板（V8.5）

依據 **V8.5 古典手繪地圖・實戰強化版** 規格書打造之單檔靜態網頁（`index.html`），零後端、免建置工具，可直接部署至 **GitHub Pages**，並支援**有網路時自動更新即時資訊、離線時自動降級與本機儲存**。

## 核心特色

- **GitHub Pages 直接運行**：單一 `index.html`（已附 `.nojekyll`），無需 Node.js 或任何前端打包流程。
- **連線即時資訊同步**：
  - **5 大樞紐即時氣象（Open-Meteo / JMA 區域模型）**：連線時自動抓取名古屋、岐阜・犬山、飛驒高山・古川、新穗高（2,156m）與常滑・中部機場的即時溫度、當日高低溫、WMO 天氣狀態與風速（新穗高即時風速 ≥ 15 m/s 自動轉紅提醒切換 Day 5 Plan B），內建 8 秒逾時與離線優雅降級。
  - **即時 JPY → TWD 參考匯率**：連線時自動抓取最新日圓匯率（Open ExchangeRate API + Currency API 雙備援），支援一鍵套用至全站預算試算與記帳本。
  - **網路狀態偵測與本機快取**：自動偵測 `online` / `offline` 切換，最後一次更新的氣象與匯率自動快取至瀏覽器 `localStorage`。
- **完整 V8.5 七大分頁**：
  1. `路線圖＆每日行程 (D1–9)`：880×530 古典羊皮紙手繪插畫 SVG 雙面板地圖、零重疊節點、鍵盤無障礙切換、Day 5 Plan A / Plan B 應變、每日 Google Maps 轉乘導航與 `tenki.jp` 預報。
  2. `飛驒套票與交通攻略`：JR 東海飛驒套票攻略、4 組官方即時查詢連結與 ¥21,380 交通總表。
  3. `住宿樞紐策略`：3 大住宿樞紐卡（Google Maps ↗、官網 ↗、複製名稱與座標）與大行李寄放雙軌方案。
  4. `美食＆口袋名單比對`：6 組優選 vs. 避雷對照、地區篩選、無跳焦點關鍵字搜尋與 27 間美食卡（地圖 ↗、Tabelog ↗）。
  5. `預估花費＆旅途記帳本`：¥333,520 零誤差對帳試算、無跳焦點即時編輯、旅途記帳本與隨身日幣現金 ¥35,000 水位監控、CSV 匯出。
  6. `天氣・衣物準備＆清單`：5 大樞紐即時氣象＋3 種冬季情境模擬、4 層洋蔥穿搭、公休避雷、三星手機支付 4 大規範與 36 項互動清單。
  7. `隨身實戰工具`：10 張日文全螢幕大字指讀卡（即時取代護照姓氏＋自訂卡片）、8 組個人訂位代號收納盒與整站 JSON 備份／還原。

## 如何部署到 GitHub Pages

1. 在 GitHub 建立一個新的公開儲存庫（Repository），例如 `nagoya-trip-v85`。
2. 將本資料夾的 `index.html`、`.nojekyll` 與 `README.md` 推送至 `main` 分支：
   ```bash
   git init
   git add index.html .nojekyll README.md
   git commit -m "Deploy Nagoya V8.5 travel dashboard"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<你的repo名稱>.git
   git push -u origin main
   ```
3. 到 GitHub 儲存庫的 **Settings → Pages**，在 **Build and deployment** 選擇：
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
4. 點擊 **Save**，約 1 分鐘後即可透過 `https://<你的帳號>.github.io/<你的repo名稱>/` 開啟（手機也可「加入主畫面」當作隨身手冊使用）。
