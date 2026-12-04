# 承智教育管理系統 - 開發規範 (PROMPT.md)

## 核心設定
- **架構**：GitHub Pages (HTML) + 單一 GAS Web App + Google Sheets
- **GAS 網址**：(`https://script.google.com/macros/s/AKfycbzGAHgtncmlUEllkPl_CwRzsVcVg1z_d8r17XPXWjU6zLSoKXd6z5XTR9Gz6nC7lZkTvQ/exec`)（預留常數 `const GAS_URL = "";`）
- **註解**：全程式碼（HTML / CSS / JS / GS）附簡潔單行繁體中文註解（`//` 或單行 `/* ... */`），**禁用多行 JSDoc**

---

## 一、 視覺配色與獨立樣式 (HTML / Tailwind CSS)

### 1. 資源與樣式獨立（禁用 `:root` 全域變數）
- **引入**：FontAwesome 6.5.1 CDN (`https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css`)、Google Fonts Noto Sans TC
- **獨立微調**：每個 UI 容器設獨立 Class（如 `.header-bar`、`.login-card`），所有 `padding`、`margin`、`color`、`font-size`、`border-radius` 直接宣告於自身 Class 內
- **捲動條美化**：統一細捲動條（寬 `5px`、圓角軌道、滑塊 `#CBD5E1`、Hover `#94A3B8`）

### 2. 四大系統主題配色（預設：深藍專業風）
- **深藍專業**：主 `#1E468A` | 懸停 `#1E3A8A` | Header淺字 `#BFDBFE` | 淺底 `#EFF6FF` | Focus `#3B82F6`
- **翠綠親和**：主 `#059669` | 懸停 `#047857` | Header淺字 `#A7F3D0` | 淺底 `#ECFDF5` | Focus `#10B981`
- **暖橙活力**：主 `#EA580C` | 懸停 `#C2410C` | Header淺字 `#FED7AA` | 淺底 `#FFF7ED` | Focus `#F97316`
- **極簡石墨**：主 `#334155` | 懸停 `#1E293B` | Header淺字 `#CBD5E1` | 淺底 `#F8FAFC` | Focus `#64748B`
- **通用材質與文字**：底色 `#F1F5F9` | 卡片 `#FFFFFF` + 1px `#E2E8F0` + `rounded-[10px]` + `shadow-sm` | 主字 `#1E293B` | 次字 `#64748B`

### 3. 四大情境提示色組（Alert / Badge / 燈號）
- **成功／可觀看／已到班（翠綠）**：底 `#ECFDF5` | 框 `#A7F3D0` | 字 `#047857` | 燈 `#10B981`
- **警告／待處理／未解鎖（琥珀黃）**：底 `#FFFBEB` | 框 `#FDE68A` | 字 `#B45309` | 燈 `#F59E0B`
- **錯誤／已過期／異常（珊瑚紅）**：底 `#FEF2F2` | 框 `#FECACA` | 字 `#B91C1C` | 燈 `#EF4444`
- **資訊／進行中／公告（天藍）**：底 `#EFF6FF` | 框 `#BFDBFE` | 字 `#1D4ED8` | 燈 `#3B82F6`

---

## 二、 統一公版骨架與雙軌版面規劃

### 1. 版面雙軌制（依任務目標指定擇一套用，全元素皆須具備自適應縮放功能）
- **模式 A｜電腦／平板版（預設：單頁滿版、高資訊密度 Compact Density）**：
  - **視窗鎖定**：`html, body` 設 `height: 100dvh; overflow: hidden; display: flex; flex-direction: column;`（嚴禁外部捲軸）
  - **主工作區**：`w-[99%] max-w-[99%] mx-auto flex-1 min-h-0 py-2 px-1 flex flex-col gap-2.5`
  - **局部捲動與尺寸尺**：卡片內距 `p-3`、間距 `gap-2.5`；僅清單或表格內部設 `flex-1 min-h-0 overflow-y-auto`；輸入框與操作鈕統一等高 `h-[38px]`、`rounded-[6px]`、`text-[14px]`；表格儲存格 `py-1.5 px-2.5`
  - **字級自適應**：所有標題、內文、表格與重點數據皆採 `clamp(最小值, min(vw, vh), 最大值)` 動態縮放
