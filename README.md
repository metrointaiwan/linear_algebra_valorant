# VALORANT 線代專題：雙視角 3D 投影與爆頭判定實驗室

這是一個純前端（HTML / CSS / JavaScript）製作的互動式線性代數專題簡報與 3D 教學網站，開啟 `index.html` 預設顯示 13 頁專題簡報，並可一鍵切換至「3D 互動實驗室 Demo」，不需任何後端或編譯步驟，即可直接於本機瀏覽器開啟或部署到免費靜態網站託管服務。

## 核心線性代數內容導覽

### 1. 透視投影與齊次座標（Slide 04）
- 透過 $4 \times 4$ 齊次投影矩陣將 3D 座標 $(x, y, z, 1)^T$ 轉換為 $(x', y', z', w)^T$，並令 $w = z$ 進行透視除法 $(x'/w, y'/w) = (x/z, y/z)$，產生「近大遠小」的立體視覺效果。

### 2. 牆角近大遠小與交戰「角度優勢」幾何模型（Slide 05 · 內建互動式探頭模擬器）
本網站已於 **Slide 05** 內建**互動式牆角探頭模擬器**（支援直接拖曳玩家 A / B 圓圈、調整離牆角距離與探頭量，以及「播放同步探頭」動畫），結合透視投影「近大遠小」原理解釋 FPS 交戰中「離牆角越遠越先看到對手」的角度優勢（Angle Advantage）：

#### 幾何變數定義
- $d_A, d_B$：玩家 A（遠離牆角）與玩家 B（靠近牆角）中心到牆角之距離（$d_A > d_B$）。
- $r$：玩家身體圓圈半徑（眼睛中心至最外側肩膀圓點之半身寬度）。
- $x_{\text{遮擋}}$：牆角在玩家 B 身上造成的視線遮擋寬度。
- $\Delta x_{\text{暴露}}$：玩家 B 超出遮擋線、實際暴露在玩家 A 視野中的身體寬度。
- $f, z$：$f$ 為虛擬攝影機焦距；$z = d_A + d_B$ 為兩名玩家之間的總深度距離。
- $\theta_A, \theta_B$：牆角切線（實線）與中心視線（虛線）之夾角；夾角越小代表橫拉時越快露出身體。

#### 公式推導
1. **對頂角相似三角形（牆角遮擋寬度）**
   $$\frac{x_{\text{遮擋}}}{d_B} = \frac{r}{d_A} \implies x_{\text{遮擋}} = r \cdot \frac{d_B}{d_A}$$
2. **玩家 B 實際暴露的 3D 身體寬度（$d_A > d_B$）**
   $$\Delta x_{\text{暴露}} = r - x_{\text{遮擋}} = r \left(1 - \frac{d_B}{d_A}\right) > 0$$
3. **投影至玩家 A 2D 螢幕的像素寬度（透視除法 $\div z$）**
   $$\Delta x'_{\text{螢幕}} = f \cdot \frac{\Delta x_{\text{暴露}}}{z} = \frac{f \cdot r \left(1 - \frac{d_B}{d_A}\right)}{d_A + d_B}$$
4. **視線切線與中心線夾角對比（雙射線模型）**
   $$\tan(\theta_A) \approx \frac{r \left(1 - \frac{d_B}{d_A}\right)}{d_A + d_B} < \tan(\theta_B) = \frac{r}{d_A}$$

> **物理結論**：因透視除法除以深度 $z$，貼牆者（B）眼中的牆角被高度放大而遮蔽視野；遠牆者（A）與牆角深度比值接近 1，故能先看見 B 暴露的身體。

### 3. 2D 轉 3D 反投影與雙視角爆頭判定 Demo（Slide 06–13 & 互動實驗室）
- 支援第一人稱透視／正交投影切換、動態 AABB 粗篩框，以及以 Hitbox 中心為原點近距離旋轉觀察射線 $p(t) = o + t\hat{d}$、法向量 $n = e_1 \times e_2$ 與 UV 落點判定。

---

## 線上展示方式（3 種免費部署）

### 方法 1：Netlify Drop（最快，免註冊 CLI）
1. 前往 https://app.netlify.com/drop
2. 直接將整個專案資料夾拖曳到網頁上，幾秒內即可獲得公開網址。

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
