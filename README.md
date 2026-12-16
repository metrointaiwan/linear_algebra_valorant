# VALORANT 線代專題：雙視角 3D 投影與爆頭判定實驗室

這是一個純前端（HTML / CSS / JavaScript + KaTeX）製作的互動式線性代數專題簡報與 3D 教學網站，開啟 `index.html` 預設顯示 **13 頁專題簡報**，並可一鍵切換至「3D 互動實驗室 Demo」，不需任何後端或編譯步驟，即可直接於本機瀏覽器開啟或部署到免費靜態網站託管服務。

## 核心線性代數內容導覽

### 1. 透視投影與齊次座標（Slide 04）
透過 $4 \times 4$ 齊次投影矩陣將 3D 座標轉換為齊次座標，並令 $w = z$ 執行透視除法產生「近大遠小」效果：

$$\begin{bmatrix} x' \\ y' \\ z' \\ w \end{bmatrix} = M_{\text{proj}} \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix} \implies \left(\frac{x'}{w},\ \frac{y'}{w}\right) = \left(\frac{x}{z},\ \frac{y}{z}\right)$$

### 2. 牆角近大遠小與交戰「角度優勢」幾何模型（Slide 05 · 內建互動式探頭模擬器）
本網站已於 **Slide 05** 內建**互動式牆角探頭模擬器**（支援直接拖曳玩家 $A$ / $B$ 圓圈、調整離牆角距離與探頭量，以及「播放同步探頭」動畫），結合透視投影「近大遠小」原理解釋 FPS 交戰中「離牆角越遠越先看到對手」的角度優勢（Angle Advantage）：

#### 幾何變數定義
- $d_A, d_B$：玩家 $A$（遠離牆角）與玩家 $B$（靠近牆角）中心到牆角之距離（$d_A > d_B$）。
- $r$：玩家身體圓圈半徑（眼睛中心至最外側肩膀圓點之半身寬度）。
- $x_{\text{遮擋}}$：牆角在玩家 $B$ 身上造成的視線遮擋寬度。
- $\Delta x_{\text{暴露}}$：玩家 $B$ 超出遮擋線、實際暴露在玩家 $A$ 視野中的身體寬度。
- $f, z$：$f$ 為虛擬攝影機焦距；$z = d_A + d_B$ 為兩名玩家之間的總深度距離。
- $\theta_A, \theta_B$：牆角切線（實線）與中心視線（虛線）之夾角；夾角越小代表橫拉時越快露出身體。

#### 公式推導
1. **對頂角相似三角形（牆角遮擋寬度）**
   $$\frac{x_{\text{遮擋}}}{d_B} = \frac{r}{d_A} \implies x_{\text{遮擋}} = r \cdot \frac{d_B}{d_A}$$
2. **玩家 $B$ 實際暴露的 3D 身體寬度（$d_A > d_B$）**
   $$\Delta x_{\text{暴露}} = r - x_{\text{遮擋}} = r\left(1 - \frac{d_B}{d_A}\right) > 0$$
3. **投影至玩家 $A$ 2D 螢幕的像素寬度（透視除法 $\div z$）**
   $$\Delta x'_{\text{螢幕}} = f \cdot \frac{\Delta x_{\text{暴露}}}{z} = f \cdot \frac{r\left(1 - \frac{d_B}{d_A}\right)}{d_A + d_B}$$
4. **視線切線與中心線夾角對比（雙射線模型）**
   $$\tan\theta_A \approx \frac{r\left(1 - \frac{d_B}{d_A}\right)}{d_A + d_B} < \tan\theta_B = \frac{r}{d_A}$$

> **物理結論**：因透視除法除以深度 $z$，貼牆者（$B$）眼中的牆角被高度放大而遮蔽視野；遠牆者（$A$）與牆角深度比值接近 $1$，故能先看見 $B$ 暴露的身體。

### 3. 全專案線性代數核心公式與方法總表（Slide 10–11）

| 專題階段 / 模組 | 核心數學公式 | 對應線性代數方法 |
| --- | --- | --- |
| 1. 向量正規化 | $\hat{\mathbf{d}} = \frac{\mathbf{d}}{\|\mathbf{d}\|}$ | 歐幾里得範數與單位向量 |
| 2. 視野與閃光判定 | $\hat{\mathbf{f}} \cdot \hat{\mathbf{e}} = \cos\theta$ | 向量內積與夾角餘弦 |
| 3. 角色轉身與視角 | $\mathbf{v}' = R_y(\theta)\mathbf{v},\ R_y(\theta)=\begin{bmatrix}\cos\theta & 0 & \sin\theta \\ 0 & 1 & 0 \\ -\sin\theta & 0 & \cos\theta\end{bmatrix}$ | 線性變換與正交矩陣（$R^T R = I$） |
| 4. 3D 轉 2D 透視成像 | $\begin{bmatrix}x'\\y'\\z'\\w\end{bmatrix}=M_{\text{MVP}}\begin{bmatrix}x\\y\\z\\1\end{bmatrix},\ \left(\frac{x'}{w},\frac{y'}{w}\right)$ | 齊次座標與矩陣合成 |
| 5. 牆角近大遠小與角度優勢 | $\Delta x_{\text{暴露}} = r\left(1 - \frac{d_B}{d_A}\right),\ \Delta x'_{\text{螢幕}} = f \cdot \frac{\Delta x_{\text{暴露}}}{d_A + d_B}$ | 相似比例幾何與透視除法深度縮放 |
| 6. 正交投影（小地圖） | $P_{\text{ortho}}\mathbf{v} = \begin{bmatrix}x \\ y \\ 0\end{bmatrix}$ | 正交投影矩陣與降維（$\det(P)=0$） |
| 7. 2D 點擊反投影射線 | $\mathbf{p}(t) = \mathbf{o} + t\hat{\mathbf{d}}\ (t \ge 0)$ | 反矩陣運算與向量參數式 |
| 8. 平面法向量與求交 | $\mathbf{n} = \mathbf{a} \times \mathbf{b},\ t = \frac{\mathbf{n}\cdot(\mathbf{p}_0 - \mathbf{o})}{\mathbf{n}\cdot\hat{\mathbf{d}}}$ | 向量外積與超平面方程式 |
| 9. 框內邊界與距離 | $u = \frac{(\mathbf{p}-\mathbf{p}_0)\cdot\mathbf{e}_1}{\mathbf{e}_1\cdot\mathbf{e}_1}\in[0,1],\ t = (\mathbf{p}-\mathbf{o})\cdot\hat{\mathbf{d}}$ | 正交投影與局部基底 |
| 10. 動態重算 AABB | $x_{\min} = \min(v'_{ix}),\ x_{\max} = \max(v'_{ix})$ | 極值包絡與軸對齊子空間邊界 |
| 11. OBB 轉局部座標 | $\mathbf{o}_{\text{loc}} = R^T(\mathbf{o}-\mathbf{c}),\ \hat{\mathbf{d}}_{\text{loc}} = R^T\hat{\mathbf{d}},\ t = \frac{\pm w - o_{\text{loc},x}}{\hat{d}_{\text{loc},x}}$ | 基底變換與轉置反矩陣（$R^{-1}=R^T$） |

### 4. 雙視角互動實驗室 Demo（Slide 12 & 頂部切換）
- 支援第一人稱透視／正交投影切換、動態 AABB 粗篩框，以及以 Hitbox 中心為原點近距離旋轉觀察射線 $\mathbf{p}(t) = \mathbf{o} + t\hat{\mathbf{d}}$、法向量 $\mathbf{n} = \mathbf{e}_1 \times \mathbf{e}_2$ 與 UV 落點判定。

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
