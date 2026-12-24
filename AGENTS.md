# slides-audience

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

全域技能 `audience-wordcloud`（即時文字雲頁）與 `audience-poll`（即時投票頁＋統計圖表）的正本，在 `skills/`。給定參數就產生一份可獨立部署的單檔 HTML，供其他專案（例如 `slides-html` 的簡報）放 QR Code 連過去。

產出的互動頁放在呼叫端專案的資料夾，本 repo 只留模板。根目錄的 `wordcloud.html`／`poll.html` 是本 repo 的示範頁。`firestore.rules` 是所有互動頁共用的安全規則正本（Firebase 專案 `word-cloud-c0bfe`）。

## 待辦

- [ ] 使用者本人用一般瀏覽器在線上頁面實測管理者登入、刪除個別字詞、清除全部（管理者登入制上線後還沒實測過）

## 專案專屬規則

**線上服務（已發出去的頁面都靠這些，改壞會同時靜默失效）**

- `firestore.rules` 的 `/clouds/{cloudId}/words/` 與 `/polls/{pollId}/votes/` 兩個區塊不可刪。一條規則涵蓋所有頁面，新增頁面不必改規則、不必部署。規則裡的欄位規格（`hasOnly`、長度與次數上限）要與 `skills/*/assets/*.html` 的對應常數一致，改一邊就要改另一邊
- `/admin_auth/` 寫入規則裡的 `== get(.../config/admin).data.passwordHash` 不可拿掉。管理者登入靠「寫得進去＝密碼正確」驗證；拿掉後錯的密碼也能登入，要到按刪除才發現
- 管理密碼沒有速率限制，可被暴力嘗試，這是已接受的風險（根治要 Cloud Functions 與 Blaze 方案），不要當成待修的錯誤
- Firebase 專案 ID `word-cloud-c0bfe` 不可改，也不要開新專案搬家：config 寫死在每份已發出的 HTML 裡，搬了全部失效
- `/decks/` 規則與頂層 `words` 集合、舊文字雲正式站（`index.html`／`index.css`／`app.js`）已刪除，不要救回來。根目錄若又冒出這三個未追蹤的檔，是雲端硬碟同步回來的殘檔
- Cloud Firestore 已開 App Check Enforce：前端要先 `initializeAppCheck()`，而且在 `getFirestore()`／`getAuth()` 之前。規則在 Playground 測起來 allow、實際請求卻回 403，就是 App Check 擋的，不是規則錯
- 換網域要同步改四處：頁面的 `APP_CHECK_HOSTS`、reCAPTCHA 主控台網域清單、Firebase Console 的 App Check 設定、Firebase API key 的 referrer 限制。漏改會靜默失敗
- 部署規則、改 Console 設定、清線上資料之前先問使用者

**驗證**

- 不要用自動化瀏覽器（Browser pane、Playwright 等）驗線上頁面：reCAPTCHA 分數太低，App Check 回 403，畫面卡在「連線驗證中…」，那是 Enforce 正常運作。線上健康與否只看 Firebase Console → App Check → Metrics，或請使用者用一般瀏覽器開
- 本機開頁面走離線示範模式（各頁的 `DEMO_HOSTS`：`localhost`／`127.0.0.1`／`file://`），管理密碼固定 `demo`，不碰線上資料。不要為了本機測試去放寬 API key 的 referrer 限制
- `python -m http.server` 不送 Cache-Control，改完沒反應先硬重新整理
- 自動化瀏覽器裡 `requestAnimationFrame` 可能不觸發，Chart.js 的畫布會是空的。要驗像素就手動 `chart.draw()`。文字雲不受影響
- 驗文字雲有沒有漏畫，監聽 `wordclouddrawn` 事件讀 `detail.drawn`，不要看截圖
- Firestore Emulator 需要 Java 21 以上。沒有就用 Firebase MCP 的 `firebase_validate_security_rules` 驗語法，並說明沒做 Emulator 測試

**模板與示範頁**

- 根目錄的示範頁是模板的產物。要改版面或行為就改 `skills/*/assets/*.html`，再重新產生示範頁；改完說「同步技能」
- 兩個模板是各自獨立的程式碼。兩邊都該有的修正（安全性、App Check 初始化順序）要各改一次
- 文字雲桌機版（≥901px）用 `height: 100vh` 框住版面，排行榜靠自己的捲軸。改左欄內容前先確認 `.stat-container` 沒被壓到 0
- 標誌以 base64 PNG 內嵌，每份 HTML 有兩處（`<link rel="icon">` 與 `<img class="logo-mark">`），換標誌兩處都要換。母檔在各技能的 `assets/logo.png`，內嵌前降到 180px 並量化成 128 色
- 示範頁的 `demo_cloud_20260805`／`demo_poll_20260805` 是測試用 id，正式上課一律另外產生新頁面、換新 id

**GitHub Pages**

- 設定是 `build_type: workflow`，push 到 `main` 就部署，而且整個 repo 根目錄都會上線
- `deploy-pages` 顯示 failure 或 timeout 不代表沒上線。判斷線上是哪一版，用 `curl` 抓線上頁面與 `git show <sha>:<檔案>` 比對
- 部署卡住要重跑完整的 `workflow_dispatch`，不要 `gh run rerun --failed`（會撞同名 artifact）。連續卡住就停手等 Pages 後端恢復，不要為此改 HTML

**安全與隱私**

- 可以進 repo 的只有兩樣：Firebase Web API key（已設 referrer 限制）與 reCAPTCHA v3 site key。secret key、Admin 憑證、token、明文密碼都不進 repo
- 管理密碼只以 SHA-256 雜湊存在 Firestore `config/admin`，用 `tools/set-admin-password.mjs` 產生
- 不儲存學生真名，正式資料只用班級代號與座號

## 工作約定

- 同步：GitHub `changyiwu/slides-audience`（公開）；Obsidian 筆記 `slides-audience/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
