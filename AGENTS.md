# Q版人物梗圖庫 — 專案開發規範 (`AGENTS.md`)

本文件定義「Q版人物梗圖庫」靜態網站的技術架構、資料結構、視覺規範與互動防呆規則。所有後續開發、AI 協作與功能擴充都必須嚴格遵守本文件規範。

---

## 1. 專案技術棧與限制

- **部署環境**：GitHub Pages（純靜態檔案託管，無後端伺服器、無資料庫）。
- **核心架構**：單頁式應用（SPA），所有程式邏輯集中於根目錄的 `index.html`。
- **允許依賴**：
  - 原生 HTML5 / CSS3 / Vanilla JavaScript（ES6+）
  - Tailwind CSS（透過官方 CDN 載入）
  - Lucide Icons（透過 unpkg CDN 載入）
- **嚴格禁止**：
  - 不可引入任何需要建置打包工具（如 Vite、Webpack、Rollup、Babel）的框架或模組語法。
  - 不可依賴後端 API 或伺服器端渲染才能運作的核心功能。
  - 必須同時支援透過 HTTPS（GitHub Pages）與本地直接開啟 `index.html` 瀏覽測試。

---

## 2. 目錄結構規範

```text
/
├── index.html          # 單頁式應用程式主體（含 initialData 與全部邏輯）
├── AGENTS.md           # 本專案架構與 AI 開發規範書
└── assets/             # 公開永久圖片資源資料夾（僅放靜態圖片檔）
    ├── cover-work.svg
    ├── cover-daily.svg
    └── ...
```

---

## 3. 資料與圖片儲存機制

### 3.1 雙層儲存架構
1. **公開永久資料（`initialData`）**：
   - 定義於 `index.html` 的 `<script>` 區塊內，格式為 `{ folders: Folder[], images: ImageItem[] }`。
   - 圖片應放置於 `assets/` 資料夾並使用**相對路徑**（如 `assets/meme-ok.png`），**嚴禁**將超長 Base64 字串寫入 `initialData`，以免編輯器卡頓或造成語法錯誤。
2. **本地暫存區（`localStorage`）**：
   - 鍵值固定為：`chibi_folder_store_v4`（不可隨意更動鍵名，避免舊資料遺失）。
   - 使用者在瀏覽器新增、編輯、刪除資料夾或圖片時，變更會即時寫入 `localStorage`。
   - 初始化流程：若 `localStorage` 無有效資料，則深拷貝 `initialData` 作為初始狀態。
3. **資料同步流程（匯出公開資料）**：
   - 導覽列提供「匯出公開資料」按鈕，將目前狀態轉為格式化 JSON，供維護者手動複製並覆蓋回 `index.html` 的 `initialData`。
   - 導覽列亦提供「重設為公開版」按鈕（需二次確認），清除 `localStorage` 並還原為 `initialData` 的公開狀態。

### 3.2 資料欄位 Schema（嚴禁任意改名或破壞相容性）

#### `Folder`（主題資料夾）
| 欄位 | 型別 | 必填 | 說明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 是 | 唯一識別碼（建議前綴 `folder_`，如 `folder_1734278400000`） |
| `name` | `string` | 是 | 資料夾顯示名稱（需經 `.trim()` 處理，不可為空字串） |
| `description` | `string` | 否 | 主題簡短說明（無內容時為 `""`） |
| `coverUrl` | `string` | 是 | 封面圖片路徑（相對路徑 `assets/...` 或測試暫存之 `data:image/...`） |
| `createdAt` | `string` | 是 | ISO 8601 時間戳記（如 `2026-12-16T00:00:00.000Z`） |

#### `ImageItem`（梗圖項目）
| 欄位 | 型別 | 必填 | 說明 |
| :--- | :--- | :--- | :--- |
| `id` | `string` | 是 | 唯一識別碼（建議前綴 `img_`，如 `img_1734278400001`） |
| `folderId` | `string` | 是 | 所屬資料夾 ID，必須對應存在的 `Folder.id` |
| `title` | `string` | 是 | 梗圖標題（需經 `.trim()` 處理，不可為空字串） |
| `note` | `string` | 否 | 梗圖備註或使用情境說明（無內容時為 `""`） |
| `imageUrl` | `string` | 是 | 圖片路徑（相對路徑 `assets/...` 或測試暫存之 `data:image/...`） |
| `createdAt` | `string` | 是 | ISO 8601 時間戳記 |

