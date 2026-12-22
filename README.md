# 高雄大學科學傳播社 官方網站

> 做酷科技，把科學帶出去。MAKE. SHARE. CREATE.

使用 [Astro](https://astro.build) 製作的靜態網站，部署在 GitHub Pages。
**新增活動不用改程式**，只要新增一個 Markdown 檔。

## 本機預覽

需要 Node.js 20 以上。

```bash
npm install      # 第一次才需要
npm run dev      # 開啟 http://localhost:4321
npm run build    # 輸出到 dist/
```

## 幹部最常做的事

### 更新家長專區與 LINE 連結

固定入口為 `/parents/`，各期沿用同一網址。LINE 可直接連到 `#camp`（營隊）、`#courses`（課程與費用）、`#registration`（報名流程）、`#gallery`（成果）、`#team`（團隊）或 `#faq`（接送、安全與退費）。

1. 編輯 `src/data/camp.ts`。逐項核對日期、招生年級、費用、課程、名額、表單、簡章、官方 LINE、繳費步驟和 FAQ。師資只填可公開且已確認的資訊。
2. 將新一期核准的 PDF 與同版 PNG 預覽放入 `public/camps/`，使用新檔名並更新 `poster`、`preview`。核對海報 QR Code 和頁面連結是否指向同一份表單與官方 LINE。
3. 目前表單與簡章的匯款戶名、退費匯費負擔說明不一致。兩份來源統一後，才清空 `paymentNote` 並更新退費問答。網站不存放匯款帳號或報名資料。
4. 執行 `npm run build`、`npm run preview`，在手機與桌面檢查連結。截止後請更新報名說明，勿沿用舊梯次繳費指示。

### 1. 新增一個活動／專案

1. 複製 `src/content/projects/_TEMPLATE.md`
2. 改檔名，例如 `2027-summer-camp.md`（英文小寫＋連字號，**檔名就是網址** → `/projects/2027-summer-camp`）
3. 填寫欄位（範本裡每個欄位都有說明），活動內容寫在 `---` 下方
4. 照片放到 `public/images/projects/<資料夾>/`，在 `coverImage`、`gallery` 填路徑
5. commit + push 到 `main`，約 1～2 分鐘後網站自動更新

新增後，**Projects、Archive、首頁最新活動、相關活動** 都會自動出現。

| category | 顯示為 |
| --- | --- |
| `school` | 校園科學教育 |
| `outreach` | 科普推廣 |
| `workshop` | 工作坊 |
| `event` | 大型活動協作 |
| `member` | 社員專案 |

> ⚠️ 不是高雄大學科學傳播社主辦的活動，`involvement` 請寫「活動協作」「活動支援」或「志工／工作人員」，不要寫「主辦」。

### 2. 照片原則

- 優先：**人在做事情**（教學、操作、實驗、討論）→ 成果物 → 活動現場 → 大合照放最後
- 上傳前先壓縮成 **WebP**、寬度 1600px 以內（可用 [squoosh.app](https://squoosh.app)）
- 沒有照片的地方網站會顯示藍色佔位圖，提醒要補照片

### 3. 更改社課時間、Email、IG、表單

全部在 `src/data/site.ts`：

- `email`、`instagram`、`instagramHandle`
- `meeting`（時間、地點、招募對象）
- `formEndpoint`：到 [Formspree](https://formspree.io) 建立免費表單後貼上網址；留空則合作表單會開啟訪客的 Email 軟體
- `gaId`：Google Analytics 4 評估 ID
- `mapPoints`：首頁地圖上的學校位置

FAQ 在 `src/pages/join.astro` 最上面的 `faq` 陣列。

### 官網流量與營隊宣傳

GA4 使用 `src/data/site.ts` 的 `gaId`，預設僅在正式網域收集資料。若更換網域，請同步調整 `gaHost` 和 GA4 串流網址。建置時可用 `PUBLIC_GA_ID` 指定測試資源並允許本機測試。若沒有設定 ID，網站不載入分析程式，也不顯示分析設定。訪客可從頁尾「隱私權與流量分析設定」停用，此選擇保存在目前的瀏覽器。

自訂事件集中在 `src/components/Analytics.astro`，依連結目的地判斷。換季更新 `src/data/camp.ts` 就會套用新網址。

| 事件 | 記錄的操作 |
| --- | --- |
| `camp_register_click` | 點擊線上報名表 |
| `camp_line_click` | 點擊營隊官方 LINE |
| `camp_brochure_click` | 點擊活動簡章 |
| `camp_poster_download` | 點擊開啟海報 PDF，無法確認是否存檔 |
| `instagram_click` | 點擊社團 Instagram |
| `join_club_click` | 點擊加入我們頁面的入口 |

2027 寒假營隊宣傳連結使用 `/parents/?utm_source=instagram&utm_medium=social&utm_campaign=winter_camp_2027`。依管道更換來源和媒介，保留同一活動名稱。不要在網址或事件參數放姓名、電話或表單答案。

在 GA4 依「工作階段廣告活動」篩選 `winter_camp_2027`，再按「工作階段來源/媒介」分組。比較各管道時，以同一管道中曾點擊報名表的使用者數除以進站使用者數。重複點擊會增加事件次數，同一位使用者也可能出現在多個管道，合計請用報表的去重總計。實際完成報名人數請另查 Google 表單。

## 部署到 GitHub Pages（第一次）

1. 在 GitHub 建立 repo（例如 `nuk-scicomm`），把這個資料夾 push 上去
2. Repo → **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**
3. 之後每次 push 到 `main` 都會自動部署（設定在 `.github/workflows/deploy.yml`）
4. 網址會是 `https://<帳號>.github.io/<repo名稱>/`，網址前綴會自動處理

使用自訂網域：在 `public/` 放一個 `CNAME` 檔，內容寫網域名稱，並在 Pages 設定中填入同樣網域。

## 專案結構

```
src/
├── content/projects/   ← 所有活動與專案（Markdown）
├── data/               ← site.ts 全站資訊、journey.ts 成長路徑、nav.ts 選單
├── pages/              ← 各頁面（index / projects / join / collaborate / archive / about）
├── components/         ← 共用元件
├── layouts/Layout.astro← SEO、Open Graph、GA
└── styles/global.css   ← 顏色、字體等設計變數
public/                 ← 圖片、favicon、og-image.png
```

## 目前待補（上線前）

- [ ] `src/data/site.ts` 的 Email 換成正式資訊
- [ ] 所有活動的實際照片、日期、成果數據（標示 ✏️ 的段落）
- [ ] Greenmind 的正式介紹與外部連結
- [ ] 大型活動的主辦單位名稱
- [ ] FAQ 中標示「待確認」的答案
- [ ] 正式社團 Logo（目前 `src/components/Logo.astro` 為暫用圖形）