- **模式 B｜手機操作版（Mobile-First：禁止左右橫滑、開放垂直上下捲動）**：
  - **視窗捲動設定**：`html, body` 鎖定 `overflow-x: hidden;`（嚴禁左右橫向滑動），開放 `min-h-[100dvh] overflow-y-auto flex flex-col`（自然垂直上下捲動，防手機虛擬鍵盤彈出遮擋操作區）
  - **主工作區**：垂直單欄佈局 `w-[96%] max-w-[540px] mx-auto flex-1 py-2.5 flex flex-col gap-3`
  - **觸控熱區與自適應**：保留全元素流體寬度與 `clamp()` 字級自適應；輸入框與按鈕統一放大為 `h-[44px]` 方便單手點擊，輸入框字級設 `text-[16px]`（防 iOS 自動放大）；資料清單改採垂直卡片呈現，避免寬版橫向表格
  - **手機互動微調**：關閉滑鼠 Hover 上浮，改採點擊縮放回饋（`active:scale-95`）；一般表單送出後預設收起鍵盤（`blur()`）避免遮擋提示（除非指定連續掃碼）
- **共用元件與版權列**：
  - 狀態徽章（Badge）統一 `rounded-full px-2 py-0.5 text-[12px] font-medium`
  - **資料列可用／停用狀態**：可用項目白底 `hover:bg-[#F8FAFC]` + 翠綠徽章 + 主色操作鈕（高 `h-[32px]`）；停用／過期項目整列 `bg-[#F1F5F9] opacity-65` + 珊瑚紅徽章 + 操作鈕 `disabled`
  - **底部版權列**：頁面最底配置高 `24px`、`text-[12px] text-[#64748B]`，顯示 `© 2026 承智教育 承智補習班版權所有`

### 2. 公版 Header Bar（嚴禁更動高度、字級與防擠壓結構，僅替換 `[子系統名稱]` 與右側按鈕）

    <header class="header-bar w-full h-[64px] bg-[#1E468A] text-white px-3 sm:px-5 flex items-center justify-between shadow-md shrink-0">
      <div class="header-title-group flex items-center gap-2.5 min-w-0 flex-1">
        <i class="fa-solid fa-graduation-cap text-[22px] text-[#BFDBFE] shrink-0"></i>
        <h1 class="text-[clamp(18px,2.2vw,24px)] font-[600] tracking-wide truncate">
          承智教育 <span class="text-[#BFDBFE] mx-1 font-normal">|</span> [子系統名稱]
        </h1>
      </div>
      <div class="header-actions flex items-center gap-2 sm:gap-3 shrink-0">
        <div id="statusBadge" class="status-badge flex items-center gap-1.5 bg-[#16356B] px-2.5 py-1 rounded-full text-[13px] font-medium text-[#BFDBFE]">
          <span id="statusDot" class="w-2 h-2 rounded-full bg-[#10B981]"></span>
          <span id="statusText">系統連線中</span>
        </div>
        <button type="button" class="header-btn h-[36px] px-2.5 sm:px-3 bg-[#2855A1] hover:bg-[#1E3A8A] text-white text-[13px] rounded-[6px] flex items-center gap-1.5 transition-all">
          <i class="fa-solid fa-rotate-right text-[13px]"></i>
          <span class="hidden sm:inline">重新整理</span>
        </button>
      </div>
    </header>

### 3. 公版 Login Modal（需驗證身分之系統統一套用）

    <div id="loginModal" class="login-overlay fixed inset-0 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center z-50">
      <div class="login-card bg-white w-[92%] max-w-[400px] rounded-[12px] p-6 shadow-xl border border-[#E2E8F0]">
        <div class="login-header flex flex-col items-center text-center mb-5">
          <div class="w-12 h-12 rounded-full bg-[#EFF6FF] text-[#1E468A] flex items-center justify-center mb-2.5">
            <i class="fa-solid fa-user-shield text-[22px]"></i>
          </div>
          <h2 class="text-[20px] font-bold text-[#1E293B]">承智教育 | [子系統名稱]</h2>
          <p class="text-[13px] text-[#64748B] mt-1">請輸入驗證資訊以繼續操作</p>
        </div>
        <div class="login-form flex flex-col gap-3">
          <input type="text" id="loginInput1" placeholder="請輸入帳號或學號" class="login-input w-full h-[42px] px-3.5 text-[16px] border border-[#CBD5E1] rounded-[8px] focus:outline-none focus:border-[#1E468A] focus:ring-2 focus:ring-blue-500/20">
          <button type="button" id="loginSubmitBtn" class="login-btn w-full h-[44px] mt-1 bg-[#1E468A] hover:bg-[#1E3A8A] text-white text-[15px] font-medium rounded-[8px] shadow-md transition-all flex items-center justify-center gap-2">
            <span>確認登入</span>
          </button>
          <div id="loginErrorMsg" class="hidden text-[13px] text-[#B91C1C] bg-[#FEF2F2] border border-[#FECACA] rounded-[6px] px-3 py-2 text-center"></div>
        </div>
      </div>
    </div>