---

## 4. 視覺設計規範

- **色彩系統（溫暖琥珀色系）**：
  - 頁面背景：`bg-amber-50/40`（搭配溫暖米白基底 `#FFFDF9`）
  - 主強調色：`amber-500`、`amber-600`（主要按鈕、焦點框、計數標籤）
  - 次要底色與邊框：`amber-50`、`amber-100`、`amber-200`
  - 主要文字：`stone-800` / `stone-900`；次要說明文字：`stone-500` / `stone-600`
  - 危險操作（刪除）：`rose-500` / `rose-600`
- **圓角與陰影**：
  - 大卡片與 Modal：`rounded-3xl`
  - 按鈕、縮圖、輸入框：`rounded-2xl` 或 `rounded-xl`
  - 卡片使用柔和陰影 `shadow-sm` 搭配懸停過渡 `hover:shadow-md`
- **圖標系統（Lucide Icons）**：
  - 每次動態修改或重新渲染 DOM 後，**必須**呼叫 `renderIcons()`（內部安全檢查 `if (window.lucide) window.lucide.createIcons()`）。

---

## 5. SPA 視圖切換與狀態管理慣例

- **視圖容器**：
  - 首頁資料夾列表：`#foldersView`
  - 資料夾內部細節：`#detailView`
  - 所有視圖切換一律透過切換 Tailwind 的 `hidden` class 實作（不可用 `display: none` 以外的非標準隱藏方式破壞版面）。
- **全域 UI 狀態（`state`）**：
  - `currentView`: `'folders' | 'detail'`
  - `activeFolderId`: `string | null`（進入 `#detailView` 時必為有效的 `Folder.id`）
  - `folderSearch`: `string`（首頁資料夾搜尋關鍵字）
  - `imageSearch`: `string`（內頁梗圖搜尋關鍵字）
  - `lightboxImageId`: `string | null`（目前燈箱預覽中的圖片 ID）
- **新增頁面擴充規則**：
  1. 在 `<main>` 內新增獨立 `<section id="xxxView" class="hidden">`。
  2. 在 `switchView(viewName, options)` 中統一管理各 `<section>` 的 `hidden` class，確保同一時間只有一個主視圖顯示。
  3. 切換視圖後必須重設捲動位置（`window.scrollTo({ top: 0, behavior: 'smooth' })`）並重新繪製 Lucide 圖標。

---

## 6. UI 安全性、錯誤處理與防呆要求

1. **XSS 防護**：
   - 所有動態插入 HTML 的使用者文字（`name`、`description`、`title`、`note`）**必須**經過 `escapeHtml()` 跳脫處理。
   - 所有圖片 `src` 與下載連結**必須**經過 `sanitizeUrl()` 驗證，僅允許 `assets/`、`./`、`http://`、`https://`、`data:image/`。
2. **級聯刪除（Cascade Delete）**：
   - 刪除 `Folder` 時，**必須**連同該資料夾下所有 `folderId === deletedFolder.id` 的 `ImageItem` 一併移除，且刪除前必須顯示包含內部圖片數量的確認彈窗。
3. **空狀態處理（Empty States）**：
   - 首頁無資料夾、資料夾內無圖片、或搜尋無符合結果時，皆須顯示友善的空狀態提示與引導按鈕。
4. **`localStorage` 容量保護**：
   - 寫入 `localStorage` 必須包裹 `try / catch`，若發生 `QuotaExceededError`，應透過 Toast 明確提示使用者圖片過大或暫存空間已滿，不可靜默失敗。
5. **表單驗證**：
   - 資料夾名稱與梗圖標題為必填；新增圖片時必須提供檔案或有效圖片路徑，未通過驗證時於表單內顯示清楚的錯誤提示。
6. **圖片載入容錯**：
   - 所有 `<img>` 標籤須具備 `onerror` 容錯處理，避免圖片檔案遺失時出現破圖。
7. **下載相容性**：
   - 下載按鈕需同時支援同源靜態檔（`assets/...`）與本地上傳的 `data:image/...` Data URL，並自動依圖片標題產生乾淨的下載檔名。
