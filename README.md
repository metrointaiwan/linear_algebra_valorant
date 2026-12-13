# VALORANT 線代專題：雙視角 3D 投影與爆頭判定實驗室

這是一個純前端（HTML / CSS / JavaScript）製作的互動式線性代數教學網站，不需任何後端或編譯步驟，即可直接於本機瀏覽器開啟或部署到免費靜態網站託管服務。

## 線上展示方式（3 種免費部署）

### 方法 1：Netlify Drop（最快，免註冊 CLI）
1. 前往 https://app.netlify.com/drop
2. 直接將整個 `valorant-3d-lab` 資料夾拖曳到網頁上，幾秒內即可獲得公開網址。

### 方法 2：GitHub Pages
1. 在 GitHub 建立一個公開 Repository，上傳 `index.html`。
2. 到 Repository 的 **Settings → Pages**。
3. Source 選擇 `Deploy from a branch`，Branch 選 `main` / `/ (root)` 後按 Save，即可產生 `https://<帳號>.github.io/<專案名>/` 網址。

### 方法 3：本機預覽
- 直接雙擊 `index.html` 用瀏覽器開啟，或於資料夾中執行：
  ```bash
  python -m http.server 8000
  ```
  接著開啟 `http://localhost:8000`。