---

## 三、 UX 互動與前端資安

### 1. 互動體驗
- **口語文案**：全介面採日常口語，**嚴禁出現「API、快取、資料庫、後端、暫存」等工程術語**
- **鍵盤與防連點**：Focus 亮主色光暈；電腦版表單按 `Enter` 送出後清空並 Focus 輸入框；行內編輯按 `Enter` 觸發 `blur()` 自動存檔不清空；按鈕送出中鎖定並顯示 Loading 轉圈，僅局部刷新 DOM
- **提示與音效**：一般訊息用圓角 Alert，重大異常彈 `alert()`；需響鈴系統於 Header 右側設「點擊啟用音效（`#F59E0B`）」按鈕，點擊解鎖後轉為「音效已就緒（`#10B981`）」

### 2. 隱私與資安
- **本機儲存分級**：純前端工具（無個資、無 API）可用 `localStorage`（讀寫與 `JSON.parse` 需包 `try...catch`）；含帳密、學生個資或機密資源之系統**嚴禁使用 `localStorage` 或 `sessionStorage`**
- **機密頁面防護（按需啟用）**：禁用反白（`user-select: none`）、右鍵（`contextmenu`），攔截 `F12`、`Ctrl+Shift+I/J/C`、`Ctrl+U/S/P/A`

---

## 四、 後端極簡模組架構 (GAS)

### 1. 兩段式直線架構與共用資料庫（無 Config 檔、無 API Key）
- **總機 (`Code.gs`)**：
  - 資料庫總表（前端嚴禁出現任何 Sheet ID）：

        const DB = {
          Student_list: {
            id: "1FDQPC90TWdGoOQwkSvxhXyMQhowOhLAlF9YG5JXeHGw",
            tab: "學生資料"
          },
          Class_list: {
            id: "1FDQPC90TWdGoOQwkSvxhXyMQhowOhLAlF9YG5JXeHGw",
            tab: "班級資料"
          },
          Makeup: {
            id: "1tgCEMRHu_c2Ugo6D-Cjq_7ZZLUjE0DsU7RD6cs7YgmM",
            tab: "補課系統設定"
          },
          Checkin_log: {
            id: "1FDQPC90TWdGoOQwkSvxhXyMQhowOhLAlF9YG5JXeHGw",
            tab: "打卡紀錄"
          },
          Schedule_log: {
            id: "1FDQPC90TWdGoOQwkSvxhXyMQhowOhLAlF9YG5JXeHGw",
            tab: "排課與上課日誌"
          }
        };

  - `doGet()`：回傳 `{ success: true, code: 200, message: "API 運作正常" }`
  - `doPost()`：內建 `LockService.getScriptLock()`，透過 `actions` 字典直接呼叫對應函式
- **功能模組 (`[功能].gs`)**：直接依功能命名獨立函式（如 `CheckIn`、`Makeup`），產出時列出需貼入 `Code.gs`（`actions` 與新增之 `DB`）的擴充程式碼；`actions` 右側僅寫函式名稱（如 `checkIn: CheckIn`），**不加 `()`**，末項不加逗號

### 2. 個資隔離與效能加速
- **最小化回傳**：後端過濾後僅回傳前端必要欄位與筆數，嚴禁整表輸出
- **精準批次讀寫**：嚴禁迴圈內單格讀寫；讀取採精準範圍（`getRange(2, 1, lastRow - 1, neededCols).getValues()`），寫入採 `setValues()` 或 `appendRow()`
- **安全快取 (`CacheService`)**：高頻靜態對照表優先使用 `CacheService.getScriptCache()`（設短效期如 600 秒）加速，資料有異動時同步清除對應快取鍵值
- **統一格式**：回傳 `{ success, code, data, message, timestamp }`（`GMT+8 yyyy-MM-dd HH:mm:ss`），全邏輯包覆 `try...catch...finally`

---

## 五、 前後端串接協定（有後端系統適用；純前端工具嚴禁引入）
- **請求規格（避開 CORS 預檢）**：

      fetch(GAS_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        redirect: "follow",
        body: JSON.stringify({ action, data })
      })

- **狀態分流**：`code === 200` 顯示成功 Alert；`400 / 404` 顯示警告 Alert；`500` 或斷線彈 `alert()` 並更新 Header 狀態燈號
