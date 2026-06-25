# 陸號行旅 · hotel6 — 旅館官方網站

台北萬華西門町背包客/小家庭旅館官方網站，採用一頁式設計，支援中英文雙語切換。

## 功能特色

- ✅ **一頁式網站** — 全內容在同一頁面，順暢滾動瀏覽
- ✅ **中英文雙語** — 點擊切換，所有內容同步轉換
- ✅ **3 家分館** — 本館、二館、三館，完整介紹
- ✅ **Google AdSense 就緒** — 已內含 AdSense 廣告區塊
- ✅ **後台管理系統** — 可修改 SEO 關鍵字、圖片連結、影片嵌入、訂房連結
- ✅ **圖片/影片連結插入** — 支援外部圖片網址和 YouTube/Vimeo 嵌入
- ✅ **訂房按鈕** — 連結到外部訂房平台（不涉及金流）
- ✅ **關於我們 / 聯絡我們** — 符合 AdSense 政策要求

## 檔案結構

```
hotel-website/
├── index.html          # 主網站（一頁式，中英文）
├── admin/
│   ├── index.html      # 後台管理介面
│   └── config.json     # 預設設定檔（參考用）
└── README.md           # 本文件
```

## 部署方式（GitHub Pages）

1. 在 GitHub 建立新 Repository（例如 `hotel6-website`）
2. 將所有檔案上傳到 Repository
3. 進入 Settings → Pages → 選擇 `main` 分支，根目錄 `/`
4. 等待幾分鐘，網站就會上線：`https://你的帳號.github.io/hotel6-website`

## 使用方式

### 前台網站 (index.html)
- 點擊右上角 `中文` / `EN` 切換語言
- 滾動瀏覽各區塊，或點擊導航列快速跳轉
- 點擊「立即訂房」按鈕前往外部訂房平台

### 後台管理 (admin/index.html)
- 透過網站導覽列的 ⚙ 圖示進入，或直接訪問 `admin/`
- 後台包含 6 個分頁：

| 分頁 | 功能說明 |
|------|---------|
| 🔍 SEO 關鍵字 | 修改網站標題、描述、關鍵字，提升搜尋排名 |
| 🖼 圖片管理 | 設定各區塊的圖片網址（支援外部連結） |
| 🎬 影片嵌入 | 插入 YouTube / Vimeo 嵌入碼 |
| 🔗 訂房設定 | 修改「立即訂房」按鈕的目標網址 |
| 📞 聯絡資訊 | 修改電話、Email |
| 📂 匯入/匯出 | 備份與還原所有設定 |

## Google AdSense 設定

1. 申請 Google AdSense 帳號
2. 在 `index.html` 中找到：
   ```html
   <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXX"></script>
   ```
3. 將 `ca-pub-XXXXXXXXXXXXXX` 替換為您的發布商 ID
4. 也可在後台管理 → SEO 分頁中修改

## SEO 最佳化建議

- 在後台 SEO 分頁中編輯關鍵字，包含中英文
- 建議關鍵字：台北住宿、西門町旅館、萬華背包客、hotel6、Taipei hostel
- 修改後儲存即可生效，Google 重新索引後排名會逐步提升

## 自訂圖片範例資源

預設使用 Unsplash 免費圖片，您可以在後台替換為自己的圖片：
- [Unsplash 旅館圖片](https://unsplash.com/s/photos/hotel-lobby)
- [Unsplash 房間圖片](https://unsplash.com/s/photos/hotel-room)
- [Unsplash 台北街景](https://unsplash.com/s/photos/taipei)

## 瀏覽器支援

- Chrome / Firefox / Safari / Edge 最新版本
- 行動裝置 RWD 響應式設計

---

© 2026 陸號行旅 hotel6
